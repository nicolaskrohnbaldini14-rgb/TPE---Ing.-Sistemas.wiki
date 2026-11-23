# Iteración 5 – Sistema de recomendación (entrega final)

## Paso 1 – Insumos
Las iteraciones 1 a 4. El monolito modular ya publica cada cambio de reserva como evento (`ReservaActualizada`), el panel es una vista precalculada (ADR-0005) y la analítica corre en un Data Warehouse aparte (ADR-0006).

## Paso 2 – Objetivo
Sumar el módulo avanzado elegido (Opción A): sugerir alternativas de alojamiento, transporte o rutas de forma proactiva, y que el modelo aprenda de lo que el usuario acepta, rechaza o ajusta (*human-in-the-loop*), sin afectar el tiempo de respuesta del panel.
**Drivers:** UC-9, UC-10, QA-13, QA-14, CRN-3. También se tienen que seguir cumpliendo QA-2 (panel ≤ 800 ms) y CON-2 (los proveedores se consultan por sus APIs).

## Paso 3 – Elementos a refinar
Un módulo nuevo, Recommendation, y tres que se modifican: Dashboard Query (muestra las sugerencias), Partner Integration (busca alternativas en los proveedores) y Analytics Export (lleva las respuestas al Data Warehouse).

## Paso 4 – Conceptos de diseño

**Decisión 1 – Dónde corre el recomendador** (UC-9, CRN-3, QA-14)

| Alternativa | Táctica / patrón | Pros | Contras | Elegida |
|---|---|---|---|---|
| Un microservicio aparte | Patrón *Microservices* | Escala y se despliega por separado | Otra pieza para operar; el ADR-0001 dice separar un módulo solo cuando aparece un disparador, y hoy no hay ninguno | ✘ |
| Un servicio comercial de recomendaciones | *Use an Intermediary* (externo) | Listo para usar | Los datos personales salen del sistema, se paga por consulta y no aprende de nuestro feedback como queremos | ✘ |
| **Módulo Recommendation dentro del monolito para servir las sugerencias + entrenamiento del modelo general aparte, en la infraestructura de analítica** | *Encapsulate* + *Maintain Multiple Copies of Data* (entrena sobre la copia del Data Warehouse) | Sigue el estilo del sistema; el cálculo pesado no compite con el panel | Si el entrenamiento crece mucho, va a ser el primer módulo candidato a separarse | ✔ |

**Decisión 2 – Cuándo se calculan las sugerencias** (UC-9, QA-13, QA-2)

| Alternativa | Táctica / patrón | Pros | Contras | Elegida |
|---|---|---|---|---|
| Al abrir el panel | — | Siempre frescas | Suman tiempo a cada lectura del panel: ponen en riesgo los 800 ms de QA-2 | ✘ |
| Una vez por noche, para todos los usuarios | *Schedule Resources* | Barato y simple | No es proactivo: una cancelación de la mañana recibe su alternativa al día siguiente (rompe QA-13) | ✘ |
| **Por eventos: cuando llega `ReservaActualizada` con una cancelación, se buscan alternativas en una cola aparte (con tiempo máximo y prioridad por cercanía del viaje) y se publica la mejor; el panel la guarda en su vista** | Pub-sub + *Maintain Multiple Copies of Data* + *Introduce Concurrency* + *Bound Execution Times* + *Prioritize Events* | Proactivo; leer el panel sigue siendo una sola consulta; un proveedor lento no frena al resto de los eventos | Se calculan sugerencias que quizás nadie mire; en un pico, algunas cancelaciones de viajes lejanos pueden quedar sin sugerencia | ✔ |

**Decisión 3 – Qué técnica de recomendación se usa** (UC-9, QA-14)

| Alternativa | Táctica / patrón | Pros | Contras | Elegida |
|---|---|---|---|---|
| Reglas fijas (por ejemplo, "si se cancela un vuelo, ofrecer el siguiente de la misma aerolínea") | — | Simple y predecible | No aprende: no hay *human-in-the-loop* | ✘ |
| Un modelo de aprendizaje automático complejo | — | Puede ser el más preciso | Necesita muchos datos, cuesta explicar por qué sugiere algo y es caro de entrenar | ✘ |
| **Puntaje por preferencias: cada alternativa se puntúa según precio, horario, escalas y cadena, con pesos propios de cada usuario que se ajustan; el algoritmo queda detrás de una interfaz** | *Defer Binding* (algoritmo intercambiable) + *Encapsulate* | Simple, explicable ("te lo sugerimos porque no tiene escalas") y aprende con el feedback | Menos preciso que un modelo complejo con muchos datos | ✔ |

**Decisión 4 – Cómo se usan las respuestas del usuario** (UC-10, CRN-3)

| Alternativa | Táctica / patrón | Pros | Contras | Elegida |
|---|---|---|---|---|
| Ignorarlas | — | Nada que guardar | No hay *human-in-the-loop* | ✘ |
| Reentrenar el modelo general con cada respuesta | — | Aprende al instante | Carísimo con millones de usuarios, y un clic raro cambia lo que ven todos | ✘ |
| **Cada respuesta es un evento `SugerenciaRespondida`: ajusta al instante los pesos de ese usuario y además alimenta el reentrenamiento periódico del modelo general en el Data Warehouse** | Pub-sub + *Maintain Multiple Copies of Data* | El usuario ve el cambio enseguida, y el modelo general mejora sin costo por clic | El modelo general aprende con horas de atraso | ✔ |

> **Aclaración:** *human-in-the-loop* quiere decir que el sistema propone y la persona decide. Cada vez que el usuario acepta, rechaza o ajusta una sugerencia (por ejemplo, "prefiero sin escalas"), eso se usa para que la próxima sugerencia se parezca más a lo que quiere. Hay dos niveles de aprendizaje: los **pesos de cada usuario**, que cambian al instante, y el **modelo general**, que se reentrena cada noche con las respuestas de todos y sirve para los usuarios nuevos que todavía no tienen historial.

## Paso 5 – Instanciación

| Elemento | Responsabilidad | QA | Táctica |
|---|---|---|---|
| Recommendation (módulo nuevo) | Escuchar los cambios de reservas, pedir alternativas, calcular y publicar sugerencias, recibir las respuestas y ajustar los pesos del usuario | UC-9, UC-10, QA-13, CRN-3 | *Encapsulate* + pub-sub |
| Cola de búsquedas del recomendador | Guardar los pedidos de alternativas y atenderlos en paralelo, con 10 s máximo por búsqueda, primero los viajes más próximos y con un tamaño máximo de cola | QA-13, QA-1, QA-5 | *Introduce Concurrency* + *Bound Execution Times* + *Bound Queue Sizes* + *Prioritize Events* |
| Algoritmo de puntaje (detrás de la interfaz `Recomendador`) | Puntuar cada alternativa con los pesos del usuario; se puede reemplazar sin tocar el resto | QA-14 | *Defer Binding* |
| Partner Integration (modificado) | Buscar alternativas disponibles en los proveedores (`buscarAlternativas()`), respetando sus límites (ADR-0011) | UC-9, CON-2 | *Use an Intermediary* + *Manage Work Requests* |
| Dashboard Query (modificado) | Guardar las sugerencias en la vista del panel, así se leen junto con el viaje | QA-2, QA-13 | *Maintain Multiple Copies of Data* |
| Analytics Export (modificado) | Llevar también las respuestas a las sugerencias al Data Warehouse, pseudonimizadas | CRN-3 | Pub-sub |
| Entrenamiento del modelo general (infraestructura de analítica) | Reentrenar cada noche con las respuestas de todos y publicar una versión nueva de los pesos generales | CRN-3, QA-14 | *Defer Binding* (el modelo se carga al ejecutar) |

**Interfaces del módulo Recommendation**

| Tipo | Interfaz |
|---|---|
| Provista (API) | `GET /v1/sugerencias` (sugerencias del usuario) · `POST /v1/sugerencias/{id}/respuesta` con `ACEPTAR`, `RECHAZAR` o `AJUSTAR` y los parámetros · `GET /v1/preferencias` |
| Publica | `SugerenciaGenerada`, `SugerenciaRespondida` |
| Consume | `ReservaActualizada` (solo cancelaciones), `ViajeArchivado` (descarta las sugerencias pendientes de ese viaje, sin tocar los pesos del usuario) |
| Requerida | `buscarAlternativas()` de Partner Integration, llamada desde la cola de búsquedas, nunca dentro del procesamiento del evento. Si tarda más de 10 s, falla o el circuit breaker del proveedor está abierto (ADR-0011), esa cancelación queda sin sugerencia y no se frena a los demás |

## Paso 6 – Vistas y decisiones

**Vista C&C – Recomendación**

```mermaid
flowchart LR
    C["Web / Móvil"] --> GW["API Gateway"]
    subgraph MON["Trotamundos – monolito modular (×N réplicas)"]
      RE["Recommendation"]
      PI["Partner Integration"]
      DQ["Dashboard Query"]
      AE["Analytics Export"]
      K{{"Bus de eventos interno"}}
    end
    PROV[["Proveedores de viaje"]]
    RDB[("Preferencias, sugerencias<br/>y respuestas")]
    DW[("Data Warehouse<br/>+ entrenamiento")]

    K -. ReservaActualizada .-> RE
    RE -- "buscarAlternativas()" --> PI
    PI --> PROV
    RE --> RDB
    RE -. SugerenciaGenerada .-> K
    K -.-> DQ
    GW -- "responder sugerencia" --> RE
    RE -. SugerenciaRespondida .-> K
    K -.-> AE
    AE --> DW
    DW -- "pesos generales nuevos (cada noche)" --> RE
```

**Leyenda:** recuadro exterior = el desplegable; rectángulo = módulo; cilindro = base de datos; hexágono = bus de eventos interno; doble borde = sistema externo; flecha llena = llamada sincrónica; flecha punteada = evento asincrónico.

**Secuencia – Sugerencia ante una cancelación y aprendizaje (UC-9, UC-10)**

```mermaid
sequenceDiagram
    participant IT as Itinerary
    participant K as Bus de eventos
    participant RE as Recommendation
    participant PI as Partner Integration
    participant DQ as Dashboard Query
    participant U as Viajero
    IT->>K: ReservaActualizada (vuelo cancelado)
    K->>RE: consume
    RE->>PI: buscarAlternativas(origen, destino, fecha)
    PI-->>RE: vuelos disponibles
    RE->>RE: puntúa con los pesos del usuario
    RE->>K: SugerenciaGenerada (la mejor alternativa)
    K->>DQ: guarda la sugerencia en el panel
    U->>DQ: abre el panel y ve la sugerencia
    U->>RE: AJUSTAR: "prefiero sin escalas"
    RE->>RE: sube el peso de "sin escalas" y recalcula
    RE->>K: SugerenciaRespondida + SugerenciaGenerada (nueva)
    K->>DQ: actualiza la sugerencia
    Note over RE,DQ: La respuesta también viaja al Data Warehouse para el reentrenamiento nocturno.
```

**Documentación de decisiones:** [ADR-0017](ADR-0017-recomendador-dentro-del-monolito), [ADR-0018](ADR-0018-sugerencias-por-eventos), [ADR-0019](ADR-0019-puntaje-por-preferencias), [ADR-0020](ADR-0020-feedback-human-in-the-loop).

## Paso 7 – Análisis

| Driver | Estado |
|---|---|
| UC-9, UC-10 | Cubiertos |
| QA-14 | Cubierto: el algoritmo está detrás de una interfaz y los pesos generales se cargan al ejecutar |
| CRN-3 | Cubierto: dos niveles de aprendizaje (pesos del usuario al instante, modelo general cada noche) |
| QA-13 | Parcial: la sugerencia sale por eventos en segundos y la búsqueda corre aparte, así que no demora al panel ni a los avisos. Pero depende de que la cancelación llegue a tiempo (QA-1) y de que el proveedor responda en menos de 10 s. Falta medirlo con proveedores reales |
| QA-2 | Se mantiene: las sugerencias se leen dentro de la misma vista del panel |

**Tradeoffs:**
- **Personalización contra privacidad:** el recomendador usa el historial de cada usuario. Se mitiga entrenando el modelo general con datos pseudonimizados (ADR-0006) y dejando que el usuario vea y borre sus preferencias (`GET /v1/preferencias`).
- **Proactividad contra costo:** calcular por eventos llega a tiempo, pero se calculan sugerencias que quizás no se miren.
- **Simplicidad y explicabilidad contra precisión:** el puntaje por preferencias se entiende y aprende, pero es menos preciso que un modelo complejo.
- **Aislamiento contra completitud:** buscar las alternativas en una cola aparte protege los tiempos del panel y de los avisos (QA-1, QA-2), a cambio de que en un pico no todas las cancelaciones reciban sugerencia.

**Riesgos:**
- **Usuarios nuevos sin historial** (arranque en frío): se usan los pesos del modelo general hasta que el usuario responda algunas sugerencias.
- **Disrupción masiva:** muchas cancelaciones juntas disparan muchas búsquedas de alternativas a los proveedores. **Mitigado:** las búsquedas no corren dentro del procesamiento de eventos sino en una cola aparte, con tiempo máximo, tamaño máximo y prioridad por cercanía del viaje, y respetando los límites de cada proveedor (ADR-0011). Así, una búsqueda lenta nunca demora la llegada de una cancelación al panel (QA-1).
- **El modelo solo aprende de lo que se mostró:** las alternativas que nunca se sugieren nunca reciben respuesta. En la evolución, conviene mostrar de vez en cuando opciones distintas.

**Kanban de drivers (al cierre de la iteración 5)**

| No abordado | Parcialmente abordado | Abordado |
|---|---|---|
| — | QA-1, QA-4, QA-5, QA-13 | UC-1, UC-2, UC-3, UC-4, UC-5, UC-6, UC-7, UC-8, UC-9, UC-10<br>QA-2, QA-3, QA-6, QA-7, QA-8, QA-9, QA-10, QA-11, QA-12, QA-14<br>CON-1, CON-2, CON-3<br>CRN-1, CRN-2, CRN-3 |

Todos los drivers tienen decisiones de diseño. QA-1, QA-4, QA-5 y QA-13 quedan parciales hasta validarlos con pruebas de carga.
