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
6. **Authentication → URL Configuration:** agregar `https://fredinho07.github.io/registro-actas/` en *Redirect URLs* (sin esto los enlaces de recuperación de contraseña no funcionan).
7. **Authentication → Emails → SMTP Settings:** configurar un SMTP propio (por ejemplo Resend). Con el correo integrado de Supabase solo salen **2 correos por hora** por proyecto, no alcanza para 35 profesores.
8. Ejecutar `parche-borrado-actas.sql` en el SQL Editor (impide que un profesor borre un acta ya validada).
9. Ejecutar `pruebas-rls.sql` en el SQL Editor y revisar que todas las líneas digan `OK`. El informe sale como un error en rojo a propósito: así no queda ningún dato de prueba.
10. Subir `index.html` a GitHub.

## Contraseñas

- **Olvidé mi contraseña:** en la pantalla de ingreso, el enlace *¿Olvidaste tu contraseña?* envía un correo con un enlace; al abrirlo la persona crea su nueva contraseña.
- **Crear usuario sin entregar claves:** en *Usuarios*, el botón *Enviar enlace para crear su contraseña* (o *Enviar enlace* en la lista) manda ese mismo correo. Reemplaza al correo automático con credenciales.
- Requiere los pasos 6 y 7 de la instalación.

## Pendiente

- Mover las fotos de asistencia y actas de la base de datos al almacenamiento (hoy se guardan dentro de `v2_registros` y la página descarga todo al iniciar sesión).
- Revisar el código de `admin-usuarios` junto con su respaldo en `supabase/`.
