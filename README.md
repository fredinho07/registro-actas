# Seguimiento Escuelas Deportivas

Aplicación web de una sola página (`index.html`) para el programa de Escuelas Deportivas: grupos, inscripciones, asistencia, actas de reunión con firma en pantalla, documentos mensuales, evaluación de profesores y reportes.

- **Publicada en:** https://fredinho07.github.io/registro-actas/
- **Datos:** Supabase (tabla `v2_registros` + bucket de Storage `actas`)
- **Correo de credenciales:** Edge Function `enviar-credenciales` + Resend

## Roles

| Rol | Puede |
|---|---|
| Profesor | Crear grupos, inscribir personas, tomar asistencia, subir actas y documentos, registrar las actividades del plan mensual |
| Supervisor | Dashboard, acompañamiento de sesiones, validar o devolver actas, evaluación mensual, reportes, **crear y eliminar usuarios** |

## Estructura

```
index.html                                   App completa (HTML + CSS + JS, sin build)
supabase/functions/enviar-credenciales/      Edge Function que envía el correo al crear un usuario
README.md
```

## Modelo de datos

Todo se guarda en una sola tabla genérica:

```sql
create table public.v2_registros (
  id             text primary key,      -- "<coleccion>:<id del objeto>", p. ej. "usuarios:u1abc"
  coleccion      text not null,         -- usuarios | profesores | grupos | beneficiarios | sesiones | documentos | actas | tareas | evaluaciones | config
  datos          jsonb not null,        -- el objeto completo
  actualizado_en timestamptz default now()
);
```

La app descarga todos los registros al abrir, trabaja en memoria y sube solo los que cambian (`syncToSupabase`).

### Usuarios

```json
{ "id": "u…", "usuario": "laura.mendez", "correo": "laura.mendez@gmail.com",
  "role": "profesor", "nombre": "Laura Méndez", "profId": "p…",
  "sal": "<16 bytes hex>", "claveHash": "<PBKDF2-SHA256, 100.000 iteraciones>",
  "creadoEn": "2026-12-17T18:00:00Z", "credEnviadas": "2026-12-17T18:00:03Z" }
```

Las contraseñas ya no se guardan en texto plano. Las cuentas antiguas que tengan `clave` se convierten a hash automáticamente la primera vez que su dueño inicia sesión.

## Correo de credenciales al crear un usuario

1. El supervisor llena el formulario en **Usuarios** y pulsa **Crear usuario**.
2. La app guarda el usuario (con la contraseña cifrada) y espera a que quede en Supabase.
3. Llama a la función `enviar-credenciales` con `{ id, clave }`.
4. La función lee el usuario en la base, comprueba que la contraseña coincide con el hash, que la cuenta tiene menos de 30 minutos y que no se le ha enviado correo antes. Luego envía el correo con Resend y marca `credEnviadas`.
5. En pantalla aparece *Correo enviado* o, si falla, el motivo con los botones **Reintentar envío** y **Enviar desde mi correo** (mailto de respaldo).

### Instalación (una sola vez)

1. **Resend:** crea una cuenta en https://resend.com, verifica tu dominio (registros DNS) y genera una API key.
   *Sin dominio verificado, Resend solo deja enviar a tu propio correo; sirve para probar, no para producción.*
2. **Supabase CLI:**
   ```bash
   npm i -g supabase
   supabase login
   supabase link --project-ref twrguavevscbbxqlirpp
   supabase secrets set RESEND_API_KEY=re_xxx \
     REMITENTE="Escuelas Deportivas <no-responder@tudominio.gov.co>" \
     APP_URL=https://fredinho07.github.io/registro-actas/ \
     ORIGEN_PERMITIDO=https://fredinho07.github.io
   supabase functions deploy enviar-credenciales --no-verify-jwt
   ```
   `--no-verify-jwt` es necesario porque la app usa la clave *publishable* (`sb_publishable_…`), que no es un JWT. La función hace su propia validación.
3. Sube el nuevo `index.html` al repositorio de GitHub Pages.
4. Prueba creando un usuario con tu propio correo.

## Seguridad: estado actual y pendientes

Corregido en esta versión:
- Contraseñas cifradas con PBKDF2 (antes en texto plano y legibles por cualquiera).
- La sesión ya no guarda el objeto completo de la cuenta.
- Las imágenes y el visor de documentos solo aceptan URLs `data:image`, `blob:` o `https:` (evita XSS almacenado por firmas/fotos manipuladas).
- Se quitaron las credenciales de demostración (`demo2026`) y la acción oculta `reset`, que habría sobrescrito la base real con datos de ejemplo.
- Cerrar sesión borra la copia local de los datos del navegador.
- Versión fija de `supabase-js`.

**Pendiente y crítico** (requiere migrar a Supabase Auth):
- La clave publishable permite a cualquiera leer, crear, modificar y borrar **todos** los registros de `v2_registros`, incluidos datos de menores (nombres, documentos, teléfonos, firmas). Esto choca con la Ley 1581 de 2012.
- El inicio de sesión y los permisos se comprueban en el navegador: se pueden saltar editando `sessionStorage` o escribiendo directamente en la tabla.
- Los hashes de contraseña siguen siendo legibles; una contraseña débil se puede adivinar fuera de línea.
- Los archivos del bucket `actas` usan URL pública.

Ruta recomendada: Supabase Auth (correo + contraseña o enlace mágico), `app_metadata.role` para el rol, políticas RLS por rol y por `profId`, bucket privado con URLs firmadas, y crear usuarios desde una Edge Function que verifique que quien llama es supervisor (`auth.admin.inviteUserByEmail`).
