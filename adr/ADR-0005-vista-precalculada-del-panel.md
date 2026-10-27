# ADR-0005: Vista precalculada del panel (CQRS)

**Estado:** Aceptada · **Fecha:** 2026-10-26 · **Iteración:** [3](04-Iteracion-3)

## Contexto y problema
El panel tiene que responder en ≤ 800 ms (QA-2), incluso en los picos de una disrupción, que es justo cuando más reservas cambian (QA-4).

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
