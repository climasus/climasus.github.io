# Contexto do projeto

> **Atualizado em:** 2026-12-23
> **Base adotada:** base-projetos 0.2.0

Este documento descreve a pilha, a estrutura real e as verificações possíveis do site estático do projeto climaSUS. A finalidade e o público estão no README, quando houver; nesta pasta não há README.

## Stack e ambiente

| Componente | Escolha e versão | Fonte ou motivo |
|---|---|---|
| Linguagem | HTML, CSS e JavaScript puros, sem gerador de site | Listagem de arquivos (`index.html`, `site-app.js`, `site-app.css`) |
| Fontes externas | Google Fonts (Newsreader, IBM Plex Sans, IBM Plex Mono), carregadas por CDN | index.html, linhas de `<link>` no cabeçalho |
| Imagens externas | Wikimedia Commons para alguns logotipos | index.html (contagem de URLs) |
| Build | Não há build; os arquivos são servidos como estão | Ausência de `package.json`, `Makefile` e workflow |
| Publicação | GitHub Pages servindo a raiz do branch `main` | Conferido em 23/12/2026 na API do GitHub (`repos/climasus/climasus.github.io/pages`): origem `main /`, estado `built` |
| Controle de versão | Branch local `main`, remoto `origin` | `.git/HEAD`, `.git/refs/heads/main` |
| Ignorados | `assets/i18n/`, `assets/data/`, `out/`, `outputs/`, `resultados/`, `.cache/` e outros | .gitignore |

## Estrutura real

- `index.html`: página principal. Também existem `index-draft.html` e 12 HTMLs de apresentação e visão geral (`climaSUS - *.html`, `climaSUS Overview*.html`).
- `sacs-logos.html`: página de logotipos do SACS.
- `site-app.css`, `site-aurora.css`: folhas de estilo.
- `site-app.js`, `deck-stage.js`, `doc-page.js`, `image-slot.js`: scripts da página e dos slides.
- `assets/`: pastas `css`, `images`, `icons`, `logos` (listadas, sem leitura de conteúdo).
- `uploads/`: 46 arquivos de imagem, GIF e JPEG (logotipos, fotos de equipe, capturas). Contém subpasta `CLIMASUS-20260816T211751Z-1-001/`.
- Logotipos na raiz: `logo-climasus.*`, `logo-cnpq-mcti-gov.png`, `logo-inct-conexao.png`, `logo-inpe.svg`, `sacs-amazonia-logo*.png`, `favicon.png`.
- `.git/`: não descrito aqui.

## Execução e verificações

| Finalidade | Comando e diretório | Pré-requisitos | Estado, data e resultado |
|---|---|---|---|
| Visualizar o site localmente | Servir a pasta com qualquer servidor estático (comando não definido no projeto) | Navegador | não definido |
| Validar HTML, links ou imagens | Não há comando definido | — | não definido |
| Testes automatizados | Não existem | — | não definido |

## Contratos e restrições

- O design-system publica seus assets no próprio GitHub Pages; este site não depende dele pelo que foi conferido (`não verificado`).
- O site carrega fontes do Google Fonts; sem rede, a tipografia cai para o padrão do navegador.
- Os nomes de arquivo em `uploads/` contêm espaços, acentos e um arquivo com nome iniciado por espaço (`uploads/ logo_ufjf_v1.png`). Os links internos devem usar a mesma grafia exata.
- Publicação: não há workflow no repositório porque não é preciso. O GitHub
  Pages serve a raiz do branch `main` direto, então um commit empurrado para
  `main` vai ao ar sozinho. Conferido em 23/12/2026.

## Armadilhas verificadas

| Armadilha | Efeito observado | Como evitar | Evidência e data |
|---|---|---|---|
| Nenhuma registrada | — | — | — |

## Exceções às diretrizes

| Regra padrão | Exceção e motivo | Origem da decisão |
|---|---|---|
| Nenhuma registrada | — | — |

## Destinos dos registros

Não há pasta de handoff, decisões ou planos neste projeto. Serão criados sob demanda.
