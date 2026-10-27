# 7. Prototipo

> **Aclaración:** el prototipo implementa **la misma arquitectura** (monolito modular, [ADR-0001](ADR-0001-monolito-modular)), pero con alcance reducido: se simulan los sistemas externos y no se despliega en varias regiones.

## 7.1 Qué se implementa

| Módulo | Carpeta | Qué demuestra |
|---|---|---|
| API Gateway | Capa `api` de cada módulo (un solo servidor web) | — |
| Mail Connector + Email Parser + Partner Integration | `ingesta` | Correo simulado con whitelist (ADR-0003) y un proveedor simulado con su adaptador (ADR-0004) |
| Itinerary | `itinerario` | Carga manual, agrupación por viaje y archivado |
| Dashboard Query + View Store | `panel` | Vista precalculada del panel (ADR-0005) |
| Notification | `notificaciones` | Aviso de cambios |
| Sharing | `compartir` | Permisos para compartir (ADR-0009) |
| Bus de eventos interno | `comun/eventos` | Los módulos se comunican por eventos |
| Data Warehouse, varias regiones, OAuth real | Fuera del prototipo | — |

## 7.2 Vista de módulos

```mermaid
flowchart TB
    subgraph APP["trotamundos (un solo desplegable)"]
      ING["ingesta"]
      ITI["itinerario"]
      PAN["panel"]
      NOT["notificaciones"]
      COM["compartir"]
      subgraph COMUN["comun"]
        MOD["modelo común de reserva"]
        BUS["bus de eventos interno"]
      end
    end
    ING -- usa --> MOD
    ITI -- usa --> MOD
    ING -. publica .-> BUS
    ITI -. publica / consume .-> BUS
    PAN -. consume .-> BUS
    NOT -. consume .-> BUS
    PAN -- usa --> COM
```

**Leyenda:** caja = módulo de código; recuadro exterior = el desplegable; flecha llena "usa" = dependencia por interfaz pública; flecha punteada = publicación o consumo de eventos por el bus interno.

## 7.3 Capas dentro de cada módulo

```
itinerario/
├── api/        ← endpoints REST (presentación)
├── negocio/    ← casos de uso y reglas
└── datos/      ← acceso a sus propias tablas
```

Cada capa solo usa a la de abajo: `api` → `negocio` → `datos`. Los demás módulos tienen la misma estructura.
