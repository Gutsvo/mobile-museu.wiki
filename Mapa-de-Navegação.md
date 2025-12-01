# Mapa de Navegação da Aplicação

A aplicação possui um fluxo simples e direto, composto por três telas principais.

---

# Fluxo Geral

**Tela Inicial → Tela de Resultados → Tela de Detalhes**

---

# 1. Tela Inicial (Busca)
- Campo de texto para digitar termo
- Botão "Buscar"
- Switch "Apenas com imagem"

Ao clicar em **Buscar** → chama `/search`.

➡ Navega para **Tela de Resultados**

---

# 2. Tela de Resultados
- Lista vertical (RecyclerView)
- Cada item contém:
  - Miniatura (primaryImageSmall)
  - Título da obra
  - Artista

Ao clicar em uma obra → abre `/objects/{objectID}`.

➡ Navega para **Tela de Detalhes**

---

# 3. Tela de Detalhes
- Imagem grande
- Título
- Artista
- Ano
- Departamento
- Botão “Voltar”

---

# Retornos
Todas as telas possuem navegação **back** para retornar.
