# 6. Vista final (C&C, dentro de una región)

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
      K{{"Bus de eventos interno"}}
    end

    GW --> DQ
    GW --> IT
    GW --> SH
    GW --> MC
    DQ --> VS[("View Store")]
    IT --> DB[("Itinerary DB")]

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
    K -.-> DW[("Data Warehouse")]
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
| Data Warehouse | Analítica separada | 0006 |

> **Aclaración:** esta es la vista de **una** región. El [despliegue en varias regiones](05-Iteracion-4) repite este mismo esquema en cada una (ADR-0002, ADR-0007). El API Gateway y las bases de datos quedan **fuera** del monolito: el gateway reparte los pedidos entre las réplicas, y todas las réplicas usan las mismas bases.
