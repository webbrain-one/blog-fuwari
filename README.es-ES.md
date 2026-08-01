

# 🍥Fuwari  
![Node.js >= 20](https://img.shields.io/badge/node.js-%3E%3D20-brightgreen) 
![pnpm >= 9](https://img.shields.io/badge/pnpm-%3E%3D9-blue) 
[![DeepWiki](https://img.shields.io/badge/DeepWiki-saicaca%2Ffuwari-blue.svg?logo=data:image/png;base64,iVBORw0KGgoAAAANSUhEUgAAACwAAAAyCAYAAAAnWDnqAAAAAXNSR0IArs4c6QAAA05JREFUaEPtmUtyEzEQhtWTQyQLHNak2AB7ZnyXZMEjXMGeK/AIi+QuHrMnbChYY7MIh8g01fJoopFb0uhhEqqcbWTp06/uv1saEDv4O3n3dV60RfP947Mm9/SQc0ICFQgzfc4CYZoTPAswgSJCCUJUnAAoRHOAUOcATwbmVLWdGoH//PB8mnKqScAhsD0kYP3j/Yt5LPQe2KvcXmGvRHcDnpxfL2zOYJ1mFwrryWTz0advv1Ut4CJgf5uhDuDj5eUcAUoahrdY/56ebRWeraTjMt/00Sh3UDtjgHtQNHwcRGOC98BJEAEymycmYcWwOprTgcB6VZ5JK5TAJ+fXGLBm3FDAmn6oPPjR4rKCAoJCal2eAiQp2x0vxTPB3ALO2CRkwmDy5WohzBDwSEFKRwPbknEggCPB/imwrycgxX2NzoMCHhPkDwqYMr9tRcP5qNrMZHkVnOjRMWwLCcr8ohBVb1OMjxLwGCvjTikrsBOiA6fNyCrm8V1rP93iVPpwaE+gO0SsWmPiXB+jikdf6SizrT5qKasx5j8ABbHpFTx+vFXp9EnYQmLx02h1QTTrl6eDqxLnGjporxl3NL3agEvXdT0WmEost648sQOYAeJS9Q7bfUVoMGnjo4AZdUMQku50McDcMWcBPvr0SzbTAFDfvJqwLzgxwATnCgnp4wDl6Aa+Ax283gghmj+vj7feE2KBBRMW3FzOpLOADl0Isb5587h/U4gGvkt5v60Z1VLG8BhYjbzRwyQZemwAd6cCR5/XFWLYZRIMpX39AR0tjaGGiGzLVyhse5C9RKC6ai42ppWPKiBagOvaYk8lO7DajerabOZP46Lby5wKjw1HCRx7p9sVMOWGzb/vA1hwiWc6jm3MvQDTogQkiqIhJV0nBQBTU+3okKCFDy9WwferkHjtxib7t3xIUQtHxnIwtx4mpg26/HfwVNVDb4oI9RHmx5WGelRVlrtiw43zboCLaxv46AZeB3IlTkwouebTr1y2NjSpHz68WNFjHvupy3q8TFn3Hos2IAk4Ju5dCo8B3wP7VPr/FGaKiG+T+v+TQqIrOqMTL1VdWV1DdmcbO8KXBz6esmYWYKPwDL5b5FA1a0hwapHiom0r/cKaoqr+27/XcrS5UwSMbQAAAABJRU5ErkJggg==)](https://deepwiki.com/saicaca/fuwari)
[![FOSSA Status](https://app.fossa.com/api/projects/git%2Bgithub.com%2Fsaicaca%2Ffuwari.svg?type=shield&issueType=license)](https://app.fossa.com/projects/git%2Bgithub.com%2Fsaicaca%2Ffuwari?ref=badge_shield&issueType=license)

Una plantilla de blog estático construida con [Astro](https://astro.build).

[**🖥️ Demo en Vivo (Vercel)**](https://fuwari.vercel.app)

![Imagen de Vista Previa](https://raw.githubusercontent.com/saicaca/resource/main/fuwari/home.png)

🌏 README en
[**中文**](https://github.com/saicaca/fuwari/blob/main/docs/README.zh-CN.md) /
[**日本語**](https://github.com/saicaca/fuwari/blob/main/docs/README.ja.md) /
[**한국어**](https://github.com/saicaca/fuwari/blob/main/docs/README.ko.md) /
[**Español**](https://github.com/saicaca/fuwari/blob/main/docs/README.es.md) /
[**ไทย**](https://github.com/saicaca/fuwari/blob/main/docs/README.th.md) /
[**Tiếng Việt**](https://github.com/saicaca/fuwari/blob/main/docs/README.vi.md) /
[**Bahasa Indonesia**](https://github.com/saicaca/fuwari/blob/main/docs/README.id.md) (Proporcionado por la comunidad y puede que no esté siempre actualizado)

## ✨ Características

- [x] Construido con [Astro](https://astro.build) y [Tailwind CSS](https://tailwindcss.com)
- [x] Animaciones y transiciones de página fluidas
- [x] Modo claro / oscuro
- [x] Colores de tema y banner personalizables
- [x] Diseño responsivo
- [x] Funcionalidad de búsqueda con [Pagefind](https://pagefind.app/)
- [x] [Características extendidas de Markdown](https://github.com/saicaca/fuwari?tab=readme-ov-file#-markdown-extended-syntax)
- [x] Tabla de contenido
- [x] Feed RSS

## 🚀 Cómo Empezar

1. Crea el repositorio de tu blog:
    - [Genera un nuevo repositorio](https://github.com/saicaca/fuwari/generate) a partir de esta plantilla o haz un fork de este repositorio.
    - O ejecuta uno de los siguientes comandos:
       ```sh
       npm create fuwari@latest
       yarn create fuwari
       pnpm create fuwari@latest
       bun create fuwari@latest
       deno run -A npm:create-fuwari@latest
       ```
2. Para editar tu blog localmente, clona tu repositorio y ejecuta `pnpm install` para instalar las dependencias.
    - Instala [pnpm](https://pnpm.io) con `npm install -g pnpm` si aún no lo tienes.
3. Edita el archivo de configuración `src/config.ts` para personalizar tu blog.
4. Ejecuta `pnpm new-post <filename>` para crear una nueva entrada y edítala en `src/content/posts/`.
5. Despliega tu blog en Vercel, Netlify, GitHub Pages, etc., siguiendo [las guías](https://docs.astro.build/en/guides/deploy/). Deberás editar la configuración del sitio en `astro.config.mjs` antes del despliegue.

## 📝 Frontmatter de las Entradas

```yaml
---
title: My First Blog Post
published: 2023-09-09
description: This is the first post of my new Astro blog.
image: ./cover.jpg
tags: [Foo, Bar]
category: Front-end
draft: false
lang: jp      # Set only if the post's language differs from the site's language in `config.ts`
---
```

## 🧩 Sintaxis Extendida de Markdown

Además del soporte predeterminado de Astro para [GitHub Flavored Markdown](https://github.github.com/gfm/), se incluyen varias características adicionales de Markdown:

- Bloques de aviso ([Vista previa y Uso](https://fuwari.vercel.app/posts/markdown-extended/#admonitions))
- Tarjetas de repositorios de GitHub ([Vista previa y Uso](https://fuwari.vercel.app/posts/markdown-extended/#github-repository-cards))
- Bloques de código mejorados con Expressive Code ([Vista previa](https://fuwari.vercel.app/posts/expressive-code/) / [Docs](https://expressive-code.com/))

## ⚡ Comandos

Todos los comandos se ejecutan desde la raíz del proyecto, en una terminal:

| Comando                    | Acción                                              |
|:---------------------------|:----------------------------------------------------|
| `pnpm install`             | Instala las dependencias                               |
| `pnpm dev`                 | Inicia el servidor de desarrollo local en `localhost:4321`         |
| `pnpm build`               | Construye tu sitio de producción en `./dist/`             |
| `pnpm preview`             | Vista previa de tu construcción localmente, antes de desplegar        |
| `pnpm check`               | Ejecuta verificaciones de errores en tu código                  |
| `pnpm format`              | Formatea tu código usando Biome                        |
| `pnpm new-post <filename>` | Crea una nueva entrada                                   |
| `pnpm astro ...`           | Ejecuta comandos de la CLI como `astro add`, `astro check`    |
| `pnpm astro --help`        | Obtén ayuda para usar la CLI de Astro                        |

## ✏️ Contribuir

Consulta la [Guía de Contribución](https://github.com/saicaca/fuwari/blob/main/CONTRIBUTING.md) para ver los detalles sobre cómo contribuir a este proyecto.

## 📄 Licencia

Este proyecto está licenciado bajo la Licencia MIT.

[![FOSSA Status](https://app.fossa.com/api/projects/git%2Bgithub.com%2Fsaicaca%2Ffuwari.svg?type=large&issueType=license)](https://app.fossa.com/projects/git%2Bgithub.com%2Fsaicaca%2Ffuwari?ref=badge_large&issueType=license)
