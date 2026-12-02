# Cadastro

É por aqui que o dono de uma empresa cria a conta no StockFlow.

## Campos

- Nome
- Nome da empresa
- CPF ou CNPJ (formata sozinho enquanto digita)
- E-mail
- E-mail de recuperação e a confirmação dele (detalhes em [email-de-recuperacao.md](email-de-recuperacao.md))
- Senha, com pelo menos 8 caracteres
- Confirmar senha

## Regras

As duas senhas precisam ser iguais, e nos campos de confirmação não dá para colar texto. O navegador também não pode ficar sugerindo senhas antigas nesse formulário, nem no celular.

Se o reCAPTCHA estiver configurado, o botão de cadastrar só libera depois do "não sou um robô". Sem reCAPTCHA configurado, o cadastro funciona normal.

Não pode haver duas contas com o mesmo e-mail ou o mesmo CPF/CNPJ. Do mesmo IP dá para fazer no máximo 10 cadastros por hora.

Cada cadastro cria uma empresa nova e separada das outras. Uma empresa nunca vê os dados de outra.

## Depois de enviar

Se der certo, o usuário vai para o login com uma mensagem de sucesso. Se o e-mail já estiver em uso, aparece um aviso no campo de e-mail. O mesmo vale para CPF/CNPJ repetido, com o aviso no campo dele.

## Para testar

- [ ] Senhas diferentes não deixam enviar.
- [ ] Senha curta mostra "Mínimo 8 caracteres".
- [ ] E-mail repetido é recusado.
- [ ] Duas contas novas não veem os produtos uma da outra.
- [ ] O link de voltar para o login funciona.
