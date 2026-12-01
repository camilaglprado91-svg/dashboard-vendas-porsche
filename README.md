# Porsche em Perspectiva

Projeto educacional de Camila Prado para o desafio da DIO. O painel interativo parte de 100 vendas da planilha do curso. Para testar localmente, abra [index.html](index.html) no navegador. Os gráficos e filtros funcionam offline.

Painel interativo em https://camilaglprado91-svg.github.io/dashboard-vendas-porsche/

## Perguntas de negócio

| Pergunta | Por que analisar | Resultado com toda a base |
| --- | --- | --- |
| Quais famílias de modelos geram mais receita? | Orienta a análise do portfólio pelo valor vendido. | A família 911 lidera com US$ 4.272.700,00. |
| Onde se concentram as vendas? | Identifica estados com maior volume na amostra. | Califórnia lidera com 16 vendas, seguida pelo Texas com 14. |
| Como os clientes pagam? | Mostra quais meios de pagamento são mais utilizados. | Wire Transfer aparece em 26 das 100 vendas. |

A receita é a soma dos preços de venda. O ticket médio divide a receita pela quantidade de vendas do recorte. A base inteira soma US$ 12.827.800,50. O painel apresenta até cinco estados por volume, com desempate alfabético.

## Da planilha ao painel

A aba Sanitized contém valores brutos e tratados. Foram extraídos os valores tratados de modelo, ano do modelo, preço, cidade, estado e pagamento, além da data sanitizada da venda. Ano e preço foram convertidos em números. Os 100 registros e seus sete campos podem ser conferidos em [vendas.csv](vendas.csv). Dados de clientes e vendedores foram omitidos. A receita é calculada em centavos.

O primeiro termo do modelo distingue as seis famílias presentes na planilha. O filtro conserva a versão completa de cada veículo. O ano identifica o modelo do carro. A coluna de data da venda contém 24 registros INVALID e essas vendas aparecem como “Sem data” na tabela de detalhes. Todas as 100 vendas contribuem para os indicadores. As categorias Wire Transfer e Bank Transfer permanecem distintas, conforme a classificação do curso.

## Construção com IA

O painel foi implementado com assistência de ChatGPT/Codex a partir do enunciado e da planilha. O trabalho foi realizado nesta conversa, sem execução separada em Canvas ou comparação entre dois agentes. Um HTML autônomo permite publicar e inspecionar os cálculos sem instalar pacotes.

**Especificação reproduzível do pedido à IA, reconstruída a partir do trabalho realizado**

> Crie um painel em um único HTML com os dados tratados das 100 vendas. Mostre quantidade, receita em USD e ticket médio. Responda quais famílias geram mais receita, onde se concentram as vendas e como os clientes pagam. Inclua filtros combináveis de modelo, estado, cidade, ano do modelo e pagamento. Use barras horizontais legíveis no celular, fundo claro e cabeçalho grafite. Incorpore apenas os campos necessários.

Ao examinar a planilha, o pedido geral de análise por modelo foi detalhado em dois níveis: agrupar famílias no gráfico e manter versões individuais no filtro. O rótulo de ano foi especificado como “Ano do modelo” e a moeda foi definida como USD. Essas decisões descrevem refinamentos de escopo; a especificação acima resume a implementação.

## Como conferir o resultado

1. Ao abrir, confira as 100 vendas e a receita total de US$ 12.827.800,50.
2. Em Estado, selecione CA. O painel exibe 16 vendas e recalcula gráficos e indicadores.
3. Mantendo CA, selecione Boston em Cidade. O painel indica zero vendas para a combinação.
4. Clique em Limpar filtros para recuperar a base inteira.


## Explorar o painel

Os seletores no topo mudam a cor de destaque e guardam a preferência no navegador quando o armazenamento local está disponível. Em **Desempenho por família**, alterne entre receita em dólares e volume de vendas. A rosca mostra a participação das formas de pagamento. As colunas comparam os anos dos modelos. O indicador semicircular informa qual parcela das 100 vendas permanece após os filtros.
