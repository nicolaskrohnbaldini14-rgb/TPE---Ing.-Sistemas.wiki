# Iteración 3 – Panel de viajes

## Paso 1 – Insumos
Las iteraciones 1 y 2. Itinerary ya publica cada cambio como evento.

## Paso 2 – Objetivo
Diseñar la lectura del panel para que responda rápido aun en picos, y resolver la gestión manual, el archivado y la analítica.
**Drivers:** UC-1, UC-5, UC-6, UC-8, QA-2, QA-4, CRN-2.

## Paso 3 – Elementos a refinar
Servicios de lectura, Itinerary Service y API Gateway.

## Paso 4 – Conceptos de diseño

| Driver | Alternativa | Pros | Contras | Elegida |
|---|---|---|---|---|
| QA-2, QA-4 | Armar el panel consultando la base de Itinerary en cada pedido | No agrega nada nuevo | Consultas pesadas justo en los picos | ✘ |
| QA-2, QA-4 | **Vista precalculada del panel por usuario (CQRS), actualizada por eventos** | Leer el panel es una sola lectura; escala fácil | Tarda unos segundos en reflejar un cambio | ✔ |
| QA-2 (móvil) | **La app guarda el último panel y lo muestra al abrir; después lo actualiza** | El primer contenido aparece al instante | Puede mostrar datos de hace un rato | ✔ |
| CRN-2, UC-8 | Que el equipo de datos consulte las bases del sistema | Datos al instante | Sus consultas pesadas frenan a los usuarios | ✘ |
| CRN-2, UC-8 | **Copiar los eventos a una base analítica separada** | No afecta a los usuarios | Los datos llegan con unos minutos de atraso | ✔ |

> **Aclaración (tácticas):** la vista precalculada y la base analítica aplican *Maintain Multiple Copies of Data*. Es "precalcular el panel una vez" en lugar de "armarlo cada vez que alguien lo pide". Para los picos (QA-4) se suma el autoescalado de la iteración 1 (*Increase Resources*).

**UC-5 y UC-6:** la carga manual entra directo a Itinerary, que publica el cambio como cualquier otro. El archivado es una tarea programada dentro de Itinerary que archiva los viajes ya terminados.

## Paso 5 – Instanciación

| Elemento | Responsabilidad | QA |
|---|---|---|
| Dashboard Query | Mantener y servir un documento de panel por usuario | QA-2, QA-4 |
| View Store | Base clave-valor con el panel de cada usuario | QA-2 |
| Itinerary Service | Carga manual (UC-5) y archivado automático (UC-6) | — |
| Notification Service | Avisar al usuario cuando cambia una reserva (cierra QA-1) | QA-1 |
| Data Warehouse | Base separada para las consultas analíticas | CRN-2 |

## Paso 6 – Vistas y decisiones

**Vista C&C – Lectura**

```mermaid
flowchart LR
    C["Web / Móvil"] --> GW["API Gateway"]
    GW -- "ver panel" --> DQ["Dashboard Query"]
    DQ --> VS[("View Store")]
    GW -- "carga manual" --> IT["Itinerary"]
    IT -. cambio .-> K{{"Kafka"}}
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

**Decisiones:** [ADR-0005](ADR-0005-vista-precalculada-del-panel), [ADR-0006](ADR-0006-analitica-separada).

## Paso 7 – Análisis

| Driver | Estado |
|---|---|
| UC-1, UC-5, UC-6, UC-8 | Cubiertos |
| QA-1 | Cubierto (el cambio llega al panel y se notifica) |
| QA-2, QA-4, CRN-2 | Cubiertos |

**Tradeoff:** performance contra consistencia: el panel puede tardar unos segundos en mostrar un cambio. Es aceptable porque QA-1 da 5 minutos.
