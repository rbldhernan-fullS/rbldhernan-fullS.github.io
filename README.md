# Portafolio de Hernán Robledo

Sitio estático en español para presentar mi perfil, proyectos y formación. Para verlo en tu equipo, abre `index.html` en un navegador. GitHub Pages puede servir estos mismos archivos directamente desde la raíz del repositorio.

## Cómo recorrer el código

1. Empieza por `index.html`. Cada sección tiene un identificador que permite enlazarla desde la navegación.
2. Abre `assets/styles/base.css` para ver la paleta morada, la tipografía, los botones y las reglas compartidas.
3. Sigue con `assets/styles/sections.css` para ver cómo se distribuyen la portada, el catálogo y la formación. Las consultas de medios del final ajustan la distribución en pantallas pequeñas.
4. En `assets/images/` encontrarás la marca personal y el retrato en `profile/` y las capturas en `projects/`.

## Cómo editar un proyecto

Busca su nombre dentro de la sección `id="proyectos"` en `index.html`. El proyecto destacado usa la clase `featured`. Para añadir otro al catálogo, copia un bloque `<article class="project">` y actualiza su categoría, enlace, nombre y descripción. Las fichas con captura usan una figura con un enlace a la imagen completa. El favicon multirresolución está en `favicon.ico`.

## Imágenes y estado de los proyectos

| Proyecto | Material presentado |
| --- | --- |
| PSYCHO | Identidad gráfica del proyecto de IA. |
| ZendaProject | Portada pública de la aplicación, capturada en la ruta `/` sin iniciar sesión. |
| ZendaFullReact | Página de inicio de la [aplicación React trasladada](https://github.com/rbldhernan-fullS/ZendaFullReact). |
| SistemaInventarioCRUD y WebResponsive | Capturas originales del portafolio, visibles desde las fichas. |
| TiendaBasicaBootstrap | Formulario «Nuevo Producto» de la compilación local del frontend. Se abrió el formulario sin registrar datos. |
| ReactnativeTeatro | [Captura de la cartelera de la primera semana](https://github.com/rbldhernan-fullS/ReactnativeTeatro/blob/main/docs/Week-01/Captura_Week_01.png). |
| ExtractMail, AINGYTOP y ManiaticAll | Próximos a desarrollo. Cuando exista una interfaz se podrá añadir su captura en la ficha. |
