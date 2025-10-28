# Página Inicial (Home)

A página inicial serve como portal do aplicativo.

- Título: **Hollow Knight: Silksong**
- Exibe os dados da API usando uma `ListView`
- Possui um campo de pesquisa para filtrar resultados
- Inclui um botão no `AppBar` que leva à página de créditos

### 🧠 Principais funções

- `loadData()` — Carrega os dados da API.
- `filterItems(String query)` — Atualiza a lista conforme o texto de pesquisa.
- `openSource(String url)` — Abre o link original do item em um navegador.

A exibição dos itens é feita de forma **dinâmica e responsiva**, com atualização em tempo real via `setState()`.
