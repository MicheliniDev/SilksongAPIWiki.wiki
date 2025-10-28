# Classe ApiService

A classe `ApiService` simula uma conexão com uma API externa e gerencia os dados retornados para o app.

### 🚀 Funções Principais

| Função | Descrição |
|--------|------------|
| `fetchTimeline()` | Retorna uma lista de `TimelineItem` simulando uma requisição HTTP |
| `_data` | Estrutura JSON simulada com eventos da linha do tempo |
| `TimelineItem.fromJson()` | Converte o JSON em objetos de Dart |

Essa separação de responsabilidades facilita a manutenção e futuras integrações com uma API real.
