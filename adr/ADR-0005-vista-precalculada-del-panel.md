# ADR-0005: Vista precalculada del panel (CQRS)

**Estado:** Aceptada · **Fecha:** 2026-10-26 · **Iteración:** [3](04-Iteracion-3)

## Contexto y problema
El panel tiene que responder en ≤ 800 ms (QA-2), incluso en los picos de una disrupción, que es justo cuando más reservas cambian (QA-5).

## Opciones consideradas
1. Armar el panel consultando la base de Itinerary en cada pedido
2. Mantener un documento de panel ya armado por usuario, que se actualiza con cada evento de cambio (CQRS)
3. Una caché (Redis) delante de la base que guarda las consultas recientes

## Resultado
**Elegida: opción 2**, porque leer el panel pasa a ser una sola lectura por usuario y la carga de lectura no compite con la de escritura (*Maintain Multiple Copies of Data*).

### Consecuencias
- (+) Respuesta rápida y fácil de escalar.
- (−) El panel puede tardar unos segundos en reflejar un cambio.
- (−) Los datos quedan guardados dos veces.

## Alternativas descartadas

| Alternativa | Táctica / patrón | A favor | Por qué se descartó |
|---|---|---|---|
| Armar el panel consultando la base de Itinerary en cada pedido | — | No agrega nada nuevo | Consultas pesadas en cada pedido, justo en los picos (QA-2, QA-5) |
| Una caché (Redis) delante de la base que guarda las consultas recientes | *Maintain Multiple Copies of Data* (caché) | Muy rápida cuando el dato está en la caché | En una disrupción cambian muchas reservas a la vez y la caché se vacía justo en el pico; además hay que decidir cuándo invalidarla |

## Tradeoffs

- **Performance contra consistencia:** leer el panel es una sola consulta, pero un cambio puede tardar unos segundos en verse. Es aceptable porque QA-1 da 5 minutos.
- **Performance contra almacenamiento:** los datos se guardan dos veces (en Itinerary y en la vista del panel).
