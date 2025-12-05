## Arquitetura Geral

A estrutura do projeto é dividida em:

-   **screens/** -- telas
-   **models/** -- modelo de dados da API
-   **services/** -- comunicação com a API
-   **widgets/** -- componente do background
-   **main.dart** -- arquivo inicial do app


## Widgets e Códigos Atualizados

### main.dart

Ponto de entrada do app.

### Widgets:

-   MaterialApp
-   MainSelectionScreen

------------------------------------------------------------------------

# Telas

## 1. MainSelectionScreen

Tela inicial do app.

### Widgets:

-   Scaffold
-   AppBar
-   Column
-   ElevatedButton
-   AppBackground

------------------------------------------------------------------------

## 2. HomeScreen 

### Widgets:

-   Scaffold
-   AppBar
-   Column
-   TextField
-   Expanded
-   ListView.builder
-   Card
-   ListTile
-   IconButton
-   InkWell

------------------------------------------------------------------------

## 3. CreditsScreen

Tela que exibe itens carregados da API.

### Widgets:

-   Scaffold
-   AppBar
-   Padding
-   SingleChildScrollView
-   Column
-   Text

------------------------------------------------------------------------

## 4. SpeedrunGuideScreen

### Widgets:

-   Scaffold
-   AppBar
-   Padding
-   SingleChildScrollView
-   Column
-   Text

------------------------------------------------------------------------

# Outros

### AppBackground

Widget de fundo reutilizado em todas as páginas do app.

### TimelineItem

Uma classe contendo todos os dados carregados pela API.

-   title
-   date
-   category
-   source

### ApiService

A classe que recebe e redireciona os dados da API, utilizado do método `fetchTimeline()` para executar sua lógica.
