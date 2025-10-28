# Código e Widgets

## Estrutura geral do projeto Flutter
```
lib/
├── main.dart
├── api_service.dart
├── home_screen.dart
├── credits_screen.dart
└── timeline_item.dart
```

---

## Widgets utilizados:
#### 1. Scaffold
Estrutura básica da tela. Contém o `AppBar`, corpo principal e organiza o layout da página inicial.

#### 2. AppBar
Título: `"Hollow Knight: Silksong"`.  
Ícone de informação (`IconButton`) no canto direito → abre a página de créditos.

#### 3. Padding
Adiciona espaçamento em torno dos widgets filhos.

#### 4. Column
Layout vertical que contém:
- O campo de pesquisa (`TextField`)
- A lista de itens (`Expanded` com `ListView.builder`)

#### 5. TextField
Campo de busca para filtrar resultados dinamicamente.

#### 6. Expanded
Permite que a `ListView` ocupe o espaço restante na tela.

#### 7. ListView.builder
Cria dinamicamente os itens da lista com base nos dados carregados da API.

---

## TimelineItem
**Arquivo:** `timeline_item.dart`  
**Classe:** `TimelineItem` (modelo de dados usado pela interface).

### Widgets relacionados (na tela principal):
- **Card:** cria contêiner visual para cada item da lista.
- **ListTile:** exibe título, subtítulo e ícone.
- **IconButton:** abre link externo com `_openSource()`.

---

## CreditsScreen
**Arquivo:** `credits_screen.dart`  
**Classe:** `CreditsScreen extends StatelessWidget`

### Widgets principais:
- **Scaffold:** estrutura da tela.
- **AppBar:** título “Créditos da API”.
- **Padding:** espaçamento do conteúdo.
- **Column:** layout vertical dos textos.
- **Text:** exibe informações sobre a API.

---

## ApiService
**Arquivo:** `api_service.dart`  
Classe lógica, sem widgets visuais. Responsável por obter e fornecer dados à interface via `fetchTimeline()`.

---

## TimelineData
**Arquivo:** `timeline_item.dart`  
Define estrutura de dados (`title`, `date`, `category`, `source`) usada pela UI.

---
