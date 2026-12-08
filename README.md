# Skills de Bruno Francesco

Repositório de skills para fluxos de trabalho em marketing e analytics.

## Analisar performance de campanhas

Use a skill para comparar campanhas a partir de um CSV do Google Ads ou de uma base equivalente. A análise combina CPA consolidado, volume de conversões, dispersão diária, dias atípicos e tendência. Com uma meta de CPA, ela também mostra a proporção de dias com CPA definido que ficaram dentro da meta.

### Prepare o CSV

| Campo | O que incluir |
| --- | --- |
| Campanha | Nome ou identificador da campanha |
| Data | Dia a que os resultados se referem |
| Custo | Investimento na linha |
| Conversões | Total de conversões na linha |

Cliques, impressões e código da moeda são opcionais. A base pode ter várias linhas por campanha e dia, como em exportações por hora ou dispositivo, desde que os valores possam ser somados sem sobreposição.

### O que digitar para usar a skill

Baixe o [SKILL.md](analisar-performance-de-campanhas/SKILL.md). A forma de chamar a skill depende de onde você vai usá-la.

**ChatGPT com os arquivos anexados**

Anexe o `SKILL.md` e o CSV a uma conversa com execução de código. Basta escrever uma frase em linguagem natural. Copie um destes pedidos e adapte à sua análise.

- **Comparar com a meta.** Siga o SKILL.md anexado e execute a análise do CSV. Minha meta é CPA de R$ 50. Compare as campanhas e diga qual você manteria em acompanhamento e qual investigaria primeiro. Justifique com CPA, conversões e estabilidade diária.
- **Comparar sem meta.** Siga o SKILL.md anexado e compare o CPA consolidado, o volume de conversões e a variação diária das campanhas no CSV.
- **Investigar um CPA que subiu.** Siga o SKILL.md anexado e analise a campanha [nome]. Compare os últimos sete dias com os sete anteriores e mostre quais dias merecem investigação.

**Codex com a skill instalada no projeto**

Coloque o arquivo em `.agents/skills/analisar-performance-de-campanhas/SKILL.md` dentro do seu projeto. No seletor de skills, escolha `analisar-performance-de-campanhas`. No Codex CLI ou na extensão da IDE, digite `$` e selecione a skill. Depois da menção, escreva o pedido e informe o caminho do CSV.

```text
$analisar-performance-de-campanhas Analise campanhas.csv com meta de CPA de R$ 50. Diga qual campanha merece investigação primeiro e explique por quê.
```

Veja a [documentação de skills do Codex](https://developers.openai.com/codex/skills).

### Execute localmente com Python

Copie o bloco Python do [SKILL.md](analisar-performance-de-campanhas/SKILL.md) para um arquivo chamado `analisar_campanhas.py`, sem os delimitadores do bloco Markdown. Execute com Python 3.9 ou posterior. O script usa apenas a biblioteca padrão e devolve os resultados em JSON.

```bash
python analisar_campanhas.py campanhas.csv --meta 50 --detalhes
```

A opção `--detalhes` inclui a série diária. Use `--help` para consultar as opções de formato de data, separador decimal, janela móvel e nível de confiança.

### Interprete o resultado

O CPA consolidado divide o custo total pelo total de conversões. O custo de dias sem conversão entra nessa conta, embora o CPA desses dias seja indefinido. Use a dispersão, os dias atípicos e a tendência para orientar o acompanhamento e priorizar investigações.
