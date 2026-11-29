# Control ERA · SEPA

Control de aire de los equipos de respiración autónoma por binomios, para el mando de la intervención. Diseñada para móvil en vertical.

**Abrir:** https://asturias112.github.io/era/ · En Chrome de Android: menú ⋮ → *Añadir a pantalla de inicio*.

- Registro por binomio: nombres, sector y presión inicial de cada bombero. Horas con un toque: entrada, llegada a zona, controles, aviso de retirada y salida.
- Consumo de cada bombero (bar/min) a partir de las presiones comunicadas y presión estimada en tiempo real. Rige el bombero con menos aire o mayor consumo.
- Aviso de retirada cuando la presión estimada baja de lo gastado en llegar a la zona + reserva (50 bar por defecto). **Criterio pendiente de validar por el SEPA.**
- Controles programados a los 10 y 20 min (configurables); un contacto reciente anula el control.
- Funciona sin cobertura, mantiene la pantalla encendida con binomios dentro, y el registro se comparte o descarga al cerrar.

Todo se guarda solo en el dispositivo. No hay servidor ni login.

Ficheros: `index.html` (app) · `sw.js` (instalable y sin conexión) · `manifest.webmanifest` · iconos.
