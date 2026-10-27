# Iteración 2 – Ingesta de reservas

## Paso 1 – Insumos
La estructura de la [Iteración 1](02-Iteracion-1).

## Paso 2 – Objetivo
Diseñar cómo entran las reservas (por correo y por terceros) para que los cambios lleguen en ≤ 5 min y se puedan sumar proveedores y medios de transporte nuevos.
**Drivers:** UC-2, UC-3, UC-4, UC-7, QA-1, QA-6, QA-7, QA-10, CON-2.

## Paso 3 – Elementos a refinar
Módulos de ingesta e Itinerary.

## Paso 4 – Conceptos de diseño

**Decisión 1 – Cómo enterarse de los correos nuevos** (UC-2, QA-1, QA-7)

| Alternativa | Táctica / patrón | Pros | Contras | Elegida |
|---|---|---|---|---|
| Revisar todos los buzones cada pocos minutos | *Schedule Resources* (consulta periódica) | Funciona con cualquier proveedor | Muchísimas consultas, y los proveedores las limitan | ✘ |
| Que el usuario reenvíe sus correos a una casilla de Trotamundos | — (carga manual) | Muy simple; no hace falta acceder al buzón | No es automático: no cumple UC-2 | ✘ |
| **Aviso del proveedor de correo (push), con revisión periódica solo si no hay aviso** | Patrón pub-sub + *Adhere to Standards* (APIs de Gmail y Outlook) | Se entera en segundos | Dos mecanismos para mantener | ✔ |

**Decisión 2 – Qué correos procesar** (UC-3, QA-1)

| Alternativa | Táctica / patrón | Pros | Contras | Elegida |
|---|---|---|---|---|
| Procesar todos los correos | — | No se pierde ninguna reserva | Se procesan millones de correos que no son de viajes | ✘ |
| Leer cada correo entero y clasificarlo por su contenido | *Introduce Concurrency* (procesar en paralelo) | Detecta reservas de remitentes nuevos | Caro, y más invasivo con la privacidad: se lee todo el buzón | ✘ |
| **Filtrar por remitente (whitelist) antes de leer el correo entero** | *Limit Event Response* | Se procesan solo los correos de viaje | Se puede escapar un remitente desconocido | ✔ |

**Decisión 3 – Cómo hablar con proveedores de formatos distintos** (UC-4, UC-7, QA-6, QA-10, CON-2)

| Alternativa | Táctica / patrón | Pros | Contras | Elegida |
|---|---|---|---|---|
| Que cada módulo entienda el formato de cada proveedor | — (acoplamiento directo) | Nada intermedio | Un cambio externo rompe varios módulos | ✘ |
| Usar un agregador comercial que ya unifica a los proveedores | *Use an Intermediary* (externo) | Menos integraciones propias | Se paga por consulta y dependemos de un solo proveedor | ✘ |
| **Un adaptador por proveedor + un modelo común de reserva** | *Use an Intermediary* + *Tailor Interface* + *Defer Binding* (plugins por medio de transporte) | El núcleo conoce un solo formato; un proveedor o un medio nuevo = un módulo nuevo | Una traducción más | ✔ |

> **Aclaración (tácticas):** el filtro por whitelist es *Limit Event Response*: se descarta lo que no sirve antes de gastar en procesarlo. El adaptador es *Use an Intermediary* + *Tailor Interface*, y cada medio de transporte entra como un plugin (*Defer Binding*). Con los terceros pasa lo mismo que con el correo: si el proveedor avisa por webhook se usa eso, y si no, se le consulta seguido para los viajes próximos.

## Paso 5 – Instanciación

| Elemento | Responsabilidad | QA | Tácticas |
|---|---|---|---|
| Mail Connector | Recibir avisos de correo nuevo, filtrar por whitelist y bajar solo los correos de viaje | UC-2, UC-3, QA-1, QA-7 | *Limit Event Response* + pub-sub |
| Email Parser | Extraer la reserva del correo y pasarla al modelo común | UC-2, QA-7 | *Tailor Interface* |
| Partner Integration | Un adaptador por proveedor (aerolínea, hotel, rentadora, agencia): recibe webhooks o consulta, y traduce al modelo común | UC-4, UC-7, QA-6, QA-10 | *Use an Intermediary* + *Tailor Interface* + *Defer Binding* |
| Itinerary | Recibir la reserva, evitar duplicados (por código de confirmación), asignarla a un viaje y publicar el cambio | QA-1 | Pub-sub (publica el cambio en el bus) |

## Paso 6 – Vistas y decisiones

**Vista C&C – Ingesta**

```mermaid
flowchart LR
    GM[["Correo"]] -. aviso .-> MC["Mail Connector<br/>(filtro whitelist)"]
    MC -. correo de viaje .-> K{{"Bus de eventos interno"}}
    K -.-> EP["Email Parser"]
    EP -. reserva .-> K
    PR[["Proveedores / agencia"]] <--> PI["Partner Integration<br/>(adaptadores)"]
    PI -. reserva .-> K
    K -. reserva .-> IT["Itinerary"]
    IT --> DB[("Itinerary DB")]
    IT -. cambio .-> K
```

**Leyenda:** igual que en la iteración 1. Doble borde = sistema externo; cilindro = base de datos.

**Secuencia – Cancelación de un vuelo (QA-1)**

```mermaid
sequenceDiagram
    participant AL as Aerolínea
    participant PI as Partner Integration
    participant K as Bus de eventos
    participant IT as Itinerary
    AL->>PI: webhook: vuelo cancelado
    PI->>PI: traduce al modelo común
    PI->>K: reserva actualizada
    K->>IT: consume
    IT->>IT: actualiza la reserva
    IT->>K: publica el cambio (lo toma el panel, iteración 3)
```

**Documentación de decisiones:** [ADR-0003](ADR-0003-correo-push-y-whitelist), [ADR-0004](ADR-0004-adaptadores-y-modelo-comun).

## Paso 7 – Análisis

| Driver | Estado |
|---|---|
| UC-2, UC-3, UC-4, UC-7 | Cubiertos |
| QA-6, QA-7, QA-10, CON-2 | Cubiertos |
| QA-1 | Parcial (falta mostrar el cambio en el panel, en la iteración 3) |

**Tradeoff:** los adaptadores mejoran la interoperabilidad y la evolucionabilidad, a cambio de una traducción más (milisegundos, nada frente a 5 min).
**Riesgo:** si un proveedor no tiene webhooks, cumplir los 5 min depende de consultarlo seguido, y eso tiene límites de pedidos.

**Kanban de drivers (al cierre de la iteración 2)**

| No abordado | Parcialmente abordado | Abordado |
|---|---|---|
| UC-1, UC-5, UC-6, UC-8<br>QA-2, QA-3, QA-8, QA-9, QA-11, QA-12<br>CON-3<br>CRN-2 | QA-1, QA-4, QA-5 | UC-2, UC-3, UC-4, UC-7<br>QA-6, QA-7, QA-10<br>CON-1, CON-2<br>CRN-1 |
