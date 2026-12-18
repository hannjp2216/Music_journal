# Music_Journal

Aplicación web autocontenida (un solo archivo HTML, sin dependencias de compilación) para sortear artistas de un catálogo personal, registrar álbumes escuchados en un diario y llevar un seguimiento ponderado por nivel de familiaridad y calificación por canción.

## Características

- **Ruleta con disco animado (`Ruleta`)**
  - Sorteo con selección ponderada opcional (`Dar más peso a los que conozco menos`), calculada a partir del nivel de escucha (`LW`) y del número de álbumes ya registrados para el artista.
  - Filtrado por **Género del mes** y **Subgénero** (con persistencia en `settings/main` o `localStorage`).
  - Controles rápidos para marcar familiaridad (`Nunca lo he escuchado`, `Unas canciones`, `Un álbum`, `Lo conozco bien`) o retirar/reincorporar artistas al sorteo.
  - Respeta `prefers-reduced-motion`.
- **Diario de escucha (`Diario`)**
  - Registro de álbum, año, fecha, canción favorita, notas (*qué aprendí o me sorprendió*) y cadena de descubrimiento (*me llevó a escuchar a…*).
  - Métricas en vivo: total de álbumes, artistas distintos y entradas del mes actual.
  - Búsqueda por texto, filtro por género/subgénero activo, borrado con confirmación en dos pasos y exportación a **CSV con BOM UTF-8** y mitigación de inyección de fórmulas (`csvCell`).
- **Catálogo de artistas (`Artistas`)**
  - Catálogo embebido en `DATA` (más de 400 registros en esta versión) con soporte para agregar artistas personalizados en tiempo real (`+ Agregar nuevo artista al sorteo`).
  - Búsqueda, edición de nivel de escucha y retiro del sorteo.
- **Guardado híbrido y temas**
  - Intenta conectarse a `window.claude?.use?.('db')` para sincronización en cuenta; si no está disponible, usa `localStorage` (`ruleta-musical-v1`) o memoria como respaldo.
  - Soporte para modo claro/oscuro automático (`prefers-color-scheme`) y forzado vía `[data-theme="dark"]` / `:root:not([data-theme="light"])`.

## Calificación ponderada de álbumes

Cuando se capturan conteos de canciones en el formulario de escucha, el puntaje final se calcula como promedio ponderado sobre las canciones calificadas:

$$\text{Calificación} = \frac{10\,n_{10} + 8\,n_{8} + 7\,n_{7} + 5\,n_{5}}{n_{10} + n_{8} + n_{7} + n_{5}}$$

- `10`: Me gustaron mucho
- `8`: Más o menos
- `7`: Interesantes / parcial
- `5`: No me gustaron

La cabecera de calificación avisa si el total calificado coincide con el total de canciones del álbum, si es parcial o si excede el total.

