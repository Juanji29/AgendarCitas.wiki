# Wiki: Proyecto Healtbook — Módulo "Agendar Cita"

## 1. Contexto del proyecto

AgendarCitas es una app Django (proyecto `Healtbook`, app `citas`) para agendamiento de citas médicas. Cuando empezamos, la app estaba vacía (sin modelos, vistas ni lógica).

Repo remoto: https://github.com/Juanji29/AgendarCitas (rama main).

---
## 2. Arquitectura por capas

Usuario → [Interfaz: View] → [Aplicación: Service] → [Dominio: Builder + Factory] → [Persistencia: Model/DB]

### 2.1 Capa de Interfaz — `citas/views.py`

`AgendarCitaView` (Class-Based View, hereda de `View`, no de `FormView`, a propósito):

- `GET` → instancia `CitaForm` vacío y renderiza el template.
- `POST` → valida el form y delega toda la lógica de negocio en `CitaService.agendar_cita(...)`. Si el Service lanza `ValidationError` (fecha inválida, choque de horario), la View la atrapa y re-renderiza el formulario con el error. Si todo sale bien, redirige a la página de confirmación.

Su única responsabilidad: capturar el request y llamar al Service. No contiene reglas de negocio.

Rutas (`citas/urls.py`, incluidas en `AgendarCitasMedicas/urls.py` bajo `/citas/`):
- `citas/agendar/` → `AgendarCitaView`
- `citas/agendar/confirmacion/` → página de éxito

### 2.2 Capa de Aplicación — `citas/services.py`

`CitaService.agendar_cita(datos)` es el algoritmo del negocio. Orquesta:

1. Builder → construye y valida el objeto `Cita`.
2. Regla de disponibilidad (propia del Service) → verifica que el médico no tenga ya una cita en esa fecha/hora (excluyendo canceladas). Si hay choque, lanza `ValidationError`.
3. `cita.save()`.
4. Factory → obtiene el notificador y le pide que confirme la cita al paciente.

### 2.3 Capa de Dominio (patrones creacionales)

#### Builder — `citas/builders.py` (`CitaBuilder`)

Construye la `Cita` paso a paso con métodos encadenables: `con_paciente()`, `con_medico()`, `con_especialidad()`, `con_fecha_hora()`, `con_motivo()`. Internamente, `con_especialidad()` aplica una política por especialidad (duración de la consulta y si requiere referido) usando un diccionario interno:

| Especialidad | Duración | Requiere referido |
|--------------|----------|-------------------|
| Cardiología | 30 min | Sí |
| Pediatría | 25 min | No |
| Dermatología | 20 min | No |
| Medicina general / otra | 20 min | No |

`build()` llama a `full_clean()` de Django, que valida campos obligatorios, formato de email, y la regla de dominio que agregamos en `Cita.clean()`: no se pueden agendar citas en fechas pasadas. Si algo falla, lanza `ValidationError` antes de que exista la posibilidad de guardar — ese es el requisito clave: "objeto válido antes de `.save()`".

#### Factory — `citas/factories.py` (`NotificadorFactory`)

No crea el modelo principal, sino una dependencia externa/servicio de apoyo: el notificador que le avisa al paciente. `crear_notificador()` decide, según el setting `NOTIFICAR_POR_EMAIL`, si devuelve:

- `EmailNotificador` (`citas/notificaciones.py`) — usa `django.core.mail.send_mail`.
- `NotificadorConsola` — alternativa que solo imprime en consola.

Ambas implementan la interfaz abstracta `Notificador.notificar_confirmacion(cita)`.

En desarrollo, `settings.py` define `EMAIL_BACKEND = 'django.core.mail.backends.console.EmailBackend'`, así que los "correos" se imprimen en la terminal donde corre `runserver` en vez de enviarse de verdad.

### 2.4 Modelo — `citas/models.py`

`Cita`
- `paciente_nombre`, `paciente_email` (opcional)
- `medico_nombre`, `especialidad`
- `fecha`, `hora`, `motivo`
- `duracion_minutos`, `requiere_referido` ← los pone el Builder según especialidad
- `estado` (`pendiente`/`confirmada`/`cancelada`)
- `creada_en` (auto)

`clean()` rechaza fechas pasadas.

### 2.5 Otras piezas de soporte

- `citas/forms.py` — `CitaForm` (`ModelForm`) captura los datos del usuario.
- `citas/templates/citas/` — `agendar_cita.html` (formulario) y `cita_agendada.html` (confirmación).
- `citas/admin.py` — `Cita` registrada en el admin de Django.
- Migraciones — `0001_initial`, `0002` (duración/referido), `0003` (email del paciente).

---
## 3. Cómo probarlo

- Formulario: `http://127.0.0.1:8000/citas/agendar/`
- Base de datos: SQLite en `AgendarCitas/db.sqlite3`, tabla `citas_cita`.
- Arrancar servidor: `python3 manage.py runserver 8000` (lo detuvimos al terminar de probar).

## 4. Qué validamos en las pruebas

- Flujo feliz: formulario → `Cita` creada → redirección a confirmación → correo simulado impreso en consola.
- Choque de horario: segunda cita mismo médico/fecha/hora → rechazada por el Service con mensaje de error, sin duplicar registro.
- Fecha pasada: rechazada por el Builder (`full_clean`) antes de llegar a `.save()`.
- Política por especialidad: verificado que cardiología asigna 30 min + referido, y otras especialidades 20-25 min sin referido.

## 5. Entorno técnico

- Django 4.2 instalado vía `pip install --user` (no había entorno virtual en la máquina).
- Python 3.9 del sistema.

## 6. Control de versiones

- Todos los cambios quedaron en un solo commit: `420ff1a` — "Implementa capas de agendar cita: View, Service, Builder y Factory".
- Se subió a `origin/main` en GitHub (autenticado vía `gh auth login`).
- Decisión tomada: `db.sqlite3` se subió tal cual, incluyendo las citas de prueba y el hash del superusuario admin.
