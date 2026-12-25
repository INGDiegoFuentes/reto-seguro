# Reto Seguro
Aplicación estática reutilizable para actividades de aprendizaje radial, con almacenamiento local y exportación de resultados.

## Publicación en GitHub Pages
1. Crear un repositorio independiente público (por ejemplo, reto-seguro).
2. Subir únicamente index.html y este README a la rama main, raíz.
3. En Settings → Pages, seleccionar Deploy from a branch → main → / (root) → Save.
4. Abrir la URL que GitHub muestre cuando finalice el despliegue.
5. El banco fijo está en `preguntas.json` (formato `reto-seguro-bank-v1`). La página lo carga al abrir, en cualquier dispositivo, y suma sus preguntas a la jornada activa sin duplicar las que ya existan (por ID o por texto). Las preguntas agregadas en el navegador siguen siendo locales.
6. Para ampliar el banco fijo: en la app, Banco de preguntas → Exportar banco, y reemplazar `preguntas.json` en el repositorio con ese archivo (o agregar preguntas a mano con `id`, `question`, `answer` y, si aplica, `category`, `source`, `options`, `reserve`).
7. `preguntas.json` es público: cualquiera con el enlace puede ver preguntas y respuestas. No incluir datos de participantes ni respaldos.

## Uso inmediato
La edición HTML privada con banco integrado se puede descargar y abrir localmente en Chrome/Edge. No necesita servidor ni conexión. Usar un único equipo y perfil de navegador, guardar respaldo JSON periódico y exportar resultados CSV al finalizar. No usar navegación privada, ni borrar datos del sitio. Un enlace publicado y un archivo descargado son orígenes distintos: transferir el respaldo para mover el historial.

## Modalidades
- Ronda principal y preguntas de reserva de desempate; se controla el uso por jornada y por ID.
- La clasificación por aciertos es predeterminada, o se puede elegir por puntos antes de iniciar desempates.
- Una respuesta por participante y pregunta; permite corregir y registrar distintas personas.
- Omitida no cuenta; pregunta realizada sin respuesta sí cuenta.
- Desempates restringidos al grupo que comparte posición; no mezclan puntos con la ronda principal.
- Preguntas abiertas por defecto y opciones de selección única opcionales.
- Datos locales, sin servidor ni sincronización entre dispositivos; los respaldos contienen datos de participantes, mantenerlos privados.
- No usar durante conducción/manipulación de equipos, ni interferir con comunicaciones operativas o de emergencia.

## Pruebas
Lógica de puntuación, omisión, deduplicación, persistencia, selección de reserva y exportación CSV validada con un entorno JS simulado. Prueba de navegador real pendiente.
