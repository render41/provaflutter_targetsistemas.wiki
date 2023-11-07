A classe `CaptureInfoStore` é responsável por gerenciar o estado relacionado à captura e manipulação de informações.

### Observáveis:

- `infoList`: Lista observável de strings, armazenando as informações capturadas.

### Ações:

- `addInfo`: Adiciona uma nova informação à lista e salva a lista.
- `removeInfo`: Remove uma informação da lista pelo índice e salva a lista.
- `showSnackBar`: Exibe um SnackBar na interface com a mensagem especificada.
- `editInfo`: Edita uma informação na lista pelo índice e salva a lista.

### Métodos Privados:

- `_saveInfoList`: Salva a lista de informações no armazenamento local (SharedPreferences).
- `loadInfoList`: Carrega a lista de informações do armazenamento local.
