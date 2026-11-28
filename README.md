# Portfólio: gestão de contratos de energia no Mercado Livre (ACL)

Estudo independente sobre a gestão técnica, econômica e contratual de unidades consumidoras no **Ambiente de Contratação Livre (ACL)** de energia elétrica, a partir de contratos reais de órgãos públicos e de dados públicos.

> Estudo independente desenvolvido com dados públicos da CCEE e documentos do PNCP. Não é trabalho prestado aos órgãos citados.

## Casos

| Caso | Contrato | Situação | Links |
|---|---|---|---|
| **SAAE Lençóis Paulista** (saneamento, 15 unidades consumidoras) | Contrato nº 04/2025, energia incentivada 50%, 2025–2027 | Concluído | [Notebook](saae_lp/saae_lp.ipynb) · [Plataforma](https://izaquenmsouza.github.io/portfolio-gestor-energia-acl/) · [Resumo do caso](saae_lp/README.md) |
| SEMAE Piracicaba (saneamento, 17 unidades consumidoras) | Contrato 2023–2027 | Em andamento | — |
| UNICAMP (campus universitário) | Contrato emergencial 2026 | Em andamento | — |

## O que cada caso contém

- **Notebook em Python** (pandas e DuckDB), escrito como uma análise exploratória em capítulos: conferência da base, carteira, aderência contratual, sazonalidade, perfil horário, flexibilidade, exposição ao PLD, previsibilidade, custos e estratégia de renovação. Cada capítulo termina com conclusões e recomendações.
- **Plataforma interativa** (HTML + Apache ECharts), que mostra os resultados de forma navegável: visão geral, carteira de unidades, mapa de consumo, matriz histórica com curva de carga horária e página individual de cada unidade.

## Fontes de dados

- **CCEE – Dados Abertos:** consumo horário por perfil de agente e PLD horário ([dadosabertos.ccee.org.br](https://dadosabertos.ccee.org.br/)).
- **PNCP – Portal Nacional de Contratações Públicas:** editais, termos de referência e contratos ([pncp.gov.br](https://pncp.gov.br/)).
- **Portais da transparência** dos órgãos, para pagamentos.

Os documentos originais (PDFs) e as bases brutas não são publicados neste repositório; são usados apenas os parâmetros e os dados agregados necessários.

## Cuidados adotados

- Separação explícita entre **dado real**, **estimativa** e **cenário hipotético**.
- Inconsistências tratadas como **pontos de conferência**, não como erro de alguém.
- Sem endereços ou localização das unidades consumidoras (infraestrutura de saneamento).
- Os dados da CCEE têm defasagem de publicação: as análises não são monitoramento em tempo real.

## Autor

**Izaque Souza** · [LinkedIn](https://www.linkedin.com/in/izaque-souza-367033114)

## Licença

Conteúdo sob [CC BY-NC 4.0](LICENSE): pode ser compartilhado e adaptado com crédito, sem uso comercial.
