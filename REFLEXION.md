# Preguntas de reflexión — StepCounter

## 1. Sensor dedicado vs. acelerómetro
- **Ventajas de `TYPE_STEP_COUNTER` frente a programar la detección con el acelerómetro:** El sensor dedicado (y el procesamiento de bajo nivel del hardware/sistema) está optimizado para reconocer patrones de caminata filtrando ruido, vibraciones o movimientos que no son pasos, además de consumir **mucha menos batería** porque opera con bajo consumo sin despertar constantemente a la CPU principal. Programarlo manualmente con el acelerómetro exige filtrar picos y gravedad, ajustar umbrales, evitar falsos positivos (como viajar en transporte o agitar el brazo) y procesar muestras con mayor frecuencia.
- **Qué hacer si un celular no tiene ese sensor:** Se puede implementar un respaldo (*fallback*) usando el acelerómetro (`Sensor.TYPE_ACCELEROMETER`) mediante un detector de picos de aceleración y un filtro de tiempo mínimo entre pasos, o mostrar un aviso claro indicando que el dispositivo no cuenta con hardware de podómetro.

## 2. Permiso en tiempo de ejecución (`ACTIVITY_RECOGNITION`)
- **Por qué Android lo trata como un permiso sensible:** Porque revela hábitos físicos y rutinas de movimiento de la persona (cuándo camina, se desplaza o está activa), información personal que puede inferir rutinas diarias o estado físico. Por ello, desde Android 10 (API 29) se solicita en tiempo de ejecución y no basta con declararlo en el manifiesto.
- **Cómo diseñar la pantalla para explicar por qué se pide y qué pasa si lo rechaza:** Mostrar un mensaje breve y claro explicando que el permiso se usa únicamente para contar los pasos del día y que la app no bloqueará su uso si se rechaza, aunque no podrá registrar pasos automáticamente. Si el usuario lo niega, mantener un mensaje visible en pantalla (`statusText`) explicando el motivo y ofrecer un acceso directo a los ajustes de la aplicación para habilitarlo cuando quiera.

## 3. Un contador acumulado (`StepStore`)
- **Cómo lo resuelve `StepStore`:** Guarda en `SharedPreferences` el valor inicial del día (`baseline`) y la fecha (`yyyy-MM-dd`). Al recibir `totalSinceBoot`, si cambió la fecha o no existe `baseline`, establece el nuevo punto de partida; si `totalSinceBoot < baseline` (indicando que el teléfono se reinició y el contador volvió a cero), ajusta `baseline = 0`, y devuelve `totalSinceBoot - baseline`.
- **Casos que no cubre bien:**
  - **Reinicio del teléfono a mitad del día:** Al fijar `baseline = 0` cuando `totalSinceBoot < baseline`, los pasos acumulados antes de reiniciar el celular se pierden o no se suman al total del día.
  - **App cerrada durante horas:** Si la app no está activa durante un cambio de día o un reinicio y se abre más tarde con un `totalSinceBoot` distinto al esperado, el cálculo diario puede quedar incompleto.
  - **Cambio de huso horario o fecha:** Si el usuario cambia de zona horaria o modifica la fecha del sistema, `today()` cambia y reinicia el `baseline` con el acumulado actual, alterando el conteo de ese día.
- **Qué usar para guardar un historial confiable:** Una base de datos local como **Room (SQLite)** para registrar fechas, totales diarios, último valor leído del sensor y marcas de tiempo, apoyada con `WorkManager` para consolidar registros periódicamente.

## 4. Privacidad y batería
- **Ventajas de guardar los datos solo en el dispositivo:** Mayor privacidad (los datos de actividad física no salen del celular ni quedan expuestos a terceros), funcionamiento sin conexión a internet y menor consumo de batería y datos móviles.
- **Decisiones al sincronizar con un servidor:**
  - Solicitar consentimiento explícito e informar qué datos se envían y con qué finalidad.
  - Transmitir la información cifrada mediante **HTTPS / TLS**, con autenticación segura y minimización de datos (enviar solo resúmenes diarios necesarios).
  - Sincronizar en lotes o en segundo plano bajo condiciones favorables (por ejemplo, con red disponible y sin despertar constantemente la radio) para cuidar la batería.

## 5. Mejoras y a quién ayuda
- **Funciones que agregaría:** Una **meta diaria** configurable con barra o porcentaje de progreso, un **historial semanal** visual y el cálculo aproximado de distancia recorrida.
- **A quién puede ayudar más y cómo cambiaría el diseño:** Puede ayudar especialmente a **adultos mayores** o personas en rehabilitación física que necesitan llevar un control sencillo de su caminata diaria. Para ellos cambiaría el diseño hacia **tipografías más grandes y de alto contraste**, botones amplios fáciles de presionar, mensajes claros y motivadores (sin saturar la pantalla con gráficas técnicas) y una navegación mínima.
