# E-commerce com DAX — Star Schema no Power BI

Desafio da Formação Power BI Analyst (DIO): a partir da tabela única **Financial Sample**, criar as tabelas dimensão e fato de um modelo em estrela usando DAX.

![Esquema em estrela](esquema-estrela.png)

## Processo de construção

1. A tabela original foi renomeada para `Financials_origem` e ocultada, servindo de backup/fonte para todas as tabelas calculadas.
2. Cada dimensão foi criada como **tabela calculada DAX** a partir da origem, selecionando só as colunas daquela visão.
3. A fato `F_Vendas` foi montada com as chaves e medidas da venda.
4. Na exibição de modelo, a fato foi posicionada no centro e ligada às cinco dimensões, formando a estrela.

## Tabelas do modelo

- **F_Vendas** — fato: `SK_ID`, `ID_Produto`, Produto, Units Sold, Sales Price, Discount Band, Segment, Country, Sales, Profit e Date.
- **D_Produtos** — um registro por produto, com média de unidades vendidas, média, mediana, máximo e mínimo do valor de vendas.
- **D_Produtos_Detalhes** — ID do produto, Discount Band, Sale Price, Units Sold e Manufacturing Price.
- **D_Descontos** — ID do produto, Discount e Discount Band.
- **D_Detalhes** — Segment, Country, Gross Sales e COGS, os detalhes da venda que não entraram nas outras dimensões.
- **D_Calendário** — criada com `CALENDAR()` entre a primeira e a última data da base, marcada como tabela de datas, com ano, mês, nome do mês, trimestre e dia.

## Funções DAX utilizadas

- `SUMMARIZE` + `ADDCOLUMNS` + `CALCULATE` — agrupar por produto e calcular média (`AVERAGE`), mediana (`MEDIAN`), máximo (`MAX`) e mínimo (`MIN`) por produto.
- `SWITCH` — coluna condicional que cria o código numérico de cada produto (Carretera = 1, Montana = 2, Paseo = 3, Velo = 4, VTT = 5, Amarilla = 6), usado como chave nas dimensões e na fato.
- `SELECTCOLUMNS` + `DISTINCT` — escolher as colunas de cada dimensão e remover linhas repetidas.
- `CALENDAR` + `ADDCOLUMNS` com `YEAR`, `MONTH`, `DAY` e `FORMAT` — dimensão de datas completa para inteligência de tempo.
- `FORMAT` com concatenação (`&`) — chave substituta `SK_ID` da fato.

Detalhe encontrado no caminho: a coluna de vendas da base se chama `[ Sales]`, com um espaço no início do nome — o DAX só encontra a coluna com o nome exato.

## Arquivos

- `ecommerce-dax-star-schema.pbix` — projeto Power BI com o modelo
- `esquema-estrela.png` — imagem do esquema em estrela

Projeto desenvolvido com apoio de IA na orientação e documentação.
