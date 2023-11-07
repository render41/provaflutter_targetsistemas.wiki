A classe `AppTheme` fornece temas para o aplicativo Flutter.

## Método `themeAppDefault`

O método `themeAppDefault` retorna um objeto `ThemeData` configurado com as preferências de estilo do aplicativo.

1. **Definição de Cor Primária:**
   - `primaryColor: AppStyle.greenBaseColor`: Define a cor primária como a cor verde base do estilo do aplicativo.

2. **Configuração de Botões Elevados (ElevatedButton):**
   - `elevatedButtonTheme`: Configura o estilo padrão para botões elevados.
     - `backgroundColor: AppStyle.greenBaseColor`: Define a cor de fundo dos botões elevados como a cor verde base.
     - `shape: RoundedRectangleBorder(...)`: Define a forma dos botões elevados como um círculo com bordas arredondadas.

3. **Configuração de Texto:**
   - `textTheme`: Aplica as cores de texto do tema, com a cor do corpo do texto definida como `AppStyle.primaryColor`.
