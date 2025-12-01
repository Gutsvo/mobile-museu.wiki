# 1. Tela de Busca

| Elemento | Widget | Atributo | Uso na aplicação |
|---------|--------|----------|------------------|
| Campo de busca | EditText | `text` | Usuário digita termo para `/search?q=` |
| Filtro imagem | Switch | `checked` | ativa `hasImages=true` |
| Botão Buscar | Button | `onClick` | Dispara requisição para API |

---

# 2. Tela de Resultados

| Elemento | Widget | Atributo | Uso |
|---------|--------|----------|-----|
| Lista de obras | RecyclerView | `adapter` | Exibe os resultados da busca |
| Miniatura da obra | ImageView | `src` | Carrega `primaryImageSmall` |
| Título | TextView | `text` | Exibe `title` |
| Artista | TextView | `text` | Exibe `artistDisplayName` |

---

# 3. Tela de Detalhes

| Elemento | Widget | Atributo | Uso |
|---------|--------|----------|-----|
| Imagem grande | ImageView | `src` | Carrega `primaryImage` |
| Título | TextView | `text` | Exibe `title` |
| Artista | TextView | `text` | Exibe `artistDisplayName` |
| Ano | TextView | `text` | Exibe `objectDate` |
| Departamento | TextView | `text` | Exibe `department` |

---

# Explicação da Implementação dos Widgets

### EditText (Busca)
Usado para capturar texto e passar ao endpoint `/search?q=`.
Importante configurar:
- `inputType="text"`
- `maxLines="1"`

### Switch (Filtro de Imagem)
Se marcado → adiciona o parâmetro `hasImages=true`.

### RecyclerView
Com ViewHolder exibindo dados básicos da obra.

### ImageView + Glide/Picasso
Carrega URL diretamente dos campos:
- `primaryImageSmall`
- `primaryImage`

### TextViews
Usados para todos atributos textuais retornados da API.