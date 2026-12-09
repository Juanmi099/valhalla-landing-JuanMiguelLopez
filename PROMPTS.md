# Uso de IA

**Herramienta:** Claude (asistente de IA).

**Uso general:** usé la IA como asistente durante la prueba para resolver dudas puntuales de Git, HTML y CSS, revisar mi código y generar fragmentos de HTML y CSS por secciones, que después revisé, ajusté y puedo explicar.

## Prompt 1 · Historial de commits
- **Objetivo:** entender cómo cumplir el punto 1 de la prueba (ramas, commits convencionales y Pull Requests).
- **Prompt exacto:** "como puedo hacer el historial de commits desde el primer punto"
- **Técnica aplicada:** contexto (la IA ya conocía el enunciado de la prueba).
- **Respuesta de la IA:** me explicó cómo trabajar con una rama por sección, los tipos de commit convencional (`feat`, `fix`, `style`, `docs`, `chore`) y cómo hacer los Pull Requests.
- **Qué conservé o cambié y por qué:** conservé la estrategia de ramas, pero escribí las descripciones de los commits en español; el tipo quedó en inglés porque es parte del estándar.

## Prompt 2 · Commits con otra cuenta
- **Objetivo:** corregir que mis commits aparecían con el usuario de otra persona.
- **Prompt exacto:** "resulta que se subio con la cuenta global de otra persona y quedo como contribuidor en mi perfil, como hago para que esto no pase?"
- **Técnica aplicada:** contexto del problema y pregunta concreta.
- **Respuesta de la IA:** me explicó que Git usaba el nombre y el correo configurados en el computador, y cómo poner los míos solo para este repositorio con `git config`, sin `--global`.
- **Qué conservé o cambié y por qué:** lo apliqué tal cual, porque el computador no es mío y no quería cambiarle la configuración global.

## Prompt 3 · Textura de fondo
- **Objetivo:** poder conseguir el contorno de los botones o llamados a la accion.
- **Prompt exacto:** "Necesito saber como curvear los botones"
- **Técnica aplicada:** contexto de el problema y respuesta concreta con ayuda de codigo.
- **Respuesta de la IA:** Me dio el codigo eacto para el lenguaje que estamos trabajando.
- **Qué conservé o cambié y por qué:** lo aplique tal cual me lo dio la ia.

## Prompt 4 · Revisión del HTML
- **Objetivo:** revisar si faltaba algo en mi `index.html`.
- **Prompt exacto:** "que hace falta en mi codigo?" (con mi `index.html` adjunto)
- **Técnica aplicada:** contexto y ejemplo.
- **Respuesta de la IA:** encontro que me hacian falta cerrar diferentes div y secciones
- **Qué conservé o cambié y por qué:** corregi todo lo que me faltaba o mas bien lo añadi para que el codigo corriera cpmo tiene que ser

## Reflexión
La IA me dijo al principio que podía usar el JavaScript de Bootstrap para el menú hamburguesa. Cuando leí las reglas del PDF, decían que el JS de Bootstrap no estaba permitido. Entonces no lo utilice