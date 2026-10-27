# 7. Prototipo – Monolito modular

> **Aclaración:** la arquitectura objetivo no cambia (microservicios, [ADR-0001](ADR-0001-microservicios-y-eventos)). Esta página describe **cómo se implementa el prototipo**: como un monolito modular ([ADR-0010](ADR-0010-prototipo-monolito-modular)).

## 7.1 De servicios a módulos

| Servicio del diseño | Módulo del prototipo | Qué demuestra |
|---|---|---|
| API Gateway | Capa `api` de cada módulo (un solo servidor web) | — |
| Mail Connector + Email Parser + Partner Integration | `ingesta` | Correo simulado con whitelist (ADR-0003) y un proveedor simulado con su adaptador (ADR-0004) |
| Itinerary Service | `itinerario` | Carga manual, agrupación por viaje y archivado |
| Dashboard Query + View Store | `panel` | Vista precalculada del panel (ADR-0005) |
| Notification | `notificaciones` | Aviso de cambios |
| Sharing | `compartir` | Permisos para compartir (ADR-0009) |
| Kafka | `comun/eventos` (bus en memoria) | Los módulos se comunican por eventos |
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
        BUS["bus de eventos en memoria"]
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

**Leyenda:** caja = módulo de código; recuadro exterior = el desplegable; flecha llena "usa" = dependencia por interfaz pública; flecha punteada = publicación o consumo de eventos por el bus en memoria.

## 7.3 Capas dentro de cada módulo

```
itinerario/
├── api/        ← endpoints REST (presentación)
├── negocio/    ← casos de uso y reglas
└── datos/      ← acceso a su propio esquema de la base
```

Cada capa solo usa a la de abajo: `api` → `negocio` → `datos`. Los demás módulos tienen la misma estructura.

> **Aclaración:** es un **monolito** porque se despliega como un solo programa, y es **modular** porque está dividido en módulos con fronteras claras. Las **capas** organizan el código dentro de cada módulo. Si en el futuro hace falta, cada módulo se convierte en un microservicio.
