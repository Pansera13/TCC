# Importar produtos por NF-e

Com o XML da nota fiscal eletrônica, o usuário cadastra de uma vez todos os produtos que vieram na nota. Só Sócio e Administrador podem importar.

## Como funciona

1. Na janela "Novo produto", o usuário escolhe "NF-e" e seleciona o XML.
2. O sistema lê a nota e mostra os produtos encontrados numa tela de confirmação.
3. O usuário confirma ou cancela.
4. Confirmando, todos os itens vão juntos para o servidor, e no fim aparece um resumo do tipo "5 produtos criados, 3 empilhados".

## Regras

Se já existe um produto ativo com o mesmo nome, a quantidade da nota é somada nele (é o que chamamos de empilhar). Se não existe, o produto é criado.

A mesma nota não entra duas vezes. O sistema reconhece a nota pela chave de acesso de 44 dígitos.

É tudo ou nada: se um item falha, nenhum é gravado.

Itens com quantidade zero são ignorados. Se a nota não tiver nenhum item com quantidade, ela é recusada.

## O que é verificado no arquivo

- Tamanho de até 2 MB.
- Extensão .xml (maiúscula ou minúscula) e conteúdo que seja XML de verdade. Imagem ou arquivo binário renomeado é recusado.
- Nome de arquivo suspeito, com "../" ou caracteres inválidos, é recusado.
- XML que tenta usar entidades externas (o ataque conhecido como XXE) é recusado.
- No máximo 500 itens por nota.

Também tem um limite de importações por período, para ninguém abusar. Toda rejeição fica registrada no log do servidor.

## Para testar

- [ ] Uma nota válida cria os produtos e mostra o resumo.
- [ ] Importar a mesma nota de novo avisa que ela já foi importada.
- [ ] Um produto que já existe recebe a quantidade somada e não é duplicado.
- [ ] Um PNG renomeado para .xml é recusado.
- [ ] Cancelar na confirmação não grava nada.
