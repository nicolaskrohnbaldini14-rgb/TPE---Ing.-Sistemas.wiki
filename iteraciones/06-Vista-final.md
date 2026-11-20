# 7. Vistas finales

## 6.1 Vista de módulos (descomposición y usos)

```mermaid
flowchart TB
    subgraph MON["«monolito» Trotamundos"]
      MC["«módulo»<br/>Mail Connector"]
      EP["«módulo»<br/>Email Parser"]
      PI["«módulo»<br/>Partner Integration"]
      IT["«módulo»<br/>Itinerary"]
      DQ["«módulo»<br/>Dashboard Query"]
      NO["«módulo»<br/>Notification"]
      SH["«módulo»<br/>Sharing"]
      AE["«módulo»<br/>Analytics Export"]
      RE["«módulo»<br/>Recommendation"]
      subgraph COM["«módulo» Común"]
        MOD["Modelo común de reserva"]
        BUS["Bus de eventos + outbox"]
      end
    end
    EP -- usa --> MOD
    PI -- usa --> MOD
    IT -- usa --> MOD
    DQ -- "usa (puedeVer)" --> SH
    MC -- usa --> BUS
    EP -- usa --> BUS
    PI -- usa --> BUS
    IT -- usa --> BUS
    SH -- usa --> BUS
    DQ -- usa --> BUS
    NO -- usa --> BUS
    AE -- usa --> BUS
    RE -- "usa (buscarAlternativas)" --> PI
    RE -- usa --> MOD
    RE -- usa --> BUS
```

**Leyenda:** recuadro exterior = el desplegable; caja «módulo» = módulo de código; flecha "usa" = dependencia permitida, solo a través de la interfaz pública del otro módulo. No hay ciclos: ningún módulo depende de otro que dependa de él.

**Catálogo de módulos**

| Módulo | Interfaz pública | Publica | Consume | Tablas propias |
|---|---|---|---|---|
| Mail Connector | `conectarBuzon()`, `configurarWhitelist()` | `CorreoDeViajeRecibido` | — | buzones, tokens (cifrados), whitelist |
| Email Parser | — (solo eventos) | `ReservaDetectada` | `CorreoDeViajeRecibido` | plantillas de remitentes |
| Partner Integration | `recibirWebhook(proveedor)`, `buscarAlternativas()` | `ReservaDetectada` | — | proveedores, credenciales |
| Itinerary | `crearReserva()`, `modificarReserva()`, `eliminarReserva()`, `obtenerViaje()` | `ReservaActualizada`, `ViajeArchivado` | `ReservaDetectada` | viajes, reservas, outbox |
| Dashboard Query | `obtenerPanel(usuario)` | — | `ReservaActualizada`, `ViajeArchivado`, `PermisoCambiado`, `SugerenciaGenerada`, `SugerenciaRespondida` | vista del panel (View Store) |
| Notification | — (solo eventos) | — | `ReservaActualizada` | dispositivos, preferencias |
| Sharing | `compartir()`, `revocar()`, `puedeVer(usuario, viaje)` | `PermisoCambiado` | `ReservaActualizada` (para saber quién es el dueño de cada viaje) | dueños de viajes, permisos |
| Analytics Export | — (solo eventos) | — | `ReservaActualizada`, `ViajeArchivado`, `SugerenciaRespondida` | — (escribe en el Data Warehouse) |
| Recommendation | `sugerenciasDe(usuario)`, `responder(sugerencia, acción, parámetros)`, `preferenciasDe(usuario)` | `SugerenciaGenerada`, `SugerenciaRespondida` | `ReservaActualizada`, `ViajeArchivado` | preferencias (pesos por usuario), sugerencias, respuestas |
| Común | Modelo común de reserva, `publicar(evento)`, `suscribir(evento)` | — | — | — |

**Capas dentro de un módulo (ejemplo: Itinerary)**

```mermaid
flowchart TB
    API["api<br/>(endpoints REST y suscripción a eventos)"]
    NEG["negocio<br/>(reglas: agrupar por viaje, evitar duplicados, archivar)"]
    DAT["datos<br/>(tablas viajes, reservas, outbox)"]
    API -- usa --> NEG
    NEG -- usa --> DAT
```

**Leyenda:** caja = capa; flecha "usa" = cada capa solo usa a la de abajo. Todos los módulos tienen la misma estructura.

> **Aclaración:** esta vista muestra lo que distingue a un monolito **modular** de uno común: cada módulo tiene su interfaz, sus eventos y sus tablas, y solo depende de los otros por las flechas "usa" del diagrama (ADR-0001).

## 6.2 Vista C&C (dentro de una región)

```mermaid
flowchart LR
    C["Web / Móvil"] --> GW["API Gateway"]
    MAIL[["Correo"]]
    PROV[["Proveedores / agencia"]]

    subgraph MON["Trotamundos – monolito modular (×N réplicas)"]
      DQ["Dashboard Query"]
      IT["Itinerary"]
      SH["Sharing"]
      MC["Mail Connector"]
      EP["Email Parser"]
      PI["Partner Integration"]
      NO["Notification"]
      AE["Analytics Export"]
      RE["Recommendation"]
      K{{"Bus de eventos interno"}}
    end

    GW --> DQ
    GW --> IT
    GW --> SH
    GW --> MC
    GW --> RE
    DQ --> VS[("View Store")]
    IT --> DB[("Base principal<br/>(con tabla outbox)")]
    K -. "eventos pendientes" .- DB

    MAIL -. aviso .-> MC
    MC -.-> K
    K -.-> EP
    EP -.-> K
    PROV <--> PI
    PI -.-> K
    K -.-> IT
    IT -.-> K
    K -.-> DQ
    K -.-> NO
    NO -. push .-> C
    K -.-> AE
    AE --> DW[("Data Warehouse")]
    K -.-> RE
    RE -.-> K
    RE -- "buscarAlternativas()" --> PI
    RE --> RDB[("Preferencias y sugerencias")]
    DW -- "pesos generales (cada noche)" --> RE
```

**Leyenda:** recuadro exterior = el desplegable (un solo programa, replicado N veces); rectángulo = módulo; cilindro = base de datos; hexágono = bus de eventos interno; doble borde = sistema externo; flecha llena = llamada sincrónica; flecha punteada = evento asincrónico.

| Módulo | Responsabilidad | ADR |
|---|---|---|
| API Gateway | Entrada única | 0001 |
| Mail Connector / Email Parser | Leer correos de viaje y extraer reservas | 0003, 0008 |
| Partner Integration | Adaptadores de proveedores y agencia | 0004 |
| Itinerary | Fuente de verdad, carga manual y archivado | 0001 |
| Dashboard Query + View Store | Panel precalculado | 0005 |
| Notification | Avisar los cambios | 0005 |
| Sharing | Permisos para compartir | 0009 |
| Analytics Export + Data Warehouse | Analítica separada | 0006 |
| Bus de eventos + outbox | Eventos que no se pierden si se cae una réplica | 0010 |
| Recommendation | Sugerencias proactivas que aprenden de las respuestas del usuario | 0017, 0018, 0019, 0020 |

> **Aclaración:** esta es la vista de **una** región. El [despliegue en varias regiones](05-Iteracion-4) repite este mismo esquema en cada una (ADR-0002, ADR-0007). El API Gateway y las bases de datos quedan **fuera** del monolito: el gateway reparte los pedidos entre las réplicas, y todas las réplicas usan las mismas bases, que están replicadas entre zonas. El bus es interno, pero cada evento se guarda primero en la tabla outbox de la base, así que no se pierde si se cae la réplica que lo publicó (ADR-0010).
