# Bloqueio por excesso de tentativas

A ideia é atrapalhar quem fica chutando senha até acertar.

## Como funciona

São dois bloqueios separados. O primeiro é por usuário: 5 senhas erradas em 15 minutos para o mesmo usuário e ele fica bloqueado por um tempo, de qualquer lugar que a pessoa tente. O segundo é por IP: 5 falhas em 15 minutos saindo do mesmo IP, mesmo que cada tentativa seja com um usuário diferente, e o IP é bloqueado.

Alguns detalhes:

- Tentar com um usuário que não existe também conta como falha.
- Tentar com uma conta desativada não conta.
- Acertar a senha zera o contador daquele usuário.
- Os 15 minutos começam a contar na primeira falha. Errar de novo não reinicia a contagem.

## O que aparece na tela

Quando bloqueia, o usuário vê uma mensagem e uma contagem regressiva, e o botão "ENTRAR" fica desabilitado até ela terminar. Outros erros, como senha errada ou servidor fora do ar, não mostram contagem.

Cada bloqueio vai para o log do servidor. A senha nunca é gravada e o usuário aparece só em parte (as duas primeiras letras e asteriscos).

## Para testar

- [ ] Na 6ª tentativa errada seguida, o sistema bloqueia e mostra quanto tempo falta.
- [ ] Quando a contagem acaba, o botão volta a funcionar.
- [ ] Depois de um login certo o contador volta para zero.
