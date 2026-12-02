# Servidor e banco de dados

Como o StockFlow funciona por trás das telas.

## Servidor

O servidor é em Python, com Django REST Framework. Ele entrou no lugar do servidor antigo em Node/Express, e as telas continuaram funcionando sem precisar mudar nada. Roda na mesma porta do antigo, e a porta pode ser configurada.

Todo erro volta em JSON com uma mensagem clara (validação, 413, 415, 422, 429).

As senhas criadas no servidor Node continuam entrando. As novas usam o mesmo tipo de proteção, bcrypt.

## Banco

O banco é PostgreSQL no Supabase. Antes era MySQL. A conexão inteira fica numa variável só, a `DATABASE_URL`.

O Django usa as tabelas que já existiam e não apaga nem recria nada quando sobe. Ele funciona com o pooler de conexões do Supabase, com cada requisição usando a sua própria conexão.

Números com casas decimais voltam como número, não como texto, e campo vazio, como o peso, não dá erro. Tem também um script que testa a conexão e confere se as tabelas existem.

## Integração com o sistema de Pedidos

O StockFlow divide o banco com outro sistema do TCC, o TCC PEDIDOS. As movimentações que vêm dos Pedidos têm a origem e o número do pedido. No histórico elas aparecem como "Sistema de Pedidos", com um selo de origem. As que são feitas no próprio StockFlow ficam com origem "estoque".

## Dados de exemplo

Tem um script que cadastra 20 produtos de alimentos e bebidas, cada um com a sua entrada no histórico. Dá para rodar quantas vezes quiser sem duplicar, porque produto que já existe é pulado. Se algo falha no meio, nada é gravado. No fim, o script diz quantos produtos inseriu e quantos pulou.

## Testes automáticos

Os testes do servidor rodam todos com um comando só (pytest). Eles cobrem login, permissões, isolamento entre empresas e as rotas principais, e conferem se as respostas têm o mesmo formato das do servidor Node antigo.

Os testes usam um banco separado, sem tocar nos dados reais, e um teste não depende do outro.

## Para testar

- [ ] Um usuário criado no servidor antigo entra no novo.
- [ ] Rodar o script de exemplo duas vezes não duplica produto.
- [ ] O `pytest` roda tudo e mostra claramente o que falhou.
