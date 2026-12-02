# Isolamento entre empresas

Uma empresa nunca pode ver nem alterar os dados de outra.

Cada cadastro novo cria uma empresa separada, e os produtos, movimentações, relatórios, equipe e notificações ficam presos a ela. Toda consulta e toda alteração no servidor filtra pela empresa do usuário logado, e essa empresa vem do banco, não do navegador. Contas criadas na aba Equipe ficam na empresa de quem as criou.

Tentar abrir o produto de outra empresa, trocando o número na URL por exemplo, não funciona.

## Para testar

- [ ] A empresa A não vê nenhum produto da empresa B.
- [ ] A empresa A não consegue editar, retirar ou arquivar produto da B, nem chamando a API direto.
- [ ] Os relatórios da A só contam os dados da A.
