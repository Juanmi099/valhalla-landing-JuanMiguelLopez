# Valhalla Landing Page

Prueba Técnica Frontend · Coder Junior

- Juan Miguel López 
- Ubuntu
- Cohorte 8

## Enlaces

- **Repositorio:** https://github.com/Juanmi099/valhalla-landing-JuanMiguelLopez
- **Sitio publicado:** https://juanmi099.github.io/valhalla-landing-JuanMiguelLopez/

## Capturas

### Móvil (375 px)
[Vista móvil](assets/img/Screenshot%20From%202026-12-09%2009-28-05.png)
[Vista móvil](/assets/img/Screenshot%20From%202026-12-09%2009-29-34.png)


### Escritorio (1440 px)
![Vista escritorio](assets/img/Screenshot%20From%202026-12-09%2009-28-41.png)
![Vista escritorio](/assets/img/Screenshot%20From%202026-12-09%2009-29-05.png)


### Validador W3C
![Validador W3C](assets/img/screenshots/w3c.png)

## Decisiones técnicas

1. **Menú sin JavaScript:** usé un checkbox escondido y un label con el ícono ☰. Cuando el checkbox se marca, el CSS muestra la lista con el selector `:checked ~`.
2. **Preguntas frecuentes con `<details>` y `<summary>`:** estas etiquetas abren y cierran solas, funcionan con el teclado y no necesitan JavaScript.
3. **Grid y Flexbox:** usé Grid para dividir las secciones en dos columnas en escritorio, y Flexbox para alinear elementos en una fila, como el menú, los servicios y las tarjetas de testimonios.

## Plus realizados

Ninguno.

## Uso de IA

Sí usé IA (Claude) como asistente durante la prueba: para generar código HTML y CSS en partes puntuales, revisar errores y resolver problemas con Git. El detalle está en [PROMPTS.md](PROMPTS.md).

## Retos encontrados

- **Commits con otra cuenta:** el primer commit se subió con el usuario configurado en el computador. Lo resolví configurando mi nombre y correo solo para este repositorio con `git config`.
- **Push rechazado:** borré una carpeta por error desde GitHub y el push no pasaba. Lo resolví revisando el historial con `git log` y dejando `main` en el commit correcto.
- **Carrusel sin JavaScript:** lo hice con `overflow-x: auto` y `scroll-snap`, y los puntos son enlaces a cada tarjeta, con ayuda de la IA.