# Wiki Técnica - AgendarCitas

**Proyecto:** HealthBook - Agendar Citas Medicas  
**Fecha de referencia:** 25 de agosto de 2026

## 1. Descripcion general

AgendarCitas es una aplicacion web construida con Django para registrar,
consultar y cancelar citas medicas. El sistema cuenta con autenticacion de
pacientes, catalogos de especialidades, validacion de disponibilidad y
notificacion de confirmaciones.

La aplicacion usa una arquitectura modular por responsabilidades. La capa de
presentacion recibe las peticiones, los formularios validan la entrada, los
servicios orquestan los casos de uso y los modelos representan los datos
persistentes en SQLite.

## 2. Justificacion de la estructura de carpetas

```text
AgendarCitas/
├── AgendarCitasMedicas/
│   ├── settings.py       # Configuracion Django
│   ├── urls.py           # Enrutamiento principal
│   ├── asgi.py           # Entrada para servidores ASGI
│   └── wsgi.py           # Entrada para servidores WSGI
├── citas/
│   ├── migrations/       # Versionado del esquema y migraciones de datos
│   ├── templates/citas/  # Vistas HTML del modulo de citas
│   ├── admin.py          # Registro del modulo en el admin
│   ├── builders.py       # Construccion paso a paso de una Cita
│   ├── factories.py      # Creacion del notificador
│   ├── forms.py          # Validacion de datos del formulario
│   ├── models.py         # Cita y Especialidad
│   ├── notificaciones.py # Contrato y adaptadores de notificacion
│   ├── services.py       # Casos de uso de citas
│   ├── urls.py            # Rutas propias de citas
│   ├── views.py           # Adaptador HTTP y renderizado
│   └── tests.py           # Pruebas del modulo
├── usuarios/
│   ├── migrations/       # Versionado del esquema de usuarios
│   ├── templates/usuarios/# Login y registro
│   ├── forms.py          # LoginForm y RegistroForm
│   ├── models.py         # Persona, Paciente y Medico
│   ├── services.py       # Registro transaccional del paciente
│   ├── urls.py            # Rutas de autenticacion
│   ├── views.py           # Login, registro y logout
│   └── tests.py           # Pruebas del flujo de usuarios
├── static/healthbook/css/
│   └── styles.css        # Estilos compartidos de la interfaz
├── docs/
│   └── WIKI_TECNICA.md   # Este documento
├── db.sqlite3            # Base de datos local de desarrollo
├── manage.py              # Utilidad de administracion Django
└── README.md              # Introduccion y ejecucion rapida
```

### Motivos de la organizacion

- **Proyecto y aplicaciones separados:** `AgendarCitasMedicas` contiene la
  configuracion global; `citas` y `usuarios` son modulos con responsabilidades
  independientes. Esto facilita probar, mantener o reemplazar un modulo.
- **Modelos aislados por contexto:** las entidades de citas viven en `citas` y
  las de identidad en `usuarios`, evitando un modelo monolitico.
- **Service Layer:** las reglas de agendar, consultar, validar disponibilidad y
  cancelar estan en `services.py`, en lugar de estar incrustadas en las vistas.
- **Templates dentro de cada aplicacion:** Django puede resolverlos por nombre
  (`citas/...` y `usuarios/...`) sin colisiones entre aplicaciones.
- **Static global con namespace:** `static/healthbook/` centraliza los estilos
  compartidos y evita que el nombre de un recurso choque con otra aplicacion.
- **Migrations versionadas:** cada cambio de base de datos queda reproducible,
  incluyendo la migracion expand-contract de `Cita.especialidad`.
- **`docs/` separado del codigo:** las decisiones arquitectonicas y el
  diagrama pueden evolucionar sin mezclar documentacion con logica ejecutable.

## 3. Componentes y responsabilidades

### 3.1. Presentacion

`AgendarCitaView` atiende GET y POST para la pantalla de citas. Renderiza el
formulario, muestra las citas activas del paciente autenticado y delega la
creacion a `CitaService`. La accion de cancelacion recibe el identificador,
verifica que sea una peticion POST autenticada y delega al servicio.

`LoginForm`, `RegistroForm` y `CitaForm` convierten y validan datos de entrada.
Las plantillas solo presentan informacion y generan URLs nombradas; no
contienen reglas de disponibilidad ni acceso directo a la base de datos.

### 3.2. Aplicacion y dominio

`CitaService` coordina los casos de uso:

1. Construye una cita mediante `CitaBuilder`.
2. Valida fecha y disponibilidad del medico.
3. Guarda la cita.
4. Obtiene un notificador mediante `NotificadorFactory`.
5. Notifica la confirmacion.

Tambien consulta las citas no canceladas de un paciente y cambia el estado a
`cancelada` al cancelar. El cambio de estado conserva el historial y permite
que el horario vuelva a estar disponible.

`Especialidad` contiene los datos de duracion y requisito de referido que antes
estaban hardcodeados en el Builder. `CitaBuilder` ensambla la entidad y llama a
`full_clean()` antes de devolverla.

### 3.3. Persistencia y dependencias externas

Los modelos Django persisten `Cita`, `Especialidad`, `Paciente` y `Medico`.
`EmailNotificador` adapta el envio de correo de Django y
`NotificadorConsola` ofrece una alternativa para desarrollo. Ambos cumplen el
contrato de `Notificador`, por lo que el servicio no necesita conocer el
detalle de cada mecanismo.

## 4. Diagrama de secuencia: agendar una cita

La funcionalidad mas compleja es agendar una cita porque combina formulario,
validacion, construccion de dominio, persistencia y una dependencia externa de
notificacion.

```mermaid
sequenceDiagram
    actor Paciente
    participant Navegador
    participant Vista as AgendarCitaView
    participant Formulario as CitaForm
    participant Servicio as CitaService
    participant Builder as CitaBuilder
    participant DB as Base de datos
    participant Factory as NotificadorFactory
    participant Notificador

    Paciente->>Navegador: Envia formulario de cita
    Navegador->>Vista: POST /citas/agendar/
    Vista->>Formulario: is_valid()
    Formulario-->>Vista: Datos limpios o errores

    alt Formulario invalido
        Vista-->>Navegador: Renderiza formulario con errores
    else Formulario valido
        Vista->>Servicio: agendar_cita(datos)
        Servicio->>Builder: Construye la cita paso a paso
        Builder->>Builder: full_clean()
        Builder-->>Servicio: Cita valida
        Servicio->>DB: Comprueba fecha y disponibilidad

        alt Horario ocupado o fecha pasada
            Servicio-->>Vista: ValidationError
            Vista-->>Navegador: Renderiza error de negocio
        else Horario disponible
            Servicio->>DB: Guarda Cita
            Servicio->>Factory: crear_notificador()
            Factory-->>Servicio: Notificador concreto
            Servicio->>Notificador: notificar_confirmacion(cita)
            Notificador-->>Servicio: Confirmacion procesada
            Servicio-->>Vista: Cita creada
            Vista-->>Navegador: Redirect a confirmacion
            Navegador-->>Paciente: Muestra cita agendada
        end
    end
```

### Flujo complementario de cancelacion

El paciente pulsa **Cancelar** y el navegador envia un POST con CSRF a
`/citas/agendar/cancelar/<id>/`. La vista delega a
`CitaService.cancelar_cita(id, correo)`. El servicio busca la cita por su
identificador y por el correo autenticado; si coincide, cambia su estado a
`cancelada`. El listado posterior la excluye sin eliminar el registro.

## 5. Preparacion para un API Gateway y escalabilidad

### Estado actual

El sistema aun expone HTML mediante vistas Django y no tiene Django REST
Framework, serializers ni un gateway desplegado. Por lo tanto, **no cumple
actualmente una arquitectura de API Gateway**, pero su separacion interna
reduce el costo de incorporarla.

### Elementos que facilitan la evolucion

- **URLs centralizadas:** `AgendarCitasMedicas/urls.py` delega por prefijo a
  `citas` y `usuarios`. Un gateway puede enrutar `/api/citas/*` y
  `/api/usuarios/*` hacia los mismos modulos o hacia servicios separados.
- **Service Layer independiente de HTML:** `CitaService` y `UsuarioService`
  reciben datos y devuelven entidades, sin depender de una plantilla. Una
  vista DRF, una tarea asincrona o un consumidor interno puede reutilizar esos
  casos de uso.
- **Contratos de entrada definidos:** los formularios ya identifican campos,
  tipos y errores. Al crear serializers, esos contratos pueden trasladarse a
  JSON sin duplicar las reglas de negocio.
- **Notificaciones desacopladas:** `Notificador` permite sustituir correo por
  una cola, webhook o proveedor externo sin modificar el flujo principal.
- **Migraciones reproducibles:** permiten levantar nuevas instancias de la
  aplicacion con el mismo esquema antes de escalar horizontalmente.
- **Estado de sesion fuera del dominio:** la logica de citas se puede exponer
  con autenticacion basada en tokens, mientras el gateway centraliza TLS,
  limites de peticiones, CORS y observabilidad.

### Evolucion propuesta

```text
Cliente web o movil
        |
        v
API Gateway / Reverse proxy
        |
        +--> API de usuarios --> UsuarioService --> Base de usuarios
        |
        +--> API de citas ----> CitaService -----> Base de citas
                                      |
                                      +----------> Cola/proveedor de correo
```

1. Incorporar Django REST Framework y crear `serializers.py` para las
   entidades expuestas.
2. Añadir endpoints versionados, por ejemplo `/api/v1/citas/`, que llamen a
   `CitaService` en lugar de duplicar la lógica en las vistas API.
3. Separar autenticacion de sesion y tokens; validar permisos en los endpoints
   y en el servicio para que ninguna entrada pueda cancelar citas ajenas.
4. Convertir conflictos de disponibilidad en errores de dominio diferenciados,
   mapeables a HTTP `409 Conflict`.
5. Mover notificaciones a una tarea asincrona y usar una cola para que el
   envio de correo no bloquee la respuesta del agendamiento.
6. Migrar de SQLite a PostgreSQL en produccion y configurar almacenamiento
   compartido para sesiones, archivos estaticos y secretos.
7. Colocar el gateway delante de varias instancias Django y añadir logs,
   metricas, trazas, rate limiting y health checks.

## 6. Relacion con SOLID

- **Responsabilidad unica:** las vistas presentan, los formularios validan,
  los servicios orquestan y los notificadores comunican.
- **Abierto/cerrado:** el contrato `Notificador` permite nuevas implementaciones;
  la Factory actual aun requiere ampliar su seleccion para nuevos tipos.
- **Sustitucion de Liskov:** `EmailNotificador` y `NotificadorConsola` cumplen
  el mismo metodo de `Notificador`.
- **Segregacion de interfaces:** `Notificador` es una interfaz pequena y
  especifica.
- **Inversion de dependencias:** es parcial; `CitaService` aun instancia
  directamente Builder y Factory. Una siguiente iteracion puede recibir esas
  dependencias por constructor o parametros de configuracion.

## 7. Verificacion

La suite automatizada cubre los flujos de usuarios y citas, incluyendo el
listado por paciente y la cancelacion. La comprobacion de Django se ejecuta
con:

```text
py manage.py check
py manage.py test
```

El proyecto debe considerarse una base modular preparada para evolucionar a
una API, no un sistema distribuido completo. La documentacion distingue ambas
cosas para que la escalabilidad propuesta no se confunda con una funcionalidad
ya desplegada.