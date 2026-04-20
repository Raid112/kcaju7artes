# Kicaju 7 Artes — Catálogo de Guardanapos

Catálogo estático de guardanapos artesanais em Patch Apliqué. Feito com carinho, peça por peça.

- **Site:** https://raid112.github.io/kcaju7artes/
- **Instagram:** [@kcaju7artes](https://instagram.com/kcaju7artes)
- **WhatsApp:** os pedidos chegam direto pelo botão do site

## Como rodar localmente

```bash
python -m http.server 8000
# abre http://localhost:8000
```

## Editando produtos

Os produtos ficam no array `products` dentro do `<script>` no fim do `index.html`. Cada item tem:

- `id`: número único
- `name`: nome do modelo
- `sub`: subtítulo / coleção (ex: "Coleção Páscoa")
- `cat`: categoria (`pascoa`, `cozinha`, `floral`, `festivo`)
- `img`: caminho da foto em `img/`
- `badge` (opcional): "Novo", "Mais vendido" ou "Destaque"
- `desc`: descrição exibida no lightbox

Para adicionar um modelo novo, copie uma linha existente, troque os dados e coloque a foto em `img/`.

## Trocar contato

No `<script>` do `index.html`:

```js
const WHATSAPP_NUMBER = "5519997723152"; // formato internacional, sem + nem espaços
```

## Otimização de imagens

Originais ficam em `img/_originais/` (ignorado pelo git). As versões servidas são reencodadas em JPG 82% a 1600px de largura máx — reduziram de ~24 MB para ~7 MB no total.
