# Cargos e permissões

Define o que cada pessoa da empresa pode fazer no sistema.

São três cargos: Funcionário, Sócio e Administrador. Cada um pode tudo o que o anterior pode e mais algumas coisas.

| Pode fazer | Funcionário | Sócio | Administrador |
|---|:-:|:-:|:-:|
| Ver Início, Produtos e Sem estoque | ✔ | ✔ | ✔ |
| Registrar entrada e retirada | ✔ | ✔ | ✔ |
| Ver as próprias movimentações | ✔ | ✔ | ✔ |
| Ver as movimentações de todos | | ✔ | ✔ |
| Cadastrar, editar e arquivar produtos | | ✔ | ✔ |
| Importar NF-e | | ✔ | ✔ |
| Ver Relatórios | | ✔ | ✔ |
| Ver a Equipe, criar e ativar/desativar Funcionários | | ✔ | ✔ |
| Restaurar e excluir produtos de vez | | | ✔ |
| Criar contas de Sócio e Administrador | | | ✔ |
| Mudar cargos e excluir usuários | | | ✔ |
| Gerenciar contas de Sócio e Administrador | | | ✔ |

## Regras

Ninguém muda o próprio cargo.

Quem decide as permissões é o servidor. A tela esconde os botões que a pessoa não pode usar, mas isso é só para facilitar: se alguém chamar a API direto, a ação sem permissão é recusada do mesmo jeito. O cargo sempre vem do banco, nunca do que o navegador manda.

A lista de permissões fica num lugar só, no servidor, e a tela lê de lá.

Contas antigas que ainda têm o nome de cargo antigo aparecem com o nome novo equivalente.

## Para testar

- [ ] Funcionário tentando cadastrar produto pela API recebe acesso negado.
- [ ] Sócio tentando excluir um usuário recebe acesso negado.
- [ ] Administrador não consegue mudar o próprio cargo.
