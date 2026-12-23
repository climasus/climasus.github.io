# climasus.github.io

Site público do **climaSUS — Ciência do clima e saúde pública**, servido pelo
GitHub Pages a partir deste repositório. O endereço é
<https://climasus.github.io>.

## Para quem é

Público geral e parceiros do projeto: a página inicial apresenta o climaSUS, e
as demais páginas guardam apresentações e documentos usados em eventos e
reuniões.

## O que tem aqui

| Arquivo ou pasta | O que é |
|---|---|
| `index.html` | A página inicial do site |
| `index-draft.html` | Rascunho da página inicial, não publicado |
| `site-app.css`, `site-app.js` | Estilo e comportamento das páginas |
| `deck-stage.js`, `doc-page.js`, `image-slot.js` | Apoio às páginas de apresentação e documento |
| `climaSUS *.html` | Apresentações e documentos: ABRASCO, Fórum de Estudantes, plano do climasusDB, projeto de pesquisa, slide institucional e as versões do *Overview* |
| `sacs-logos.html` | Página com os logotipos do SACS-Amazônia |
| `uploads/` | Imagens usadas pelas páginas: logotipos das instituições e fotos da equipe |
| `logo-*.png`, `logo-*.svg`, `favicon.png` | Marca do projeto e das instituições de apoio |

## Como ver

Não há etapa de construção nem dependência a instalar: são páginas prontas.

- **No seu computador:** abra `index.html` no navegador, ou sirva a pasta com
  `python -m http.server` e acesse `http://localhost:8000`.
- **Publicado:** o GitHub Pages serve a raiz do branch `main`. Um commit
  empurrado para `main` vai ao ar sozinho, sem ação de publicação.

## Como mudar

Edite o HTML diretamente. Ao acrescentar imagem, ponha em `uploads/` e use
caminho relativo, para a página funcionar tanto aberta localmente quanto
publicada.

O contexto técnico está no [CONTEXTO](CONTEXTO.md) e as diretrizes de trabalho
no [AGENTS](AGENTS.md).
