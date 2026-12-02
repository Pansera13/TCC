# Login

O usuário entra no StockFlow com o nome da empresa, o CPF ou o CNPJ, junto com a senha.

## Regras

O campo de identificação aceita os três. Quando a pessoa digita 11 números, o campo já formata como CPF (000.000.000-00). Com 14 números vira CNPJ (00.000.000/0000-00). Se for texto, fica do jeito que foi digitado.

A senha tem um botão de olho para mostrar ou esconder o que foi digitado.

Com os dados certos, o sistema abre o Dashboard. Com os dados errados, aparece "credenciais inválidas". Essa mensagem é a mesma quando a conta não existe e quando só a senha está errada, assim ninguém consegue descobrir quais contas estão cadastradas.

Conta desativada não entra.

## Tela

- Logo do StockFlow com animação e sem o fundo branco.
- Link "Esqueci minha senha", que leva para a recuperação.
- Link para criar conta.
- Botão de tema claro/escuro. A escolha fica salva para a próxima vez.
- Quem acabou de se cadastrar chega no login com uma mensagem de sucesso.
- Se a sessão caiu porque a conta foi desativada, aparece um aviso explicando o motivo.

## Para testar

- [ ] Nome da empresa e senha certos abrem o Dashboard.
- [ ] 11 números viram CPF e 14 viram CNPJ.
- [ ] Senha errada mostra "credenciais inválidas".
- [ ] Conta que não existe mostra a mesma mensagem.
- [ ] O tema continua o mesmo depois de recarregar a página.
