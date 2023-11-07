A classe `AppSettings` representa o ponto de entrada principal do aplicativo Flutter.

### Método `build`

O método `build` cria a estrutura inicial do aplicativo.

1. **Inicialização das Rotas e do Tema:**
   - `final routes = AppRoutes();`: Cria uma instância da classe `AppRoutes` para gerenciar as rotas do aplicativo.
   - `final theme = AppTheme();`: Cria uma instância da classe `AppTheme` para gerenciar o tema do aplicativo.

2. **Retorno do MaterialApp Configurado:**
   - `return MaterialApp(...)`: Retorna um widget MaterialApp configurado com as definições do aplicativo.
     - `title: 'Prova Flutter: Target Sistemas'`: Define o título do aplicativo.
     - `theme: theme.themeAppDefault(context)`: Aplica o tema padrão do aplicativo.
     - `debugShowCheckedModeBanner: false`: Oculta o banner de depuração em modo release.
     - `routes: routes.routesMap`: Mapeia as rotas do aplicativo.
     - `initialRoute: '/login'`: Define a rota inicial como '/login'.