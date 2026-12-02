# Cadastrar produto

O botão "Novo produto" abre uma janela com duas opções: digitar os dados na mão ou importar uma nota fiscal. A parte da nota está em [importar-nfe.md](importar-nfe.md). Aqui fica só o cadastro manual.

Só Sócio e Administrador podem cadastrar.

## Campos

- Nome (obrigatório)
- Categoria (obrigatório)
- Quantidade (obrigatório, número maior que zero)
- Unidade
- Fornecedor (opcional)

O peso não aparece no formulário.

## Regras

Se algum campo obrigatório ficar vazio, aparece erro e não salva. Quantidade com letra, zero ou negativa também dá erro.

Salvando, o produto aparece na lista e uma entrada é registrada nas movimentações.

A janela fecha pelo "Cancelar", pela tecla Esc ou clicando fora dela, e nesses casos nada é salvo.

## Fornecedor

O fornecedor é opcional. Quando preenchido, aparece em todas as listagens de produtos. Quando não, as listagens mostram um traço no lugar. Dá para mudar depois, editando o produto.

## Para testar

- [ ] Um produto com todos os campos aparece na lista.
- [ ] Sem nome não salva.
- [ ] Sem fornecedor salva e mostra o traço.
- [ ] Funcionário não vê o botão "Novo produto".
