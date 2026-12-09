# Decisiones, verificación y publicación

## Por qué un sitio estático

| Decisión implementada | Alternativa considerada | Cuándo cambiarla |
| --- | --- | --- |
| El contenido editorial vive en HTML. Los cinco hitos usan `details` y `summary`. | Una SPA o un componente para cada hito agregaría instalación y lógica para una interacción que el navegador ya ofrece. | Un generador de sitio estático puede ayudar si hay que mantener muchas ediciones o repetir plantillas. |
| El filtro es JavaScript del navegador, sin librerías. | React o Vue serían útiles para más pantallas y estado compartido, pero aquí basta con controlar la visibilidad y el estado de cuatro botones. | Considerar una capa de componentes si aumentan las interacciones y hay repetición real. |
| El CSS adapta la composición y `picture` elige una portada más liviana en pantallas de hasta 640 px. Los retratos usan WebP y las ilustraciones usan SVG/WebP. | Una sola imagen grande simplificaría los archivos, pero descargaría más en el celular. | Probar nuevos tamaños con el tráfico y las imágenes efectivas, sin retirar créditos. |
| GitHub Pages sirve la raíz de `main`. Un archivo de entrada dirige a la revista mediante una ruta relativa y deja un enlace alternativo. | Cloudflare Pages o un servidor serían posibles, pero hoy no se necesitan despliegues adicionales ni ingresos de contenido remoto. | Si se abre la edición a colaboradores no técnicos, evaluar un CMS con revisión editorial. |

Estos puntos explican el diseño actual; no implican que se hayan implementado las alternativas. No hay API propia, base de datos, cuentas, paquete de instalación ni claves.

## Cambiar una ficha sin romper los filtros

1. En [la revista](../avances-github-pages/index.html), identifica la sección y copia la estructura de un perfil existente. Da al nuevo `article` un ID único y usa `data-area="ciencia"`, `"musica"` o `"literatura"`.
2. Vincula una fuente que permita comprobar el logro. Para una foto, conserva autor, enlace al archivo original, licencia, texto alternativo y, cuando corresponda, indicación de la adaptación. No asumas que una foto es reutilizable por el solo hecho de aparecer en Internet.
3. Conserva el contenido en el HTML, no dentro del filtro. Si JavaScript no carga, todos los perfiles se siguen leyendo y el control queda oculto.
4. Si agregas un hito o perfil, revisa los recuentos en títulos, entradillas y README; la etiqueta de resultados del filtro se calcula automáticamente.

## Comprobación antes de publicar

Desde la raíz, ejecuta `python3 -m http.server 8000` (en Windows también funciona `py -m http.server 8000`) y abre <http://localhost:8000/>. Esa entrada debe llevar a `/avances-github-pages/`.

- **Portada:** abre escritorio y móvil. Confirma que los elementos no se cortan y que cada enlace de navegación llega a la sección esperada.
- **Hitos:** navega a un título con Tab y pulsa Enter para expandirlo y contraerlo. Comprueba que su enlace de fuente abre el documento previsto.
- **Perfiles:** prueba Ciencia, Música, Literatura y Todas. Confirma que se actualizan los resultados y el botón seleccionado; en la edición actual hay dos perfiles por disciplina.
- **Sin JavaScript:** comprueba que los seis perfiles y los hitos siguen disponibles.
- **Actualidad:** sigue los enlaces y verifica título, entidad, fecha y alcance de cada informe. Si un enlace deja de abrir, actualiza la referencia con otra que respalde el mismo dato.
- **Después del merge:** espera el despliegue de GitHub Pages, abre la [edición pública](https://yarbravo5.github.io/avances-con-memoria/) y repite el flujo principal. Un merge no demuestra por sí solo que el sitio se publicó.

No hay una suite automatizada en este repositorio. Las comprobaciones de arriba son reproducibles; un ensayo en un navegador no equivale a cobertura de dispositivos y navegadores distintos.

## Historial y futuros cambios

Consulta los [commits reales de la rama principal](https://github.com/yarbravo5/avances-con-memoria/commits/main/). Los hitos editoriales previos a la migración, documentados en el README, no son commits de este repositorio.

Para nuevos cambios: rama corta, diff pequeño, `git diff --check`, comprobación del contenido y pull request antes de integrar. Usar `tipo(ámbito): resumen` desde ahora, por ejemplo `feat(editorial): añade un perfil con sus fuentes`, `fix(filtros): corrige el recuento de perfiles visibles` o `docs(publicacion): aclara la comprobación de GitHub Pages`. No modificar commits anteriores para imponer esa convención.

Git contiene código y piezas autorizadas para publicación. No incluir borradores con datos personales, material con derechos no comprobados ni credenciales.
