---
name: analisar-performance-de-campanhas
description: Analisa a performance de campanhas a partir de um CSV do Google Ads ou de uma base equivalente. Use para comparar CPA, volume, estabilidade, dias atípicos e tendência, ou para fundamentar uma decisão de acompanhamento ou investigação.
---

# Analisar performance de campanhas

Transforme uma exportação de mídia em uma decisão acompanhada de números e limites. Trabalhe com os dados fornecidos pelo usuário e responda no idioma da pergunta.

## Antes de calcular

- Se o CSV estiver ausente, peça uma exportação com campanha, data, custo e conversões. Cliques, impressões e código da moeda são úteis. Uma exportação pode ter várias linhas por campanha e dia devido à granularidade horária ou às segmentações. Confirme que as linhas são aditivas se houver indícios de sobreposição.
- Use a meta de CPA informada pelo usuário. Sem meta, faça a comparação sem classificar as campanhas como dentro ou fora dela. Para reproduzir a atividade do MBA, use a meta didática de R$ 50 quando solicitada. Os parâmetros iniciais são janela móvel de 7 dias, classes de histograma de 10 unidades monetárias e IC de 95%.
- Use o bloco Python abaixo como fonte de cálculo. Execute-o com a base anexada e os parâmetros vigentes no ambiente de análise. Ele requer apenas a biblioteca padrão do Python 3.9 ou posterior. Para executar como script, extraia apenas o conteúdo do bloco para um arquivo temporário e passe o caminho real do CSV. Se a conta não permitir executar código, informe quais cálculos precisam de execução e peça os resultados computados antes de quantificar. Preserve o CSV recebido.
- Confira o intervalo, as campanhas, a moeda e os totais brutos no resultado. Investigue cabeçalhos, separadores ambíguos, moedas misturadas, linhas duplicadas e campos ausentes antes de interpretar. Um dia ausente permanece ausente. Um dia registrado sem conversões tem CPA indefinido, mas seu custo conta nas razões de somas.

## Interprete os resultados

1. Comece com CPA consolidado e conversões. Para comparar constância, use o desvio padrão populacional e o IQR dos CPAs diários definidos. Se houver visualização, use mesmas classes e eixos no histograma e mostre o CPA diário junto ao móvel.
2. Leia a frequência histórica como a proporção de dias com CPA definido em que ele foi menor ou igual ao limiar. Mostre o denominador. Para um dia atípico, cite data, CPA, custo e conversões. Compare a mudança hipotética no CPA consolidado com a meta ou outra referência comercial relevante. Mantenha esses dias na análise principal.
3. Compare os últimos sete dias de calendário aos sete anteriores, com as mesmas datas entre campanhas. Relacione o resultado com a inclinação da regressão diária em moeda por dia, o IC e o p-valor. A regressão tem intercepto e dá peso igual a cada dia com CPA definido. Se o IC incluir zero, descreva as direções que os dados admitem.
4. Rode com --detalhes para inspecionar as séries diárias. Procure sequências ou mudanças de amplitude nos resíduos e indique dias com distância de Cook maior que 4/n como triagem. Os p-valores e intervalos são convencionais, condicionados às hipóteses do modelo. Se o usuário pedir os intervalos da curva, distinga o IC pontual da média do intervalo para um novo dia nas datas observadas. Um histórico curto, sazonalidade e dias influentes limitam a extrapolação. Evite atribuição causal ou uma promessa de desempenho futuro.
5. Entregue uma síntese por campanha com CPA, conversões, dispersão, dias atípicos, comparação semanal e tendência com IC. Inclua a frequência em relação à meta quando ela existir. Encerre com a decisão que os dados sustentam, o que verificar e o que faria mudar a decisão. Uma pergunta focada pode receber uma resposta focada. Mantenha precisão completa nos cálculos e arredonde apenas a apresentação.

Exemplo de pedido para a aula. “Use esta Skill com o CSV anexado. A meta é R$ 50. Compare as três campanhas e diga qual merece investigação primeiro e qual você acompanharia na próxima semana.”

## Motor de cálculo

Uso no ambiente de análise. `python calcular.py arquivo.csv --meta 50`. Sem `--meta`, a análise segue sem meta. Se houver ambiguidade, use `--decimal ,` ou `--decimal .` e, para datas não ISO, informe `--formato-data` quando o padrão não for dia/mês/ano. `--limiar` acrescenta um ponto de leitura da ECDF sem alterar a meta. `--detalhes` inclui as séries diárias e seus intervalos no JSON.

~~~python
import argparse
import csv
import io
import json
import math
import re
import statistics
import unicodedata
from collections import defaultdict
from datetime import date, datetime, timedelta
from decimal import Decimal
from pathlib import Path

ALIASES = {
    "campanha": {"campanha", "campaign", "nome da campanha", "campaign name"},
    "dia": {"dia", "data", "day", "date"},
    "custo": {"custo", "cost", "spend", "investimento"},
    "conversoes": {"conversoes", "conversions"},
    "cliques": {"cliques", "clicks"},
    "impressoes": {"impr", "impressoes", "impressions", "impr."},
    "moeda": {"codigo da moeda", "currency code", "moeda", "currency"},
}
OBRIGATORIAS = {"campanha", "dia", "custo", "conversoes"}
METRICAS = ("custo", "impressoes", "cliques", "conversoes")
UM_DIA = timedelta(days=1)


def normalizar(texto):
    sem_acentos = unicodedata.normalize("NFKD", texto).encode("ascii", "ignore").decode()
    return " ".join(sem_acentos.casefold().replace("_", " ").split())


def ler_csv(caminho):
    bruto = Path(caminho).read_bytes()
    try:
        texto = bruto.decode("utf-8-sig")
    except UnicodeDecodeError:
        texto = bruto.decode("cp1252")

    # O Google Ads pode colocar título e período antes do cabeçalho.
    linhas = texto.splitlines(keepends=True)
    for numero, linha in enumerate(linhas[:15]):
        for separador in (",", ";", "\t"):
            nomes = [normalizar(c) for c in next(csv.reader([linha], delimiter=separador), [])]
            colunas = {}
            for campo, aliases in ALIASES.items():
                indices = [i for i, nome in enumerate(nomes) if nome in aliases]
                if indices:
                    colunas[campo] = indices
            if OBRIGATORIAS <= colunas.keys():
                if any(len(indices) > 1 for indices in colunas.values()):
                    raise ValueError("Há colunas equivalentes repetidas. Identifique a coluna correta.")
                leitor = csv.reader(io.StringIO("".join(linhas[numero + 1 :]), newline=""),
                                    delimiter=separador, strict=True)
                return leitor, {campo: v[0] for campo, v in colunas.items()}, len(nomes), numero + 1
    raise ValueError("Cabeçalho não reconhecido. Verifique campanha, data, custo e conversões.")


def registros(caminho, formato_data):
    leitor, colunas, largura, cabecalho = ler_csv(caminho)
    vistos, linhas = set(), []
    totalizadores = 0
    for linha in leitor:
        numero = cabecalho + leitor.line_num
        if not any(c.strip() for c in linha):
            continue
        if len(linha) != largura:
            raise ValueError(f"Linha {numero}: número de campos diferente do cabeçalho.")
        row = {campo: linha[i].strip() for campo, i in colunas.items()}
        campanha = normalizar(row["campanha"])
        if campanha.startswith("total:") or (
            campanha in {"total", "totals", "totais"} and row["dia"] in {"", "--", "-"}
        ):
            totalizadores += 1
            continue
        try:
            try:
                row["dia"] = date.fromisoformat(row["dia"])
            except ValueError:
                row["dia"] = datetime.strptime(row["dia"], formato_data).date()
        except ValueError as erro:
            raise ValueError(f"Linha {numero}: data inválida. Confira o formato da data.") from erro
        if not campanha:
            raise ValueError(f"Linha {numero}: campanha ausente.")
        assinatura = tuple(c.strip() for c in linha)
        if assinatura in vistos:
            raise ValueError(f"Linha {numero}: registro idêntico repetido. Revise a exportação.")
        vistos.add(assinatura)
        linhas.append((numero, row))
    if not linhas:
        raise ValueError("Nenhuma linha de dados foi encontrada.")
    return linhas, totalizadores


def limpar_valor(texto):
    valor = re.sub(r"^(?:R\$|US\$|\$|€|£)\s*", "", texto)
    return re.sub(r"[\s\u00a0\u202f]+", "", valor)


def padrao_numero(decimal):
    decimal_regex = re.escape(decimal)
    grupo = r"\." if decimal == "," else ","
    return re.compile(rf"(?:\d+|\d{{1,3}}(?:{grupo}\d{{3}})+)(?:{decimal_regex}\d+)?")


def agrupar(caminho, formato_data, decimal):
    linhas, totalizadores = registros(caminho, formato_data)
    medidas = [k for k in METRICAS if k in linhas[0][1]]
    tokens = [(numero, k, limpar_valor(r[k])) for numero, r in linhas for k in medidas]
    formatos = {d: padrao_numero(d) for d in (",", ".")}
    candidatos = [decimal] if decimal else list(formatos)
    opcoes = [d for d in candidatos if all(formatos[d].fullmatch(v) for _, _, v in tokens)]
    if not opcoes:
        for numero, k, valor in tokens:
            if not any(formatos[d].fullmatch(valor) for d in candidatos):
                raise ValueError(f"Linha {numero}: valor ausente, negativo ou inválido em {k}.")
        raise ValueError("Há convenções numéricas diferentes na mesma exportação.")
    if len(opcoes) == 2 and any("," in v or "." in v for _, _, v in tokens):
        raise ValueError("Separador decimal ambíguo. Informe --decimal , ou --decimal .")
    decimal = opcoes[0]
    grupo = "." if decimal == "," else ","
    moedas = {r.get("moeda", "").upper() for _, r in linhas}
    if len(moedas) > 1 or ("moeda" in linhas[0][1] and moedas == {""}):
        raise ValueError("Moeda ausente ou misturada. Separe e identifique os registros por moeda.")
    agrupado = defaultdict(lambda: defaultdict(lambda: dict.fromkeys(medidas, Decimal(0))))
    for _, row in linhas:
        totais = agrupado[row["campanha"]][row["dia"]]
        for k in medidas:
            valor = limpar_valor(row[k]).replace(grupo, "").replace(decimal, ".")
            totais[k] += Decimal(valor)
    return agrupado, medidas, moedas.pop() or None, len(linhas), totalizadores


def razao(numerador, denominador, escala=1):
    if numerador is None or not denominador:
        return None
    return float(numerador / denominador * escala)


def consolidar(linhas, medidas):
    return {k: sum((r[k] for r in linhas), Decimal(0)) for k in medidas}


def quantil(ordenados, probabilidade):
    posicao = (len(ordenados) - 1) * probabilidade
    i = math.floor(posicao)
    return ordenados[i] + (posicao - i) * (ordenados[min(i + 1, len(ordenados) - 1)] - ordenados[i])


# NIST DLMF 8.17.22–23: fração contínua da beta incompleta regularizada.
def beta_regularizada(x, a, b):
    if x <= 0 or x >= 1:
        return float(x >= 1)
    if x > (a + 1) / (a + b + 2):
        return 1.0 - beta_regularizada(1.0 - x, b, a)
    log_fator = (math.lgamma(a + b) - math.lgamma(a) - math.lgamma(b)
                 + a * math.log(x) + b * math.log1p(-x))
    pequeno = 1e-300

    def seguro(v):
        return v if abs(v) >= pequeno else math.copysign(pequeno, v)

    c, d, fracao = 1.0, 0.0, 1.0
    for m in range(2000):
        par = 0.0 if m == 0 else m * (b - m) * x / ((a + 2*m - 1) * (a + 2*m))
        impar = -(a + m) * (a + b + m) * x / ((a + 2*m) * (a + 2*m + 1))
        for coef in ((impar,) if m == 0 else (par, impar)):
            d = 1.0 / seguro(1.0 + coef * d)
            c = seguro(1.0 + coef / c)
            ajuste = c * d
            fracao *= ajuste
        if m > 0 and abs(ajuste - 1.0) < 3e-14:
            return min(1.0, max(0.0, math.exp(log_fator) / (a * fracao)))
    raise ArithmeticError("A série não convergiu para a distribuição t.")


def p_bilateral(t, gl):
    # Relação entre t central e beta incompleta usada em stats::pt no R.
    z = t * t
    if z < 1.0:
        return 1.0 - beta_regularizada(z / (gl + z), 0.5, gl / 2)
    return beta_regularizada(gl / (gl + z), gl / 2, 0.5)


def critico_t(nivel, gl):
    alvo = 1.0 - nivel
    inferior, superior = 0.0, 1.0
    while p_bilateral(superior, gl) > alvo:
        superior *= 2.0
    for _ in range(70):
        meio = (inferior + superior) / 2.0
        if p_bilateral(meio, gl) > alvo:
            inferior = meio
        else:
            superior = meio
    return (inferior + superior) / 2.0


def regressao(serie, inicio, nivel):
    validos = [r for r in serie if r["cpa_diario"] is not None]
    n = len(validos)
    if n < 3:
        return {"n": n, "aviso": "São necessários pelo menos três dias com CPA definido."}
    x = [(r["dia"] - inicio).days for r in validos]
    y = [r["cpa_diario"] for r in validos]
    xm, ym = statistics.mean(x), statistics.mean(y)
    sxx = math.fsum((t - xm)**2 for t in x)
    inclinacao = math.fsum((t - xm) * (v - ym) for t, v in zip(x, y)) / sxx
    intercepto = ym - inclinacao * xm
    estimados = [intercepto + inclinacao * t for t in x]
    residuos = [v - fit for v, fit in zip(y, estimados)]
    sq_erro = math.fsum(r*r for r in residuos)
    sq_total = math.fsum((v - ym)**2 for v in y)
    gl = n - 2
    r2 = 1 - sq_erro / sq_total if sq_total else None
    sigma = math.sqrt(sq_erro / gl)
    resultado = {
        "n": n, "gl": gl, "intercepto": intercepto, "estimativa": inclinacao,
        "erro_residual": sigma, "r2": r2,
        "r2_ajustado": 1 - (1 - r2) * (n - 1) / gl if r2 is not None else None,
    }
    if sigma <= 4 * math.ulp(max(y)):
        resultado["aviso"] = "Ajuste constante ou praticamente perfeito. Inferência indisponível."
        return resultado

    critico = critico_t(nivel, gl)
    ep = sigma / math.sqrt(sxx)
    t = inclinacao / ep
    resultado.update(erro_padrao=ep, estatistica_t=t, p_valor=p_bilateral(t, gl),
                     limite_inferior=inclinacao - critico * ep,
                     limite_superior=inclinacao + critico * ep)
    influentes = []
    for row, tempo, fit, residuo in zip(validos, x, estimados, residuos):
        h = 1/n + (tempo - xm)**2 / sxx
        cook = (residuo / sigma)**2 * h / (2 * (1 - h)**2)
        erro_media = critico * sigma * math.sqrt(h)
        erro_dia = critico * sigma * math.sqrt(1 + h)
        row.update(estimado=fit, residuo=residuo, cook=cook,
                   ic_inferior=fit - erro_media, ic_superior=fit + erro_media,
                   ip_inferior=fit - erro_dia, ip_superior=fit + erro_dia)
        if cook > 4/n:
            influentes.append(row["dia"].isoformat())
    resultado["dias_influentes"] = influentes
    return resultado


def intervalo_dias(fim, tamanho):
    inicio = fim - timedelta(days=tamanho - 1)
    return [inicio + i * UM_DIA for i in range(tamanho)]


def cpa_janela(dias, fim, tamanho):
    recorte = intervalo_dias(fim, tamanho)
    if not all(d in dias for d in recorte):
        return None
    custo = sum(dias[d]["custo"] for d in recorte)
    conversoes = sum(dias[d]["conversoes"] for d in recorte)
    return razao(custo, conversoes)


def analisar_campanha(dias, inicio, fim, medidas, meta, limiares, janela, nivel, classe, detalhes):
    total = consolidar(dias.values(), medidas)
    cpa = razao(total["custo"], total["conversoes"])
    resultados = {
        "totais": {k: float(v) for k, v in total.items()},
        "cpa": cpa,
        "cpc": razao(total["custo"], total.get("cliques")),
        "cpm": razao(total["custo"], total.get("impressoes"), 1000),
        "ctr_pct": razao(total.get("cliques"), total.get("impressoes"), 100),
        "taxa_conversao_pct": razao(total["conversoes"], total.get("cliques"), 100),
        "meta_atingida": cpa <= meta if meta is not None and cpa is not None else None,
        "dias_observados": len(dias),
        "dias_ausentes_no_periodo": (fim - inicio).days + 1 - len(dias),
        "dias_sem_conversoes": sum(r["conversoes"] == 0 for r in dias.values()),
        "cpa_7d_anteriores": cpa_janela(dias, fim - timedelta(days=7), 7),
        "cpa_ultimos_7d": cpa_janela(dias, fim, 7),
        "cpa_movel_na_data_final": cpa_janela(dias, fim, janela),
    }
    serie = [
        {"dia": d, "cpa_diario": razao(r["custo"], r["conversoes"]),
         "cpa_movel": cpa_janela(dias, d, janela)}
        for d, r in sorted(dias.items())
    ]
    valores = sorted(r["cpa_diario"] for r in serie if r["cpa_diario"] is not None)
    resultados["dias_validos"] = len(valores)
    if valores:
        q1, mediana, q3, p90 = (quantil(valores, q) for q in (0.25, 0.5, 0.75, 0.9))
        iqr = q3 - q1
        inferior, superior = q1 - 1.5 * iqr, q3 + 1.5 * iqr
        atipicos = [r for r in serie if r["cpa_diario"] is not None
                    and (r["cpa_diario"] < inferior or r["cpa_diario"] > superior)]
        atipicos_dias = {r["dia"] for r in atipicos}
        sem_atipicos = consolidar([v for d, v in dias.items() if d not in atipicos_dias], medidas)
        cpa_hipotetico = razao(sem_atipicos["custo"], sem_atipicos["conversoes"])
        faixas = defaultdict(int)
        for v in valores:
            faixas[math.floor(v / classe)] += 1
        resultados.update(
            variancia=statistics.pvariance(valores), desvio_padrao=statistics.pstdev(valores),
            q1=q1, mediana=mediana, q3=q3, p90=p90, iqr=iqr,
            tukey_inferior=inferior, tukey_superior=superior,
            outliers=[
                {"dia": r["dia"].isoformat(), "cpa_diario": r["cpa_diario"],
                 "custo": float(dias[r["dia"]]["custo"]),
                 "conversoes": float(dias[r["dia"]]["conversoes"])}
                for r in atipicos
            ],
            parcela_custo_outliers=razao(total["custo"] - sem_atipicos["custo"], total["custo"]),
            cpa_sem_outliers=cpa_hipotetico,
            diferenca_cpa_hipotetica=cpa_hipotetico - cpa if cpa_hipotetico is not None else None,
            ecdf=[{"limiar": v, "dias_ate_limiar": sum(c <= v for c in valores),
                   "dias_com_cpa": len(valores)} for v in limiares],
            histograma=[{"inicio": i * classe, "fim": (i+1) * classe, "dias": qtd}
                        for i, qtd in sorted(faixas.items())],
        )
    else:
        resultados["aviso"] = "Todos os CPAs diários são indefinidos."
    resultados["tendencia"] = regressao(serie, inicio, nivel)
    if detalhes:
        resultados["serie"] = [dict(r, dia=r["dia"].isoformat()) for r in serie]
    return resultados


def main():
    cli = argparse.ArgumentParser(description="Analisa um CSV de campanhas.")
    cli.add_argument("csv")
    cli.add_argument("--meta", type=float)
    cli.add_argument("--limiar", type=float, action="append", default=[])
    cli.add_argument("--janela", type=int, default=7)
    cli.add_argument("--classe", type=float, default=10.0)
    cli.add_argument("--confianca", type=float, default=0.95)
    cli.add_argument("--formato-data", default="%d/%m/%Y")
    cli.add_argument("--decimal", choices=[",", "."])
    cli.add_argument("--detalhes", action="store_true")
    args = cli.parse_args()
    if args.meta is not None and (not math.isfinite(args.meta) or args.meta <= 0):
        cli.error("A meta deve ser positiva e finita.")
    if any(v < 0 or not math.isfinite(v) for v in args.limiar):
        cli.error("O limiar deve ser finito e não negativo.")
    if args.janela < 1 or not (0 < args.confianca < 1) or not (0 < args.classe < math.inf):
        cli.error("Confira a janela, o nível de confiança e a largura da classe.")
    try:
        dados, medidas, moeda, n, totais_ignorados = agrupar(args.csv, args.formato_data, args.decimal)
        inicio = min(min(dias) for dias in dados.values())
        fim = max(max(dias) for dias in dados.values())
        limiares = sorted(set(args.limiar + ([args.meta] if args.meta is not None else [])))
        campanhas = {
            nome: analisar_campanha(dias, inicio, fim, medidas, args.meta, limiares,
                                    args.janela, args.confianca, args.classe, args.detalhes)
            for nome, dias in sorted(dados.items())
        }
    except (OSError, UnicodeError, csv.Error, ValueError, ArithmeticError) as erro:
        cli.error(str(erro))
    geral = consolidar([r for dias in dados.values() for r in dias.values()], medidas)
    relatorio = {
        "inicio": inicio.isoformat(), "fim": fim.isoformat(), "moeda": moeda,
        "linhas": n, "dias_campanha": sum(len(dias) for dias in dados.values()),
        "linhas_de_totais_ignoradas": totais_ignorados,
        "meta": args.meta, "janela": args.janela, "nivel_confianca": args.confianca,
        "totais": {k: float(v) for k, v in geral.items()}, "campanhas": campanhas,
    }
    print(json.dumps(relatorio, ensure_ascii=True, allow_nan=False, indent=2))


if __name__ == "__main__":
    main()
~~~
