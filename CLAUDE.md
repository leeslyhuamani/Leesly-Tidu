# Seguimiento

Herramienta de seguimiento de tareas por persona. Cada quien del equipo entra con su nombre y ve sus propios pasos; el responsable ve un tablero con el avance de todos y aprueba los pasos.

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

## Pendiente, porque guarda datos de otras personas

Como esta herramienta guarda nombres y avances de personas del equipo (no solo de quien la construyó), estas dos piezas del arnés no son opcionales y quedan por armar:

- Ambiente de prueba (una copia donde probar cambios grandes antes de tocar la versión real).
- Revisión de seguridad enfocada en el acceso abierto de las reglas de RLS.
