# Atualização da lista de produtos

Com várias pessoas mexendo no estoque ao mesmo tempo, a lista na tela precisa acompanhar o que está no servidor.

## Automático

Quando alguém adiciona, altera ou arquiva um produto, a mudança aparece sozinha para os outros. Isso é feito pelo tempo real do Supabase.

Se essa conexão cair, o sistema passa a buscar os produtos a cada 60 segundos até ela voltar. Com a aba do navegador escondida não tem busca automática, e quando a pessoa volta para a aba o sistema busca na hora.

Se o servidor responder que está recebendo requisições demais, a busca automática para por pelo menos 30 segundos.

## Botão "Recarregar"

As abas de produtos têm um botão para recarregar. Enquanto carrega, ele mostra isso e ignora cliques extras. Recarregar só lê os dados, sem gravar nada, e a busca e a página em que o usuário estava continuam as mesmas.

Quando uma entrada ou uma retirada dá erro, a lista recarrega sozinha para corrigir alguma quantidade que tenha ficado desatualizada.

Se o recarregamento falhar, a lista que estava na tela fica e aparece um aviso pequeno do lado do botão, que some depois de alguns segundos. Falha da busca automática não mostra aviso nenhum.

## Para testar

- [ ] Com duas abas abertas, um produto criado numa aparece na outra sem recarregar.
- [ ] O botão corrige uma quantidade desatualizada.
- [ ] Recarregar não muda nada no banco.
