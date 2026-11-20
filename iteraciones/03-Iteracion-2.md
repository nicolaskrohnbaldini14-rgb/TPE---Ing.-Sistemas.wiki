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

**Decisión 4 – Cómo tolerar fallas y límites de los sistemas externos** (QA-1, QA-6, CON-2)

| Alternativa | Táctica / patrón | Pros | Contras | Elegida |
|---|---|---|---|---|
| Reintentar enseguida hasta que responda | *Retry* (sin espera) | Simple | Si el proveedor está caído o saturado, lo empeora, y nos puede bloquear por exceso de pedidos | ✘ |
| Descartar el mensaje o la consulta si falla | — | No suma lógica | Se pierden reservas y cambios: rompe QA-1 y QA-6 | ✘ |
| **Reintentos con espera creciente + circuit breaker por proveedor + respetar sus límites de pedidos + bandeja para revisar lo que no se entiende** | *Retry* + patrón *Circuit Breaker* + *Manage Work Requests* | No se pierden mensajes, no saturamos al proveedor, y un proveedor caído no frena a los demás | Más lógica para configurar; mientras un proveedor está caído, sus cambios se demoran | ✔ |

> **Aclaración:** el *circuit breaker* funciona como una llave térmica. Si las llamadas a un proveedor fallan muchas veces seguidas, se deja de llamarlo por un rato (el circuito "se abre") y después se prueba de nuevo. Así no gastamos recursos ni pedidos en un proveedor caído. Esta decisión está registrada en el ADR-0011.

## Paso 5 – Instanciación

| Elemento | Responsabilidad | QA | Tácticas |
|---|---|---|---|
| Mail Connector | Recibir avisos de correo nuevo, filtrar por whitelist y bajar solo los correos de viaje | UC-2, UC-3, QA-1, QA-7 | *Limit Event Response* + pub-sub |
| Email Parser | Extraer la reserva del correo y pasarla al modelo común | UC-2, QA-7 | *Tailor Interface* |
| Partner Integration | Un adaptador por proveedor (aerolínea, hotel, rentadora, agencia): recibe webhooks o consulta, y traduce al modelo común | UC-4, UC-7, QA-6, QA-10 | *Use an Intermediary* + *Tailor Interface* + *Defer Binding* |
| Itinerary | Recibir la reserva, evitar duplicados (por código de confirmación), asignarla a un viaje y publicar el cambio | QA-1 | Pub-sub (publica el cambio en el bus) |
| Cliente de sistemas externos (dentro de Mail Connector y Partner Integration) | Hacer las llamadas a los sistemas externos: reintentar con espera creciente, cortar por proveedor si falla seguido, respetar sus límites de pedidos y mandar a revisión lo que no se entiende | QA-1, QA-6, CON-2 | *Retry* + *Circuit Breaker* + *Manage Work Requests* |

**Interfaces requeridas** (lo que necesitamos de los sistemas externos y qué hacemos si fallan)

| Sistema externo | Qué nos da / qué le pedimos | Límites y condiciones | Si falla |
|---|---|---|---|
| Proveedores de correo (Gmail, Outlook) – usa Mail Connector | Nos avisa cuando llega un correo nuevo; le pedimos el remitente y, si pasa el filtro, el correo entero. Acceso por OAuth de solo lectura (ADR-0008) | Cantidad de pedidos limitada por usuario y por aplicación; las suscripciones de aviso vencen y hay que renovarlas | Error temporal o "demasiados pedidos": reintento con espera creciente. Permiso vencido o revocado: el buzón queda desconectado y se avisa al usuario. Si dejan de llegar avisos: revisión periódica del buzón |
| Aerolíneas, hoteles y rentadoras – usa Partner Integration | Nos mandan webhooks firmados con reservas y cambios; a los que no tienen webhooks les consultamos la reserva por código | Cada proveedor fija cuántos pedidos por minuto acepta; cada uno tiene su formato | Sin respuesta, error del servidor o "demasiados pedidos": reintento con espera creciente; si falla muchas veces seguidas, se abre el circuit breaker de ese proveedor. Mensaje que no se entiende: va a la bandeja de revisión sin frenar el resto. Firma inválida: se rechaza |
| Agencia de viajes – usa Partner Integration | Le abrimos un caso con el contexto del viaje (UC-7) | Depende de cada agencia | El caso queda pendiente y se reintenta; si no se puede abrir, se avisa al usuario |

Las **interfaces provistas** por cada módulo (sus operaciones y los eventos que publica y consume) están en el catálogo de la [vista de módulos](06-Vista-final).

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

**Secuencia – Llega un correo de viaje (UC-2, QA-1, QA-7)**

```mermaid
sequenceDiagram
    participant G as Gmail / Outlook
    participant MC as Mail Connector
    participant K as Bus de eventos
    participant EP as Email Parser
    participant IT as Itinerary
    alt el proveedor avisa (push)
      G->>MC: aviso: hay un correo nuevo
    else no llegó ningún aviso
      MC->>G: revisión periódica del buzón
    end
    MC->>G: pide remitente y asunto
    G-->>MC: remitente y asunto
    MC->>MC: filtro por whitelist
    alt el remitente no es de viajes
      MC->>MC: se descarta sin bajar el correo
    else el remitente es de viajes
      MC->>G: pide el correo entero
      G-->>MC: correo
      MC->>K: CorreoDeViajeRecibido
      K->>EP: consume
      EP->>EP: extrae la reserva con la plantilla del remitente
      EP->>K: ReservaDetectada
      K->>IT: consume
      IT->>IT: evita duplicados y agrupa en un viaje
      IT->>K: ReservaActualizada (por outbox; la toma el panel)
    end
```

Si alguna llamada a Gmail u Outlook falla, se reintenta con espera creciente (Decisión 4). Si el correo no coincide con ninguna plantilla, va a la bandeja de revisión.

**Documentación de decisiones:** [ADR-0003](ADR-0003-correo-push-y-whitelist), [ADR-0004](ADR-0004-adaptadores-y-modelo-comun), [ADR-0011](ADR-0011-tolerancia-a-fallas-de-terceros).

## Paso 7 – Análisis

| Driver | Estado |
|---|---|
| UC-2, UC-3, UC-4, UC-7 | Cubiertos |
| QA-6, QA-7, QA-10, CON-2 | Cubiertos |
| QA-1 | Parcial (falta mostrar el cambio en el panel, en la iteración 3) |

**Tradeoffs:**
- Los adaptadores mejoran la interoperabilidad y la evolucionabilidad, a cambio de una traducción más (milisegundos, nada frente a 5 min).
- Los reintentos y el circuit breaker hacen que una falla de un tercero no se convierta en una falla nuestra, a cambio de que, mientras el proveedor esté caído, sus cambios tarden más en llegar.

**Riesgo:** si un proveedor no tiene webhooks, cumplir los 5 min depende de consultarlo seguido, y eso tiene límites de pedidos. La Decisión 4 evita saturarlo, pero no puede acelerar a un proveedor lento.

**Kanban de drivers (al cierre de la iteración 2)**

| No abordado | Parcialmente abordado | Abordado |
|---|---|---|
| UC-1, UC-5, UC-6, UC-8, UC-9, UC-10<br>QA-2, QA-3, QA-8, QA-9, QA-11, QA-12, QA-13, QA-14<br>CON-3<br>CRN-2, CRN-3 | QA-1, QA-4, QA-5 | UC-2, UC-3, UC-4, UC-7<br>QA-6, QA-7, QA-10<br>CON-1, CON-2<br>CRN-1 |
