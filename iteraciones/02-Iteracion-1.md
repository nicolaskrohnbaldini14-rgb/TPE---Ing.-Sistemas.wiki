# Iteración 1 – Estructura general

## Paso 1 – Insumos
Drivers de la [página 1](01-Analisis-y-drivers).
Sistema greenfield: no hay arquitectura previa.

## Paso 2 – Objetivo
Definir la estructura general del sistema. **Drivers:** CRN-1, QA-5 (Escalabilidad), CON-1 (Web + Móvil), QA-4 (Disponibilidad)

## Paso 3 – Elementos a refinar
El sistema completo.

## Paso 4 – Conceptos de diseño

**Decisión 1 – Estilo general** (CRN-1, QA-5)

| Alternativa | Táctica / patrón | Pros | Contras | Elegida |
|---|---|---|---|---|
| Monolito en capas | Patrón *Layers* | Simple de construir y desplegar | Todo el código queda mezclado en tres capas: agregar un medio de transporte toca todo (QA-10) | ✘ |
| **Monolito modular + bus de eventos interno** | *Encapsulate* + *Use an Intermediary* (pub-sub) | Un solo programa: simple de desarrollar y operar; los módulos tienen fronteras claras; si hace falta, se puede partir después | Las réplicas escalan juntas: no se puede escalar la ingesta aparte del panel | ✔ |
| Microservicios + bus de eventos | Patrón *Microservices* + pub-sub | Cada parte escala y falla por separado | Muchas piezas para operar y monitorear; demasiado para una startup que arranca | ✘ |

**Decisión 2 – Dónde corre el sistema** (QA-5, QA-4)

| Alternativa | Táctica / patrón | Pros | Contras | Elegida |
|---|---|---|---|---|
| Un solo servidor grande | *Increase Resources* (vertical) | Lo más simple | Tiene un techo de capacidad, y si se cae, se cae todo | ✘ |
| Máquinas virtuales con autoescalado | *Maintain Multiple Copies of Computations* | Simples de entender | Escalan lento (tardan minutos en arrancar) | ✘ |
| **Contenedores con autoescalado en 3 zonas** | *Maintain Multiple Copies of Computations* + *Active Redundancy* | Agregan réplicas del monolito solos y reemplazan las caídas | Hay que aprender Kubernetes | ✔ |

> **Aclaración:** elegimos el monolito modular porque es una startup: un solo programa es mucho más simple de construir y operar, y los módulos mantienen separadas las responsabilidades. Para soportar los picos (QA-5) se corren **varias réplicas iguales del monolito** y se agregan más cuando sube el tráfico (*Maintain Multiple Copies of Computations*). Al estar en 3 zonas, si se cae una, las otras siguen atendiendo (*Active Redundancy*, QA-4). El costo es que no se puede escalar solo la ingesta: se escala todo junto. En la Iteración 4 esto se mitiga desplegando el mismo programa en dos roles, web y procesamiento (ADR-0021).

## Paso 5 – Instanciación y designación de responsabilidades

| Elemento | Responsabilidad | Táctica |
|---|---|---|
| API Gateway | Entrada única para web y móvil (CON-1) | *Use an Intermediary* |
| Módulos de ingesta | Traer reservas del correo y de terceros | *Encapsulate* |
| Módulo Itinerary | Guardar viajes y reservas (fuente de verdad) | *Encapsulate* |
| Módulos de lectura | Servir el panel | *Encapsulate* |
| Bus de eventos interno | Comunicar a los módulos sin que dependan entre sí | Pub-sub |
| Kubernetes en 3 zonas | Ejecutar, replicar y escalar las réplicas del monolito | *Maintain Multiple Copies of Computations*, *Active Redundancy* |

## Paso 6 – Vistas y decisiones

**Vista C&C**

```mermaid
flowchart LR
    C["Web / Móvil"] -- HTTPS --> GW["API Gateway"]
    subgraph MON["Trotamundos – monolito modular (×N réplicas)"]
      R["Módulos de lectura"]
      IT["Itinerary"]
      IN["Módulos de ingesta"]
      K{{"Bus de eventos interno"}}
    end
    GW --> R
    GW --> IT
    IN -. eventos .-> K
    K -. eventos .-> IT
    IT -. eventos .-> K
    K -. eventos .-> R
```

**Leyenda:** recuadro exterior = el desplegable (un solo programa, replicado N veces); rectángulo = módulo; hexágono = bus de eventos interno; flecha llena = llamada sincrónica; flecha punteada = evento asincrónico.

**Documentación de decisiones:** [ADR-0001](ADR-0001-monolito-modular), [ADR-0002](ADR-0002-contenedores-multi-zona).

## Paso 7 – Análisis

| Driver | Estado |
|---|---|
| CRN-1 | Cubierto |
| CON-1 | Cubierto |
| QA-5 | Parcial (falta el panel, en la iteración 3) |
| QA-4 | Parcial (réplicas en 3 zonas; faltan las regiones, en la iteración 4) |

**Tradeoff:** ganamos simplicidad de desarrollo y operación, pero perdemos la posibilidad de escalar o aislar fallas por módulo: si un módulo consume muchos recursos, afecta a los demás en esa réplica.

**Kanban de drivers (al cierre de la iteración 1)**

| No abordado | Parcialmente abordado | Abordado |
|---|---|---|
| UC-1, UC-2, UC-3, UC-4, UC-5, UC-6, UC-7, UC-8, UC-9, UC-10<br>QA-1, QA-2, QA-3, QA-6, QA-7, QA-8, QA-9, QA-10, QA-11, QA-12, QA-13, QA-14<br>CON-2, CON-3<br>CRN-2, CRN-3 | QA-4, QA-5 | CRN-1<br>CON-1 |
