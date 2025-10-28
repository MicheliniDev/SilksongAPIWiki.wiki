# API e Exibição Dinâmica

A aplicação utiliza uma API simulada, representada pela classe `ApiService`.

### 💾 Fonte dos Dados
Os dados vêm de uma lista local `_data`, simulando uma resposta JSON da API.

### ⏱️ Exibição Dinâmica
A função `fetchTimeline()` utiliza `Future` e `await` para simular uma requisição assíncrona:

```dart
Future<List<TimelineItem>> fetchTimeline() async {
  await Future.delayed(const Duration(milliseconds: 500));
  return _data.map((json) => TimelineItem.fromJson(json)).toList();
}
```

Assim que os dados são carregados, o app atualiza automaticamente a interface com:

```dart
setState(() {
  timelineItems = items;
  filteredItems = items;
});
```

---

### 🔗 Estrutura do Modelo
```dart
class TimelineItem {
  final String id;
  final String date;
  final String title;
  final String description;
  final String type;
  final String source;
  final String category;
}
```

Cada item contém informações detalhadas sobre um evento na linha do tempo de *Silksong*.
