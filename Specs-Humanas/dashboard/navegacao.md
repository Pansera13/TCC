# Navegação do Dashboard

O painel é dividido em abas. Cada uma faz uma coisa, e cada pessoa só vê as abas que pode usar.

## Abas

Na ordem em que aparecem:

1. Início, com o resumo do estoque em cards.
2. Produtos, com a lista e as ações de estoque.
3. Movimentações, o histórico de quem fez o quê.
4. Relatórios, com consumo e giro.
5. Arquivados, que só Sócio e Administrador veem.
6. Equipe, só para quem pode gerenciar as contas da empresa.

Não tem aba "Categorias". A separação por categoria fica dentro de Produtos.

## Barra de cima

A barra fica fixa no topo e não some quando a página rola. Ela é baixa, para sobrar espaço para o conteúdo, e cabe na tela do celular. Nela ficam as abas, o sino de notificações, o perfil e o botão de tema, com a aba atual destacada.

## Aparência e carregamento

O fundo é um degradê, que muda no tema escuro. A página inteira não rola, só a área do conteúdo.

Os links do GitHub e do LinkedIn ficam fixos no canto de baixo à esquerda em todas as telas, no login e no Dashboard, e abrem em outra aba.

Os dados de cada aba só são buscados na primeira vez que ela é aberta. Quando o painel abre, o sistema busca o perfil do usuário uma vez só, e se o cargo tiver mudado no servidor as abas se ajustam.

## Para testar

- [ ] Funcionário não vê Arquivados nem Equipe.
- [ ] Administrador vê todas as abas.
- [ ] Rolar a lista de produtos não esconde a barra de cima.
- [ ] Os links sociais aparecem no login e em todas as abas.
