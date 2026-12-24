# Instruções do Projeto (Jekyll + GitHub Pages)

## Idioma e Comunicação
- Responda sempre em **português do Brasil**.
- Seja direto e objetivo nas explicações e nos comentários de código.

## Estrutura e Padrões do Jekyll
- Este é um site estático gerado com **Jekyll** (tema `minimal-mistakes-jekyll`, skin `dark`) e hospedado no **GitHub Pages** (`url: https://teles-max.github.io`, `baseurl: /marcos-tatoo`).
- **Páginas de conteúdo** ficam na raiz do repositório como arquivos `.md` com Front Matter (ex.: `index.md`, `portfolio.md`). Não há pasta `_pages/` nem `_layouts/` no projeto: o layout vem do tema, indicado por `layout:` no Front Matter.
- **Novos posts** (publicações do blog) devem ser criados dentro da pasta `_posts/` seguindo rigorosamente o padrão de nome `AAAA-MM-DD-titulo-do-post.md`.
- **Páginas de conteúdo fixas** (como `portfolio.md`, `index.md`) ficam na raiz, **fora** de `_posts/`, e usam `layout: single` ou `layout: splash`.
- Sempre inclua o cabeçalho Front Matter (YAML) no início de cada post ou página, mantendo os mesmos campos já usados nos arquivos existentes do projeto: `layout`, `title`, `date` (para posts), `categories`, `tags`, `classes` e `header` (quando houver imagem de capa).
- **Páginas** com `permalink:` próprio (ex.: `portfolio.md` → `permalink: /portfolio/`) devem ter URLs consistentes com a navegação em `_data/navigation.yml` e com os `actions` em `index.md`.
- Antes de alterar o `_config.yml` ou arquivos em `_includes/`, leia os arquivos atuais para manter a compatibilidade com o tema.
- **Galeria de portfólio**: a pasta `_includes/galeria.html` lista automaticamente as imagens dentro de `assets/images/portfolio/` por `filtro`/`filtro2` (que correspondem a padrões no nome do arquivo). Use nomes de arquivo com hífens e chaves que identifiquem a categoria para a filtragem funcionar.

## Organização de Imagens
- **Todas as imagens do portfólio ficam em `assets/images/portfolio/`**. Não deixar cópias soltas na raiz nem em outras pastas de `assets/`.
- Referências de imagem nos `.md`/`.yml` devem apontar para `/assets/images/portfolio/` (ex.: `overlay_image`, `logo`, `galeria.html` já usam esse caminho).
- As 5 chamadas `<%- include -%>` de `galeria.html` em `portfolio.md` cobrem as categorias `darkwork`, `cybersigilism`, `maori`, `tattoo-psy-work` e `tattoo-dark`/`tattoo-fine-line`.

## Fluxo de Trabalho e Segurança (Git)
- Nunca execute `git push` ou apague arquivos sem pedir minha confirmação explícita antes.
- Sempre que concluir uma tarefa, resuma quais arquivos foram criados ou modificados e sugira a mensagem de `git commit` em português.
- O padrão `.DS_Store` está no `.gitignore`; não recriar esses arquivos de sistema nem adicioná-los ao git.
- Caso precise testar o site localmente, use `bundle exec jekyll serve` ou informe qual comando devo rodar.
