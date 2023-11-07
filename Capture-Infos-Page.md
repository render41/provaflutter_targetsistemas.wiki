A classe `CaptureInfosPage` representa a página de captura e gerenciamento de informações do aplicativo.

### Controladores:

- `_textController`: Controlador para o campo de texto utilizado na captura de novas informações.

### Observáveis:

- `privacyPoliciesButton`: Botão de políticas de privacidade da classe `PrivacyPolicies`.

### Método `build`

O método `build` cria a estrutura da página de captura de informações.

1. **Inicialização de Widgets:**
   - `final privacyPoliciesButton = PrivacyPolicies();`: Cria uma instância do botão de políticas de privacidade.

2. **Retorno do Scaffold com Corpo da Página:**
   - `return Scaffold(body: body);`: Retorna um Scaffold com o corpo da página.

### Método `body`

O método `body` retorna o conteúdo principal da página de captura de informações.

1. **Container com Gradiente Linear de Fundo:**
   - `Container(..., child: SingleChildScrollView(...))`: Container com gradiente linear como fundo, contendo um SingleChildScrollView para rolar o conteúdo.

2. **Coluna com Lista de Informações, Botão de Adição e Botão de Políticas de Privacidade:**
   - `Column(..., children: [content, privacyPoliciesButton.privacyPoliciesButton])`: Coluna contendo a lista de informações, botão de adição e botão de políticas de privacidade.

### Método `content`

O método `content` retorna o conteúdo da página, incluindo a lista de informações e botão de adição.

### Método `buildInfoListView`

O método `buildInfoListView` retorna a lista de informações usando um ListView.

### Método `buildInfoListTile`

O método `buildInfoListTile` retorna um ListTile para cada informação na lista.

### Método `addTextButton`

O método `addTextButton` retorna o botão de adição de texto.

### Método `_showInputDialog`

O método `_showInputDialog` exibe um diálogo para a entrada de novo texto.

### Métodos `_showEditDialog` e `_showDeleteDialog`

Os métodos `_showEditDialog` e `_showDeleteDialog` exibem diálogos para edição e exclusão de informações, respectivamente.
