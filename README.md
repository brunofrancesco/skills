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

### Use no ChatGPT ou no Codex

1. Baixe o [SKILL.md](analisar-performance-de-campanhas/SKILL.md).
2. No **ChatGPT**, anexe o `SKILL.md` e o CSV a uma conversa com execução de código. Peça ao ChatGPT para seguir as instruções do arquivo e executar a análise.
3. No **Codex**, coloque o arquivo em `.agents/skills/analisar-performance-de-campanhas/SKILL.md` dentro do seu projeto. Abra o projeto no Codex e selecione `analisar-performance-de-campanhas` pelo menu de skills. Informe o caminho do CSV. Veja a [documentação de skills do Codex](https://developers.openai.com/codex/skills).

**Exemplo de pedido**

> Use a skill analisar-performance-de-campanhas com este CSV. Minha meta é CPA de R$ 50. Compare as campanhas, indique qual merece investigação primeiro e explique qual você acompanharia na próxima semana.

Se você ainda não tiver uma meta de CPA, peça uma comparação entre as campanhas. Para investigar um resultado, informe a campanha, o período e a pergunta que você quer responder.

### Execute localmente com Python

Copie o bloco Python do [SKILL.md](analisar-performance-de-campanhas/SKILL.md) para um arquivo chamado `analisar_campanhas.py`, sem os delimitadores do bloco Markdown. Execute com Python 3.9 ou posterior. O script usa apenas a biblioteca padrão e devolve os resultados em JSON.

```bash
python analisar_campanhas.py campanhas.csv --meta 50 --detalhes
```

A opção `--detalhes` inclui a série diária. Use `--help` para consultar as opções de formato de data, separador decimal, janela móvel e nível de confiança.

### Interprete o resultado

O CPA consolidado divide o custo total pelo total de conversões. O custo de dias sem conversão entra nessa conta, embora o CPA desses dias seja indefinido. Use a dispersão, os dias atípicos e a tendência para orientar o acompanhamento e priorizar investigações.
