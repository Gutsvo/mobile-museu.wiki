O objetivo da aplicação é permitir que usuários explorem obras do acervo público do The Met de forma simples e interativa.

---

# Funcionalidades Implementadas

### Busca de obras
- Usuário digita um termo
- App chama `/search`
- Lista os resultados

### Listagem de obras
- Exibe miniatura + título + artista
- Usa imagens em `primaryImageSmall`

### Visualização de detalhes
- Tela exibe:
  - Imagem em tamanho maior
  - Título
  - Artista
  - Ano
  - Departamento

### Navegação simples
- Navegação linear entre telas
- Botão voltar disponível

---

# Plataforma Destino: Android
Recursos usados:
- Retrofit (ou HttpClient)
- RecyclerView
- Glide/Picasso para imagens
- ConstraintLayout
