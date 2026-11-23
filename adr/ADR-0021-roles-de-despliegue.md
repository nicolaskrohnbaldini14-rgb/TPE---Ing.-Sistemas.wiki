# ADR-0021: El monolito se despliega en dos roles, web y procesamiento

**Estado:** Aceptada · **Fecha:** 2026-11-20 · **Iteración:** [4](05-Iteracion-4)

## Contexto y problema
Con el monolito modular (ADR-0001), todas las réplicas son iguales y escalan juntas. En una disrupción masiva el tráfico se duplica (QA-5) y la ingesta recibe una ráfaga de cambios: para sumar capacidad de ingesta habría que duplicar también el panel, y un pico de ingesta le quitaría recursos a las lecturas de la misma réplica. ¿Cómo escalamos la ingesta por separado sin pasar a microservicios?

## Opciones consideradas
1. Todas las réplicas iguales: se escala todo junto
2. El mismo monolito desplegado en dos roles: réplicas "web", que atienden los pedidos HTTP, y réplicas "procesamiento", que consumen los eventos. Cada rol se escala por separado
3. Separar la ingesta como microservicio

## Resultado
**Elegida: opción 2**, porque se escala solo lo que hace falta (*Maintain Multiple Copies of Computations*, por rol) y sigue siendo un solo código y un solo programa: el rol se elige al arrancar.

Cómo funciona:
- Las réplicas **web** atienden HTTP (panel, carga manual, compartir, webhooks, respuestas a sugerencias). Guardan cada cambio y su evento en la tabla outbox (ADR-0010) y leen el panel de su vista precalculada (ADR-0005).
- Las réplicas **procesamiento** leen la tabla outbox y ejecutan los módulos que consumen eventos: ingesta, itinerario, recomendador, avisos, analítica. También mantienen la vista del panel. El recomendador hace sus búsquedas a los proveedores en un grupo de hilos propio, con tiempo máximo y cola priorizada (ADR-0018), para que una búsqueda lenta no demore a los demás consumidores.
- El autoescalado mira cada rol con su propia métrica: pedidos por segundo para web, eventos pendientes en el outbox para procesamiento.

### Consecuencias
- (+) En una disrupción se suman réplicas de procesamiento sin tocar las de web, y viceversa.
- (+) Un pico de ingesta no le quita recursos al panel (QA-2 y QA-5).
- (+) No hace falta un broker externo: la tabla outbox hace de canal entre los dos roles.
- (−) Hay dos tipos de réplica para configurar y monitorear.
- (−) Todas las escrituras siguen yendo a la misma base de la región (riesgo anotado en la Iteración 4).

## Alternativas descartadas

| Alternativa | Táctica / patrón | A favor | Por qué se descartó |
|---|---|---|---|
| Todas las réplicas iguales: se escala todo junto | *Maintain Multiple Copies of Computations* | Lo más simple | Para sumar capacidad de ingesta hay que duplicar también el panel, y un pico de ingesta compite con las lecturas en la misma réplica |
| Separar la ingesta como microservicio | Patrón *Microservices* | Escala y falla por separado | Otra pieza para desplegar y operar; el ADR-0001 dice separar un módulo solo ante un disparador, y los roles resuelven el problema antes de llegar a eso |

## Tradeoffs

- **Escalabilidad contra simplicidad de operación:** cada parte escala por separado, a cambio de manejar dos tipos de réplica.
- **Escalar por rol contra escalar por módulo:** los roles separan "atender" de "procesar", pero no separan un módulo de otro. Si un módulo necesitara escalar solo, se aplica el disparador del ADR-0001 y se lo separa con el patrón *Strangler*.
