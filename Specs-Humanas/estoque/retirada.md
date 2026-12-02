# Retirada de estoque

Registra a saída de unidades de um produto, sem deixar o estoque ficar negativo.

## Como funciona

Cada produto tem um botão "Retirar", que fica desabilitado quando o estoque é zero. A janela mostra o nome do produto, quanto tem disponível e o campo da quantidade. O botão de confirmar é vermelho. "Cancelar" ou Esc fecham sem mexer no estoque.

## Regras

A quantidade tem que ser maior que zero e não pode passar do que tem em estoque. Se passar, a mensagem diz quanto está disponível. Retirar exatamente o que tem é permitido e zera o estoque.

Confirmando, a quantidade é tirada do estoque, a lista atualiza e a retirada vai para o histórico.

Qualquer cargo pode retirar.

Se duas pessoas tentarem retirar ao mesmo tempo e só tiver estoque para uma, só uma consegue. A outra recebe "Estoque insuficiente". O estoque nunca fica negativo.

## Para testar

- [ ] Com 5 unidades, retirar 6 dá erro.
- [ ] Com 5 unidades, retirar 5 deixa em 0 e desabilita o botão "Retirar".
- [ ] A retirada aparece em Movimentações.
