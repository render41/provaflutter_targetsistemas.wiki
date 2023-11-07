## Introdução
Este é o ponto de entrada (`main.dart`) para o projeto Flutter. O objetivo principal deste aplicativo é realizar a captura de informações e gerenciar o login.

## Configuração Inicial
Antes de iniciar a interface gráfica, é necessário inicializar o Flutter e carregar informações essenciais. Isso é feito no método `main` usando `WidgetsFlutterBinding.ensureInitialized()`.

```dart
void main() async {
  WidgetsFlutterBinding.ensureInitialized();
  // ...
}
```
## Store de Captura de Informações
O projeto utiliza a classe CaptureInfoStore para gerenciar e armazenar as informações capturadas.
```dart
final captureInfoStore = CaptureInfoStore();
await captureInfoStore.loadInfoList();
```
## Provedores de Estado
O aplicativo utiliza o Provider para gerenciar o estado global das lojas (stores). Neste caso, são fornecidas instâncias de LoginStore e CaptureInfoStore como provedores para toda a árvore de widgets.
```dart
MultiProvider(
  providers: [
    Provider<LoginStore>(create: (context) => LoginStore()),
    Provider<CaptureInfoStore>(create: (context) => captureInfoStore),
  ],
  child: const AppSettings(),
),
```

## AppSettings
O componente principal (AppSettings) é responsável por renderizar a interface gráfica do aplicativo.
```dart
runApp(
  MultiProvider(
    providers: [
      Provider<LoginStore>(create: (context) => LoginStore()),
      Provider<CaptureInfoStore>(create: (context) => captureInfoStore),
    ],
    child: const AppSettings(),
  ),
);

```