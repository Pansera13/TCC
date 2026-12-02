# Histórico de movimentações

A aba Movimentações mostra quem fez cada coisa no estoque, em qual produto e quando.

## Cada registro

O registro mostra quem fez a ação. Se ela veio do sistema de Pedidos, aparece "Sistema de Pedidos" e um selo de origem.

Mostra também o tipo (entrada, retirada, edição, remoção ou arquivamento), com uma cor por tipo: entrada em verde, retirada em vermelho. Depois vêm o produto, a quantidade, a data e a hora.

Nas edições dá para abrir a linha e ver o que mudou, uma linha aberta por vez.

## Filtros

Dá para filtrar por usuário, tipo de ação, produto (digitando parte do nome) e período, com data inicial e final, e combinar os filtros como quiser. O botão "Limpar" volta tudo ao padrão.

Se a data final for antes da inicial, aparece erro e a busca não é feita. Mudar qualquer filtro volta para a página 1. Quando não tem resultado, aparece uma mensagem de lista vazia.

## Ordem e páginas

Os registros vêm do mais novo para o mais antigo. A lista é paginada e não tem limite fixo de registros. Aparecem a página atual e o total de páginas, e quando tudo cabe numa página só, a paginação nem aparece.

## Quem vê o quê

Funcionário vê só as movimentações que ele mesmo fez. Sócio e Administrador veem as de todo mundo da empresa.

## Para testar

- [ ] Filtrar por "Retirada" nos últimos 7 dias mostra só as retiradas desse período.
- [ ] Funcionário não vê as ações dos colegas.
- [ ] As movimentações antigas, de antes dessas mudanças, continuam aparecendo.
