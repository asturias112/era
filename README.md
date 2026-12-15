# Control ERA · SEPA

Control de aire de los equipos de respiración autónoma por binomios, para el mando de la intervención. Diseñada para móvil en vertical.

**Abrir:** https://asturias112.github.io/era/ · En Chrome de Android: menú ⋮ → *Añadir a pantalla de inicio*.

- Parque prefijado arriba: los bomberos se eligen por indicativo (J-n y n-1…n-q). La lista está en `PARQUES`, al principio del código de `index.html`.
- Presiones con rueda de 320 a 50 bar: hay que girarla o tocarla para que cuente.
- Tres tamaños de letra (botón Aa).
- Registro por binomio: indicativos, sector y presión inicial de cada bombero. Horas con un toque: entrada, llegada a zona, controles, aviso de retirada y salida.
- Consumo de cada bombero (bar/min) a partir de las presiones comunicadas y presión estimada en tiempo real. Rige el bombero con menos aire o mayor consumo.
- Límite de retirada: lo gastado en la ida + 50 bar. Sin llegada comunicada, mitad de la inicial + 50. Una nueva posición suma su gasto a la ida. **Criterio pendiente de validar por el SEPA.**
- Pide presión cada 5 min (configurable) desde la última lectura, sin tope de tiempo. Registra la presión de salida.
- Funciona sin cobertura, mantiene la pantalla encendida con binomios dentro, y el registro se comparte o descarga al cerrar.

Todo se guarda solo en el dispositivo. No hay servidor ni login.

Ficheros: `index.html` (app) · `sw.js` (instalable y sin conexión) · `manifest.webmanifest` · iconos.
