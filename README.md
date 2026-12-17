# Seguimiento Escuelas Deportivas

Aplicación web de una sola página (`index.html`) para el programa de Escuelas Deportivas: grupos, inscripciones, asistencia, actas de reunión con firma en pantalla, documentos mensuales, evaluación de profesores y reportes.

- **Publicada en:** https://fredinho07.github.io/registro-actas/
- **Datos y sesión:** Supabase (Auth + tabla `v2_registros` + tabla `perfiles` + bucket privado `actas`)
- **Administración de usuarios:** Edge Function `admin-usuarios`

## Qué sube a GitHub

Solo `index.html` (y este `README.md`). La carpeta `supabase/` es el respaldo del backend; se aplica en Supabase, no en GitHub Pages.

## Roles

| Rol | Puede |
|---|---|
| Profesor | Ver y editar solo **sus** grupos, inscritos, sesiones, actas, documentos y plan mensual |
| Supervisor | Ver todo; validar o devolver actas; acompañar sesiones; evaluación mensual; reportes; crear y eliminar usuarios |

Estas reglas las aplica la base de datos (RLS), no solo la pantalla.

## Cómo funciona la seguridad

- **Inicio de sesión:** Supabase Auth con correo y contraseña. El registro público está desactivado.
- **`perfiles`:** una fila por cuenta con `role` y `prof_id`. Las funciones `es_supervisor()` y `mi_prof_id()` leen de ahí.
- **`v2_registros`:** cada fila tiene `prof_id` (su dueño), calculado por un trigger a partir de los datos. Un profesor solo lee y escribe filas cuyo `prof_id` es el suyo; la colección `config` es de lectura para todos; `profesores` y `evaluaciones` solo las escribe el supervisor.
- **Trigger de campos de revisión:** un profesor no puede marcar un acta como validada/devuelta ni registrar el acompañamiento de una sesión, y un acta validada no se puede modificar.
- **Bucket `actas`:** privado. Los archivos van en `docs/<prof_id>/<mes>/…` y se abren con enlaces temporales (5 minutos). Cada profesor solo accede a su carpeta.
- **Crear / eliminar usuarios:** solo por la función `admin-usuarios`, que verifica que quien llama es supervisor.
- La página ya no guarda datos en el navegador y cierra la sesión borrando lo cargado.

## Instalación

1. `supabase/migracion-auth.sql` → pegar y ejecutar en **SQL Editor** (una sola vez).
2. **Authentication → Sign In / Providers → Email:** desactivar *Allow new users to sign up*.
3. **Authentication → Users → Add user:** crear el primer supervisor (correo y contraseña, marcar *Auto Confirm User*).
4. Vincular esa cuenta como supervisor (cambia el correo):
   ```sql
   insert into public.perfiles (id, usuario, correo, nombre, role)
   select id, 'admin', email, 'Supervisor del programa', 'supervisor'
   from auth.users where email = 'TU_CORREO';
   ```
5. Publicar la función `admin-usuarios` con **verificación JWT desactivada** (la función valida la sesión por su cuenta):
   - Panel: Edge Functions → Deploy a new function → Via Editor, o
   - CLI: `supabase functions deploy admin-usuarios --no-verify-jwt`
6. Subir `index.html` a GitHub.

## Pendiente

- Correo automático con las credenciales al crear un usuario (en pausa). Se puede añadir dentro de `admin-usuarios` con Resend.
- Recuperar contraseña olvidada: hoy el supervisor elimina y vuelve a crear la cuenta. Se puede añadir `resetPasswordForEmail`.
