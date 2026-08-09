# Sitio del Diplomado en Periodismo Especializado en el Entorno Digital

**Fecha:** 2026-08-09
**Estado:** Aprobado

## Propósito

Sitio estático público donde ji publica los trabajos escritos (artículos, crónicas)
propios y de sus compañeros del diplomado. Solo ji sube contenido. Hospedado en
GitHub Pages, sin backend.

## Requisitos

- Cada trabajo es un archivo Markdown; agregar un trabajo no debe requerir
  terminal ni herramientas locales (flujo: editor web de github.com → commit).
- Organización por autor/a: cada compañero tiene su página con sus trabajos.
- Diseño: fondo blanco, texto negro, Arial, sin ornamentos (sin gradientes,
  sombras, emojis, animaciones ni imágenes decorativas). Estética de sitio de
  texto clásico, columna de lectura de ~65 caracteres.
- Artículos indexables (HTML generado en build, no render en cliente).

## Enfoque técnico

**Jekyll**, compilado nativamente por GitHub Pages. Sin GitHub Actions ni
toolchain de Node. Ruby/Jekyll local solo para desarrollo inicial y pruebas.

## Estructura del repositorio

```
_config.yml           # título del sitio, colección "trabajos", defaults
_data/autores.yml     # slug → {nombre, bio opcional} por autor/a
_trabajos/            # un .md por trabajo
  2026-08-09-titulo-corto.md
_layouts/
  default.html        # esqueleto HTML común
  trabajo.html        # página de artículo
  autor.html          # página por autor/a
_includes/            # (solo si hace falta; evitar de entrada)
autores/              # una página .md por autor/a que usa layout autor
index.md              # portada
acerca.md             # página "Acerca de" (opcional, puede quedar como stub)
assets/estilo.css     # único CSS, escrito a mano
```

### Formato de un trabajo

```markdown
---
title: "El título del trabajo"
author: maria-perez        # slug que existe en _data/autores.yml
date: 2026-08-09
---

Texto del trabajo en Markdown.
```

### Formato de _data/autores.yml

```yaml
maria-perez:
  nombre: María Pérez
  bio: Opcional, una línea.
```

## Páginas generadas

- **Portada (`/`):** lista de autores/as; bajo cada nombre, sus trabajos con
  fecha, enlazados. El nombre enlaza a la página del autor/a.
- **Página por autor/a (`/autores/<slug>/`):** nombre, bio si existe, y sus
  trabajos ordenados por fecha descendente.
- **Página de trabajo:** título, autor (enlazado a su página) y fecha arriba;
  luego el texto a ancho de lectura.
- **Acerca de (`/acerca/`):** texto libre sobre el diplomado.

Nota: las páginas por autor/a son un `.md` mínimo cada una (Jekyll sin plugins
no genera páginas desde data files). Agregar un autor = 2 líneas en
`autores.yml` + un archivo de 4 líneas en `autores/`.

## Diseño visual

- `font-family: Arial, Helvetica, sans-serif` en todo.
- Fondo `#fff`, texto `#000` (o casi negro), enlaces azul estándar o subrayado
  simple.
- Columna centrada, `max-width` ≈ 34rem para ~65 caracteres por línea,
  `line-height` ≥ 1.5.
- Sin JavaScript.

## Flujo de actualización

1. ji recibe el trabajo.
2. En github.com: Add file → `_trabajos/AAAA-MM-DD-titulo.md` → pegar texto con
   frontmatter → commit a `main`.
3. GitHub Pages reconstruye y publica en ~1 minuto.

Si el autor/a es nuevo: mismo flujo para `_data/autores.yml` y `autores/<slug>.md`.

## Manejo de errores

- Trabajo con `author` que no existe en `autores.yml`: el sitio no debe romperse;
  se muestra el slug tal cual como nombre.
- Frontmatter malformado: Jekyll falla el build y GitHub avisa por correo; el
  sitio anterior sigue publicado.

## Pruebas

- Build local con `jekyll build` sin errores ni warnings.
- Revisión manual: portada, una página de autor, una página de trabajo, y un
  trabajo cuyo autor no está en `autores.yml`.
- Verificar el sitio publicado en GitHub Pages tras el primer push.

## Fuera de alcance (YAGNI)

- Búsqueda, tags, RSS, comentarios, analytics.
- Organización por módulo o cronológica global (la portada ya lista todo).
- Modo oscuro, imágenes en los trabajos (se pueden agregar después si hacen falta).
