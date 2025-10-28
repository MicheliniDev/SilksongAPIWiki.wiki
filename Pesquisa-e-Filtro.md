# Pesquisa e Filtro

A funcionalidade de pesquisa permite ao usuário refinar os resultados em tempo real.

### 🔤 Campo de Busca
```dart
TextField(
  decoration: InputDecoration(
    labelText: 'Pesquisar por título ou categoria',
    prefixIcon: Icon(Icons.search),
  ),
  onChanged: filterItems,
)
```

### 🧠 Lógica do Filtro
```dart
void filterItems(String query) {
  final filtered = timelineItems.where((item) =>
    item.title.toLowerCase().contains(query.toLowerCase()) ||
    item.category.toLowerCase().contains(query.toLowerCase())
  ).toList();

  setState(() {
    filteredItems = filtered;
  });
}
```

### ⚡ Resultado
A lista de itens (`ListView.builder`) é atualizada instantaneamente conforme o texto digitado.
