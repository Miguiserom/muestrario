# Muestrario — paletas locales desde imágenes

## Qué es

Una utilidad web autocontenida que estima colores dominantes de una imagen en el navegador. Ofrece copia de variables CSS y descarga JSON.

## Por qué resulta útil

Al preparar una interfaz o una pieza gráfica, suele hacer falta reutilizar los colores de una referencia visual. Muestrario extrae una paleta sin enviar la imagen a un servicio externo.

## Investigación y elección

Se consideraron cuatro opciones: extractor de paletas desde imágenes, generador de favicon SVG, previsualizador de recortes para redes y conversor de fotos a arte de puntos. La búsqueda de inspiración consultó [ideas de creative coding de Lovable](https://lovable.dev/guides/creative-coding-examples-project-ideas) y el [tema creative-coding en GitHub](https://github.com/topics/creative-coding). Se eligió el extractor por su tarea concreta y su alcance pequeño. El generador de favicon y el previsualizador de recortes parecían utilidades más genéricas; el conversor de puntos necesitaba más controles para ofrecer resultados consistentes.

## Decisiones de diseño

- Un solo archivo HTML, sin dependencias ni servidor.
- Canvas reduce la imagen a una muestra pequeña. Los píxeles se agrupan en cubetas RGB de 4 bits por canal y se ordenan por frecuencia.
- Se dejan elegir de 4 a 8 colores; si existen menos tonos distintos, el resultado devuelve menos.
- Cada muestra muestra su porcentaje aproximado y el contraste sugerido entre texto blanco o negro.
- El procesamiento es local. La salida se copia como variables CSS o se descarga como JSON.

## Prototipo y problemas encontrados

El boceto comprobó selección de archivo, extracción de muestras y copia de variables. La prueba sintética tenía tres colores planos. La primera aserción automática esperaba cinco resultados por haber seleccionado cinco, así que falló al comparar contra la cardinalidad de los colores de entrada. Se corrigió la prueba para exigir los tres tonos reales; no era un defecto del producto.

## Auditoría

- [x] Abre desde `file://` en Chromium sin servidor.
- [x] Imagen de prueba de 120 × 80 px con rojo, verde y azul produjo `#FF0000`, `#00B400` y `#0000FF`.
- [x] Cambiar el selector actualiza la cantidad solicitada; la app no inventa tonos para llenar la cuota.
- [x] Copia del bloque CSS verificada leyendo el portapapeles del navegador.
- [x] Descarga verificada como `muestrario-paleta.json`.
- [x] A 320 px de ancho no aparece desbordamiento horizontal.
- [x] Cero excepciones JavaScript de página en la prueba.
- [x] Rechaza archivos cuyo tipo MIME no es imagen y actualiza correctamente una imagen válida.

## Estado

**COMPLETADO.** Aplicación, guía y memoria local listas en `muestrario/`. No se publicó en GitHub ni se creó o actualizó Notion. Para la próxima ejecución, leer `ESTADO.md`; no hay proyecto activo y corresponde comenzar la Fase 1.
