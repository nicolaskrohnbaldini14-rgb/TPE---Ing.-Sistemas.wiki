# Iteración 3 – Panel de viajes

## Paso 1 – Insumos
Las iteraciones 1 y 2. Itinerary ya publica cada cambio como evento.

## Paso 2 – Objetivo
Diseñar la lectura del panel para que responda rápido en web y en móvil aun en picos, aprovechar el GPS del móvil, y resolver la gestión manual, el archivado y la analítica.
**Drivers:** UC-1, UC-5, UC-6, UC-8, QA-2, QA-3, QA-5, QA-11, CRN-2.

## Paso 3 – Elementos a refinar
Módulos de lectura, Itinerary y API Gateway.

## Paso 4 – Conceptos de diseño

**Decisión 1 – Cómo leer el panel rápido** (UC-1, QA-2, QA-5)

| Alternativa | Táctica / patrón | Pros | Contras | Elegida |
|---|---|---|---|---|
| Armar el panel consultando la base de Itinerary en cada pedido | — | No agrega nada nuevo | Consultas pesadas justo en los picos | ✘ |
| Una caché (Redis) delante de la base que guarda las consultas recientes | *Maintain Multiple Copies of Data* (caché) | Muy rápida cuando el dato está en la caché | En una disrupción cambian muchas reservas a la vez y la caché se vacía justo en el pico | ✘ |
| **Vista precalculada del panel por usuario (CQRS), actualizada por eventos** | Patrón *CQRS* + *Maintain Multiple Copies of Data* + *Reduce Computational Overhead* | Leer el panel es una sola lectura; escala fácil | Tarda unos segundos en reflejar un cambio | ✔ |

**Decisión 2 – Primer contenido rápido en el móvil** (QA-3)

| Alternativa | Táctica / patrón | Pros | Contras | Elegida |
|---|---|---|---|---|
| Pedir el panel completo al servidor cada vez que se abre la app | — | Siempre muestra el dato más nuevo | Con mala señal tarda en mostrar algo | ✘ |
| Una API reducida para móvil que manda solo lo necesario | *Reduce Computational Overhead* (patrón *Backend for Frontend*) | Viajan menos datos por la red | Hay que mantener otra API, y sigue dependiendo de la red | ✘ |
| **La app guarda el último panel y lo muestra al abrir; después lo actualiza** | *Maintain Multiple Copies of Data* (caché en el cliente) | El primer contenido aparece al instante | Puede mostrar datos de hace un rato | ✔ |

**Decisión 3 – Dónde corre la analítica** (CRN-2, UC-8)

| Alternativa | Táctica / patrón | Pros | Contras | Elegida |
|---|---|---|---|---|
| Que el equipo de datos consulte las bases del sistema | — | Datos al instante | Sus consultas pesadas frenan a los usuarios | ✘ |
| Una réplica de la base solo para analítica | *Maintain Multiple Copies of Data* (réplica de lectura) | Aísla la carga | El formato no está pensado para análisis (tablas operativas) | ✘ |
| **Copiar los eventos a una base analítica separada** | *Maintain Multiple Copies of Data* (modelo para análisis) + pub-sub | No afecta a los usuarios | Los datos llegan con unos minutos de atraso | ✔ |

**Decisión 4 – Cómo aprovechar el GPS del móvil** (QA-11, CON-1)

| Alternativa | Táctica / patrón | Pros | Contras | Elegida |
|---|---|---|---|---|
| Solo una web adaptada al celular | — | Un único código para todo | El acceso al GPS y a las notificaciones es limitado | ✘ |
| Dos apps nativas (una para iOS y otra para Android) | — (un código por plataforma) | Acceso completo al GPS y a todo el celular | Dos códigos para mantener | ✘ |
| **Una app multiplataforma (por ej. Flutter o React Native)** | *Abstract Common Services* (una capa común sobre iOS y Android) | Un solo código para iOS y Android, con acceso al GPS y a las notificaciones | Algo menos fluida que una app nativa | ✔ |

> **Aclaración (tácticas):** la vista precalculada, la caché de la app y la base analítica aplican *Maintain Multiple Copies of Data*. Es "precalcular el panel una vez" en lugar de "armarlo cada vez que alguien lo pide". Para los picos (QA-5) se suma el autoescalado de la iteración 1 (*Maintain Multiple Copies of Computations*).

**UC-5 y UC-6:** la carga manual entra directo a Itinerary, que publica el cambio como cualquier otro. El archivado es una tarea programada dentro de Itinerary que archiva los viajes ya terminados.

## Paso 5 – Instanciación

| Elemento | Responsabilidad | QA | Táctica |
|---|---|---|---|
| Dashboard Query | Mantener y servir un documento de panel por usuario | QA-2, QA-5 | Patrón *CQRS* + *Reduce Computational Overhead* |
| View Store | Base clave-valor con el panel de cada usuario | QA-2 | *Maintain Multiple Copies of Data* |
| App móvil (multiplataforma) | Mostrar el último panel guardado al abrir y usar el GPS para indicar cómo llegar a la próxima reserva | QA-3, QA-11 | *Maintain Multiple Copies of Data* + *Abstract Common Services* |
| Itinerary | Carga manual (UC-5) y archivado automático (UC-6) | — | *Schedule Resources* (tarea programada de archivado) |
| Notification | Avisar al usuario cuando cambia una reserva (cierra QA-1) | QA-1 | Pub-sub |
| Data Warehouse | Base separada para las consultas analíticas | CRN-2 | *Maintain Multiple Copies of Data* |

## Paso 6 – Vistas y decisiones

**Vista C&C – Lectura**

```mermaid
flowchart LR
    C["Web / Móvil"] --> GW["API Gateway"]
    GW -- "ver panel" --> DQ["Dashboard Query"]
    DQ --> VS[("View Store")]
    GW -- "carga manual" --> IT["Itinerary"]
    IT -. cambio .-> K{{"Bus de eventos interno"}}
    K -.-> DQ
    K -.-> NO["Notification"] -. push .-> C
    K -.-> DW[("Data Warehouse")]
```

**Secuencia – Abrir el panel (QA-2)**

```mermaid
sequenceDiagram
    participant U as Viajero
    participant GW as Gateway
    participant DQ as Dashboard Query
    participant VS as View Store
    U->>GW: GET /dashboard
    GW->>DQ: panel del usuario
    DQ->>VS: leer por userId
    VS-->>DQ: documento del panel
    DQ-->>U: panel (una sola lectura)
```

**Documentación de decisiones:** [ADR-0005](ADR-0005-vista-precalculada-del-panel), [ADR-0006](ADR-0006-analitica-separada), [ADR-0012](ADR-0012-cache-del-panel-en-la-app), [ADR-0013](ADR-0013-app-multiplataforma).

## Paso 7 – Análisis

| Driver | Estado |
|---|---|
| UC-1, UC-5, UC-6, UC-8 | Cubiertos |
| QA-1 | Parcial: con aviso push el cambio llega en segundos (aviso → filtro → parser → Itinerary → panel), muy por debajo de 5 min. Pero con proveedores sin webhooks depende de cada cuánto se los consulta, y eso tiene límites de pedidos. |
| QA-2 | Cubierto: leer el panel es una sola consulta a la vista precalculada. En el prototipo, una prueba de carga local dio p95 de 35 ms con 50 pedidos en paralelo, muy por debajo de 800 ms ([detalle](07-Prototipo)) |
| QA-3, QA-11, CRN-2 | Cubiertos |
| QA-5 | Parcial: el panel es una sola lectura y las réplicas escalan, pero falta asegurar que no se pierdan eventos (iteración 4) y medirlo con una prueba de carga. |

**Tradeoff:** performance contra consistencia: el panel puede tardar unos segundos en mostrar un cambio. Es aceptable porque QA-1 da 5 minutos.

**Kanban de drivers (al cierre de la iteración 3)**

| No abordado | Parcialmente abordado | Abordado |
|---|---|---|
| UC-9, UC-10<br>QA-8, QA-9, QA-12, QA-13, QA-14<br>CON-3<br>CRN-3 | QA-1, QA-4, QA-5 | UC-1, UC-2, UC-3, UC-4, UC-5, UC-6, UC-7, UC-8<br>QA-2, QA-3, QA-6, QA-7, QA-10, QA-11<br>CON-1, CON-2<br>CRN-1, CRN-2 |
