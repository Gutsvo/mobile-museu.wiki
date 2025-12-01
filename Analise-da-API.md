# Análise da API — The Metropolitan Museum of Art Collection API

## Documentação Oficial
https://metmuseum.github.io/

## URL Base da API
https://collectionapi.metmuseum.org/public/collection/v1/


---

# Autenticação
- **Nenhuma necessidade de login**
- **Nenhuma API Key é exigida**
- A API é totalmente pública e gratuita

---

# Endpoints Disponíveis

| Endpoint | Descrição |
|---------|-----------|
| **GET /objects** | Retorna todos os IDs de objetos do museu |
| **GET /objects/{objectID}** | Retorna os dados completos de uma obra |
| **GET /departments** | Lista todos os departamentos |
| **GET /search** | Busca baseada em termos e filtros |

---

# Endpoints Utilizados na Aplicação

A aplicação utilizará:

- **/search**
- **/objects/{objectID}**
- **Opcional:** /departments (para filtro avançado)

---

# Parâmetros de Cada Método

## **GET /search**

| Parâmetro | Tipo | Obrigatório | Descrição |
|----------|------|-------------|-----------|
| `q` | string | Sim | Termo de busca |
| `hasImages` | boolean | Não | Filtra apenas obras com imagem |
| `departmentId` | int | Não | Filtra por departamento |
| `isHighlight` | boolean | Não | Apenas obras destacadas |

---

### Exemplo de Resposta – /search
```json
{
  "total": 27,
  "objectIDs": [437329, 436535, 436121]
}
```

| Campo | Tipo | Descrição |
| ----- | ------ | -------- |
| `total` | int | Quantidade de resultados |
| `objectIDs` | array[int] | IDs das obras que correspondem à busca |

## **GET /objects/{objectID}**

| Campo | Tipo | Descrição |
| -- | -- | -- |
| `objectID` | int | ID único da obra |
| `primaryImage` | string | Imagem principal |
| `primaryImageSmall` | string | Miniatura |
| `title` | string | Título da obra |
| `artistDisplayName` | string | Nome do artista |
| `department` | string | Departamento |
| `objectDate` | string | Ano/Período da obra |
| `isPublicDomain` | boolean | Indica se imagem pode ser usada livremente |

### Exemplo de Resposta — /objects/437329
```json
{
  "objectID": 437329,
  "isHighlight": false,
  "accessionYear": "1964",
  "isPublicDomain": true,
  "primaryImage": "https://images.metmuseum.org/.../full.jpg",
  "primaryImageSmall": "https://images.metmuseum.org/.../small.jpg",
  "department": "European Paintings",
  "title": "Woman with a Lute",
  "artistDisplayName": "Johannes Vermeer",
  "objectDate": "1660–1662"
}
```

## **GET /departments**
```json
{
  "departments": [
    { "departmentId": 1, "displayName": "American Decorative Arts" },
    { "departmentId": 3, "displayName": "Ancient Near Eastern Art" }
  ]
}
```

# Conclusão

A API é simples, direta e totalmente pública, ideal para:

- Apps Android

- Protótipos

- Aplicações educativas

Sua estrutura JSON clara permite integração rápida usando Retrofit ou Fetch.