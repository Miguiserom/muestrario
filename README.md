# Muestrario

Muestrario extrae una paleta de colores de una imagen directamente en el navegador. Permite copiar variables CSS y descargar los colores en JSON.

![Vista de Muestrario](./captura.png)

## Uso

1. Abre `index.html` en un navegador moderno.
2. Arrastra una imagen al recuadro o selecciónala desde el equipo.
3. Elige cuántos colores quieres buscar, entre 4 y 8.
4. Pulsa **Extraer colores**. Copia las variables CSS o descarga el resultado como JSON.

No requiere instalación, servidor ni conexión. Solo procesa imágenes de tipo imagen compatibles con el navegador. La cantidad devuelta puede ser menor a la elegida si la imagen contiene pocos colores distintos.

## Privacidad

La imagen se decodifica y analiza localmente mediante Canvas. Muestrario no carga librerías externas ni envía archivos a un servidor.

## Archivos

- `index.html`: aplicación completa, estilos y lógica incluidos.
- `captura.png`: vista de ejemplo.
- `PROYECTO.md`: decisiones, prototipo y auditoría.
