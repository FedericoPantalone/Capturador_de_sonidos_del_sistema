# Capturador de sonidos del sistema

Aplicación web sencilla para grabar el audio que reproduce el sistema o una pestaña del navegador, escucharlo y hacer ediciones básicas antes de descargarlo. No utiliza el micrófono ni guarda vídeo.

[▶ **Abrir la aplicación**](https://federicopantalone.github.io/Capturador_de_sonidos_del_sistema/)

<p align="center">
  <img src="logo.png" alt="Logo del Capturador de sonidos del sistema" width="33%">
</p>

## Qué puedes hacer

- Grabar audio del sistema o de una pestaña compatible.
- Abrir un archivo de audio existente o arrastrarlo a la aplicación.
- Escuchar el audio, ajustar el volumen y normalizarlo.
- Seleccionar un fragmento para conservarlo o eliminarlo.
- Deshacer y rehacer ediciones.
- Descargar el resultado en MP3 o WAV.

## Cómo empezar

1. Abre `index.html` desde un servidor web local o desde una publicación HTTPS de GitHub Pages. Para capturar audio, usa una versión actualizada de **Chrome** o **Microsoft Edge**.
2. Pulsa **Grabar** y elige una pantalla completa o una pestaña en el selector del navegador.
3. Activa la opción **Compartir audio del sistema** o **Compartir audio de la pestaña** antes de confirmar. Si no compartes audio, la grabación no podrá capturarlo.
4. Cuando termines, pulsa **Detener**. También puedes pulsar **Cargar audio** o arrastrar un archivo a la ventana.
5. Edita el audio y pulsa **Exportar MP3** o **WAV** para descargarlo.

> La captura de pantalla/audio requiere un contexto seguro. Usa HTTPS (por ejemplo, GitHub Pages) o un servidor local; abrir el archivo directamente puede impedir que el navegador muestre el selector de captura.

## Edición

Arrastra sobre la forma de onda para seleccionar un fragmento. Puedes ajustar la selección arrastrando sus bordes o escribir los tiempos de inicio y fin. **Recortar** conserva solo el fragmento seleccionado; **Eliminar selección** lo quita. También puedes usar estos atajos:

- **Espacio**: reproducir o pausar.
- **Supr**: eliminar la selección.
- **Ctrl+Z**: deshacer.
- **Ctrl+Y**: rehacer.

## Privacidad y requisitos

- La captura y la edición se realizan en tu navegador; esta aplicación no envía tus grabaciones a un servidor.
- El navegador te pide permiso para compartir la pantalla o pestaña y su audio. Selecciona únicamente contenido que tengas permiso para grabar.
- La exportación MP3 carga el codificador `lamejs` desde una CDN y requiere conexión a Internet. La exportación WAV no necesita ese codificador.

## Archivos del proyecto

- `index.html`: aplicación completa; no requiere instalación ni dependencias locales.
- `logo.png`: imagen del proyecto.
