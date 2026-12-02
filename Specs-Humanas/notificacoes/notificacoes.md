# Notificações

Avisa o usuário de coisas que ele precisa resolver. O aviso fica lá até ele resolver ou dispensar.

## Sino

O sino fica na barra de cima, do lado do perfil, sem deixar a barra mais alta. Ele mostra quantos avisos não foram lidos, e acima de 9 aparece "9+".

Clicando, abre a lista; clicando fora, fecha. Quando a lista abre, os avisos contam como lidos e o número zera.

## Lista

Cada usuário só vê os próprios avisos. Tentar abrir o aviso de outra pessoa não funciona.

Um aviso pode ter um botão de ação (por exemplo "Cadastrar e-mail") e um botão para dispensar. Se der erro ao dispensar, o aviso continua na lista e aparece uma mensagem. Sem avisos, a lista diz que está vazia.

## Atualização

Avisos novos chegam sozinhos pelo tempo real. Se o tempo real cair, o sistema confere de tempos em tempos.

Com a aba do navegador escondida não tem consulta nenhuma. Quando a pessoa volta para a aba, o sistema faz uma consulta só, mesmo que o navegador dispare dois eventos.

O canal de tempo real não leva o conteúdo dos avisos. Ele só avisa que algo mudou e a tela busca o resto no servidor.

## O primeiro aviso: "Cadastre seu e-mail de recuperação"

Aparece para contas antigas que ainda não têm e-mail de recuperação. Contas novas já cadastram o e-mail no cadastro, então não recebem, e contas de equipe também não.

O botão de ação abre o formulário de e-mail de recuperação no perfil. Quando o e-mail é cadastrado, o aviso some sozinho. O mesmo aviso nunca é criado duas vezes para a mesma conta.

## Para testar

- [ ] Uma conta antiga sem e-mail de recuperação vê o aviso no sino.
- [ ] Cadastrar o e-mail faz o aviso sumir.
- [ ] Um usuário não vê os avisos de outro.
