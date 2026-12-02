# Editar, arquivar e excluir produto

Serve para corrigir os dados de um produto ou tirá-lo de uso sem perder o histórico.

## Editar

O botão "Editar" abre uma janela com os dados atuais já preenchidos. O nome não pode ficar vazio e a quantidade só aceita números.

Quando a pessoa salva, o histórico registra quem editou e o que mudou, com o valor antigo e o novo. Se ela salvar sem mudar nada, nada é registrado.

Só Sócio e Administrador editam.

## Arquivar

Arquivar tira o produto das listas e dos totais, mas o histórico dele continua todo lá. O sistema pede confirmação em duas etapas, e dá para desistir no meio.

Sócio e Administrador podem arquivar. Funcionário não.

Produto arquivado não aceita entrada nem retirada. O arquivamento aparece no histórico, e se alguém arquiva um produto ele some na hora da tela dos outros usuários.

Na janela de edição, enquanto a confirmação de arquivar está aberta, a opção de excluir some, e o contrário também.

## Aba Arquivados

Mostra os produtos arquivados e tem um botão "Atualizar".

O Administrador pode restaurar o produto, e aí ele volta para as listas, ou excluir de vez. A exclusão pede confirmação e fica no histórico com o nome do produto. Se o produto estiver ligado a algum pedido, não dá para excluir, e o sistema explica por quê.

## Para testar

- [ ] Editar o nome gera um registro com o nome antigo e o novo.
- [ ] Um produto arquivado sai de Produtos e aparece em Arquivados.
- [ ] Restaurar faz ele voltar para Produtos.
- [ ] Sócio não consegue excluir de vez.
- [ ] Produto com pedido não pode ser excluído.
