A classe `LoginStore` é responsável por gerenciar o estado relacionado ao processo de login.

### Observáveis:

- `login`: Armazena o valor do campo de login.
- `loginError`: Armazena mensagens de erro relacionadas ao campo de login.
- `password`: Armazena o valor do campo de senha.
- `passwordError`: Armazena mensagens de erro relacionadas ao campo de senha.

### Ações:

- `setLogin`: Atualiza o valor do campo de login.
- `setPassword`: Atualiza o valor do campo de senha.
- `validateLogin`: Valida o campo de login e atualiza `loginError` com mensagens de erro, se aplicável.
- `validatePassword`: Valida o campo de senha e atualiza `passwordError` com mensagens de erro, se aplicável.

### Calculados:

- `isFormValid`: Retorna verdadeiro se o formulário de login for válido com base nas condições especificadas.
- `isPasswordValid`: Retorna verdadeiro se a senha atender aos critérios de validação.
