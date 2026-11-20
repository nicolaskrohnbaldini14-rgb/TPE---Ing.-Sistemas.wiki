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
| UC-2 | Escanear el correo y agregar reservas automáticamente | Alta |
| UC-3 | Filtros y listas de remitentes | Media |
| UC-4 | Integración con terceros (detalle, cambios y cancelaciones) | Alta |
| UC-5 | Agregar, actualizar y eliminar reservas manualmente | Alta |
| UC-6 | Agrupar por viaje y archivar el viaje cuando termina | Media |
| UC-7 | Resolver problemas con la agencia preferida | Media |
| UC-8 | Analítica de viajes para el equipo de datos | Baja |
| UC-9 | Recibir sugerencias proactivas de alojamiento, transporte o rutas, según el historial y las preferencias | Alta |
| UC-10 | Aceptar, rechazar o ajustar los parámetros de una sugerencia, para que el modelo aprenda (*human-in-the-loop*) | Alta |

UC-9 y UC-10 son el módulo avanzado que elegimos para la entrega final (Opción A: Sistema de Recomendación).

## 1.4 Escenarios de atributos de calidad

Cada escenario tiene **un solo estímulo y una sola medida**, y se ataca como un driver individual. Un mismo atributo tiene varios escenarios solo cuando cada uno se resuelve con un elemento o una táctica distinta; si no, se escriben como uno solo (por ejemplo, compartir en redes sociales queda dentro de QA-9). Prioridad = (negocio, dificultad técnica).

| ID | Atributo | Fuente | Estímulo | Artefacto | Ambiente | Respuesta | Medida | Prioridad |
|---|---|---|---|---|---|---|---|---|
| QA-1 | Performance (actualizaciones) | Proveedor externo | Genera un cambio en una reserva | Sistema | Normal | El cambio aparece en el panel | ≤ 5 min | (A, A) |
| QA-2 | Performance (web) | Viajero | Abre el panel en la web | Web + sistema | Normal | Se muestra el panel | ≤ 800 ms | (A, M) |
| QA-3 | Performance (móvil) | Viajero | Abre la app móvil | App móvil | Normal | Se muestra el primer contenido | < 1,4 s | (A, M) |
| QA-4 | Disponibilidad | Falla interna | Se cae un servidor, una zona o una región | Sistema | Normal | Sigue atendiendo | ≤ 5 min/mes de inactividad del servicio | (A, A) |
| QA-5 | Escalabilidad | Muchos viajeros | Un evento disruptivo masivo duplica el tráfico: de 2 M a 4 M de usuarios activos en la semana, sobre una base de 15 M de cuentas | Sistema | Operando en pico | Agrega capacidad y sigue atendiendo | Tiempo de procesamiento sin aumentar más del 10% respecto a la operación normal; 0 eventos perdidos | (A, A) |
| QA-6 | Interoperabilidad (proveedores de viaje) | Aerolínea, hotel o arrendadora | Envía una reserva o un cambio en su propio formato | Adaptador de integración | Normal | Se incorpora al viaje | 99% de información intercambiada correctamente | (A, M) |
| QA-7 | Interoperabilidad (correo) | Proveedor de correo | Entrega un correo de viaje nuevo | Adapatador de integración | Normal | La reserva se incorpora al viaje | 99% de información intercambiada correctamente | (A, M) |
| QA-8 | Seguridad (correos) | Persona no autorizada | Intenta leer los correos de un usuario | Base de Datos, web API| Normal | Se niega el acceso | 100 % de los accesos ajenos bloqueados, 0 datos expuestos | (A, A) |
| QA-9 | Seguridad (itinerarios compartidos) | Persona no designada | Abre el link de un itinerario compartido (por ejemplo, publicado en una red social) | Módulo de itinerarios | Normal | Se niega el acceso | 100 % de los accesos ajenos bloqueados, 0 datos expuestos | (A, M) |
| QA-10 | Evolucionabilidad | Desarrollador | Agrega un medio de transporte nuevo | Código | Desarrollo | Se agrega sin cambiar el núcleo | ≤ 30 días-persona para la modificación; 0 minutos sin servicio | (A, M) |
| QA-11 | Usabilidad | Viajero en destino | Abre la app para ir a su próxima reserva | App móvil | Normal | Se muestra cómo llegar desde su ubicación (GPS) | ≤ 2 toques desde que abre la app hasta ver la ruta a su próxima reserva | (M, M) |
| QA-12 | Internacionalización | Mercado | Se abre a un país nuevo | Sistema | Despliegue | Opera en ese mercado | 0% de líneas de código modificadas, 0 minutos sin servicio | (M, M) |
| QA-13 | Performance (sugerencias proactivas) | Proveedor externo | Cancela una reserva del usuario | Recomendador + panel | Normal | Aparece en el panel al menos una alternativa | ≤ 5 min desde la cancelación | (A, M) |
| QA-14 | Modificabilidad (algoritmo de recomendación) | Equipo de datos | Cambia el algoritmo o el modelo de recomendación | Recomendador | Operación | Se usa el algoritmo nuevo | 0 módulos modificados fuera del recomendador; 0 minutos sin servicio | (M, M) |

### Árbol de utilidad

```mermaid
flowchart LR
    U(("Utilidad"))

    U --> PF["Performance"]
    PF --> PF1["Latencia de actualizaciones"]
    PF1 --> QA1["QA-1: un cambio externo se ve en el panel en ≤ 5 min<br/><b>(A, A)</b>"]
    PF --> PF2["Tiempo de respuesta"]
    PF2 --> QA2["QA-2: el panel web responde en ≤ 800 ms<br/>(A, M)"]
    PF2 --> QA3["QA-3: primer contenido móvil en < 1,4 s<br/>(A, M)"]
    PF --> PF3["Sugerencias proactivas"]
    PF3 --> QA13["QA-13: ante una cancelación, aparece una alternativa en ≤ 5 min<br/>(A, M)"]

    U --> DI["Disponibilidad"]
    DI --> DI1["Fallas internas"]
    DI1 --> QA4["QA-4: ≤ 5 min/mes sin servicio ante la caída de un servidor, zona o región<br/><b>(A, A)</b>"]

    U --> ES["Escalabilidad"]
    ES --> ES1["Picos de tráfico"]
    ES1 --> QA5["QA-5: con el tráfico al doble (4 M de usuarios), el tiempo no sube más de 10 % y no se pierden eventos<br/><b>(A, A)</b>"]

    U --> IN["Interoperabilidad"]
    IN --> IN1["Proveedores de viaje"]
    IN1 --> QA6["QA-6: 99 % de la información de aerolíneas, hoteles y arrendadoras se incorpora bien<br/>(A, M)"]
    IN --> IN2["Proveedores de correo"]
    IN2 --> QA7["QA-7: 99 % de los correos de viaje se incorporan bien<br/>(A, M)"]

    U --> SE["Seguridad"]
    SE --> SE1["Acceso a los correos"]
    SE1 --> QA8["QA-8: 100 % de los accesos ajenos a los correos bloqueados<br/><b>(A, A)</b>"]
    SE --> SE2["Itinerarios compartidos"]
    SE2 --> QA9["QA-9: 100 % de las personas no designadas bloqueadas<br/>(A, M)"]

    U --> EV["Evolucionabilidad"]
    EV --> EV1["Nuevos medios de transporte"]
    EV1 --> QA10["QA-10: agregar un medio en ≤ 30 días-persona sin tocar el núcleo<br/>(A, M)"]
    EV --> EV2["Algoritmo de recomendación"]
    EV2 --> QA14["QA-14: cambiar el algoritmo sin tocar otros módulos ni cortar el servicio<br/>(M, M)"]

    U --> US["Usabilidad"]
    US --> US1["Uso del GPS"]
    US1 --> QA11["QA-11: ver la ruta a la próxima reserva en ≤ 2 toques<br/>(M, M)"]

    U --> I18["Internacionalización"]
    I18 --> I181["Mercados nuevos"]
    I181 --> QA12["QA-12: abrir un país nuevo sin modificar código<br/>(M, M)"]
```

**Leyenda:** círculo = raíz (utilidad del sistema); primer nivel = atributo de calidad; segundo nivel = refinamiento; hojas = escenarios. Cada hoja lleva su prioridad (importancia para el negocio, dificultad técnica): A = alta, M = media, B = baja. En negrita, los escenarios (A, A).

### Orden de prioridad

Primero van los escenarios (A, A), después los (A, M) y al final los (M, M). Dentro de cada grupo, se ordenan por ID.

| Orden | Escenario | Prioridad | Iteración que lo ataca |
|---|---|---|---|
| 1 | QA-1 Performance (actualizaciones ≤ 5 min) | (A, A) | 2 y 3 |
| 2 | QA-4 Disponibilidad (≤ 5 min/mes) | (A, A) | 1 y 4 |
| 3 | QA-5 Escalabilidad (tráfico al doble) | (A, A) | 1, 3 y 4 |
| 4 | QA-8 Seguridad (correos) | (A, A) | 4 |
| 5 | QA-2 Performance (web ≤ 800 ms) | (A, M) | 3 |
| 6 | QA-3 Performance (móvil < 1,4 s) | (A, M) | 3 |
| 7 | QA-6 Interoperabilidad (proveedores de viaje) | (A, M) | 2 |
| 8 | QA-7 Interoperabilidad (correo) | (A, M) | 2 |
| 9 | QA-9 Seguridad (itinerarios compartidos) | (A, M) | 4 |
| 10 | QA-10 Evolucionabilidad | (A, M) | 2 |
| 11 | QA-13 Performance (sugerencias proactivas) | (A, M) | 5 |
| 12 | QA-11 Usabilidad (GPS) | (M, M) | 3 |
| 13 | QA-12 Internacionalización | (M, M) | 4 |
| 14 | QA-14 Modificabilidad (algoritmo de recomendación) | (M, M) | 5 |

> **Aclaración:** los cuatro escenarios (A, A) son los que más condicionan la arquitectura, y por eso se atacan desde las primeras iteraciones: la Iteración 1 ya empieza con QA-4 y QA-5, y la Iteración 2 con QA-1.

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
| CRN-3 | Que las respuestas del usuario a las sugerencias (aceptar, rechazar, ajustar) refinen el modelo de recomendación de forma continua |

## 1.7 Supuestos

- "Archivar" el viaje = sacarlo de la vista principal sin borrarlo.
- El pico de una disrupción masiva es el **doble** de los 2 M de usuarios activos por semana que da el enunciado (4 M). El enunciado dice "dramáticos picos" pero no da el número.
- El enunciado no da escenarios de calidad para el recomendador. QA-13 y QA-14 y sus medidas son nuestros: QA-13 usa los mismos 5 min que QA-1 para que la alternativa llegue junto con el aviso de cancelación.

## 1.8 Plan de iteraciones

| Iteración | Objetivo | Drivers |
|---|---|---|
| 1 | Estructura general | CRN-1, QA-4, QA-5, CON-1 |
| 2 | Ingesta de reservas | UC-2, UC-3, UC-4, UC-7, QA-1, QA-6, QA-7, QA-10, CON-2 |
| 3 | Panel de viajes | UC-1, UC-5, UC-6, UC-8, QA-2, QA-3, QA-5, QA-11, CRN-2 |
| 4 | Disponibilidad y seguridad | QA-4, QA-5, QA-8, QA-9, QA-12, CON-3 |
| 5 | Sistema de recomendación (entrega final) | UC-9, UC-10, QA-13, QA-14, CRN-3 |

