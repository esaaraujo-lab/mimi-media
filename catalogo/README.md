# Catálogo MAISON de MiMi — dados abertos do acervo

Estrutura de dados do maior acervo de perfumaria da MAISON de MiMi,
alimentada por script a partir do master próprio da loja e de fontes
abertas com licença registada ao lado dos dados.

## Estrutura
- `indice.json` — manifesto: contagens, fontes, licenças, ficheiros por marca.
- `marcas/<brandSlug>.json` — enriquecimento por perfume (notas
  topo/coração/fundo, concentração, perfumistas, carácter, estações),
  com proveniência por registo (`source`).
- `dicionario-notas.json` — dicionário de notas olfactivas (CC0, parfica).
- `fontes/` — o texto da licença de cada fonte usada.

## Fontes e licenças
- **Master próprio** — 2.980 perfumes, 136+ marcas (inspiração/similaridade
  e faixas de preço BR são dados próprios da loja).
- **Scento** (CC BY 4.0) — notas e metadados. Atribuição: Scento —
  https://www.scento.com/perfume-database
- **parfica-open-data** (CC0, parte autoral) — dicionário de notas e
  identidade Wikidata das marcas.

A espinha é o master: nenhuma fonte externa sobrescreve
inspiration/similarity/priceRange.
