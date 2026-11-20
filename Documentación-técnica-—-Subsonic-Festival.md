# Documentación técnica — Subsonic Festival

## 1. Propósito

Subsonic Festival es una aplicación web para gestionar las funciones principales de un festival: cuentas, entradas, programación artística, espacios, merchandising y estadísticas. La solución parte de los contratos OpenAPI de la práctica y organiza la lógica del servidor en servicios independientes.

Esta documentación describe la arquitectura que aparece en el proyecto `ASEE_proyecto.zip`, las tecnologías utilizadas y las razones prácticas de su elección.

## 2. Arquitectura general

La aplicación separa la interfaz web de las APIs. El navegador sirve las páginas HTML, CSS y JavaScript estáticos y se comunica por HTTP con los servicios FastAPI. Cada servicio tiene sus propias rutas y su propia base SQLite cuando necesita guardar datos.

```mermaid
flowchart LR
    U[Persona usuaria / administrador / proveedor] --> FE[Frontend HTML, CSS y JavaScript]
    FE --> US[Usuarios · 8001]
    FE --> EN[Entradas · 8000]
    FE --> ES[Escaleta · 8002]
    FE --> EP[Espacios · 8003]
    FE --> ME[Merchandising · 8004]
    FE --> ST[Estadísticas · 8005]
    EN --> US
    ME --> US
    ES --> EP
    EP --> ES
    ST --> US
    ST --> EN
    ST --> ES
    ST --> EP
    ST --> ME
    US --> DBU[(usuarios.sqlite3)]
    EN --> DBE[(entradas.sqlite3)]
    ES --> DBES[(escaleta.sqlite3)]
    EP --> DBEP[(espacios.sqlite3)]
    ME --> DBM[(merchandising.sqlite3)]
```

En desarrollo, las APIs se ejecutan localmente en procesos y puertos separados. Las comunicaciones entre servicios son llamadas HTTP síncronas. Los contratos OpenAPI de `especificacionesOPEN_API/` describen las operaciones y los modelos intercambiados.

## 3. Tecnologías y motivos de elección

| Tecnología | Uso en el proyecto | Motivo práctico |
| --- | --- | --- |
| Python | Lógica de los servicios | Lenguaje legible, adecuado para implementar rápidamente las reglas del dominio y ampliamente utilizado en backend. |
| FastAPI | APIs REST | Permite declarar rutas con claridad, genera documentación interactiva en `/docs` y se integra directamente con modelos de validación. |
| Uvicorn | Servidor de aplicaciones | Ejecuta cada aplicación FastAPI como un servicio ASGI independiente durante el desarrollo. |
| Pydantic | Modelos y validación | Comprueba tipos, campos obligatorios, rangos y formatos de las peticiones antes de ejecutar la lógica de negocio. |
| SQLite | Persistencia local por servicio | No necesita instalar ni mantener un servidor de base de datos. Es suficiente para el alcance de la práctica y guarda los datos en archivos locales. |
| HTML, CSS y JavaScript | Interfaz web | Permite construir una interfaz estática que consume las APIs con `fetch`, sin añadir un proceso de compilación o un framework frontend. |
| HTTP/JSON | Comunicación entre servicios | Es un mecanismo simple y estándar para integrar APIs independientes. Los contratos OpenAPI documentan esas interacciones. |
| `httpx` y `urllib` | Clientes HTTP de servidor | Permiten que unos servicios consulten a otros para validar usuarios, sesiones, espacios o datos estadísticos. |
| pytest y FastAPI TestClient | Pruebas | Facilitan probar respuestas de las APIs y flujos de integración, incluyendo casos válidos y errores. |
| Git | Control de versiones y colaboración | Registra cambios del código y permite que el equipo integre su trabajo mediante commits y ramas. |

## 4. Servicios y responsabilidades

### Usuarios

Gestiona el registro y acceso de clientes y proveedores, las sesiones, el perfil, los métodos de pago de demostración y el saldo de prueba. Almacena usuarios y sesiones en SQLite. Los servicios que necesitan comprobar una identidad consultan la sesión mediante `GET /api/usuarios/sesion`.

El rol proveedor se asigna a una cuenta desde el panel de administración. El registro público crea cuentas de cliente; la asignación de permisos se reserva al administrador.

### Entradas

Gestiona los tipos de entrada, el stock, las compras y las entradas asociadas a cada usuario. Usa SQLite para conservar catálogo, compras y unidades emitidas. Para una compra consulta a Usuarios y comprueba que el usuario y el método de pago de demostración correspondan.

La compra es una operación demostrativa: registra la operación y actualiza el stock, pero no realiza cargos reales.

### Escaleta

Gestiona artistas y actuaciones, con sus fechas, horarios y espacios. Persiste artistas y actuaciones en SQLite. Al programar o modificar actuaciones se comunica con Espacios para validar el espacio y comprobar disponibilidad.

### Espacios

Gestiona los espacios del recinto, sus categorías, capacidad, estado y disponibilidad. Sus datos se guardan en `espacios.sqlite3`. Consulta Escaleta cuando necesita comprobar actuaciones asociadas a un espacio.

### Merchandising

Gestiona productos, categorías, stock y compras de merchandising. Usa SQLite para conservar el inventario y el historial de compras. Consulta Usuarios para validar compradores y sus métodos de pago.

Los productos pueden pertenecer a un proveedor. Las rutas de proveedor verifican su sesión y limitan las modificaciones al inventario que le pertenece.

### Estadísticas

Consulta los servicios de Usuarios, Entradas, Escaleta, Espacios y Merchandising para calcular indicadores y recomendaciones. No mantiene un historial propio separado: obtiene los datos disponibles de las APIs que los poseen. Las rutas del panel requieren una sesión de administrador.

## 5. Flujos principales

### Inicio de sesión y roles

1. La persona envía su correo y contraseña a Usuarios.
2. Usuarios verifica la contraseña y devuelve un token de sesión.
3. El frontend conserva la sesión para adjuntar el token a las peticiones protegidas.
4. El servicio receptor valida el token consultando Usuarios y comprueba el rol necesario.
5. El administrador puede asignar el rol proveedor desde el panel. El proveedor inicia sesión con su propia cuenta y accede a su inventario.

La interfaz puede ocultar o mostrar páginas según el rol para facilitar la navegación, pero la autorización efectiva se realiza en las APIs.

### Compra de entradas

El frontend obtiene los tipos de entrada, permite elegir una opción y envía la compra a Entradas. Entradas valida al usuario y su método de pago con Usuarios, registra la compra y actualiza el stock en su base de datos.

### Gestión de productos de proveedor

El panel de administración asigna el rol proveedor a una cuenta existente. El proveedor inicia sesión y usa las rutas de inventario de Merchandising para listar, crear, editar o eliminar sus productos. El servidor asocia los productos creados con el identificador del proveedor y comprueba la propiedad antes de editar o borrar. Los productos con compras asociadas no se eliminan.

### Estadísticas

El administrador abre la sección de estadísticas. Estadísticas valida la sesión contra Usuarios y consulta las APIs propietarias de cada dato. Si una API requerida no responde, el servicio comunica un error de integración en vez de presentar resultados incompletos como si fueran cero.

## 6. Persistencia y datos

Cada servicio mantiene su almacenamiento en una base SQLite local dentro de su carpeta `data`. Las tablas y operaciones de persistencia están separadas por servicio. Este diseño evita un servidor externo y hace que la aplicación pueda ejecutarse en los equipos del grupo sin pagar por infraestructura.

Los archivos `.sqlite3` contienen datos locales y no se deben versionar como parte del código. GitHub distribuye el código y el esquema de inicialización; cada integrante puede tener su propio conjunto de usuarios, productos y actuaciones. Para que varias personas compartan una base de datos en ejecución se necesitaría configurar un almacenamiento compartido adicional.

## 7. Seguridad

- Las APIs validan los datos recibidos mediante modelos Pydantic.
- Las operaciones de administración comprueban que la sesión corresponda a un administrador.
- Los cambios de inventario de proveedor comprueban que el producto pertenece al proveedor autenticado.
- Las credenciales de demostración y claves internas se configuran mediante variables de entorno en el arranque; no se deben publicar secretos reales en el repositorio.
- El frontend inserta como texto los datos no confiables o los escapa cuando construye contenido HTML.
- Las cuentas de demostración y los métodos de pago no procesan cargos reales.

## 8. Pruebas

Las pruebas se agrupan en `tests/unitarios/` y `tests/integracion/`. Las unitarias comprueban validaciones, permisos, persistencia y respuestas de error. Las de integración arrancan servicios locales, ejecutan flujos que cruzan varias APIs y usan bases SQLite temporales para no mezclar los datos de prueba con los datos personales.

Desde la raíz del proyecto:

```powershell
.\.venv\Scripts\python.exe -m pytest tests/unitarios -v
.\.venv\Scripts\python.exe -m pytest tests/integracion -v
```

## 9. Puesta en marcha local

Crear el entorno e instalar dependencias:

```powershell
python -m venv .venv
.\.venv\Scripts\python.exe -m pip install -r requirements-test.txt
```

Arrancar los servicios:

```powershell
$env:CLAVE_INTERNA_ESTADISTICAS = "clave-local"
$env:SUBSONIC_ADMIN_EMAIL = "admin@example.test"
$env:SUBSONIC_ADMIN_PASSWORD = "elige-una-clave-local"
.\apis.bat
```

Servir la web en otra terminal:

```powershell
.\.venv\Scripts\python.exe -m http.server 5500 --directory view
```

Abrir `http://127.0.0.1:5500/`. Los puertos de las APIs van de 8000 a 8005; cada documentación interactiva está disponible en `http://127.0.0.1:<puerto>/docs`.

## 10. Alcance y límites

- SQLite es local a cada ejecución y no sincroniza automáticamente los datos entre compañeros.
- La integración de pagos es de demostración y no contacta con una entidad financiera.
- Estadísticas solo puede calcular resultados que los servicios actuales expongan mediante sus APIs.
- Para desplegar en producción habría que configurar almacenamiento compartido, gestión segura de secretos, TLS y una estrategia de despliegue y supervisión acorde con el entorno.