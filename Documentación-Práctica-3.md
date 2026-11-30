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
├