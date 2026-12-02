# Specs do StockFlow

Aqui estão as specs do sistema escritas de um jeito mais fácil de ler. Elas foram feitas em cima das 52 specs técnicas do OpenSpec, que usam SHALL, WHEN/THEN e citam bastante código. Nestas eu tentei explicar o que o sistema faz, e no fim de quase todas tem uma lista do que conferir para saber se está funcionando.

Separei por assunto, uma pasta para cada parte do sistema:

| Pasta | O que tem |
|---|---|
| [login](login/) | login, bloqueio de tentativas e sessão |
| [cadastro](cadastro/) | cadastro e e-mail de recuperação |
| [recuperar-senha](recuperar-senha/) | recuperação de senha por código |
| [perfil](perfil/) | foto, e-mail de recuperação, tema e sair |
| [dashboard](dashboard/) | navegação, Início, Sem estoque, atualização em tempo real e tabelas |
| [produtos](produtos/) | ver, cadastrar, importar NF-e, editar, arquivar e excluir |
| [estoque](estoque/) | entrada, retirada e consistência |
| [movimentacoes](movimentacoes/) | histórico |
| [relatorios](relatorios/) | relatórios e CSV |
| [equipe](equipe/) | cargos, permissões e gestão da equipe |
| [notificacoes](notificacoes/) | sino e avisos |
| [seguranca](seguranca/) | proteções da API, dependências, repositório e isolamento entre empresas |
| [backend](backend/) | servidor, banco, integração com Pedidos, dados de exemplo e testes |

As specs seguem mais ou menos o mesmo esqueleto: para que serve, as regras e o que testar. Não é um formato rígido, em algumas fez mais sentido explicar em texto corrido.
