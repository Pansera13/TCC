# Consistência do estoque

O saldo e o histórico têm que bater sempre, mesmo com muita gente fazendo entrada e retirada ao mesmo tempo.

Cada entrada ou retirada é gravada de uma vez: o saldo novo e o registro no histórico entram juntos, ou nenhum dos dois entra. Enquanto uma operação está mexendo num produto, qualquer outra operação nesse mesmo produto espera ela acabar. Se algo falhar no meio do caminho, o saldo volta ao que era e não sobra registro pela metade.

## Para testar

- [ ] Dez retiradas de 1 unidade ao mesmo tempo num produto com 5: só 5 passam e o saldo termina em 0.
- [ ] Uma entrada e uma retirada simultâneas terminam com o saldo certo.
- [ ] O saldo de cada produto bate com a soma das movimentações dele.
