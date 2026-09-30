# Migración a Microservicios (Strangler Pattern)

## Contexto

Healthbook nació como un **monolito en Django** que gestiona el agendamiento de
citas médicas. Como primer paso hacia una arquitectura de microservicios,
aplicamos el **Patrón del Estrangulador (Strangler Fig Pattern)**: en lugar de
reescribir todo el sistema, extraemos **una** funcionalidad y la migramos a un
servicio independiente, dejando que el monolito y el microservicio coexistan
detrás de un mismo punto de entrada (Nginx).

---

## Módulo Estrangulado: Notificaciones

### Matriz de Decisión

Evaluamos los tres módulos principales del sistema según su carga de recursos,
frecuencia de cambio y acoplamiento a la base de datos:

| Módulo                  | Carga / Recursos                | Frecuencia de Cambio | Acoplamiento a BD                          | Decisión                  |
|-------------------------|---------------------------------|----------------------|--------------------------------------------|---------------------------|
| Autenticación / Usuarios | Baja                            | Baja                 | **Alto** (usa `auth.User`, sesiones)       | Mantener en Django        |
| Agendamiento de Citas   | Media                           | Media                | **Muy alto** (`Cita`, `Especialidad`, FKs) | Mantener en Django        |
| **Notificaciones (email)** | **Media-Alta** (I/O SMTP bloqueante) | Media          | **Nulo** (no consulta ni escribe en la BD) | **Estrangular (Flask)** ✅ |

### Justificación

El módulo de **Notificaciones** es el candidato ideal por tres razones:

1. **Acoplamiento nulo a la base de datos.** El `EmailNotificador` solo lee
   campos de una cita ya construida (nombre, médico, fecha, hora) y envía un
   correo. No ejecuta ninguna consulta ni escritura, por lo que puede vivir
   fuera del monolito sin compartir el esquema de datos.

2. **I/O bloqueante y riesgo de *timeouts*.** El envío por SMTP es una operación
   de red lenta. Dentro del monolito, un proveedor de correo lento o caído
   bloqueaba el hilo que atiende el agendamiento, degradando la experiencia de
   **todos** los usuarios. Al aislarlo en Flask, un fallo de notificación ya no
   tumba el flujo crítico de citas.

3. **Ya estaba desacoplado por diseño.** El monolito usa el patrón
   `Notificador` (ABC) + `NotificadorFactory`. Extraer la lógica solo requirió
   añadir un `NotificadorHTTP` que llama al microservicio; **cero cambios** en la
   lógica de negocio de citas.

---

## Separación Técnica

### 1. Microservicio Flask (`notificaciones_service/`)

Expone una API REST que recibe y responde JSON nativo:

| Método | Ruta                                    | Descripción                                  |
|--------|-----------------------------------------|----------------------------------------------|
| GET    | `/health`                               | Healthcheck del servicio.                    |
| POST   | `/api/v2/notificaciones/confirmacion`   | Recibe los datos de la cita y notifica.      |

Manejo de errores estructurado para garantizar resiliencia:

- **400 Bad Request** — cuerpo JSON inválido o faltan campos requeridos
  (`paciente_nombre`, `medico_nombre`, `especialidad`, `fecha`, `hora`).
- **500 Internal Server Error** — cualquier excepción no controlada se captura
  y se responde con un JSON de error, registrando el detalle en los logs.

Ejemplo de petición:

```json
POST /api/v2/notificaciones/confirmacion
{
  "paciente_nombre": "Ana López",
  "paciente_email": "ana@example.com",
  "medico_nombre": "Dr. Pérez",
  "especialidad": "Cardiología",
  "fecha": "2026-10-15",
  "hora": "10:30"
}
```

Respuesta:

```json
{
  "enviado": true,
  "canal": "consola",
  "destinatario": "ana@example.com",
  "mensaje": "Hola Ana López, tu cita con Dr. Pérez (Cardiología) quedó agendada para el 2026-10-15 a las 10:30."
}
```

### 2. Integración desde el monolito

- `citas/notificaciones.py` añade `NotificadorHTTP`, que serializa la cita a JSON
  y hace `POST` al microservicio vía `urllib` (stdlib, sin dependencias extra).
  Es **resiliente**: si el servicio no responde, registra el error pero no
  interrumpe el agendamiento.
- `citas/factories.py`: `NotificadorFactory` devuelve `NotificadorHTTP` cuando
  `USAR_MICROSERVICIO_NOTIFICACIONES=True`, o la lógica legacy en caso contrario.
- Esto permite un *feature toggle* para volver al monolito instantáneamente si
  hiciera falta (rollback seguro, propio del Strangler Pattern).

### 3. Orquestación de tráfico (Nginx)

`nginx.conf` bifurca las peticiones por URL:

- `/api/v2/notificaciones/` → microservicio **Flask**.
- `/api/v1/` y el resto del monolito (`/citas`, `/usuarios`, `/admin`) → **Django**.

### 4. Contenedorización (Docker)

`docker-compose.yml` levanta los tres servicios en una misma red:

- `django` (gunicorn, puerto interno 8000)
- `notificaciones` (Flask + gunicorn, puerto interno 5000)
- `nginx` (único puerto expuesto al exterior: **80**)

---

## Impacto Esperado

- **Aislamiento de fallos:** una caída del proveedor de correo ya no afecta el
  agendamiento de citas.
- **Escalabilidad independiente:** el microservicio de notificaciones puede
  escalar (más *workers*/réplicas) sin tocar el monolito.
- **Despliegues desacoplados:** se puede desplegar una nueva versión de
  notificaciones sin reiniciar Django.
- **Migración incremental y reversible:** gracias al *feature toggle*, la
  extracción no es un salto al vacío; se puede revertir al monolito al instante.

---

## Diagrama de la Nueva Arquitectura

```mermaid
flowchart TD
    Cliente([Cliente / Navegador]) -->|HTTP :80| Nginx[Nginx - Reverse Proxy]

    Nginx -->|/api/v2/notificaciones/| Flask[Microservicio Notificaciones - Flask :5000]
    Nginx -->|/api/v1/ y resto| Django[Monolito Healthbook - Django :8000]

    Django -->|POST JSON /api/v2/notificaciones/confirmacion| Flask
    Django --> DB[(SQLite / BD)]
    Flask -->|SMTP / consola| Correo([Servidor de Correo])

    subgraph Docker Compose
        Nginx
        Django
        Flask
    end
```

### Flujo de una cita con notificación

```mermaid
sequenceDiagram
    participant U as Usuario
    participant N as Nginx
    participant D as Django (monolito)
    participant F as Flask (microservicio)

    U->>N: POST agendar cita
    N->>D: proxy_pass
    D->>D: Valida y guarda la cita (BD)
    D->>F: POST /api/v2/notificaciones/confirmacion (JSON)
    F-->>D: 200 { enviado: true }
    D-->>U: Redirige a confirmación
    Note over D,F: Si Flask falla, Django registra el error<br/>pero la cita queda agendada (resiliencia)
```
