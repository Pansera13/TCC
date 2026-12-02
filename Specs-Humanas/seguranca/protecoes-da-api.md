# Proteções da API

Defesas do servidor contra ataques comuns e contra uso abusivo.

## Limite de tentativas

- Login: 5 falhas em 15 minutos bloqueiam o usuário ou o IP (explicado em [login/bloqueio-de-tentativas.md](../login/bloqueio-de-tentativas.md)).
- Cadastro: até 10 por hora do mesmo IP.
- Recuperação de senha: 10 buscas por hora por IP e 3 envios de código por hora por conta.

Quando bloqueia, o servidor responde com o código 429, uma mensagem e quanto tempo falta. Todo bloqueio vai para o log, com o usuário só em parte.

Sobre o IP: o servidor só confia no IP que vem de um proxy quando isso está configurado. Sem essa configuração, ele usa o IP real da conexão.

## Tamanho das requisições

Requisições normais podem ter até 64 KB. O upload de NF-e pode ter até 2 MB. Passando disso, a requisição é recusada antes mesmo de ser lida, com o código 413 e uma mensagem em JSON. Os dois limites podem ser mudados por variável de ambiente.

## Cabeçalhos de segurança

Todas as respostas, as de erro também, vão com cabeçalhos de segurança. Eles impedem que o site seja aberto dentro de outro (clickjacking) e que o navegador tente adivinhar o tipo do arquivo. Também controlam o que é mandado como página de origem (referrer), limitam o que a página pode carregar (Content Security Policy) e desligam recursos do navegador que a API não usa, como câmera e localização.

## Produção

O modo de depuração (DEBUG) vem desligado por padrão. O servidor só aceita os endereços configurados, e não é permitido liberar qualquer endereço com "*".

Em produção, quem acessa por HTTP é mandado para HTTPS, o servidor envia o cabeçalho HSTS e os cookies são seguros. Em desenvolvimento nada disso é obrigatório.

O CORS só libera as origens configuradas e continua funcionando junto com esses cabeçalhos.

## Para testar

- [ ] Uma requisição de 1 MB no login é recusada com 413.
- [ ] Toda resposta tem os cabeçalhos de segurança.
- [ ] Uma requisição de um site não autorizado é barrada pelo CORS.
- [ ] Em produção, acessar por http:// redireciona para https://.
