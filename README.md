# @coongro/google

Plugin base de integración con Google para Coongro. Gestiona la autenticación OAuth 2.0, almacenamiento de tokens y provee un servicio reutilizable para que otros plugins (como `google-calendar`, `google-drive`, etc.) puedan interactuar con las APIs de Google sin reinventar la autenticación.

## Idea

Este plugin **no hace nada visible por sí solo** para el usuario final. Su único propósito es:

1. **Conectar la cuenta de Google del usuario** — mediante OAuth 2.0
2. **Almacenar tokens de forma segura** — access token, refresh token, expiración
3. **Exponer un servicio** — para que plugins dependientes hagan requests autenticados a cualquier API de Google

Es el mismo patrón de dependencia que usan otros plugins de Coongro (ej: `contacts` → `patients`). Los plugins específicos como `google-calendar` declaran `@coongro/google` como dependencia y consumen su servicio.

## Flujo para el cliente

### 1. Instalación

El cliente instala un plugin que depende de Google (ej: `google-calendar`).
El plugin `google` se **auto-instala como dependencia**.

### 2. Configuración

Al ir a **Configuración > Google**, el usuario ve:

```
┌─────────────────────────────────────────────┐
│  Configuración > Google                     │
├─────────────────────────────────────────────┤
│                                             │
│  Estado: No conectado                       │
│                                             │
│  Para usar las integraciones de Google,     │
│  conectá tu cuenta.                         │
│                                             │
│  [Conectar con Google]                      │
│                                             │
└─────────────────────────────────────────────┘
```

### 3. Conexión

Al hacer clic en "Conectar con Google":

1. Se abre un popup con la pantalla de consentimiento de Google
2. El usuario autoriza a Coongro a acceder a los servicios solicitados
3. Google devuelve los tokens al backend
4. El plugin los almacena en la base de datos del tenant
5. La pantalla cambia a:

```
┌─────────────────────────────────────────────┐
│  Configuración > Google                     │
├─────────────────────────────────────────────┤
│                                             │
│  Estado: Conectado                          │
│  Cuenta: usuario@gmail.com                  │
│                                             │
│  [Desconectar]                              │
│                                             │
└─────────────────────────────────────────────┘
```

### 4. Uso

Listo. Los plugins que dependen de `google` (como `google-calendar`) ya pueden operar.
El usuario no necesita configurar nada más.

## Configuración de la plataforma

### Variables de entorno

El plugin lee las credenciales de Google Cloud desde variables de entorno del API:

| Variable | Descripción |
|----------|-------------|
| `GOOGLE_CLIENT_ID` | Client ID de la aplicación en Google Cloud |
| `GOOGLE_CLIENT_SECRET` | Client Secret de la aplicación en Google Cloud |

Estas se configuran **una sola vez** en el entorno de la API (Railway en producción, `.env` en desarrollo). Son credenciales de Coongro como plataforma, no del cliente final.

### Cómo obtener las credenciales

1. Ir a [Google Cloud Console](https://console.cloud.google.com/)
2. Crear un proyecto (o usar uno existente)
3. Ir a **APIs & Services > Credentials**
4. Crear credenciales → **OAuth 2.0 Client ID**
   - Tipo de aplicación: **Web application**
   - Agregar URI de redirección autorizado: `https://<api-domain>/api/google/oauth/callback`
   - Para desarrollo local: `http://localhost:3000/api/google/oauth/callback`
5. Copiar el **Client ID** y **Client Secret**
6. Ir a **APIs & Services > OAuth consent screen**
   - Configurar nombre de la app, logo, etc. (lo que ve el cliente en el popup)
   - Agregar los scopes necesarios (cada plugin dependiente define los suyos)
7. Configurar las variables de entorno:
   ```bash
   GOOGLE_CLIENT_ID=xxxxx.apps.googleusercontent.com
   GOOGLE_CLIENT_SECRET=xxxxx
   ```

### Scopes

Cada plugin dependiente registra los scopes de Google que necesita. Por ejemplo:

- `google-calendar` → `https://www.googleapis.com/auth/calendar`
- `google-drive` → `https://www.googleapis.com/auth/drive`

El plugin `google` consolida todos los scopes al momento del OAuth y solicita todos los permisos necesarios en una sola pantalla de consentimiento.

## Arquitectura

```
@coongro/google                  ← Este plugin
  │
  ├── Settings: conectar/desconectar cuenta Google
  ├── OAuth 2.0: flujo de autenticación
  ├── Tokens: almacenamiento por usuario en el schema del tenant
  └── GoogleApiClient: servicio reutilizable
        │
        ├── @coongro/google-calendar  (consume GoogleApiClient)
        ├── @coongro/google-drive     (futuro)
        └── @coongro/google-contacts  (futuro)
```

## Base de datos

El plugin crea una tabla `google_tokens` en el schema del tenant:

| Columna | Tipo | Descripción |
|---------|------|-------------|
| `id` | UUID | PK |
| `user_id` | UUID | FK al usuario del tenant |
| `email` | VARCHAR | Email de la cuenta Google conectada |
| `access_token` | TEXT | Token de acceso (encriptado) |
| `refresh_token` | TEXT | Token de refresh (encriptado) |
| `expires_at` | TIMESTAMP | Expiración del access token |
| `scopes` | TEXT[] | Scopes autorizados |
| `created_at` | TIMESTAMP | Fecha de conexión |
| `updated_at` | TIMESTAMP | Última actualización de tokens |

## Dependencias

Este plugin **no depende** de ningún otro plugin de Coongro.

Plugins que dependen de este:
- `@coongro/google-calendar` — Integración con Google Calendar
- _(futuros: google-drive, google-contacts, etc.)_

## Estado

🚧 En diseño — este README documenta la idea y arquitectura planificada.
