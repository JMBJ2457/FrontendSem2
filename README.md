# Actividad: Tarjetas de Perfil (HTML + CSS)

Este proyecto implementa una página web sencilla con **tres tarjetas de perfil** que cumplen los requisitos solicitados:

- **Imagen de perfil** por tarjeta.
- **Nombre completo**.
- **Breve descripción/experiencia**.
- **Botón interactivo** (sin funcionalidad requerida).
- **Diseño centrado**, distribución con **Flexbox** y **estilos responsivos**.

## Vista previa local

1. Requisitos: navegador web. Opcional: Python 3 para un servidor local.
2. Ejecuta un servidor (opcional):

   ```bash
   python3 -m http.server 8080
   ```

3. Abre en el navegador: `http://localhost:8080`.

## Estructura del proyecto

```text
FrontendSem2/
├─ index.html               # Estructura de la página y tarjetas
└─ src/
   ├─ img/                  # Imágenes de perfil (1.jpeg, 2.jpeg, 3.jpeg)
   └─ styles/
      └─ styles.css         # Estilos, Flexbox y media queries
```

## Publicación

### GitHub Pages

1. Crear repositorio y subir código a la rama `main`.
2. En GitHub: Settings → Pages → "Deploy from a branch".
3. Branch: `main` y carpeta `/root` (la raíz del repo). Guardar.
4. El sitio quedará disponible en: `https://<tu-usuario>.github.io/<tu-repo>/`.

### GitLab Pages (alternativa)

1. Subir el repo a GitLab en la rama `main`.
2. Agregar un `.gitlab-ci.yml` con este contenido:

   ```yaml
   pages:
     stage: deploy
     script:
       - mkdir .public
       - cp -r * .public
       - mv .public public
     artifacts:
       paths:
         - public
     only:
       - main
   ```

3. Activar GitLab Pages en Settings → Pages.

## Personalización

- Cambia nombres y descripciones en `index.html` (`.name` y `.bio`).

- Reemplaza imágenes en `src/img/` y actualiza `src` si es necesario.

- Ajusta colores en `src/styles/styles.css` (variables `:root`, por ejemplo `--primary`).

## Accesibilidad y buenas prácticas

- Estructura semántica con `main`, `section` y `article`.

- Texto alternativo en imágenes.

- Estados de foco en botones.

## Autoría

- Página creada para la actividad académica de tarjetas de perfil.
- Perfiles de ejemplo: actualiza con tus datos y los de tus compañeros.
