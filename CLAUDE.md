# Seguimiento

Herramienta de seguimiento de tareas por persona. Cada quien del equipo entra con su nombre y ve sus propios pasos; el responsable ve un tablero con el avance de todos y aprueba los pasos.

Este proyecto es un modelo de aprendizaje (Laboratorio Code), no la app final que va a usar el equipo real. Las decisiones de seguridad de abajo se tomaron pensando en eso: son válidas para un modelo, no para una versión con datos reales de personas a largo plazo.

## Decisiones fijas

- Todo el proyecto es un único archivo estático: `index.html` (HTML, CSS y JavaScript, sin build ni frameworks).
- Base de datos: Supabase, plan gratuito. Proyecto: `ncmnuocwcvhbtloamikl`.
- Publicación: pensada para un hosting gratuito conectado a este repositorio (Vercel o Netlify), sin costo.
- Login: simple, como el prototipo original. Cada persona del equipo elige nombre y contraseña la primera vez que entra; el responsable define un código de administración la primera vez que alguien entra por esa vía. No hay verificación de identidad real hecha por Supabase (sin Supabase Auth), fue una decisión consciente para mantenerlo simple y gratis.
- Reglas de acceso (RLS): están activas en las cuatro tablas pero configuradas como abiertas (`using (true)`), porque sin login real de Supabase no hay forma de que la base distinga con certeza quién pregunta. Queda documentado que esto es una limitación de seguridad aceptada, no un descuido.
- La plantilla de pasos base (`plantilla_pasos`) empieza vacía. El responsable debe agregar los pasos base desde la pestaña "Plantilla base" antes de que el equipo empiece a usar la herramienta, o las personas nuevas entrarán sin ningún paso asignado.

## Tablas en Supabase

- `configuracion`: fila única (id=1) con el código de administración.
- `plantilla_pasos`: pasos base que se copian a cada persona nueva.
- `usuarios`: nombre, username y contraseña de cada persona del equipo.
- `pasos_usuario`: los pasos de cada persona y su estado (pendiente, revision, aprobado).

## Seguridad: revisado y aceptado como modelo

Una revisión de seguridad (agosto 2026) encontró que, por el login simple sin Supabase Auth, cualquiera con la llave pública del proyecto (visible en el código de la página) puede leer y modificar directamente los datos de las cuatro tablas, incluidas las contraseñas en texto plano. Se corrigieron dos fallas de XSS que encontró la misma revisión (nombre de usuario sin escapar en dos pantallas). La falla de acceso abierto se dejó tal cual a propósito: este proyecto es un modelo, no la app final, así que no se justifica agregarle más protección todavía.

Si en algún momento este proyecto deja de ser un modelo y pasa a usarse de verdad con el equipo, antes de eso hay que resolver:

- Login real (Supabase Auth) o al menos una función intermedia que verifique la contraseña antes de tocar la base de datos.
- Ambiente de prueba, porque en ese momento sí estaría guardando datos reales de otras personas.
