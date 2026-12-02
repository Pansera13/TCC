# Gestão da equipe

Pela aba Equipe, quem é responsável pela empresa cria e controla as contas dos colegas.

## A aba

Ela lista as contas da empresa com nome, e-mail, cargo e se a conta está ativa ou desativada. Funcionário não vê essa aba. Os botões de cada conta mudam conforme o cargo de quem está olhando.

## Criar conta

A janela pede nome, e-mail, senha (mínimo de 6 caracteres) e cargo. O cursor já começa no nome, e a senha tem o botão para mostrar e esconder. E-mail em formato inválido dá erro, e e-mail que já existe mostra um aviso. Esc fecha a janela.

Os cargos que aparecem para escolher dependem de quem está criando. Sócio só cria Funcionário. Administrador cria qualquer cargo.

A conta nova fica na mesma empresa de quem criou.

## Ativar e desativar

Sócio ativa e desativa Funcionários. Administrador ativa e desativa qualquer conta. Conta desativada não entra no sistema, e quem estiver logado com ela sai na próxima ação.

## Mudar cargo e excluir

Isso só o Administrador faz.

## Para testar

- [ ] Sócio só vê "Funcionário" ao criar uma conta.
- [ ] Desativar um Funcionário tira ele do sistema.
- [ ] Sócio não vê os botões de mudar cargo e de excluir.
- [ ] Uma conta criada numa empresa não aparece em outra.
