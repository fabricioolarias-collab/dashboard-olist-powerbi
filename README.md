# Dashboard de Vendas — Olist (2016-2018)

Análise de 99.441 pedidos do e-commerce brasileiro Olist, em Power BI.

![Dashboard de Vendas — Olist](Captura%20de%20tela%202026-12-08%20113008.png)

## Resultados

- **Faturamento:** R$ 13,59 milhões
- **Total de pedidos:** 99.441
- **Ticket médio:** R$ 136,68
- **SP** concentra quase 40% do faturamento
- **Health Beauty** é a categoria que mais fatura
- O faturamento cresce de 2016 a 2018 — a queda em out/2018 é mês incompleto (dados só até meados de outubro de 2018)

## Ferramentas

Power BI, DAX, Power Query, modelagem em estrela e tabela calendário com CALENDARAUTO().

## Medidas em DAX

- `Faturamento = SUM('olist_order_items_dataset'[price])`
- `Total Pedidos = DISTINCTCOUNT('Pedidos_Olist'[order_id])`
- `Ticket Médio = DIVIDE([Faturamento], [Total Pedidos])`

Os valores são brutos (todos os status, incluindo pedidos cancelados, menos de 1% do total).

## O que aprendi fazendo

- Tabela calendário com CALENDARAUTO()
- Modelagem em estrela e relacionamentos ativos
- A identificar um erro de separador decimal que deixava o faturamento 100x maior — e corrigir dividindo por 100 no Power Query
- A limpeza de categorias só pode ser feita na coluna `product_category_name_english`; limpar a coluna-chave `product_category_name` quebra o relacionamento com Produtos

## Arquivo do Power BI

Baixe o arquivo do projeto aqui: [ProjetoOlist.pbix (Google Drive)](https://drive.google.com/file/d/1jipL-4fekkOeEYyOvg_JbmVNPIiznayL/view?usp=sharing)

Para abrir, basta ter o Power BI Desktop instalado (grátis).

## Fonte

Olist — Brazilian E-Commerce (Kaggle).
