# 8. Prototipo

El código está en la pestaña **Code**: [TPE---Ing.-Sistemas](https://github.com/nicolaskrohnbaldini14-rgb/TPE---Ing.-Sistemas). 
El README explica cómo correrlo y tiene una demo paso a paso.

## Qué muestra

Es el **monolito modular** de la [vista de módulos](06-Vista-final) implementado en Java, con el flujo principal funcionando de punta a punta:

1. Una reserva llega por **webhook de un proveedor** o por **correo**.
2. Se traduce al **modelo común**.
3. **Itinerary** la guarda, evita duplicados y la agrupa en un viaje.
4. El evento sale por el **outbox**.
5. El **panel** y los **avisos** se actualizan.

También incluye la carga manual, compartir un viaje con personas designadas, el archivado de viajes terminados y el **sistema de recomendación**: cuando se cancela un vuelo aparece una alternativa, y lo que el usuario responde cambia las sugerencias siguientes.

| Módulo | Qué se ve funcionando | Decisión |
|---|---|---|
| Mail Connector | Filtro por whitelist: los correos que no son de viajes se descartan | ADR-0003 |
| Email Parser | Extrae vuelos y hoteles de correos con plantilla | ADR-0003 |
| Partner Integration | Dos proveedores con formatos distintos, cada uno con su adaptador | ADR-0004 |
| Itinerary | Evita duplicados, agrupa en viajes, archiva; publica por outbox | ADR-0001, ADR-0010 |
| Dashboard Query | Panel precalculado por usuario | ADR-0005 |
| Sharing | Compartir y revocar; sin permiso no se ve el viaje; publica por outbox | ADR-0009, ADR-0010 |
| Notification | Aviso de cada cambio | ADR-0005 |
| Recommendation | Sugiere una alternativa ante una cancelación; aceptar, rechazar o ajustar cambia los pesos del usuario y las sugerencias siguientes | ADR-0017 a ADR-0020 |

## Pruebas

| Prueba | Qué verifica | Driver / ADR |
|---|---|---|
| Fronteras | Ningún módulo usa algo de otro que no esté en la vista de módulos, y siempre a través de su fachada | ADR-0001 |
| Outbox | Si un evento falla, se reintenta y después de 5 intentos se aparta sin trabar a los demás | ADR-0010 |
| Punta a punta | 26 resultados: ingesta, panel, cancelación, recomendador, carga manual, compartir y archivado | UC-1 a UC-10 |
| Carga del panel | Tiempo de respuesta del panel con muchos pedidos en paralelo | QA-2, QA-5 |

**Resultado de la prueba de carga** (10.000 pedidos al panel, 50 en paralelo, en una notebook):

| Escenario | p50 | p95 | p99 |
|---|---|---|---|
| Solo lecturas | 13 ms | 35 ms | 62 ms |
| Lecturas mientras entran ~1.000 webhooks | 12 ms | 29 ms | 47 ms |

> **Aclaración:** es una medición local, con los datos en memoria y un solo programa. Sirve como evidencia de orden de magnitud para QA-2 (muy por debajo de 800 ms) y muestra que la ingesta no frena al panel, que es lo que promete el CQRS (ADR-0005). No reemplaza una prueba en el entorno real con 4 M de usuarios, por eso QA-5 sigue como parcial.

## Pendientes

- **Infraestructura:** todo está en memoria, el login es simulado y corre una sola instancia, que cumple los dos roles (web y procesamiento) a la vez. Faltan la base con un esquema por módulo, el login real, las réplicas por rol (ADR-0021) y las regiones.
- **Outbox:** en el prototipo lo usan Itinerary, Sharing y Recommendation; los módulos de ingesta todavía publican directo en el bus.
- **Funcionalidad que no está:** el correo real con OAuth, la consulta periódica a proveedores sin webhooks, la agencia, la analítica, la app móvil con GPS y la internacionalización.
- **Validación:** pruebas de carga y de fallas en el entorno real para QA-1, QA-4 y QA-5, que siguen como parciales.
- **Recomendador:** las alternativas salen de un catálogo de ejemplo en lugar de consultarse a los proveedores, así que la búsqueda se hace en el momento, sin la cola aparte del ADR-0018 (con un catálogo local no hay demora que aislar). Tampoco está implementado el reentrenamiento nocturno del modelo general.

El detalle de cada punto, con el driver al que corresponde, está en el README del código.
