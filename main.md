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
final captureInfoStore = CaptureInfoStore();
await captureInfoStore.loadInfoList();
