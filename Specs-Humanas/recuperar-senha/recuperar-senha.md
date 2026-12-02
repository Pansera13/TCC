# Recuperar senha

Para quem esqueceu a senha. A pessoa recebe um código no e-mail de recuperação e com ele cria uma senha nova.

## Passo a passo

1. A pessoa informa o e-mail e o CPF/CNPJ. Se o reCAPTCHA estiver configurado, precisa marcar antes de buscar.
2. O sistema mostra a conta encontrada com parte dos dados escondida (algo como "Lu***" e "lu***@gmail.com") e pergunta se é ela. Se não for, volta para o passo 1.
3. Chega um código de 6 dígitos no e-mail de recuperação. Ao digitar, o cursor pula sozinho para o próximo campo, e também dá para colar o código inteiro de uma vez.
4. A pessoa digita a senha nova (mínimo de 8 caracteres) e a confirmação. Deu certo, volta para o login.

## Sobre o código

O código vale 15 minutos e só serve uma vez. Errou 5 vezes, ele para de funcionar, e a cada erro a tela mostra quantas tentativas sobram. Se a pessoa pedir outro código, o anterior deixa de valer.

O reenvio só libera 60 segundos depois do último envio, com uma contagem na tela.

Quem envia o e-mail é o Resend. Se o envio falhar, o usuário vê uma mensagem de erro.

## Quando não dá para recuperar por código

Alguns casos não têm como:

- a conta não existe;
- é uma conta antiga que nunca cadastrou e-mail de recuperação;
- é conta de alguém da equipe, criada pelo administrador (aí quem resolve é o administrador da empresa);
- a conta está desativada.

O sistema mostra uma mensagem dizendo o que fazer em cada um.

## Limites

Do mesmo IP dá para fazer no máximo 10 buscas por hora. Para a mesma conta, no máximo 3 envios de código por hora.

## Para testar

- [ ] Com e-mail e CPF/CNPJ certos, aparece a conta com parte dos dados escondida.
- [ ] O código chega e funciona.
- [ ] Depois de 5 erros o código não funciona mais.
- [ ] O mesmo código não funciona duas vezes.
- [ ] Depois da troca, a senha antiga não entra e a nova entra.
