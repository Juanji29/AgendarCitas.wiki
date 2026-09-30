# Migración a Microservicios: Strangler Pattern

## Contexto

Healthbook nació como un monolito en Django que gestiona el agendamiento de citas médicas. Se aplicó el Patrón del Estrangulador para extraer una funcionalidad crítica sin reescribir todo el sistema.

La funcionalidad seleccionada fue el envío de notificaciones de confirmación. Django y Flask coexisten detrás de Nginx.

## Módulo Estrangulado: Notificaciones

### Matriz de Decisión

| Módulo | Carga / Recursos | Frecuencia de cambio | Acoplamiento a BD | Decisión |
|---|---|---|---|---|
| Autenticación / Usuarios | Baja | Baja | Alto | Mantener en Django |
| Agendamiento de citas | Media | Media | Muy alto | Mantener en Django |
| Consulta y cancelación | Baja | Baja | Alto | Mantener en Django |
| Notificaciones por correo | Media-Alta, I/O SMTP bloqueante | Media | Nulo | Extraer a Flask |

### Justificación

Las notificaciones son el mejor candidato porque:

1. No consultan ni modifican directamente la base de datos.
2. Dependen de una operación externa SMTP que puede ser lenta o fallar.
3. Pueden evolucionar independientemente del agendamiento.
4. El monolito ya utiliza `Notificador`, `NotificadorFactory` y un cliente HTTP desacoplado.

La validación de disponibilidad permanece en Django porque depende directamente de los modelos `Cita` y `Especialidad`.

## Arquitectura

```mermaid
flowchart LR
    Cliente -->|HTTP :80| Nginx[Nginx Reverse Proxy]

    Nginx -->|/api/v1/ y rutas legacy| Django[Django :8000]
    Nginx -->|/api/v2/notificaciones/| Flask[Flask :5000]

    Django -->|POST JSON a http://nginx| Nginx
    Django --> SQLite[(SQLite)]
    Flask -->|SMTP o consola| Correo[Servicio de correo]
```

La base de datos continúa siendo SQLite dentro del monolito. No se migró a PostgreSQL porque esa tarea requiere una estrategia independiente de migración y persistencia.

## Flujo de una cita

```mermaid
sequenceDiagram
    participant U as Usuario
    participant N as Nginx
    participant D as Django
    participant F as Flask
    participant DB as SQLite

    U->>N: POST /citas/agendar/
    N->>D: proxy_pass
    D->>D: Valida la cita
    D->>DB: Guarda la cita
    D->>N: POST /api/v2/notificaciones/confirmacion
    N->>F: proxy_pass
    F-->>N: Respuesta JSON
    N-->>D: Respuesta JSON
    D-->>U: Redirecciona a confirmación

    Note over D,F: Si Flask falla, Django registra el error y conserva la cita
```

## Microservicio Flask

El microservicio se encuentra en `notificaciones_service`.

### Endpoints

| Método | Ruta pública | Descripción |
|---|---|---|
| `GET` | `/api/v2/notificaciones/health` | Healthcheck expuesto por Nginx |
| `POST` | `/api/v2/notificaciones/confirmacion` | Envía la confirmación de la cita |

La ruta interna de Flask para el healthcheck es `/health`.

### Petición

```json
{
  "paciente_nombre": "Ana Lopez",
  "paciente_email": "ana@example.com",
  "medico_nombre": "Dr. Perez",
  "especialidad": "Cardiologia",
  "fecha": "2026-10-15",
  "hora": "10:30"
}
```

### Respuesta exitosa

```json
{
  "enviado": true,
  "canal": "consola",
  "destinatario": "ana@example.com",
  "mensaje": "Hola Ana Lopez, tu cita con Dr. Perez quedó agendada para el 2026-10-15 a las 10:30."
}
```

### Manejo de errores

- `400 Bad Request`: JSON inválido o campos requeridos ausentes.
- `500 Internal Server Error`: excepción interna o fallo SMTP.
- Las respuestas de error tienen formato JSON estructurado.

Si no se configura `SMTP_HOST`, el microservicio utiliza la consola como canal de prueba.

## Integración Django

Django utiliza `NotificadorHTTP` para enviar la petición:

```text
Django -> http://nginx/api/v2/notificaciones/confirmacion
     -> Nginx -> notificaciones:5000
     -> Flask -> SMTP o consola
```

El timeout configurado es de 5 segundos. Si Flask no responde, Django registra el error y no interrumpe el agendamiento de una cita ya guardada.

La configuración se controla mediante:

```text
USAR_MICROSERVICIO_NOTIFICACIONES=True
NOTIFICACIONES_SERVICE_URL=http://nginx
NOTIFICACIONES_SERVICE_TIMEOUT=5
```

El feature toggle permite volver temporalmente al notificador legacy mediante:

```text
USAR_MICROSERVICIO_NOTIFICACIONES=False
```

El cambio de configuración requiere reiniciar el contenedor Django.

## Enrutamiento Nginx

`nginx.conf` divide el tráfico según la URL:

```nginx
upstream django_web {
    server django:8000;
}

upstream flask_notificaciones {
    server notificaciones:5000;
}

location /api/v2/notificaciones/ {
    proxy_pass http://flask_notificaciones;
}

location /api/v1/ {
    proxy_pass http://django_web;
}

location / {
    proxy_pass http://django_web;
}
```

Las rutas antiguas y el resto de la aplicación continúan en Django. La ruta nueva de notificaciones se dirige a Flask.

## Docker Compose

`docker-compose.yml` levanta tres servicios:

- `django`: monolito Django con Gunicorn.
- `notificaciones`: microservicio Flask con Gunicorn.
- `nginx`: único servicio expuesto públicamente en el puerto 80.

Para iniciar la arquitectura:

```powershell
docker compose up --build
```

Para validar la configuración:

```powershell
docker compose config
```

Para detener los servicios:

```powershell
docker compose down
```

## Impacto esperado

- Aislamiento de fallos del proveedor SMTP.
- Menor acoplamiento entre notificaciones y la agenda.
- Escalabilidad independiente del microservicio.
- Evolución independiente de la integración de correo.
- Migración incremental y reversible.
- Conservación del flujo crítico de agendamiento dentro de Django.

## Pruebas

Pruebas del microservicio Flask:

```powershell
python -m unittest discover -s notificaciones_service -p "test_*.py" -v
```

Se validan:

- Respuesta `200` con payload válido.
- Respuesta `400` con payload inválido.
- Respuesta `500` ante un error interno.

Pruebas Django:

```powershell
python manage.py collectstatic --noinput
python manage.py test citas --verbosity 2
```

Se validan:

- Agendamiento y disponibilidad.
- Consulta de citas.
- Cancelación.
- Comunicación Django → Nginx → Flask.

Resultado verificado:

- Flask: `3` pruebas correctas.
- Django: `7` pruebas correctas.
- Sistema Django: sin errores de configuración.

## Evidencia de código

- `app.py`: API Flask.
- `Dockerfile`: imagen independiente.
- `requirements.txt`: Flask y Gunicorn.
- `notificaciones.py`: cliente HTTP desde Django.
- `factories.py`: feature toggle y selección del notificador.
- `nginx.conf`: bifurcación del tráfico.
- `docker-compose.yml`: orquestación de servicios.
- `test_app.py`: pruebas Flask.
- `tests.py`: pruebas Django e integración.
