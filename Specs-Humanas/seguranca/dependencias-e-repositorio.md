# Dependências e repositório

Cuidados para não entrar no projeto biblioteca com falha conhecida nem senha vazada.

## Dependências

As bibliotecas Python ficam travadas numa versão exata. Nada de "versão 2 ou mais nova". As que só servem para desenvolvimento e testes ficam num arquivo separado.

Toda vez que o código vai para o GitHub, roda uma verificação de bibliotecas com falha conhecida: pip-audit no Python e npm audit no frontend. O Dependabot também abre pedidos de atualização sozinho, para Python e para npm.

## Repositório

A pasta `node_modules` não vai para o Git.

Senha e chave nunca ficam no código. Elas vão em variáveis de ambiente, no arquivo `.env`, que também não vai para o Git. O `.env.example` mostra quais variáveis existem, mas sem nenhum valor real. Sem as variáveis obrigatórias, o servidor de produção nem sobe.

Se algum segredo já foi parar no histórico do Git, ele tem que ser trocado.

## Para testar

- [ ] O `requirements.txt` só tem versões exatas.
- [ ] O CI falha quando aparece uma vulnerabilidade conhecida.
- [ ] O `.env.example` não tem senha nem chave de verdade.
