A classe `LoginPage` representa a página de login do aplicativo.

### Método `build`

O método `build` cria a estrutura da página de login.

1. **Inicialização de Widgets:**
   - `final privacyPoliciesButton = PrivacyPolicies();`: Cria uma instância do botão de políticas de privacidade.

2. **Retorno do Scaffold com Corpo da Página:**
   - `return Scaffold(body: body);`: Retorna um Scaffold com o corpo da página.

### Método `body`

O método `body` retorna o conteúdo principal da página de login.

1. **Container com Gradiente Linear de Fundo:**
   - `Container(..., child: SingleChildScrollView(...))`: Container com gradiente linear como fundo, contendo um SingleChildScrollView para rolar o conteúdo.

2. **Coluna com Formulário e Botão de Políticas de Privacidade:**
   - `Column(..., children: [contentForm, privacyPoliciesButton.privacyPoliciesButton])`: Coluna contendo o formulário de login e o botão de políticas de privacidade.

### Método `contentForm`

O método `contentForm` retorna o conteúdo do formulário de login.

1. **Obtenção da Instância de `LoginStore`:**
   - `final loginStore = Provider.of<LoginStore>(context);`: Obtém a instância de `LoginStore` usando o Provider.

2. **Retorno de Coluna com Campos de Texto, Botão e Mensagens de Erro:**
   - `Column(..., children: [loginTextField(...), const SizedBox(...), loginTextField(...), const SizedBox(...), ElevatedButton(...)])`: Coluna contendo os campos de texto de login, senha, botão de entrada e mensagens de erro.
