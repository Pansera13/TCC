# Relatórios

Mostra quanto do estoque foi consumido e como está o giro dos produtos num certo período.

## Período

As opções são 7, 30 ou 90 dias, ou "Personalizado", com data inicial e final. Abre com 30 dias.

No personalizado, se a data final vier antes da inicial, aparece erro e nada é buscado. Enquanto a pessoa digita as datas, o sistema espera ela parar antes de buscar. Clicar em "Personalizado" sozinho não refaz a busca: os dados que já estão na tela ficam até as datas serem escolhidas.

Quando um período novo está carregando, os dados antigos ficam apagados (mais claros) em vez de sumir.

## O que aparece

Primeiro, cards com o total de produtos, o estoque baixo (1 a 3 unidades), os esgotados e o total de entradas e de saídas no período.

Embaixo vem o Top 10 dos produtos mais retirados no período e o consumo por categoria, que é o total retirado em cada uma.

Por último, o giro de estoque: para cada produto, quanto saiu comparado com o que tem. Produto com estoque zero mostra um traço no giro.

Edição e remoção não contam nos totais de entrada e saída. Produto arquivado também não entra.

## Exportar

Tem um botão para baixar o relatório do período em CSV. Ele fica desabilitado enquanto os dados carregam.

## Outros

Funciona no celular e no tema escuro, e só quem está logado consegue abrir.

## Para testar

- [ ] A tela abre com 30 dias.
- [ ] Trocar para 90 dias recalcula os números.
- [ ] O CSV tem os mesmos dados da tela.
- [ ] Sem retiradas no período, o Top 10 mostra que está vazio.
