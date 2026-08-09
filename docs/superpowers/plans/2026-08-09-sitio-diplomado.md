# Sitio del Diplomado — Plan de Implementación

> **For agentic workers:** REQUIRED SUB-SKILL: Use superpowers:subagent-driven-development (recommended) or superpowers:executing-plans to implement this plan task-by-task. Steps use checkbox (`- [ ]`) syntax for tracking.

**Goal:** Sitio estático Jekyll en GitHub Pages que publica trabajos escritos del diplomado, organizados por autor/a, actualizable subiendo un `.md` desde github.com.

**Architecture:** Jekyll compilado nativamente por GitHub Pages (sin Actions). Una colección `trabajos` (un `.md` por artículo con frontmatter `title/author/date`), datos de autores en `_data/autores.yml`, una página stub por autor/a en `autores/`, tres layouts (`default`, `trabajo`, `autor`) y un solo CSS a mano.

**Tech Stack:** Jekyll (gema `github-pages`), Liquid, CSS plano. Sin JavaScript, sin plugins de terceros.

## Global Constraints

- Diseño: fondo `#fff`, texto casi negro, `font-family: Arial, Helvetica, sans-serif` en todo, columna `max-width: 34rem`, `line-height ≥ 1.5`. Sin gradientes, sombras, emojis, animaciones ni imágenes decorativas.
- Sin JavaScript en el sitio publicado.
- Todo enlace interno usa el filtro `relative_url` (para que funcione con `baseurl` de project pages).
- Un trabajo cuyo `author` no existe en `_data/autores.yml` NO rompe el build: se muestra el slug tal cual.
- Todo el copy visible al público en español.
- Verificación de cada tarea: `bundle exec jekyll build` sin errores + inspección del HTML generado en `_site/` con `grep`.

---

### Task 1: Esqueleto Jekyll que compila

**Files:**
- Create: `Gemfile`
- Create: `.gitignore`
- Create: `_config.yml`
- Create: `_layouts/default.html`
- Create: `index.html`
- Create: `assets/estilo.css`

**Interfaces:**
- Produces: layout `default` (usado por todos los demás layouts/páginas vía `layout: default`); variable `site.title`; hoja `assets/estilo.css` con clases `.meta` y `ul.trabajos` que usan las tareas 2–4.

- [ ] **Step 1: Verificar Ruby ≥ 3.1**

Run: `ruby -v`

Si la versión es < 3.1 (el Ruby del sistema en macOS es 2.6), instalar con Homebrew y usar ese binario en los pasos siguientes:

```bash
brew install ruby
export PATH="$(brew --prefix ruby)/bin:$PATH"
ruby -v   # debe mostrar >= 3.1
```

- [ ] **Step 2: Crear `Gemfile`**

```ruby
source "https://rubygems.org"

gem "github-pages", group: :jekyll_plugins
```

- [ ] **Step 3: Crear `.gitignore`**

```
_site/
.jekyll-cache/
.jekyll-metadata
Gemfile.lock
vendor/
.bundle/
.remember/
```

- [ ] **Step 4: Crear `_config.yml`**

```yaml
title: Diplomado en Periodismo Especializado en el Entorno Digital
description: Trabajos del diplomado
lang: es
url: ""
baseurl: ""

exclude:
  - docs/
  - README.md
  - Gemfile
  - Gemfile.lock
  - vendor/
```

- [ ] **Step 5: Crear `_layouts/default.html`**

```html
<!DOCTYPE html>
<html lang="es">
<head>
<meta charset="utf-8">
<meta name="viewport" content="width=device-width, initial-scale=1">
<title>{% if page.title %}{{ page.title }} — {% endif %}{{ site.title }}</title>
<link rel="stylesheet" href="{{ '/assets/estilo.css' | relative_url }}">
</head>
<body>
<header class="sitio">
  <a href="{{ '/' | relative_url }}">{{ site.title }}</a>
</header>
<main>
{{ content }}
</main>
</body>
</html>
```

- [ ] **Step 6: Crear `index.html` (stub, se reemplaza en Task 4)**

```html
---
layout: default
---
<p>Sitio en construcción.</p>
```

- [ ] **Step 7: Crear `assets/estilo.css`**

```css
* { box-sizing: border-box; }

body {
  margin: 0;
  font-family: Arial, Helvetica, sans-serif;
  font-size: 1rem;
  line-height: 1.6;
  color: #111;
  background: #fff;
}

header.sitio {
  max-width: 34rem;
  margin: 0 auto;
  padding: 1.5rem 1rem 0;
}

header.sitio a {
  color: #111;
  text-decoration: none;
  font-weight: bold;
}

main {
  max-width: 34rem;
  margin: 0 auto;
  padding: 0 1rem 4rem;
}

a { color: #0645ad; }

h1 {
  font-size: 1.6rem;
  line-height: 1.3;
  margin: 2rem 0 0.5rem;
}

h2 {
  font-size: 1.2rem;
  margin: 2rem 0 0.5rem;
}

.meta {
  color: #555;
  margin: 0 0 2rem;
}

ul.trabajos {
  list-style: none;
  padding: 0;
}

ul.trabajos li { margin: 0.5rem 0; }
```

- [ ] **Step 8: Instalar dependencias y compilar**

```bash
bundle config set --local path vendor/bundle
bundle install
bundle exec jekyll build
```

Expected: `bundle install` termina sin errores (tarda unos minutos la primera vez); `jekyll build` termina con `done in X seconds`, sin warnings.

Nota de compatibilidad: en Ruby ≥ 3.4, Jekyll 3.x (el que trae `github-pages`) puede fallar con `cannot load such file -- csv` (o `base64`/`bigdecimal`/`logger`). Si pasa, agregar al `Gemfile` las líneas `gem "csv"`, `gem "base64"`, `gem "bigdecimal"`, `gem "logger"` y repetir `bundle install`. Para `jekyll serve` local puede requerirse también `gem "webrick"`.

- [ ] **Step 9: Verificar el HTML generado**

```bash
grep -c "Diplomado en Periodismo" _site/index.html   # >= 2 (title + header)
test -f _site/assets/estilo.css && echo CSS-OK
grep -c "<script" _site/index.html                    # 0 (sin JavaScript)
```

Expected: `2` (o más), `CSS-OK`, `0` (grep -c sale con código 1 cuando imprime 0 — es lo esperado).

- [ ] **Step 10: Commit**

```bash
git add Gemfile .gitignore _config.yml _layouts/ index.html assets/
git commit -m "feat: esqueleto Jekyll con layout base y CSS"
```

---

### Task 2: Colección de trabajos

**Files:**
- Modify: `_config.yml` (agregar colección y defaults al final)
- Create: `_includes/fecha.html`
- Create: `_layouts/trabajo.html`
- Create: `_trabajos/2026-08-09-ejemplo-cronica.md`

**Interfaces:**
- Consumes: layout `default` (Task 1), clase CSS `.meta` (Task 1).
- Produces: colección `site.trabajos` (docs con `title`, `author` (slug string), `date`, `url`); include `fecha.html` con parámetro `date` que imprime «9 de agosto de 2026»; layout `trabajo` aplicado por default a toda la colección. Las tareas 3–4 iteran `site.trabajos` y usan `fecha.html`.

- [ ] **Step 1: Agregar al final de `_config.yml`**

```yaml
collections:
  trabajos:
    output: true
    permalink: /trabajos/:title/

defaults:
  - scope:
      path: ""
      type: trabajos
    values:
      layout: trabajo
```

- [ ] **Step 2: Crear `_includes/fecha.html`**

Una sola línea (los guiones en `{%- -%}` evitan espacios sueltos en el HTML):

```liquid
{%- assign meses = "enero febrero marzo abril mayo junio julio agosto septiembre octubre noviembre diciembre" | split: " " -%}{%- assign m = include.date | date: "%-m" | plus: 0 -%}{{ include.date | date: "%-d" }} de {{ meses[m | minus: 1] }} de {{ include.date | date: "%Y" }}
```

- [ ] **Step 3: Crear `_layouts/trabajo.html`**

```html
---
layout: default
---
{% assign autor = site.data.autores[page.author] %}
<article>
<h1>{{ page.title }}</h1>
<p class="meta">
  {% if autor %}<a href="{{ '/autores/' | append: page.author | append: '/' | relative_url }}">{{ autor.nombre }}</a>{% else %}{{ page.author }}{% endif %}
  · {% include fecha.html date=page.date %}
</p>
{{ content }}
</article>
```

- [ ] **Step 4: Crear `_trabajos/2026-08-09-ejemplo-cronica.md`**

```markdown
---
title: "Crónica de ejemplo"
author: ji
date: 2026-08-09
---

Este es un trabajo de ejemplo para verificar el sitio. Bórralo cuando
subas el primer trabajo real.

Un segundo párrafo, con *cursivas* y **negritas**, para comprobar que el
Markdown se convierte bien.
```

- [ ] **Step 5: Compilar y verificar**

```bash
bundle exec jekyll build
find _site/trabajos -name index.html
```

Expected: build sin errores; aparece un `index.html` bajo `_site/trabajos/` (la ruta exacta puede ser `ejemplo-cronica/` o incluir la fecha según la versión de Jekyll — cualquiera de las dos es aceptable; anotar cuál fue).

```bash
TRABAJO=$(find _site/trabajos -name index.html | head -1)
grep -c "Crónica de ejemplo" "$TRABAJO"        # >= 2 (title + h1)
grep -c "9 de agosto de 2026" "$TRABAJO"       # 1 (fecha en español)
grep -A2 'class="meta"' "$TRABAJO" | grep -cw "ji"   # 1 (aún no hay autores.yml: fallback al slug, SIN romper el build)
```

Expected: los tres greps encuentran lo indicado. El tercero verifica el requisito de que un autor desconocido no rompe nada.

- [ ] **Step 6: Commit**

```bash
git add _config.yml _includes/ _layouts/trabajo.html _trabajos/
git commit -m "feat: colección de trabajos con layout y fechas en español"
```

---

### Task 3: Autores

**Files:**
- Create: `_data/autores.yml`
- Create: `_layouts/autor.html`
- Create: `autores/ji.md`
- Create: `autores/maria-perez.md`
- Create: `_trabajos/2026-08-02-ejemplo-reportaje.md`

**Interfaces:**
- Consumes: `site.trabajos`, include `fecha.html` (Task 2); layout `default`, clases `.meta` y `ul.trabajos` (Task 1).
- Produces: `site.data.autores` (mapa slug → `{nombre, bio}`); layout `autor` que lee `page.slug` del frontmatter; URLs `/autores/<slug>/`. La Task 4 itera `site.data.autores`.

- [ ] **Step 1: Crear `_data/autores.yml`**

Los dos autores son ejemplos: ji corrige su nombre y reemplaza a María al cargar los reales.

```yaml
ji:
  nombre: Ji
maria-perez:
  nombre: María Pérez
  bio: Ejemplo de bio de una línea. Es opcional.
```

- [ ] **Step 2: Crear `_layouts/autor.html`**

Nota: `slug` viene del frontmatter de cada página de autor (las Pages de Jekyll no tienen slug automático).

```html
---
layout: default
---
{% assign autor = site.data.autores[page.slug] %}
<h1>{{ autor.nombre | default: page.slug }}</h1>
{% if autor.bio %}<p class="meta">{{ autor.bio }}</p>{% endif %}
{% assign trabajos = site.trabajos | where: "author", page.slug | sort: "date" | reverse %}
<ul class="trabajos">
{% for t in trabajos %}
  <li><a href="{{ t.url | relative_url }}">{{ t.title }}</a> — {% include fecha.html date=t.date %}</li>
{% endfor %}
</ul>
```

- [ ] **Step 3: Crear `autores/ji.md`**

```markdown
---
layout: autor
slug: ji
title: Ji
permalink: /autores/ji/
---
```

- [ ] **Step 4: Crear `autores/maria-perez.md`**

```markdown
---
layout: autor
slug: maria-perez
title: María Pérez
permalink: /autores/maria-perez/
---
```

- [ ] **Step 5: Crear `_trabajos/2026-08-02-ejemplo-reportaje.md`** (segundo trabajo, de otra autora, para probar el filtrado)

```markdown
---
title: "Reportaje de ejemplo"
author: maria-perez
date: 2026-08-02
---

Trabajo de ejemplo de una segunda autora, para verificar que cada página
de autor/a muestra solo lo suyo. Bórralo junto con el otro ejemplo.
```

- [ ] **Step 6: Compilar y verificar**

```bash
bundle exec jekyll build
grep -c "Reportaje de ejemplo" _site/autores/maria-perez/index.html   # 1 (su trabajo listado)
grep -c "Crónica de ejemplo" _site/autores/maria-perez/index.html     # 0 (el de ji NO aparece; grep sale con código 1)
grep -c "Ejemplo de bio" _site/autores/maria-perez/index.html         # 1 (bio presente)
TRABAJO=$(grep -rl "Reportaje de ejemplo" _site/trabajos/)
grep -c 'href=".*/autores/maria-perez/"' "$TRABAJO"                   # 1 (el trabajo enlaza a su autora por nombre)
```

Expected: `1`, `0`, `1`, `1`.

- [ ] **Step 7: Commit**

```bash
git add _data/ _layouts/autor.html autores/ _trabajos/
git commit -m "feat: páginas por autor/a con datos en autores.yml"
```

---

### Task 4: Portada

**Files:**
- Modify: `index.html` (reemplazar el stub completo)

**Interfaces:**
- Consumes: `site.data.autores`, `site.trabajos`, `fecha.html`, layout `default`, clases CSS.
- Produces: portada final en `/`. Enlaza a `/acerca/` (la página se crea en Task 5; hasta entonces el enlace da 404 local — se verifica en Task 5).

- [ ] **Step 1: Reemplazar `index.html` completo**

```html
---
layout: default
---
{% for par in site.data.autores %}
{% assign slug = par[0] %}
{% assign autor = par[1] %}
{% assign trabajos = site.trabajos | where: "author", slug | sort: "date" | reverse %}
<section>
  <h2><a href="{{ '/autores/' | append: slug | append: '/' | relative_url }}">{{ autor.nombre }}</a></h2>
  {% if trabajos.size > 0 %}
  <ul class="trabajos">
  {% for t in trabajos %}
    <li><a href="{{ t.url | relative_url }}">{{ t.title }}</a> — {% include fecha.html date=t.date %}</li>
  {% endfor %}
  </ul>
  {% endif %}
</section>
{% endfor %}

<p class="meta"><a href="{{ '/acerca/' | relative_url }}">Acerca de este sitio</a></p>
```

- [ ] **Step 2: Compilar y verificar**

```bash
bundle exec jekyll build
grep -c "María Pérez" _site/index.html            # >= 1 (autora listada)
grep -c "Crónica de ejemplo" _site/index.html     # 1 (trabajo de ji en la portada)
grep -c "Reportaje de ejemplo" _site/index.html   # 1 (trabajo de maría en la portada)
grep -c "Sitio en construcción" _site/index.html  # 0 (stub eliminado; grep sale con código 1)
```

Expected: `>=1`, `1`, `1`, `0`.

- [ ] **Step 3: Commit**

```bash
git add index.html
git commit -m "feat: portada con autores y sus trabajos"
```

---

### Task 5: Página «Acerca de» y README de mantención

**Files:**
- Create: `acerca.md`
- Create: `README.md`

**Interfaces:**
- Consumes: layout `default`; el enlace `/acerca/` que la portada ya emite (Task 4).
- Produces: página `/acerca/`; README con el flujo de actualización (no se publica: está en `exclude` de `_config.yml`).

- [ ] **Step 1: Crear `acerca.md`**

El texto es un borrador razonable; ji lo edita después con el texto real.

```markdown
---
layout: default
title: Acerca de
permalink: /acerca/
---

# Acerca de este sitio

Aquí reunimos los trabajos escritos durante el Diplomado en Periodismo
Especializado en el Entorno Digital. Cada autor y autora conserva los
derechos sobre sus textos.
```

- [ ] **Step 2: Crear `README.md`**

````markdown
# Sitio del diplomado

Sitio estático en Jekyll, publicado con GitHub Pages.

## Cómo agregar un trabajo (sin terminal)

1. En github.com, entrar a la carpeta `_trabajos/`.
2. **Add file → Create new file**. Nombre: `AAAA-MM-DD-titulo-corto.md`.
3. Pegar el contenido con este encabezado:

   ```
   ---
   title: "El título del trabajo"
   author: slug-del-autor
   date: AAAA-MM-DD
   ---

   El texto del trabajo en Markdown.
   ```

4. **Commit changes** (directo a `main`). El sitio se actualiza solo en ~1 minuto.

El `author` debe ser un slug que exista en `_data/autores.yml`. Si no
existe, el sitio muestra el slug tal cual (no se rompe), pero mejor
agregar primero al autor/a.

## Cómo agregar un autor o autora

1. Editar `_data/autores.yml` y agregar:

   ```
   nombre-apellido:
     nombre: Nombre Apellido
     bio: Una línea opcional.
   ```

2. Crear `autores/nombre-apellido.md` con:

   ```
   ---
   layout: autor
   slug: nombre-apellido
   title: Nombre Apellido
   permalink: /autores/nombre-apellido/
   ---
   ```

## Desarrollo local (opcional)

```
bundle install
bundle exec jekyll serve
```

y abrir http://localhost:4000
````

- [ ] **Step 3: Compilar y verificar**

```bash
bundle exec jekyll build
grep -c "Acerca de este sitio" _site/acerca/index.html   # 1
test -f _site/README.md && echo PUBLICADO || echo EXCLUIDO
```

Expected: `1`, `EXCLUIDO` (el README no debe salir al sitio público).

- [ ] **Step 4: Commit**

```bash
git add acerca.md README.md
git commit -m "feat: página acerca de y README con flujo de actualización"
```

---

### Task 6: Publicar en GitHub Pages

**Files:**
- Modify: `_config.yml:4-5` (campos `url` y `baseurl`)

**Interfaces:**
- Consumes: todo el sitio de las tareas 1–5.
- Produces: sitio público en `https://<usuario>.github.io/<repo>/`.

- [ ] **Step 1: CHECKPOINT — confirmar con ji el nombre del repositorio y visibilidad**

Crear un repo público es una acción hacia afuera: confirmar antes el nombre
(propuesta: `diplomado-periodismo-digital`) y que esté bien que sea público
(GitHub Pages gratuito lo requiere).

- [ ] **Step 2: Configurar `url` y `baseurl`**

Con el nombre confirmado (aquí como `<repo>` y el usuario de GitHub como `<usuario>`, obtenible con `gh api user -q .login`), editar en `_config.yml`:

```yaml
url: "https://<usuario>.github.io"
baseurl: "/<repo>"
```

- [ ] **Step 3: Verificar que los enlaces respetan el baseurl**

```bash
bundle exec jekyll build
grep -c 'href="/<repo>/assets/estilo.css"' _site/index.html   # 1
```

Expected: `1` (por eso todos los enlaces usan `relative_url`).

- [ ] **Step 4: Commit y crear el repositorio**

```bash
git add _config.yml
git commit -m "feat: configurar URL de GitHub Pages"
gh repo create <repo> --public --source . --push
```

Expected: repo creado y rama `main` subida.

- [ ] **Step 5: Activar GitHub Pages (build Jekyll desde `main`)**

```bash
gh api -X POST "repos/{owner}/<repo>/pages" -f "source[branch]=main" -f "source[path]=/"
```

Expected: respuesta 201. (Si devuelve 409, Pages ya estaba activo — seguir.)

- [ ] **Step 6: Verificar el sitio publicado**

Esperar ~2 minutos al primer build y comprobar:

```bash
curl -sI "https://<usuario>.github.io/<repo>/" | head -1        # HTTP/2 200
curl -s "https://<usuario>.github.io/<repo>/" | grep -c "Diplomado en Periodismo"   # >= 2
curl -sI "https://<usuario>.github.io/<repo>/assets/estilo.css" | head -1           # 200 (CSS carga)
```

Expected: `200`, `>=2`, `200`. Revisar también a ojo en el navegador: portada, una página de autor, un trabajo.

- [ ] **Step 7: Commit final de cualquier ajuste y push**

```bash
git push
```
