# Sessão

Depois de entrar, o usuário continua logado enquanto usa o sistema e é tirado quando a sessão deixa de valer.

## Regras

O login gera um token que dura 8 horas. Passou disso, a pessoa precisa entrar de novo.

Cada aba do navegador tem a sua sessão, então dá para ficar com duas contas abertas em abas diferentes. Recarregar a página não desloga.

A cada ação o servidor vai no banco e confere se a conta ainda está ativa e qual é o cargo atual. Se a conta foi desativada ou apagada, o usuário volta para o login. Se o banco falhar por um instante, ele não é deslogado: aparece só um erro temporário.

O Dashboard só abre para quem está logado. Quem tenta acessar direto sem login cai na tela de login.

Se der algum erro inesperado na tela, aparece uma página de erro em vez da tela branca.

## Para testar

- [ ] Abrir /dashboard sem login leva para o login.
- [ ] Recarregar o Dashboard não desloga.
- [ ] Depois que a conta de alguém é desativada, a pessoa sai na próxima ação.
- [ ] Depois de 8 horas é preciso entrar de novo.
