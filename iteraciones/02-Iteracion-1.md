# Iteración 1 – Estructura general

## Paso 1 – Insumos
Drivers de la [página 1](01-Analisis-y-drivers). Sistema greenfield: no hay arquitectura previa.

## Paso 2 – Objetivo
Definir la estructura general del sistema. **Drivers:** CRN-1, QA-4 (escalabilidad), CON-1 (web + móvil).

## Paso 3 – Elementos a refinar
El sistema completo.

## Paso 4 – Conceptos de diseño

| Driver | Alternativa | Pros | Contras | Elegida |
|---|---|---|---|---|
| CRN-1, QA-4 | Monolito en capas | Simple | Escala todo junto; si falla una parte, se cae todo | ✘ |
| CRN-1, QA-4 | **Microservicios + bus de eventos** | Cada parte escala y falla por separado | Más piezas para operar | ✔ |
| QA-4 | Máquinas virtuales | Simples | Escalan lento | ✘ |
| QA-4 | **Contenedores con autoescalado en 3 zonas** | Agregan réplicas solos y reemplazan las caídas | Hay que aprender Kubernetes | ✔ |

> **Aclaración:** elegimos microservicios porque la **ingesta** (leer correos y APIs todo el tiempo) y la **lectura del panel** (picos de usuarios) tienen cargas muy distintas, y conviene escalarlas por separado (QA-4).

## Paso 5 – Instanciación

| Elemento | Responsabilidad | Táctica |
|---|---|---|
| API Gateway | Entrada única para web y móvil (CON-1) | *Use an Intermediary* |
| Servicios de ingesta | Traer reservas del correo y de terceros | — |
| Itinerary Service | Guardar viajes y reservas (fuente de verdad) | — |
| Servicios de lectura | Servir el panel | — |
| Bus de eventos (Kafka) | Comunicar a los servicios sin que dependan entre sí | Pub-sub |
| Kubernetes en 3 zonas | Ejecutar, replicar y escalar los servicios | *Increase Resources*, *Active Redundancy* |

## Paso 6 – Vistas y decisiones

**Vista C&C**

```mermaid
flowchart LR
    C["Web / Móvil"] -- HTTPS --> GW["API Gateway"]
    GW --> R["Servicios de lectura"]
    GW --> IT["Itinerary Service"]
    IN["Servicios de ingesta"] -. eventos .-> K{{"Kafka"}}
    K -. eventos .-> IT
    IT -. eventos .-> K
    K -. eventos .-> R
```

**Leyenda:** rectángulo = componente; hexágono = bus de eventos; flecha llena = llamada sincrónica; flecha punteada = evento asincrónico.

**Decisiones:** [ADR-0001](ADR-0001-microservicios-y-eventos), [ADR-0002](ADR-0002-contenedores-multi-zona).

## Paso 7 – Análisis

| Driver | Estado |
|---|---|
| CRN-1 | Cubierto |
| CON-1 | Cubierto |
| QA-4 | Parcial (falta el panel, en la iteración 3) |

**Tradeoff:** ganamos escalabilidad, pero el sistema es más complejo de operar y los datos entre servicios quedan "eventualmente consistentes" (tardan unos segundos en propagarse).
