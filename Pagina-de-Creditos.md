# Página de Créditos

A página de créditos contém informações sobre a API utilizada no projeto.

### 🧱 Estrutura
A página é gerenciada pela classe `CreditsScreen`, que exibe:

- Nome da API  
- URL da documentação  
- Endpoint de acesso  
- Métodos disponíveis  
- Tipo de autenticação

### 🧩 Código principal
```dart
class CreditsScreen extends StatelessWidget {
  @override
  Widget build(BuildContext context) {
    return Scaffold(
      appBar: AppBar(title: Text('Créditos da API')),
      body: Column(
        children: [
          Text('API: Hollow Knight Silksong Timeline'),
          Text('URL da documentação: https://exemplo-docs.com'),
          Text('URL de acesso à API: https://example.com/api'),
          Text('Métodos disponíveis: GET /timeline'),
          Text('Autenticação: Não necessária'),
        ],
      ),
    );
  }
}
```
