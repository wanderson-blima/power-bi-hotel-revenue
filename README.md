<a href="https://wanderson-blima.github.io/power-bi-hotel-revenue/"><img src="docs/cartao.jpg" alt="De onde vem a receita do hotel: 2º lugar na categoria Non-Member do Power BI Challenge 22."></a>

# Receita de hotel no Power BI

**[Abrir a página](https://wanderson-blima.github.io/power-bi-hotel-revenue/)** para mexer no relatório sem conta nem login, com uma visita guiada pelas telas.

Fiz este relatório para o Power BI Challenge 22, da Enterprise DNA, que teve 51 inscritos. Ele ficou em 2º lugar na categoria Non-Member e entre os três indicados a vencedor geral.

São cinco telas, que mostram de onde vem a receita, quais agências e canais mais vendem, quem se hospeda, quanto se perde em cancelamento e o que estava errado nos dados.

## O que dá para descobrir nele

<p><a href="https://wanderson-blima.github.io/power-bi-hotel-revenue/"><picture>
  <source media="(max-width: 700px)" srcset="imagens/visita-celular.gif">
  <img src="imagens/visita.gif" alt="O relatório em quatro momentos: 8 agências com 70% da receita de hospedagem, 41 agências quando o corte vai para 90%, o alerta do canal direto recalculado para o resort e a tela de cancelamentos.">
</picture></a></p>

- **Agências:** 8 delas somam 70% da receita de hospedagem, e quem usa pode mudar o corte para 80% ou 90%.
- **Canal direto:** um alerta em texto compara a diária média da venda direta com a das agências online, e recalcula quando o filtro muda.
- **Cancelamento:** 36% das reservas foram canceladas, e a média móvel de 90 dias ajuda a reagir mais rápido quando a taxa sobe.
- **Dados:** a última tela lista os problemas que encontrei na base e as contas que assumi.

## A conta da receita

| Medida | Como foi calculada |
|---|---|
| Hospedagem | diária média × noites, menos o desconto do segmento de mercado |
| Refeições | custo da refeição × (adultos + crianças) × noites |
| Receita total | hospedagem + refeições |
| Cancelamento | média móvel dos últimos 90 dias |

Os dados foram entregues pela Enterprise DNA para o desafio, sem relação com nenhuma empresa em que trabalhei.

## Prêmio

<img src="imagens/resultado-challenge-22.jpg" width="640" alt="Imagem do resultado do Power BI Challenge 22, com o título Runners up, o nome Wanderson Barbosa e uma tela do relatório">

O relatório ficou em 2º lugar na categoria Non-Member, e "Runners up" são os segundos colocados. O anúncio dos três indicados a vencedor geral está [no vídeo do resultado](https://www.youtube.com/watch?v=GG8qE8WjlN8&t=145s), em inglês, a partir de 2:24.
