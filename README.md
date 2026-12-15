# Stream web en tiempo real con OV7670 y ESP32

Este proyecto utiliza un ESP32 y una cámara OV7670 para crear un servidor HTTP local. El ESP32 captura continuamente los fotogramas de la cámara, los convierte a imágenes JPEG y los publica como un stream MJPEG.

Las imágenes pueden visualizarse desde un navegador web o desde una página HTML local mediante el servidor que se ejecuta en el ESP32.

## Características

- Captura de vídeo con una cámara OV7670.
- Conversión de los fotogramas a formato JPEG.
- Stream MJPEG continuo disponible por HTTP.
- Servidor web local en el puerto 80.
- Conexión mediante Wi-Fi o Ethernet configurada con ESP-IDF.
- Ejemplos adicionales de rutas HTTP: `/hello`, `/echo` y `/ctrl`.

## Requisitos

- Placa ESP32 compatible con la configuración de pines del proyecto.
- Cámara OV7670.
- ESP-IDF instalado y configurado.
- Una red Wi-Fi o una conexión Ethernet disponible.
- Un navegador web en el mismo dispositivo o red que el ESP32.

El proyecto usa la configuración de pines del módulo AI-Thinker ESP32-CAM. Los pines se encuentran definidos al inicio de `main/main.c`; si se utiliza otro módulo o conexión, deben ajustarse antes de compilar.

## Configuración

1. Abre una terminal del entorno ESP-IDF.
2. En el directorio del proyecto, ejecuta:

   ```sh
   idf.py menuconfig
   ```

3. Configura la conexión Wi-Fi o Ethernet en el apartado correspondiente a los ejemplos de conexión.
4. Comprueba que el soporte de cámara OV7670 esté habilitado en la configuración del componente `esp32-camera`.
5. Guarda los cambios y compila el proyecto:

   ```sh
   idf.py build
   ```

## Flasheo

Conecta el ESP32 al ordenador y reemplaza `PORT` por el puerto serie correspondiente:

```sh
idf.py -p PORT flash
```

Después inicia el monitor serie para ver la dirección IP asignada:

```sh
idf.py -p PORT monitor
```

El servidor HTTP usa el puerto 80. Detén el monitor con `Ctrl+]`.

## Visualización del stream

Una vez que el ESP32 haya obtenido una dirección IP, abre directamente la siguiente ruta en el navegador:

```text
http://DIRECCION_IP_DEL_ESP32/cam
```

La ruta `/cam` devuelve el stream MJPEG con el tipo de contenido `multipart/x-mixed-replace`.

También puedes crear una página HTML local que muestre las imágenes:

```html
<!doctype html>
<html lang="es">
<head>
  <meta charset="utf-8">
  <title>Stream OV7670</title>
  <style>
    body {
      margin: 0;
      background: #111;
      display: grid;
      place-items: center;
      min-height: 100vh;
    }
    img {
      max-width: 100%;
      height: auto;
    }
  </style>
</head>
<body>
  <img
    src="http://DIRECCION_IP_DEL_ESP32/cam"
    alt="Stream de la cámara OV7670"
  >
</body>
</html>
```

Guarda esta página con nombre `index.html`, reemplaza `DIRECCION_IP_DEL_ESP32` por la dirección que aparezca en el monitor serie y ábrela en el navegador. El navegador y el ESP32 deben estar en la misma red.

## Rutas HTTP disponibles

| Ruta | Método | Descripción |
| --- | --- | --- |
| `/cam` | GET | Stream MJPEG de la cámara OV7670. |
| `/hello` | GET | Devuelve el mensaje de demostración `Hello World!`. |
| `/echo` | POST | Devuelve el mismo contenido enviado en la petición. |
| `/ctrl` | PUT | Activa o desactiva las rutas `/hello` y `/echo`. |

Ejemplos desde una terminal, suponiendo que la IP asignada es `192.168.43.130`:

```sh
curl http://192.168.43.130/hello
curl -X POST --data-binary "Hola desde ESP32" http://192.168.43.130/echo
curl -X PUT -d "0" http://192.168.43.130/ctrl
curl -X PUT -d "1" http://192.168.43.130/ctrl
```

## Resolución de problemas

- **No aparece la dirección IP:** revisa la configuración de Wi-Fi o Ethernet y el monitor serie.
- **El stream no carga:** verifica que el ESP32 y el navegador estén en la misma red y que no haya bloqueos de firewall.
- **La cámara no se inicia:** confirma que el modelo OV7670 esté habilitado, que la alimentación sea adecuada y que los pines coincidan con la conexión física.
- **La imagen tiene baja velocidad de actualización:** reduce el tamaño o la frecuencia de captura según las capacidades de memoria y red del módulo.
