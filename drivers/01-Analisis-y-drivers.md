# 1. Análisis inicial y drivers

## 1.1 Propósito

Trotamundos es un panel que junta todas las reservas de viaje de un usuario (hoteles, autos, vuelos, trenes, autobuses), agrupadas por viaje, en web y en móvil.

**Tipo de sistema:** greenfield (sistema nuevo).

## 1.2 Diagrama de contexto

```mermaid
flowchart LR
    V(["Viajero<br/>(web / móvil)"])
    D(["Equipo de datos"])
    T["<b>Trotamundos</b>"]
    M[["Proveedores de correo"]]
    P[["Aerolíneas, hoteles,<br/>rentadoras"]]
    A[["Agencia de viajes"]]
    S[["Redes sociales"]]

    V -- "ve y gestiona sus viajes" --> T
    D -- "consultas analíticas" --> T
    T -- "lee correos de viaje" --> M
    T <-- "reservas y cambios (APIs)" --> P
    T -- "abre casos" --> A
    T -- "comparte itinerarios" --> S
```

**Leyenda:** óvalo = actor humano; rectángulo = el sistema a diseñar; doble borde = sistema externo; flecha = interacción.

> **Aclaración:** el diagrama marca el **límite del sistema**. Todo lo que está afuera no lo controlamos, así que puede fallar o cambiar sin aviso.

## 1.3 Casos de uso

Son los requerimientos funcionales del enunciado, uno por uno.

| ID | Caso de uso | Prioridad |
|---|---|---|
| UC-1 | Ver las reservas organizadas por viaje (web y móvil) | Alta |
| UC-2 | Escanear el correo y agregar reservas solas | Alta |
| UC-3 | Filtros y whitelists de remitentes | Media |
| UC-4 | Integración con terceros (detalle, cambios y cancelaciones) | Alta |
| UC-5 | Agregar, modificar y eliminar reservas a mano | Alta |
| UC-6 | Agrupar por viaje y archivar el viaje cuando termina | Media |
| UC-7 | Resolver problemas con la agencia preferida | Media |
| UC-8 | Analítica de viajes para el equipo de datos | Baja |

## 1.4 Escenarios de atributos de calidad

Hay uno por cada atributo del enunciado, y las medidas son las del enunciado. Prioridad = (negocio, dificultad técnica).

| ID | Atributo | Fuente | Estímulo | Artefacto | Ambiente | Respuesta | Medida | Prioridad |
|---|---|---|---|---|---|---|---|---|
| QA-1 | Performance (actualizaciones) | Proveedor externo | Genera un cambio en una reserva | Sistema | Normal | El cambio aparece en el panel | ≤ 5 min | (A, A) |
| QA-2 | Performance (respuesta) | Viajero | Abre el panel | Web / app móvil | Normal | Se muestra el panel | Web ≤ 800 ms; móvil: primer contenido < 1,4 s | (A, M) |
| QA-3 | Disponibilidad | Falla interna | Se cae un servidor, una zona o una región | Sistema | Normal | Sigue atendiendo | ≤ 5 min/mes sin servicio | (A, A) |
| QA-4 | Escalabilidad | Muchos viajeros | Pico de tráfico por una disrupción masiva | Sistema | Pico | Agrega capacidad y sigue atendiendo | Se mantiene QA-2 | (A, A) |
| QA-5 | Interoperabilidad | Proveedor de viaje o de correo | Envía datos en su propio formato | Integración | Normal | Se incorporan al viaje | Por APIs estándar | (A, M) |
| QA-6 | Seguridad | Persona no autorizada | Intenta leer correos o un itinerario compartido | Correos e itinerarios | Normal | Se niega el acceso | Solo acceden el dueño y las personas designadas | (A, A) |
| QA-7 | Evolucionabilidad | Desarrollador | Agrega un medio de transporte nuevo | Código | Desarrollo | Se agrega sin cambiar el núcleo | Solo se suman módulos nuevos | (A, M) |
| QA-8 | Usabilidad / internacionalización | Negocio | Se abre un país nuevo | Sistema | Despliegue | Opera en ese mercado | Sin rediseñar la arquitectura | (M, M) |

## 1.5 Restricciones

| ID | Restricción |
|---|---|
| CON-1 | Clientes web y móvil |
| CON-2 | La integración con terceros es por sus APIs estándar |
| CON-3 | Uso global (multirregión) |

## 1.6 Concerns

| ID | Concern |
|---|---|
| CRN-1 | Definir la estructura inicial del sistema |
| CRN-2 | Que las consultas analíticas pesadas no afecten a los usuarios |

## 1.7 Supuestos

- "Archivar" el viaje = sacarlo de la vista principal sin borrarlo.
- Las tecnologías que se nombran (Kafka, Kubernetes, etc.) son ejemplos para poder instanciar el diseño; el enunciado no las exige.

## 1.8 Plan de iteraciones

| Iteración | Objetivo | Drivers |
|---|---|---|
| 1 | Estructura general | CRN-1, QA-4, CON-1 |
| 2 | Ingesta de reservas | UC-2, UC-3, UC-4, UC-7, QA-1, QA-5, QA-7, CON-2 |
| 3 | Panel de viajes | UC-1, UC-5, UC-6, UC-8, QA-2, QA-4, CRN-2 |
| 4 | Disponibilidad y seguridad | QA-3, QA-6, QA-8, CON-3 |

> **Aclaración (orden):** en greenfield la iteración 1 siempre es la estructura general. La ingesta va antes que el panel porque sin reservas no hay nada que mostrar.
