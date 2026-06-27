[README_PUBLICAR.md](https://github.com/user-attachments/files/29401173/README_PUBLICAR.md)
# Site Dashboard Porsche

Este pacote contem um site estatico pronto para publicacao.

## Arquivo principal

- `index.html`: dashboard completo, com filtros, graficos, dados embutidos e secao de noticias.

## Como publicar rapidamente

1. Acesse uma hospedagem estatica, como Netlify Drop, Vercel, GitHub Pages ou o painel do seu servidor.
2. Envie a pasta `porsche-dashboard-site` ou o arquivo `.zip` gerado.
3. Garanta que o arquivo inicial seja `index.html`.
4. Compartilhe o link publico gerado pela hospedagem.

## Observacao

O site nao precisa de banco de dados ou backend. A base usada no dashboard esta embutida no HTML. A secao de noticias tenta buscar a Porsche Newsroom no navegador do visitante e usa um fallback oficial quando a fonte externa nao responde.
