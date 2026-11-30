# Práctica 3 – Despliegue de la ASEE con Docker

## 1. Introducción

En esta práctica se ha contenedorizado la arquitectura de microservicios del **Subsonic Festival** desarrollada en la Práctica 2. El objetivo es que cada componente se ejecute de forma aislada en su propio contenedor y que toda la arquitectura se pueda levantar, configurar y conectar con un único comando mediante **Docker Compose**.

La arquitectura está formada por **siete componentes**:

| Componente | Tecnología | Carpeta | Puerto | Base de datos |
| --- | --- | --- | --- | --- |
| Usuarios | FastAPI (Python) | `Usuarios/` | 8001 | SQLite (`usuarios.sqlite3`) |
| Entradas | FastAPI (Python) | `Entradas/` | 8000 | SQLite (`entradas.sqlite3`) |
| Escaleta | FastAPI (Python) | `Escaleta/` | 8002 | SQLite (`escaleta.sqlite3`) |
| Espacios | FastAPI (Python) | `Espacios/` | 8003 | SQLite (`espacios.sqlite3`) |
| Merchandising | FastAPI (Python) | `Merchandising/` | 8004 | SQLite (`merchandising.sqlite3`) |
| Estadísticas | FastAPI (Python) | `Estadisticas/` | 8005 | No tiene; consulta al resto de servicios |
| Front-end | HTML + CSS + JavaScript servido con Nginx | `view/` | 80 (publicado en el 8080) | — |

Cada microservicio tiene su propia base de datos SQLite, de manera que ningún servicio accede directamente a los datos de otro. Toda la comunicación entre ellos se hace por HTTP a través de sus APIs REST.

---

## 2. Esquema de la arquitectura en Docker

```mermaid
flowchart LR
    Navegador((Navegador))

    subgraph Host["Máquina anfitriona"]
        subgraph Red["Red Docker: subsonic-net (bridge)"]
            FE["frontend<br/>nginx:alpine<br/>:80"]
            USU["usuarios<br/>:8001"]
            ENT["entradas<br/>:8000"]
            ESC["escaleta<br/>:8002"]
            ESP["espacios<br/>:8003"]
            MER["merchandising<br/>:8004"]
            EST["estadisticas<br/>:8005"]
        end

        V1[("usuarios_data")]
        V2[("entradas_data")]
        V3[("escaleta_data")]
        V4[("espacios_data")]
        V5[("merchandising_data")]
    end

    Navegador -- "localhost:8080" --> FE
    Navegador -- "localhost:8000-8005" --> USU & ENT & ESC & ESP & MER & EST

    ENT --> USU
    ESC --> USU
    ESC --> ESP
    ESP --> USU
    ESP --> ESC
    MER --> USU
    EST --> USU & ENT & ESC & ESP & MER

    USU --- V1
    ENT --- V2
    ESC --- V3
    ESP --- V4
    MER --- V5
```

- El **navegador** descarga la web desde el contenedor `frontend` (puerto 8080) y, desde el JavaScript, llama a las APIs a través de los puertos publicados en la máquina anfitriona (8000–8005).
- Los **microservicios** se comunican entre sí dentro de la red interna `subsonic-net`, usando el **nombre del servicio** como nombre de host (por ejemplo, `http://usuarios:8001/api`).
- Cada servicio con base de datos guarda su fichero SQLite en un **volumen con nombre**, de modo que los datos se conservan aunque se borre y se vuelva a crear el contenedor.

---

## 3. Estructura de ficheros relacionados con el despliegue

```text
PASEASEE/
├── docker-compose.yml          # Orquestación de toda la arquitectura
├── requirements.txt            # Dependencias Python comunes a los microservicios
├── Usuarios/Dockerfile
├── Entradas/Dockerfile
├── Escaleta/Dockerfile
├── Espacios/Dockerfile
├── Merchandising/Dockerfile
├── Estadisticas/Dockerfile
└── view/Dockerfile             # Front-end (Nginx)
```

Cada componente tiene su propio `Dockerfile` dentro de su carpeta. Sin embargo, **el contexto de construcción es la raíz del proyecto** (`context: .` en el `docker-compose.yml`). Se ha hecho así por dos motivos:

1. El fichero `requirements.txt` con las dependencias comunes está en la raíz y varios Dockerfiles lo necesitan.
2. Los servicios se arrancan como **módulos de paquete** (`Usuarios.main_usuario:app`, `Entradas.main_entradas:app`...) y algunos importan sus módulos con el nombre del paquete (por ejemplo `from Usuarios.persistencia_usuarios import ...`). Por eso el código de cada servicio se copia a `/app/<NombreServicio>/` y el directorio de trabajo es `/app`, igual que cuando se ejecutan en local desde la raíz del proyecto con `apis.bat`.

Dependencias comunes (`requirements.txt`):

```text
fastapi
uvicorn[standard]
pydantic>=2
httpx
tzdata
```

- `fastapi` y `pydantic`: framework web y validación de datos.
- `uvicorn`: servidor ASGI que ejecuta cada API.
- `httpx`: cliente HTTP con el que los microservicios se llaman entre sí.
- `tzdata`: base de datos de zonas horarias. Es necesaria en las imágenes `slim`, porque no la incluyen y la Escaleta trabaja con la zona `Europe/Madrid`.

---

## 4. Configuración de cada contenedor (Dockerfiles)

### 4.1 Microservicios con `requirements.txt` (Entradas, Escaleta, Merchandising, Estadísticas)

Estos cuatro servicios siguen exactamente el mismo patrón. Como ejemplo, el Dockerfile de **Entradas**:

```dockerfile
FROM python:3.11-slim
WORKDIR /app
COPY requirements.txt .
RUN pip install --no-cache-dir -r requirements.txt
COPY Entradas ./Entradas
EXPOSE 8000
CMD ["uvicorn", "Entradas.main_entradas:app", "--host", "0.0.0.0", "--port", "8000"]
```

Explicación línea a línea:

| Instrucción | Qué hace |
| --- | --- |
| `FROM python:3.11-slim` | Parte de la imagen oficial de Python 3.11 en su variante *slim*, mucho más ligera que la completa porque no incluye compiladores ni herramientas innecesarias. |
| `WORKDIR /app` | Fija `/app` como directorio de trabajo dentro del contenedor. |
| `COPY requirements.txt .` | Copia primero solo el fichero de dependencias. |
| `RUN pip install --no-cache-dir -r requirements.txt` | Instala las dependencias. `--no-cache-dir` evita guardar la caché de pip y la imagen pesa menos. Como esta capa va **antes** de copiar el código, Docker la reutiliza en las siguientes construcciones mientras no cambie `requirements.txt`, y reconstruir tarda mucho menos. |
| `COPY Entradas ./Entradas` | Copia el código del microservicio a `/app/Entradas`. |
| `EXPOSE 8000` | Documenta el puerto en el que escucha el servicio. |
| `CMD [...]` | Arranca la API con Uvicorn. Se usa `--host 0.0.0.0` para que escuche en todas las interfaces del contenedor; con `127.0.0.1` solo sería accesible desde dentro del propio contenedor. |

Los otros tres solo cambian en la carpeta copiada, el módulo de la aplicación y el puerto:

| Servicio | Código copiado | Aplicación ASGI | Puerto |
| --- | --- | --- | --- |
| Entradas | `Entradas/` | `Entradas.main_entradas:app` | 8000 |
| Escaleta | `Escaleta/` | `Escaleta.main_escaleta:app` | 8002 |
| Merchandising | `Merchandising/` | `Merchandising.main_tienda:app` | 8004 |
| Estadísticas | `Estadisticas/` | `Estadisticas.main_estadisticas:app` | 8005 |

### 4.2 Usuarios

```dockerfile
FROM python:3.12-slim

WORKDIR /app

# Instalar las dependencias necesarias
RUN pip install --no-cache-dir fastapi uvicorn pydantic httpx tzdata

# Copiar el microservicio de Usuarios
COPY Usuarios/ /app/Usuarios/

# Puerto del microservicio
EXPOSE 8001

# Arrancar la API
CMD ["python", "-m", "uvicorn", "Usuarios.main_usuario:app", "--host", "0.0.0.0", "--port", "8001"]
```

- Usa **Python 3.12 slim** e instala las dependencias directamente en el Dockerfile, sin `requirements.txt`.
- Copia el código a `/app/Usuarios/` y arranca con `python -m uvicorn`. Es equivalente a ejecutar `uvicorn`, pero garantiza que se usa el intérprete de la imagen.
- Al arrancar, el servicio crea la base de datos si no existe. Si están definidas las variables `SUBSONIC_ADMIN_EMAIL` y `SUBSONIC_ADMIN_PASSWORD`, crea también el **usuario administrador inicial**, solo cuando todavía no existe una cuenta con ese correo.

### 4.3 Espacios

```dockerfile
FROM python:3.12-slim

WORKDIR /app

# Instalar las dependencias del microservicio
RUN pip install --no-cache-dir fastapi uvicorn "pydantic>=2" httpx tzdata

# Copiar el código de Espacios
COPY Espacios/ /app/Espacios/

# Configurar la base de datos SQLite
ENV ESPACIOS_DB=/app/Espacios/data/espacios.sqlite3

# Puerto del microservicio
EXPOSE 8003

# Arrancar Espacios
CMD ["python", "-m", "uvicorn", "Espacios.main_espacios:app", "--host", "0.0.0.0", "--port", "8003"]
```

Es igual que Usuarios, pero además define con `ENV` la variable **`ESPACIOS_DB`**, que indica de forma explícita dónde se guarda la base de datos. Esa ruta está dentro de la carpeta que se monta como volumen (ver apartado 5.4).

### 4.4 Front-end

```dockerfile
FROM nginx:alpine

# Copiar los archivos de la web a Nginx
COPY view/ /usr/share/nginx/html/

# Puerto HTTP del contenedor
EXPOSE 80

# Ejecutar Nginx
CMD ["nginx", "-g", "daemon off;"]
```

- El front-end es una web estática (HTML, CSS, JavaScript e imágenes), así que no necesita Python. Se sirve con **Nginx** sobre **Alpine Linux**, una imagen muy ligera.
- Los ficheros de `view/` se copian a `/usr/share/nginx/html/`, que es la carpeta que Nginx sirve por defecto.
- `daemon off;` mantiene Nginx en primer plano. Si Nginx se fuera a segundo plano, el proceso principal terminaría y Docker pararía el contenedor.
- Este contenedor sustituye al `python -m http.server 5500` que se usaba en local en la Práctica 2.

---

## 5. Orquestación con Docker Compose

Toda la arquitectura se define en el fichero `docker-compose.yml` de la raíz del proyecto.

### 5.1 Definición de cada servicio

Todos los servicios siguen la misma estructura. Por ejemplo, **Entradas**:

```yaml
  entradas:
    build:
      context: .
      dockerfile: Entradas/Dockerfile
    container_name: subsonic-entradas
    ports:
      - "8000:8000"
    environment:
      - URL_USUARIOS=http://usuarios:8001/api
    volumes:
      - entradas_data:/app/Entradas/data
    depends_on:
      - usuarios
    networks:
      - subsonic-net
    restart: unless-stopped
```

| Clave | Para qué sirve |
| --- | --- |
| `build.context` / `build.dockerfile` | Construye la imagen usando la raíz del proyecto como contexto y el Dockerfile de la carpeta del servicio. |
| `container_name` | Da un nombre fijo y legible al contenedor (`subsonic-entradas`), útil para `docker logs` o `docker exec`. |
| `ports` | Publica el puerto del contenedor en la máquina anfitriona (`anfitrión:contenedor`). |
| `environment` | Variables de entorno que configuran el servicio, sobre todo las URLs de los demás microservicios. |
| `volumes` | Monta un volumen persistente donde el servicio guarda su base de datos SQLite. |
| `depends_on` | Indica el orden de arranque: el contenedor se inicia después de los servicios de los que depende. |
| `networks` | Conecta el contenedor a la red interna `subsonic-net`. |
| `restart: unless-stopped` | Si el contenedor se cae, Docker lo reinicia automáticamente, salvo que se haya parado a mano. |

### 5.2 Puertos

| Servicio | Contenedor | Puerto publicado | Acceso desde el navegador |
| --- | --- | --- | --- |
| frontend | `subsonic-frontend` | `8080 → 80` | http://localhost:8080 |
| entradas | `subsonic-entradas` | `8000 → 8000` | http://localhost:8000/docs |
| usuarios | `subsonic-usuarios` | `8001 → 8001` | http://localhost:8001/docs |
| escaleta | `subsonic-escaleta` | `8002 → 8002` | http://localhost:8002/docs |
| espacios | `subsonic-espacios` | `8003 → 8003` | http://localhost:8003/docs |
| merchandising | `subsonic-merchandising` | `8004 → 8004` | http://localhost:8004/docs |
| estadisticas | `subsonic-estadisticas` | `8005 → 8005` | http://localhost:8005/docs |

Hay que publicar los puertos de las APIs, y no solo el del front-end, porque el JavaScript de la web se ejecuta en el **navegador del usuario**. Es el navegador el que hace las peticiones a `http://127.0.0.1:800X/api`, así que esos puertos tienen que ser accesibles desde la máquina anfitriona. Así se mantienen las mismas URLs que en la Práctica 2 y no hubo que modificar el front-end.

### 5.3 Red y comunicación entre microservicios

```yaml
networks:
  subsonic-net:
    driver: bridge
```

Todos los contenedores están en la red `subsonic-net` de tipo **bridge**. Dentro de esta red Docker tiene un **DNS interno**: cada contenedor puede llegar a otro usando el nombre del servicio como nombre de host.

En local, los servicios se llamaban entre sí con `http://127.0.0.1:<puerto>`. Dentro de un contenedor, `127.0.0.1` es el propio contenedor y no la máquina anfitriona, así que esas URLs dejan de funcionar. Para resolverlo, cada servicio lee las URLs de los demás de **variables de entorno**. Si la variable no está definida, usa la de local, así que el mismo código funciona igual con `apis.bat` y con Docker. En el `docker-compose.yml` se les da el valor con el nombre del servicio:

| Servicio | Variables de entorno | Valor en Docker |
| --- | --- | --- |
| entradas | `URL_USUARIOS` | `http://usuarios:8001/api` |
| escaleta | `USUARIOS_URL`, `URL_USUARIOS` | `http://usuarios:8001/api` |
| | `ESPACIOS_URL`, `URL_ESPACIOS` | `http://espacios:8003/api` |
| espacios | `USUARIOS_URL` | `http://usuarios:8001/api` |
| | `ESCALETA_URL` | `http://escaleta:8002/api` |
| merchandising | `USUARIOS_URL` | `http://usuarios:8001/api` |
| estadisticas | `URL_USUARIOS` | `http://usuarios:8001/api` |
| | `URL_ENTRADAS` | `http://entradas:8000/api` |
| | `URL_ESCALETA` | `http://escaleta:8002/api` |
| | `URL_ESPACIOS` | `http://espacios:8003/api` |
| | `URL_MERCHANDISING` | `http://merchandising:8004/api` |

Por ejemplo, en `Entradas/main_entradas.py`:

```python
URL_USUARIOS = os.getenv("URL_USUARIOS", "http://127.0.0.1:8001/api")
```

Para qué usa cada servicio estas conexiones:

- **Entradas, Escaleta, Espacios y Merchandising → Usuarios**: validan el token de sesión de quien hace la petición (`/usuarios/sesion`) y comprueban su rol (administrador, proveedor...). Entradas consulta además los datos y los métodos de pago del usuario al comprar.
- **Escaleta ↔ Espacios**: la Escaleta comprueba que el escenario de una actuación existe y está disponible. Espacios consulta la Escaleta para calcular la disponibilidad de los espacios en una fecha y antes de modificar o eliminar un espacio que tiene actuaciones asignadas.
- **Estadísticas → todos**: Estadísticas no tiene base de datos propia. Calcula sus resultados pidiendo los datos a los demás microservicios.

### 5.4 Volúmenes y persistencia de las bases de datos

```yaml
volumes:
  usuarios_data:
  entradas_data:
  escaleta_data:
  espacios_data:
  merchandising_data:
```

Los datos de un contenedor se pierden cuando se elimina. Para que las bases de datos sobrevivan a un `docker compose down` o a una reconstrucción de las imágenes, cada servicio monta un **volumen con nombre** gestionado por Docker sobre la carpeta `data/` donde guarda su SQLite:

| Servicio | Volumen | Ruta en el contenedor | Fichero de base de datos |
| --- | --- | --- | --- |
| usuarios | `usuarios_data` | `/app/Usuarios/data` | `usuarios.sqlite3` |
| entradas | `entradas_data` | `/app/Entradas/data` | `entradas.sqlite3` |
| escaleta | `escaleta_data` | `/app/Escaleta/data` | `escaleta.sqlite3` |
| espacios | `espacios_data` | `/app/Espacios/data` | `espacios.sqlite3` |
| merchandising | `merchandising_data` | `/app/Merchandising/data` | `merchandising.sqlite3` |

Cada servicio calcula la ruta de su base de datos a partir de su propia carpeta (`<carpeta del servicio>/data/<nombre>.sqlite3`). Por eso basta con montar el volumen en esa carpeta. Si la base no existe, el servicio crea la carpeta y las tablas al arrancar. Además, la ruta se puede cambiar con las variables `USUARIOS_DB`, `ENTRADAS_DB`, `ESCALETA_DB`, `ESPACIOS_DB` y `MERCHANDISING_DB`.

Estadísticas y el front-end **no tienen volumen** porque no guardan datos.

Se usan **volúmenes con nombre** en vez de montar carpetas del proyecto (*bind mounts*) por varios motivos:

- Las bases de datos de desarrollo de cada miembro del grupo no se mezclan con las del despliegue.
- Docker se encarga de los permisos.
- El despliegue funciona igual en Windows, Linux y macOS.

### 5.5 Orden de arranque (`depends_on`)

| Servicio | Depende de |
| --- | --- |
| usuarios | — |
| entradas | usuarios |
| espacios | usuarios |
| escaleta | usuarios, espacios |
| merchandising | usuarios |
| estadisticas | usuarios, entradas, escaleta, espacios, merchandising |
| frontend | todos los microservicios |

**Usuarios** es el primero en arrancar porque todos los demás lo necesitan para autenticar. **Estadísticas** y el **front-end** son los últimos porque consumen al resto de servicios.

`depends_on` solo garantiza el **orden de arranque**, no que el servicio del que se depende esté ya listo para recibir peticiones. En esta arquitectura no es un problema, porque los servicios no llaman a los demás al arrancar, sino solo cuando reciben una petición. Además, `restart: unless-stopped` reinicia cualquier contenedor que falle.

### 5.6 Variables del administrador inicial

```yaml
  usuarios:
    environment:
      - SUBSONIC_ADMIN_EMAIL=admin@subsonic.com
      - SUBSONIC_ADMIN_PASSWORD=admin123
```

La primera vez que arranca, el servicio de Usuarios crea con estos datos una cuenta de **administrador**, que sirve para entrar en el panel de administración desde *Perfil*. Si la cuenta ya existe en el volumen, no se modifica ni su contraseña ni su rol. Estos valores son solo para el entorno de desarrollo y pruebas, y deben cambiarse en un despliegue real.

### 5.7 CORS

El front-end se sirve desde un origen (`http://localhost:8080`) distinto del de las APIs (`http://127.0.0.1:800X`). Por eso cada microservicio tiene configurado el middleware **CORS** de FastAPI para aceptar peticiones de `localhost` y `127.0.0.1` en cualquier puerto:

```python
app.add_middleware(
    CORSMiddleware,
    allow_origin_regex=r"https?://(localhost|127\.0\.0\.1)(:\d+)?",
    ...
)
```

Así la web funciona igual en el puerto 5500 de la Práctica 2 que en el 8080 del contenedor de Nginx.

---

## 6. Puesta en marcha

### 6.1 Requisitos

- **Docker Desktop** (Windows/macOS) o **Docker Engine con el plugin Compose** (Linux).
- Tener libres los puertos 8000–8005 y 8080. Si se están ejecutando los servicios en local con `apis.bat`, hay que pararlos antes.

### 6.2 Construir y arrancar

Desde la raíz del proyecto:

```bash
docker compose up --build -d
```

- `--build` construye (o reconstruye) las imágenes a partir de los Dockerfiles.
- `-d` arranca los contenedores en segundo plano.

### 6.3 Comprobar que todo funciona

```bash
docker compose ps
```

Los siete contenedores deben aparecer en estado `running` (o `Up`). Después:

1. Abrir **http://localhost:8080** y comprobar que carga la web del festival.
2. Ir a **Perfil** e iniciar sesión con el administrador (`admin@subsonic.com` / `admin123`).
3. Desde el panel de administración, crear un espacio, una actuación en la escaleta y un producto.
4. Registrar un usuario normal, comprar una entrada y un producto de merchandising.
5. Consultar las estadísticas desde el panel.
6. Opcionalmente, abrir la documentación Swagger de cada API en `http://localhost:800X/docs`.

### 6.4 Comandos útiles

| Comando | Para qué sirve |
| --- | --- |
| `docker compose logs -f` | Ver los logs de todos los servicios en tiempo real. |
| `docker compose logs -f usuarios` | Ver los logs de un servicio concreto. |
| `docker compose restart escaleta` | Reiniciar un servicio. |
| `docker compose up --build -d entradas` | Reconstruir y relanzar solo un servicio tras cambiar su código. |
| `docker compose down` | Parar y eliminar los contenedores y la red. **Los datos se conservan** en los volúmenes. |
| `docker compose down -v` | Lo mismo, pero borrando también los volúmenes, es decir, **todas las bases de datos**. |
| `docker volume ls` | Listar los volúmenes creados. |
| `docker exec -it subsonic-usuarios sh` | Abrir una terminal dentro de un contenedor. |

---

## 7. Resumen

- Se ha creado **un Dockerfile por componente**: seis microservicios FastAPI sobre `python:slim` y el front-end sobre `nginx:alpine`.
- Un único **`docker-compose.yml`** construye y levanta la arquitectura completa:
  - una **red interna** (`subsonic-net`) por la que los servicios se comunican usando su nombre;
  - **variables de entorno** que adaptan las URLs entre servicios sin tocar el código;
  - **cinco volúmenes** que hacen persistentes las bases de datos SQLite;
  - la **publicación de puertos** para el navegador;
  - el **orden de arranque** y el **reinicio automático** de los contenedores.
- Toda la aplicación se despliega con un solo comando: `docker compose up --build -d`.