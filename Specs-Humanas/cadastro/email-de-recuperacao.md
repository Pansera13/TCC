# E-mail de recuperação no cadastro

Toda conta nova precisa sair do cadastro com um e-mail que funcione, porque é para ele que vai o código quando a pessoa esquecer a senha.

## Regras

O campo é obrigatório e tem que ser digitado duas vezes. Ele não pode ser igual ao e-mail de login, e só aceitamos provedores conhecidos, como Gmail, Outlook, Hotmail e Yahoo.

Se a pessoa erra a digitação de um provedor, tipo "gmial.com", o sistema pergunta "Você quis dizer gmail.com?" e um clique já corrige.

Contas diferentes podem usar o mesmo e-mail de recuperação, isso é permitido.

O servidor faz as mesmas verificações. Mesmo que alguém mande os dados direto para a API, pulando a tela, um e-mail inválido é recusado.

## Para testar

- [ ] E-mail de recuperação igual ao de login é recusado.
- [ ] Confirmação diferente mostra erro.
- [ ] "fulano@gmial.com" sugere "gmail.com".
- [ ] Provedor desconhecido é recusado.
