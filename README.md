# Porsche em Perspectiva

Sou Camila Prado. Neste projeto da DIO, parti de uma planilha com 100 vendas de veículos Porsche para responder a três perguntas comerciais. Quis que quem abrisse o painel pudesse investigar uma pergunta própria também, por exemplo, como muda o ranking das famílias quando seleciono apenas a Califórnia?

[Abrir o painel interativo](https://camilaglprado91-svg.github.io/dashboard-vendas-porsche/)

## Minhas perguntas de negócio

| O que eu quis saber | Por que escolhi essa pergunta | O que encontrei nas 100 vendas |
| --- | --- | --- |
| Qual família Porsche responde pela maior receita? | Quero comparar o peso de cada família no faturamento e ver se a ordem muda quando conto veículos vendidos. | A família 911 lidera em receita, com US$ 4.272.700,00. |
| Em quais estados se concentra o maior número de vendas? | Quero saber onde há mais transações antes de investigar cidades ou modelos específicos. | A Califórnia lidera com 16 vendas, seguida pelo Texas com 14. |
| Qual forma de pagamento aparece com mais frequência? | Quero entender como os clientes dessa amostra costumam pagar e se o padrão muda entre modelos. | Wire Transfer aparece em 26 das 100 vendas. |

## Como orientei a construção do painel

Usei o ChatGPT com o Codex para transformar a planilha em um painel HTML. A IA me auxiliou na implementação dos filtros, dos gráficos e dos cálculos. Escolhi um arquivo HTML único porque posso abri-lo no navegador, inclusive offline, e publicar a mesma página no GitHub Pages.

**Meu pedido à IA, em versão consolidada**

> Quero um painel para explorar as 100 vendas da planilha. Mostre a receita em dólares, a quantidade de vendas e o ticket médio. Quero descobrir quais famílias geram mais receita, quais estados vendem mais e como os clientes pagam. Permita que eu combine filtros de modelo, estado, cidade, ano do modelo e forma de pagamento. Quando eu mudar um filtro, atualize os gráficos e mostre quais vendas entraram naquele resultado.

Depois de abrir a primeira versão no celular, pedi para retirar o texto explicativo abaixo do título. Preferi identificar a planilha no rodapé, perto da tabela, onde também faz sentido explicar por que algumas vendas aparecem como “Sem data”.

Na revisão seguinte, pedi um visual mais fluido, com seletores de cor e gráficos. A versão publicada usa fundo grafite e quatro cores de destaque. No gráfico de famílias, posso alternar entre **Receita** e **Volume**. A rosca mostra as formas de pagamento, as colunas comparam os anos dos modelos e o indicador semicircular mostra qual percentual das 100 vendas está no recorte.

## Como tratei e interpretei os dados

Parti das colunas já tratadas da aba `Sanitized` da planilha do curso. A base usada no painel reúne sete campos: modelo, ano do modelo, preço, cidade, estado, forma de pagamento e data da venda. Ano e preço foram convertidos em números. A base pública contém apenas os campos de análise. [Consultar as 100 vendas em CSV](vendas.csv)

- **Modelos.** Para comparar as seis famílias, usei o primeiro termo do nome do modelo. No filtro, posso escolher a versão completa, como Taycan 4S.
- **Datas.** Encontrei 24 vendas com a data marcada como `INVALID`. Elas aparecem como “Sem data” na tabela e continuam entrando na receita e no volume. O filtro **Ano do modelo** se refere ao veículo.
- **Receita e ticket médio.** A receita soma os preços em centavos antes da conversão para dólares. O ticket médio divide essa soma pela quantidade de vendas selecionadas.
- **Rankings.** O gráfico geográfico mostra até cinco estados por volume, com desempate alfabético. Mantive as categorias Wire Transfer e Bank Transfer separadas conforme a planilha do curso.

## Como conferir minha análise

1. Abra o painel. A visão geral apresenta **100 vendas** e **US$ 12.827.800,50** em receita.
2. Selecione **CA** em **Estado**. O total passa a **16 vendas**, e o indicador mostra **16%** da base.
3. Com **CA** selecionado, escolha **Boston** em **Cidade**. Essa combinação retorna zero vendas. Use **Limpar filtros** para voltar às 100.

[Captura da visão geral](visao-geral.jpg) · [Captura com o filtro da Califórnia](filtro-california.jpg) · [Arquivo HTML para uso local](index.html)
