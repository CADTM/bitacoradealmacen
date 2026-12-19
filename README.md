# Bitácora de almacén MX3

Control del almacén MX3 (Fisher & Paykel): montacargas, cargadores, arneses, escáneres, radios, insumos y reportes imprimibles.

| App | Carpeta | Para qué sirve |
|---|---|---|
| Servidor | `servidor/` | Control completo, insumos, escáneres, reportes. Importa los datos de los clientes. |
| Cliente | `cliente/` | Solo checklist de montacargas, cargadores y arneses. Exporta JSON y CSV. |

Cada carpeta es una app instalable (PWA) e independiente, con su propio manifiesto, íconos y service worker.
Los datos se guardan en cada dispositivo; este repositorio no contiene datos del almacén.

Publicación: GitHub Pages desde `main`, carpeta raíz.

@cybercadtm

## Tiempo real (Firebase)

El servidor y los clientes se pueden mantener sincronizados al instante con una Realtime Database de Firebase (plan gratuito):

- Los clientes envían cada checklist, revisión de cargador e inspección de arnés en cuanto se guardan (si no hay señal quedan pendientes y se envían solos al volver).
- El servidor los recibe en vivo y publica el catálogo (montacargas, cargadores, arneses y horómetros) para que los clientes lo reciban al instante.
- Se configura una sola vez con el botón "Tiempo real" del encabezado (dirección de la base y clave del almacén), o dejando ambos valores en `LIVE_DEF` dentro de `index.html`.
- Reglas de la base de datos: `{"rules":{".read":false,".write":false,"mx3":{"$clave":{".read":true,".write":true}}}}`. La clave del almacén funciona como contraseña.

Los archivos JSON y CSV siguen funcionando como respaldo.
