# Arqueo Poker

App para el arqueo de caja de los torneos de poker: entradas, fichas (bounty), entregas anticipadas, conteo de caja, cierre de fichas, cierre poker e historial de cierres.

Es un solo archivo (`index.html`). No necesita servidor ni instalación.

## Cómo publicarla en GitHub Pages

1. Creá un repositorio nuevo en GitHub (por ejemplo `arqueo-poker`).
2. Subí **todos** los archivos de la carpeta: `index.html`, `manifest.webmanifest`, `sw.js`, `README.md` y los íconos (`icon.svg`, `icon-180.png`, `icon-192.png`, `icon-512.png`, `icon-maskable-512.png`) (botón **Add file → Upload files**).
3. Entrá a **Settings → Pages**. En **Source** elegí **Deploy from a branch**, rama `main`, carpeta `/ (root)` y tocá **Save**.
4. En uno o dos minutos la app queda en `https://TU-USUARIO.github.io/arqueo-poker/`.

## Instalarla como app (PWA)

- **PC (Chrome o Edge):** aparece el ícono de instalar en la barra de direcciones, o el botón **Instalar app** arriba en la página.
- **Android (Chrome):** menú ⋮ → **Instalar app** / **Agregar a la pantalla principal**.
- **iPhone (Safari):** botón Compartir → **Agregar a inicio**.

Una vez instalada funciona sin internet. Cuando subas una versión nueva a GitHub, la app la toma sola la próxima vez que se abra con conexión.

## Uso rápido

- **Pantalla de inicio:** si no hay torneo iniciado, la app muestra solo **Nuevo torneo** y el enlace **Historial** (con clave).
- **Arqueo:** valor de inscripción, anticipadas, inscripciones, recompras, cargo y fichas que quedan, y el conteo de caja (lo que hay ahora).
- **Entregas anticipadas:** armá la entrega y tocá **Registrar**. Los billetes se descuentan solos del conteo. Se puede imprimir o compartir (texto o imagen).
- **Cierre total:** cierre de fichas (se entrega aparte) y conciliación por billete, cada uno con su comprobante.
- **Cierre de poker y adelantos en ticket (80 mm):** salen horizontal en 3 columnas (datos, billetes y firmas), con letra grande. Si la ticketera no los imprime bien, usá **Ticket vertical (reserva)**.
- **Cerrar arqueo:** guarda la noche en el **Historial** y ofrece imprimir o compartir.
- **Historial:** ver o reimprimir cierres anteriores y **Descargar / Restaurar copia de seguridad**.
- **Nuevo arqueo:** empieza una noche nueva. El valor de inscripción aparece vacío (hay que escribirlo cada vez); el cargo de fichas aparece en $ 30.000.000 (se puede cambiar) y, con bounty y ese cargo, ya aparecen cargadas 20 fichas de $ 1.000.000 y 200 de $ 50.000.
- **Nuevo torneo**, **Agregar torneo** y **Corregir datos del torneo:** no piden clave. Al corregir, el jefe queda fijo (el legajo logueado que inició el torneo). Al empezar o agregar se ingresa el **legajo del jefe** a cargo y la app muestra su nombre. Solo se aceptan los legajos de la lista de jefes (Grupo 1 y Grupo 2). Los **cajeros** también se cargan por legajo (lista de la programación de cajeros).
- **Clave** para *Ajustar tamaños*, *Anular* entregas y *Borrar* cierres del historial: 1318.

## Importante

- Los datos se guardan **en el navegador** donde se usa la app. Si se borran los datos del navegador o se usa otra computadora, no aparecen. Descargá una **copia de seguridad** cada tanto desde el Historial.
- La clave evita errores, pero no es una protección real: se puede leer en el código.
- Imprimir funciona abriendo la app en el navegador (Chrome, Edge, etc.).
