# Gestão de contrato de energia no Mercado Livre: 16 meses de consumo horário de 15 unidades consumidoras do SAAE Lençóis Paulista

Case de portfólio em gestão de energia no Ambiente de Contratação Livre (ACL), desenvolvido a partir de um contrato público real e de dados abertos da CCEE, com foco na análise de aderência contratual, perfil de consumo, flexibilidade, exposição ao PLD, custos e estratégia de renovação.

> Estudo independente desenvolvido com dados públicos da CCEE e documentos do PNCP. Não é trabalho prestado ao SAAE Lençóis Paulista.

## Acesse

- **Plataforma interativa:** https://izaquenmsouza.github.io/portfolio-gestor-energia-acl/
- **Notebook completo da análise:** https://github.com/izaquenmsouza/portfolio-gestor-energia-acl/blob/main/saae_lp/saae_lp.ipynb

## Visão geral

O SAAE Lençóis Paulista, autarquia de água e esgoto, migrou 15 unidades consumidoras (estações de tratamento, poços e elevatórias) para o mercado livre de energia a partir de jun/2025, por meio do Contrato nº 04/2025 (Pregão Eletrônico nº 90006/2025).

Este projeto analisa o contrato do ponto de vista do consultor do lado do cliente: quanto se consome, se o volume contratado está adequado, quanto a energia custa de fato e o que negociar na renovação. As análises foram feitas em Python (pandas e DuckDB) sobre a medição horária de cada unidade, e os resultados foram reunidos em uma plataforma interativa de acompanhamento.

## Objetivos do projeto

1. Validar a base de consumo horário da CCEE para as 15 unidades consumidoras do contrato.
2. Avaliar a aderência do consumo ao volume contratado e à banda de flexibilidade (±30%).
3. Investigar sazonalidade, perfil horário e comportamento no horário de ponta.
4. Estimar a exposição horária ao PLD e o custo real da energia (energia, encargos da CCEE e gestão).
5. Comparar o consumo atual com o histórico que fundamentou a contratação (2022–2023) e construir um orçamento energético estimado por unidade.
6. Propor recomendações para a renovação do contrato a partir de 2028.
7. Transformar os resultados em uma plataforma interativa, inspirada em interfaces do mercado financeiro.

## Contrato analisado

| Item | Valor |
|---|---|
| Contrato | nº 04/2025 · Pregão Eletrônico nº 90006/2025 |
| Produto | Energia incentivada 50%, centro de gravidade SE/CO |
| Vigência do suprimento | mai/2025 a dez/2027 |
| Volume | 1,40 MW médio (2025) e 1,60 MW médio (2026–2027), flat |
| Flexibilidade | ±30% ao mês |
| Preço | R$ 264,14/MWh sem ICMS |

## Base de dados

- **Consumo horário por perfil de agente (CCEE):** https://dadosabertos.ccee.org.br/dataset/consumo_horario_perfil_agente
- **PLD horário (CCEE):** https://dadosabertos.ccee.org.br/
- **Editais, termo de referência e contrato (PNCP):** https://pncp.gov.br/
- **Pagamentos:** Portal da Transparência do SAAE Lençóis Paulista.
- **Histórico de consumo de 2022–2023:** estudo que fundamentou a contratação, publicado com os documentos do pregão.

Os documentos originais (PDFs) e as bases brutas não são publicados neste repositório. São usados apenas os parâmetros e os dados agregados necessários.

## Principais resultados

**Base analisada**
- 159.912 registros horários
- 15 unidades consumidoras
- 16 meses de referência (jun/2025 a set/2026)
- 16.852,8 MWh medidos no período
- 12 meses de histórico anterior à migração (ago/2022 a jul/2023)

**Achados**
- **Contrato bem dimensionado:** uso mensal entre 94,5% e 107,3% do volume contratado, longe dos limites da banda (70% a 130%).
- **O preço do contrato não é o custo da energia:** com encargos da CCEE, gestão e acerto horário, o custo estimado ficou entre R$ 296 e R$ 336/MWh (mai–set/2026, sem ICMS), contra R$ 264,14 do contrato.
- **Folga contratual cerca de 4 vezes maior que a variação observada:** uma faixa de ±15% cobriria os cenários testados, se o desconto oferecido passar de ~R$ 5–6/MWh.
- **Sazonalidade fraca (~±4%):** a recomendação é manter o contrato flat.
- **Horário de ponta:** só 1 das 15 unidades reduz o consumo entre 18h e 21h. Deslocar bombeamento para fora da ponta é uma oportunidade a investigar.
- **Consumo de volta ao nível usado para contratar, mas redistribuído:** as 12 unidades originais estão no mesmo nível total de 2022–2023; algumas consomem bem mais que antes e outras, menos.

## Visualização

A plataforma interativa reúne os resultados em seis telas: visão geral, carteira de unidades (no estilo de uma watchlist), mapa de consumo (treemap), matriz histórica com curva de carga horária de cada dia, análise individual por unidade e uma aba com fontes e métodos. Cada unidade pode ser comparada com seis referências: orçamento energético estimado, histórico da contratação, período anterior, mesmo período do ano anterior e médias móveis de 30 e 90 dias.

https://izaquenmsouza.github.io/portfolio-gestor-energia-acl/

## Ferramentas

Python · pandas · DuckDB · matplotlib · Jupyter · HTML/CSS/JavaScript · Apache ECharts · GitHub Pages

## Estrutura do repositório

```
portfolio-gestor-energia-acl/
├── README.md
├── LICENSE
├── index.html                  redireciona para a plataforma
└── saae_lp/
    ├── README.md               resumo do caso e como reproduzir
    ├── saae_lp.ipynb           notebook da análise (capítulos 0 a 11)
    └── plataforma/
        ├── plataforma_energia_saae_lp.html
        └── dados/              dados agregados exportados pelo notebook
```

## Cuidados adotados

- Separação explícita entre **dado real**, **estimativa** e **cenário hipotético**.
- Inconsistências tratadas como **pontos de conferência**, não como erro de alguém.
- Sem endereços ou localização das unidades (infraestrutura de saneamento).
- Os dados da CCEE têm defasagem de publicação: não é monitoramento em tempo real.

## Próximos casos

- SEMAE Piracicaba (17 unidades consumidoras, contrato 2023–2027) — em andamento
- UNICAMP (campus universitário, contrato emergencial de 2026) — em andamento

## Autor

**Izaque Souza** · https://www.linkedin.com/in/izaque-souza-367033114

## Licença

Conteúdo sob [CC BY-NC 4.0](LICENSE): pode ser compartilhado e adaptado com crédito, sem uso comercial.
