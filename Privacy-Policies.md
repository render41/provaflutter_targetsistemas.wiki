A classe `PrivacyPolicies` fornece funcionalidades relacionadas às políticas de privacidade do aplicativo.

### Método Privado `_launchURLBrowser`

O método `_launchURLBrowser` é responsável por abrir a URL das políticas de privacidade em um navegador.

1. **Criação da URL:**
   - `final Uri url = Uri.parse('https://www.google.com');`: Cria uma instância da classe `Uri` com a URL das políticas de privacidade.

2. **Verificação de Disponibilidade do Navegador:**
   - `if (!await canLaunchUrl(url))`: Verifica se é possível lançar a URL no navegador.

3. **Lançamento da URL:**
   - `await launchUrl(url);`: Abre a URL no navegador.

4. **Tratamento de Erros:**
   - `throw 'Could not launch $url';`: Lança uma exceção caso não seja possível abrir a URL.

### Botão de Políticas de Privacidade

- `privacyPoliciesButton`: Retorna um botão de texto (`TextButton`) para visualização das políticas de privacidade.
  - `onPressed: _launchURLBrowser`: Associa o método `_launchURLBrowser` ao evento de pressionar o botão.
  - `child: const Text('Políticas de Privacidade', style: TextStyle(color: Colors.white70))`: Define o texto do botão como "Políticas de Privacidade" com estilo.
