# Ver os produtos

A aba Produtos deixa o usuário escolher como quer ver a lista e tem busca, filtro e ordenação para achar as coisas.

## Layouts

São quatro formas de mostrar, e dá para trocar quando quiser:

- Lista: uma tabela agrupada por categoria. Cada categoria abre e fecha com um clique, e várias podem ficar abertas juntas.
- Acordeão: as categorias em blocos que expandem.
- Grade: cartões com as informações do produto, fornecedor incluído.
- Compacto: cartões pequenos, com os botões em forma de ícone.

Também dá para escolher entre três tamanhos (pequeno, médio e grande). Layout e tamanho ficam salvos para a próxima visita.

## Barra de ferramentas

Tem a busca por nome e o filtro por categoria. O filtro lista as categorias que realmente existem nos produtos, e os que não têm categoria aparecem em "Sem categoria". Quando o filtro está ligado, a borda do seletor muda de cor. Fazer uma busca limpa o filtro de categoria.

Também tem a ordenação (por nome, por exemplo) e o botão "Novo produto", que só aparece para quem pode cadastrar.

## Paginação

Cada categoria mostra no máximo 15 produtos por página, em qualquer layout. As categorias paginam separadas: mudar de página numa não mexe nas outras. Categoria com 15 produtos ou menos não mostra paginação.

Buscar ou filtrar volta todas as categorias para a página 1. Se um produto da última página for removido e ela ficar vazia, a categoria volta para a página anterior.

## Cor da quantidade

Zero fica em vermelho. De 1 a 3 fica em amarelo, que é o estoque baixo. Acima de 3 fica cinza.

## Botões de cada produto

Cada produto tem Entrada e Retirar, e o Retirar fica desabilitado quando o estoque é zero. O Editar só aparece para quem pode editar.

## Para testar

- [ ] Trocar o layout e recarregar a página mantém o layout.
- [ ] Uma categoria com 40 produtos tem 3 páginas.
- [ ] Filtrar por "Bebidas" mostra só bebidas em qualquer layout.
- [ ] Uma busca sem resultado mostra a mensagem de lista vazia.
