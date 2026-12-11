# StepCounter

Aplicación Android desarrollada en **Kotlin** que utiliza el sensor `TYPE_STEP_COUNTER` para contar los pasos realizados en el día, guardar la referencia diaria y permitir reiniciar el conteo manualmente.

## Requisitos
- Android Studio (con soporte para Kotlin y SDK 34).
- Dispositivo Android físico (API 24+, recomendado API 29+ para probar el permiso `ACTIVITY_RECOGNITION`) con sensor de contador de pasos.
- Cable USB y **Depuración USB** activada en el dispositivo.

## Cómo ejecutar el proyecto
1. Clona o descarga el repositorio en tu computadora.
2. Abre la carpeta `StepCounter` en Android Studio (`File → Open`) y espera a que Gradle termine de sincronizar.
3. Conecta tu teléfono Android con depuración USB activada y confía en la computadora si aparece el aviso.
4. Haz clic en **Run** y acepta el permiso de actividad física cuando la app lo solicite.
5. Camina con el teléfono en la mano o en el bolsillo para ver el incremento de pasos (los primeros pasos pueden tardar unos segundos en aparecer porque el sensor agrupa eventos para ahorrar batería).
