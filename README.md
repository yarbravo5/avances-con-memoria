# Avances con memoria

Sitio web editorial sobre avances que cambiaron la vida cotidiana y los aportes de las mujeres a la ciencia, la música y la literatura. Cada perfil enlaza a una fuente para verificar el logro y seguir investigando.

**[Ver sitio en vivo](https://yarbravo5.github.io/avances-con-memoria/)** · Español · GitHub Pages

![Cartel editorial violeta con una científica, una guitarrista y una escritora ilustradas](avances-github-pages/cartel-violeta-760.webp)

## Qué incluye

- **Línea de tiempo:** cinco hitos desplegables, desde la escritura hasta la web abierta, con una explicación de por qué importan.
- **Las mujeres que ampliaron lo posible:** seis perfiles con filtros por disciplina, retratos acreditados y fuentes. Incluye a Christina Koch, Katalin Karikó, Karol G, Totó la Momposina, Han Kang y Cristina Rivera Garza.
- **Actualidad:** tres lecturas sobre seguridad, educación y conflicto, con enlaces a los informes originales.
- **Diseño:** estética rock editorial en violeta y verde, adaptable a celular y escritorio. La portada es una ilustración; los retratos de los perfiles son fotografías acreditadas.

## Stack y estructura

HTML, CSS y JavaScript sin frameworks. No requiere backend, base de datos, claves ni instalación de dependencias.

| Archivo | Para qué sirve |
| --- | --- |
| [index.html](index.html) | Entrada del enlace público; dirige a la página editorial. |
| [avances-github-pages/index.html](avances-github-pages/index.html) | Contenido, estructura y enlaces a fuentes. |
| [avances-github-pages/style.css](avances-github-pages/style.css) | Estilos, diseño adaptable e identidad editorial. |
| [avances-github-pages/site.js](avances-github-pages/site.js) | Filtros de los perfiles y estados de selección. |
| [avances-github-pages/](avances-github-pages/) | También reúne las ilustraciones y fotografías en SVG y WebP. |

## Ejecutar en local

Con Git y Python 3 instalados:

```bash
git clone https://github.com/yarbravo5/avances-con-memoria.git
cd avances-con-memoria
python3 -m http.server 8000
```

Abre <http://localhost:8000/>. En Windows también puedes usar `py -m http.server 8000`. GitHub Pages publica desde la raíz de la rama principal, sin compilación. La [guía técnica](docs/ARQUITECTURA.md) explica las decisiones y alternativas, cómo agregar contenido, qué comprobar antes de publicar y cómo mantener el historial.

## Evolución del proyecto

| Etapa | Qué cambió |
| --- | --- |
| Primera versión | Línea de tiempo, perfiles por disciplina y sección de actualidad con fuentes. |
| Identidad editorial | Paleta violeta y verde e ilustraciones temáticas. |
| Edición rock | Portada tipo cartel, texturas de papel y una composición inspirada en pósteres musicales. |
| Retratos y verificación | Portada violeta, seis retratos reales acreditados y enlaces directos para comprobar cada logro. |
| GitHub Pages | Migración de la versión terminada y una entrada en la raíz para compartir un enlace corto. |

Las primeras etapas se versionaron antes de migrar. El [historial público](https://github.com/yarbravo5/avances-con-memoria/commits/main/) empieza con la carga a GitHub: la tabla documenta el trabajo anterior, no lo presenta como commits de este repositorio.

## Cómo trabajar los próximos cambios

1. Crea una rama por mejora, por ejemplo **feat/nuevo-perfil** o **fix/filtro-musica**.
2. Haz commits pequeños y descriptivos. Separa contenido, diseño y lógica cuando sean cambios independientes.
3. Antes de integrar el pull request, prueba los filtros, revisa los enlaces y créditos y comprueba el diseño en celular y escritorio.
4. Integra en la rama principal, verifica la página pública y actualiza esta documentación si cambia la estructura o el uso.

## Fuentes y créditos

Los enlaces de verificación, autores y licencias de las fotografías están junto a cada perfil. Los derechos de cada imagen se rigen por sus créditos y su licencia original.
