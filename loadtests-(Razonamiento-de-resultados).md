
<img width="1055" alt="Response Time Graph" src="https://github.com/user-attachments/assets/170aeebc-3f25-4a61-a2bd-4cdca1d82371">

El resultado esperado se alcanza (El tiempo promedio de respuesta no debe superar los 2 segundos para manejar 50 usuarios concurrentes cargando una imagen DICOM en un plazo de 20 segundos). Esto sugiere que el servidor está bien optimizado para la cantidad de usuarios y el tipo de carga simulada en la prueba

Respecto a situaciones específicas del gráfico:
- El pico inicial podría deberse al calentamiento del servidor o a la carga inicial del sistema
- El pico al final puede estar relacionado con el cierre de la prueba o con un incremento temporal en las solicitudes.

En cuanto al rendimiento general, a lo largo del tiempo, los tiempos de respuesta son muy consistentes y bajos, lo que indica que no hay signos de sobrecarga o latencia significativa.

Plan de pruebas (2 adicionales):

Visualización de Imágenes DICOM

- Endpoint: /viewer
- Método: GET
- Simula usuarios solicitando ver imágenes previamente cargadas.
- Criterio: Tiempo promedio de respuesta < 1 segundo.

Logeo de múltiples usuarios

- Endpoint: /login
- Método: POST
- Simula el logeo simultáneo de múltiples usuarios.
- Criterio: Tiempo promedio de respuesta < 1 segundo.