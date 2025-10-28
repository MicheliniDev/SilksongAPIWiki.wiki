# Estrutura da Aplicação

A aplicação foi desenvolvida em Flutter e cumpre os requisitos de exibição dinâmica, busca, filtro e gerenciamento de informações da API.

### 🧩 Componentes principais

| Arquivo | Função |
|----------|--------|
| `main.dart` | Inicializa o app e define o tema principal |
| `home_screen.dart` | Página inicial e hub de navegação |
| `credits_screen.dart` | Página de créditos e informações da API |
| `api_service.dart` | Classe responsável por fornecer os dados da API |
| `timeline_item.dart` | Modelo de dados (estrutura dos itens da linha do tempo) |

---

### 🌐 Navegação

A navegação é feita pelo `Navigator.push` entre `HomeScreen` e `CreditsScreen`, criando uma experiência fluida e dinâmica.
