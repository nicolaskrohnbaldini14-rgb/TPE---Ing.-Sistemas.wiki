# 6. Vista final (C&C, dentro de una región)

```mermaid
flowchart LR
    C["Web / Móvil"] --> GW["API Gateway"]
    GW --> DQ["Dashboard Query"]
    DQ --> VS[("View Store")]
    GW --> IT["Itinerary"]
    GW --> SH["Sharing"]
    GW --> MC["Mail Connector"]
    IT --> DB[("Itinerary DB")]

    MAIL[["Correo"]] -. aviso .-> MC
    MC -.-> K{{"Kafka"}}
    K -.-> EP["Email Parser"]
    EP -.-> K
    PROV[["Proveedores / agencia"]] <--> PI["Partner Integration"]
    PI -.-> K
    K -.-> IT
    IT -.-> K
    K -.-> DQ
    K -.-> NO["Notification"]
    NO -. push .-> C
    K -.-> DW[("Data Warehouse")]
```

**Leyenda:** rectángulo = componente; cilindro = base de datos; hexágono = Kafka; doble borde = sistema externo; flecha llena = llamada sincrónica; flecha punteada = evento asincrónico.

| Componente | Responsabilidad | ADR |
|---|---|---|
| API Gateway | Entrada única | 0001 |
| Mail Connector / Email Parser | Leer correos de viaje y extraer reservas | 0003, 0008 |
| Partner Integration | Adaptadores de proveedores y agencia | 0004 |
| Itinerary | Fuente de verdad, carga manual y archivado | 0001 |
| Dashboard Query + View Store | Panel precalculado | 0005 |
| Notification | Avisar los cambios | 0005 |
| Sharing | Permisos para compartir | 0009 |
| Data Warehouse | Analítica separada | 0006 |

> **Aclaración:** esta es la vista de **una** región. El [despliegue en varias regiones](05-Iteracion-4) repite este mismo esquema en cada una (ADR-0002, ADR-0007).
