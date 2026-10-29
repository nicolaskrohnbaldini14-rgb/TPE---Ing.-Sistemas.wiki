# ADR-0011: Reintentos y circuit breaker con los sistemas externos

**Estado:** Aceptada · **Fecha:** 2026-10-29 · **Iteración:** [2](03-Iteracion-2)

## Contexto y problema
Las reservas llegan de sistemas que no controlamos (CON-2): proveedores de correo, aerolíneas, hoteles, rentadoras y agencias. Esos sistemas se caen, responden lento, limitan cuántos pedidos aceptan o mandan mensajes que no se entienden. Si cada falla se pierde o nos traba, no se cumplen QA-1 (cambios en ≤ 5 min) ni QA-6 (99 % de la información intercambiada correctamente). ¿Cómo tratamos las fallas de los terceros?

## Opciones consideradas
1. Reintentar enseguida hasta que responda
2. Reintentos con espera creciente + circuit breaker por proveedor + respetar sus límites de pedidos + bandeja para revisar lo que no se entiende
3. Descartar el mensaje o la consulta si falla

## Resultado
**Elegida: opción 2**, porque no se pierde ningún mensaje, no saturamos al proveedor y un proveedor caído no frena a los demás (*Retry*, patrón *Circuit Breaker*, *Manage Work Requests*).

Cómo funciona:
- **Reintento con espera creciente:** si una llamada falla por un error temporal, se reintenta esperando cada vez más (por ejemplo 1 s, 2 s, 4 s…).
- **Circuit breaker por proveedor:** si las llamadas a un proveedor fallan muchas veces seguidas, se deja de llamarlo un rato y después se prueba de nuevo.
- **Límites de pedidos:** se respeta cuántos pedidos por minuto acepta cada proveedor.
- **Bandeja de revisión:** lo que no se puede interpretar se aparta sin frenar el resto.

El detalle por sistema externo está en la tabla de interfaces requeridas de la [Iteración 2](03-Iteracion-2).

### Consecuencias
- (+) Una falla de un tercero no se convierte en una falla nuestra.
- (+) No nos bloquean por hacer demasiados pedidos.
- (−) Mientras un proveedor está caído, sus cambios tardan más en llegar.
- (−) Hay que configurar los tiempos de espera y los umbrales de cada proveedor.

## Alternativas descartadas

| Alternativa | Táctica / patrón | A favor | Por qué se descartó |
|---|---|---|---|
| Reintentar enseguida hasta que responda | *Retry* (sin espera) | Simple | Si el proveedor está caído o saturado, lo empeora, y nos puede bloquear por exceso de pedidos |
| Descartar el mensaje o la consulta si falla | — | No suma lógica | Se pierden reservas y cambios: rompe QA-1 y QA-6 |

## Tradeoffs

- **Disponibilidad contra latencia:** el sistema sigue funcionando aunque un proveedor falle, pero los cambios de ese proveedor se demoran mientras dure la falla (QA-1).
- **Robustez contra complejidad:** hay más lógica y más parámetros para ajustar por proveedor.
