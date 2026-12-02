# Entrada de estoque

Usada quando chegam mais unidades de um produto que já está cadastrado.

## Como funciona

Cada produto tem um botão "Entrada". Ele abre uma janela com o nome do produto, o estoque atual e um campo para a quantidade. O botão de confirmar é verde. Para fechar sem fazer nada, tem o "Cancelar", a tecla Esc ou o clique fora da janela.

## Regras

A quantidade precisa ser um número maior que zero, sem letras. Confirmando, ela é somada ao estoque e o histórico registra quem fez, quando e quanto.

Qualquer cargo pode dar entrada, Funcionário também. Só não dá em produto arquivado.

Se duas entradas chegarem ao mesmo tempo no mesmo produto, as duas precisam ser somadas, sem perder nenhuma.

Se der erro, a janela mostra a mensagem e a lista de produtos recarrega.

## Para testar

- [ ] Um produto com 10 unidades e entrada de 5 fica com 15.
- [ ] Quantidade 0 mostra erro.
- [ ] A entrada aparece em Movimentações.
