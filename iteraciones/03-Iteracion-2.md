# Iteración 2 – Ingesta de reservas

## Paso 1 – Insumos
La estructura de la [Iteración 1](02-Iteracion-1).

## Paso 2 – Objetivo
Diseñar cómo entran las reservas (por correo y por terceros) para que los cambios lleguen en ≤ 5 min y se puedan sumar proveedores y medios de transporte nuevos.
**Drivers:** UC-2, UC-3, UC-4, UC-7, QA-1, QA-5, QA-7, CON-2.

## Paso 3 – Elementos a refinar
Servicios de ingesta e Itinerary Service.

## Paso 4 – Conceptos de diseño

| Driver | Alternativa | Pros | Contras | Elegida |
|---|---|---|---|---|
| UC-2, QA-1 | Revisar todos los buzones cada pocos minutos | Funciona con cualquier proveedor | Muchísimas consultas, y los proveedores las limitan | ✘ |
| UC-2, QA-1 | **Aviso del proveedor de correo (push), con revisión periódica solo si no hay aviso** | Se entera en segundos | Dos mecanismos para mantener | ✔ |
| UC-3, QA-1 | **Filtrar por remitente (whitelist) antes de leer el correo entero** | Se procesan solo los correos de viaje | Se puede escapar un remitente desconocido | ✔ |
| QA-5, QA-7 | Cada servicio entiende el formato de cada proveedor | Nada intermedio | Un cambio externo rompe varios servicios | ✘ |
| QA-5, QA-7 | **Un adaptador por proveedor + un modelo común de reserva** | El núcleo conoce un solo formato; un proveedor o un medio nuevo = un módulo nuevo | Una traducción más | ✔ |

> **Aclaración (tácticas):** el filtro por whitelist es *Limit Event Response*: se descarta lo que no sirve antes de gastar en procesarlo. El adaptador es *Use an Intermediary* + *Tailor Interface*, y cada medio de transporte entra como un plugin (*Defer Binding*). Con los terceros pasa lo mismo que con el correo: si el proveedor avisa por webhook se usa eso, y si no, se le consulta seguido para los viajes próximos.

## Paso 5 – Instanciación

| Elemento | Responsabilidad | QA |
|---|---|---|
| Mail Connector | Recibir avisos de correo nuevo, filtrar por whitelist y bajar solo los correos de viaje | UC-2, UC-3, QA-1 |
| Email Parser | Extraer la reserva del correo y pasarla al modelo común | UC-2, QA-5 |
| Partner Integration | Un adaptador por proveedor (aerolínea, hotel, rentadora, agencia): recibe webhooks o consulta, y traduce al modelo común | UC-4, UC-7, QA-5, QA-7 |
| Itinerary Service | Recibir la reserva, evitar duplicados (por código de confirmación), asignarla a un viaje y publicar el cambio | QA-1 |

## Paso 6 – Vistas y decisiones

**Vista C&C – Ingesta**

```mermaid
flowchart LR
    GM[["Correo"]] -. aviso .-> MC["Mail Connector<br/>(filtro whitelist)"]
    MC -. correo de viaje .-> K{{"Kafka"}}
    K -.-> EP["Email Parser"]
    EP -. reserva .-> K
    PR[["Proveedores / agencia"]] <--> PI["Partner Integration<br/>(adaptadores)"]
    PI -. reserva .-> K
    K -. reserva .-> IT["Itinerary Service"]
    IT --> DB[("Itinerary DB")]
    IT -. cambio .-> K
```

**Leyenda:** igual que en la iteración 1. Doble borde = sistema externo; cilindro = base de datos.

**Secuencia – Cancelación de un vuelo (QA-1)**

```mermaid
sequenceDiagram
    participant AL as Aerolínea
    participant PI as Partner Integration
    participant K as Kafka
    participant IT as Itinerary
    AL->>PI: webhook: vuelo cancelado
    PI->>PI: traduce al modelo común
    PI->>K: reserva actualizada
    K->>IT: consume
    IT->>IT: actualiza la reserva
    IT->>K: publica el cambio (lo toma el panel, iteración 3)
```

**Decisiones:** [ADR-0003](ADR-0003-correo-push-y-whitelist), [ADR-0004](ADR-0004-adaptadores-y-modelo-comun).

## Paso 7 – Análisis

| Driver | Estado |
|---|---|
| UC-2, UC-3, UC-4, UC-7 | Cubiertos |
| QA-5, QA-7 | Cubiertos |
| QA-1 | Parcial (falta mostrar el cambio en el panel, en la iteración 3) |

**Tradeoff:** los adaptadores mejoran la interoperabilidad y la evolucionabilidad, a cambio de una traducción más (milisegundos, nada frente a 5 min).
**Riesgo:** si un proveedor no tiene webhooks, cumplir los 5 min depende de consultarlo seguido, y eso tiene límites de pedidos.
