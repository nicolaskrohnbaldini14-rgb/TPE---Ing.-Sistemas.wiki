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

Una prueba de punta a punta recorre estos flujos y verifica 19 resultados. Otra prueba verifica que, si un evento falla, se reintenta y después de 5 intentos se aparta sin trabar a los demás.

## Pendientes

- **Infraestructura:** todo está en memoria, el login es simulado y corre una sola instancia. Faltan la base con un esquema por módulo, el login real, las réplicas y las regiones.
- **Outbox:** en el prototipo lo usan Itinerary y Sharing; los módulos de ingesta todavía publican directo en el bus.
- **Funcionalidad que no está:** el correo real con OAuth, la consulta periódica a proveedores sin webhooks, la agencia, la analítica, la app móvil con GPS y la internacionalización.
- **Validación:** pruebas de carga para medir QA-2, QA-4 y QA-5, que hoy figuran como parciales.
- **Recomendador:** las alternativas salen de un catálogo de ejemplo en lugar de consultarse a los proveedores, y el reentrenamiento nocturno del modelo general no está implementado.

El detalle de cada punto, con el driver al que corresponde, está en el README del código.
