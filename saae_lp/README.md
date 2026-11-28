# SAAE Lençóis Paulista: gestão do contrato de energia no Mercado Livre

> Estudo independente com dados públicos da CCEE e documentos do PNCP. Não é trabalho prestado ao SAAE Lençóis Paulista. Valores marcados como estimativa ou cenário são hipotéticos.

**Cliente:** autarquia de água e esgoto com 15 unidades consumidoras (estações de tratamento, poços e elevatórias), no mercado livre desde jun/2025.
**Contrato:** nº 04/2025 (Pregão Eletrônico nº 90006/2025), energia incentivada 50%, de mai/2025 a dez/2027; 1,40 MW médio em 2025 e 1,60 MW médio em 2026–2027, flat; flexibilidade de ±30%; R$ 264,14/MWh sem ICMS.
**Período analisado:** jun/2025 a set/2026 (16 meses de dados da CCEE) e histórico de consumo de ago/2022 a jul/2023, do estudo que fundamentou a contratação.

- 📓 [Notebook da análise](saae_lp.ipynb)
- 📊 [Plataforma interativa](https://izaquenmsouza.github.io/portfolio-gestor-energia-acl/)

## Principais achados

1. **O contrato está bem dimensionado.** O uso mensal ficou entre 94,5% e 107,3% do volume contratado, longe dos limites da banda (70% a 130%).
2. **O preço do contrato não é o custo da energia.** Somando encargos da CCEE, gestão e acerto horário, o custo estimado ficou entre R$ 296 e R$ 336/MWh (mai–set/2026, sem ICMS), contra R$ 264,14 do contrato. A fatura da distribuidora não está incluída.
3. **A folga contratada é cerca de 4 vezes maior que a variação observada.** Uma faixa de ±15% cobriria os cenários testados; a troca compensa se o desconto for maior que ~R$ 5–6/MWh.
4. **Sazonalidade fraca (~±4%).** A recomendação é manter o contrato flat.
5. **Só 1 das 15 unidades reduz o consumo no horário de ponta.** Deslocar bombeamento para fora da ponta é uma oportunidade a investigar, com efeito na fatura da distribuidora.
6. **O consumo voltou ao nível usado para contratar, mas mudou de lugar.** As 12 unidades originais estão no mesmo nível total de 2022–23; algumas consomem bem mais que antes e outras, menos.

## Roteiro do notebook

| Capítulo | Pergunta |
|---|---|
| 0. Base | Os dados são confiáveis? |
| 1. Carteira | Quem consome a energia? |
| 2. Aderência | Estou contratando demais ou de menos? |
| 3. Sazonalidade | O contrato acompanha as variações do ano? |
| 4. Perfil horário | O horário de consumo cria oportunidades? |
| 5. Flexibilidade | A folga contratada é suficiente? |
| 6. Exposição | Quanto vale o acerto horário ao PLD? |
| 7. Previsibilidade | Quanto contratar com segurança? |
| 8. Custos | Quanto a energia custa de fato? |
| 9. Renovação | Que volume e que estrutura negociar? |
| 10. Plataforma | Preparação dos dados para a plataforma |
| 11. Histórico | O consumo atual é igual ao de antes da migração? Como acompanhar cada unidade? |

## Como reproduzir

1. Instale Python 3 com `pandas`, `duckdb`, `matplotlib` e `jupyter`.
2. Baixe da CCEE (Dados Abertos) o **consumo horário por perfil de agente** de 2025 e 2026 (convertido para Parquet) e o **PLD horário** de 2025 e 2026 (CSV).
3. Ao lado do notebook, crie dois arquivos de texto com o caminho local de cada pasta: `caminho_dados.txt` (Parquets de consumo) e `caminho_pld.txt` (CSVs de PLD). Eles não são versionados.
4. Abra o `saae_lp.ipynb` e rode todas as células em ordem. Os capítulos 10 e 11 regravam a pasta `plataforma/dados/`.

## Estrutura

```
saae_lp/
├── saae_lp.ipynb                         notebook da análise
└── plataforma/
    ├── plataforma_energia_saae_lp.html   plataforma interativa (abre direto no navegador)
    └── dados/                            dados agregados exportados pelo notebook
        ├── dados_diarios.js              consumo diário por unidade e PLD médio mensal
        ├── dados_diarios_aux.js          demanda máxima horária e horas zeradas por dia
        ├── horario_indice.js             índice dos arquivos horários
        ├── horario/                      consumo horário por unidade e mês (carregado sob demanda)
        └── planejado.js                  referências de comparação (orçamento estimado e histórico)
```
