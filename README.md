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
