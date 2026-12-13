# Turnos del Consultorio

Agenda web de turnos para consultorio, compartida entre varios administrativos.

## Qué hace

- Ingreso con email y contraseña (solo usuarios creados por el administrador).
- Carga de turnos por especialidad, médico y ubicación.
- Cada consultorio tiene su propia agenda, con límite de 20 turnos por día y horarios cada 30 minutos.
- Lista de turnos con opción de eliminar.
- Exportación a Excel (CSV).

## Cómo está armado

- `index.html`: toda la aplicación (una sola página, sin instalación).
- Base de datos: Supabase (tablas `turnos_consultorio` y `opciones_consultorio`).
- Seguridad: solo usuarios logueados pueden leer o escribir datos (Row Level Security).

## Configuración

1. En Supabase, ejecutar el SQL de creación de tablas (incluido en la documentación del proyecto).
2. Crear los usuarios en Authentication → Users.
3. Desactivar el registro público en Authentication → Sign In / Providers → Email.

La clave que aparece en `index.html` es la **publishable key**, que es pública por diseño. Nunca subir la **secret key** a este repositorio.

## Publicar con GitHub Pages

1. En el repositorio: Settings → Pages.
2. En "Build and deployment", elegir Source: "Deploy from a branch", branch `main`, carpeta `/ (root)`.
3. Guardar. Al cabo de un minuto la app queda en `https://<usuario>.github.io/<nombre-del-repo>/`.

Nota: GitHub Pages en cuentas gratuitas requiere que el repositorio sea público. El código es público, pero los datos de pacientes están en Supabase y solo se ven con login.
