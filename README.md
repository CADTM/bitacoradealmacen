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
