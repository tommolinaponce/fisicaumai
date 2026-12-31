# Física UMAI

Guía teórica de Física escrita en Markdown y publicada mediante GitHub Pages.

## Contenido

- Plantilla de guía teórica: [`docs/guia-teorica.md`](docs/guia-teorica.md)
- Sitio web: [`index.md`](index.md)
- Configuración de Jekyll: [`_config.yml`](_config.yml)

## Publicar el sitio

1. Subir los cambios a la rama `main`.
2. En GitHub, abrir **Settings > Pages**.
3. En **Build and deployment**, elegir:
   - **Source:** `Deploy from a branch`
   - **Branch:** `main` y carpeta `/ (root)`
4. Guardar la configuración y esperar a que GitHub genere el sitio.

No es necesario compilar el Markdown: GitHub Pages y Jekyll procesan los archivos `.md`.

## Editar una guía

1. Crear o modificar un archivo dentro de `docs/`.
2. Mantener el encabezado YAML al inicio del documento.
3. Usar títulos, tablas, listas, ecuaciones en LaTeX y bloques de código Markdown.
4. Agregar el enlace de la nueva guía a `index.md`.

## Vista previa local

Con Ruby y Bundler instalados:

```sh
bundle init
bundle add jekyll github-pages
bundle exec jekyll serve
```

Abrir `http://localhost:4000`.
