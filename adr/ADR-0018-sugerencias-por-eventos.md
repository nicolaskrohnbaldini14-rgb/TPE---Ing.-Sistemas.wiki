# ADR-0018: Las sugerencias se calculan por eventos y se guardan en el panel

**Estado:** Aceptada · **Fecha:** 2026-11-20 · **Iteración:** [5](08-Iteracion-5)

## Contexto y problema
Las sugerencias tienen que ser proactivas: si se cancela un vuelo, la alternativa tiene que aparecer en ≤ 5 min (QA-13). Al mismo tiempo, el panel tiene que seguir respondiendo en ≤ 800 ms (QA-2). ¿Cuándo se calculan las sugerencias?

## Opciones consideradas
1. Al abrir el panel
2. Por eventos: cuando llega `ReservaActualizada` con una **cancelación**, se buscan alternativas para esa reserva, se publica la mejor como `SugerenciaGenerada` y el panel la guarda en su vistaen su vista
3. Una vez por noche, para todos los usuarios

## Resultado
**Elegida: opción 2**, porque reacciona en el momento en que cambia una reserva (pub-sub) y deja la sugerencia ya lista dentro de la vista del panel (*Maintain Multiple Copies of Data*). Leer el panel sigue siendo una sola consulta, igual que en el ADR-0005.

**Cómo se hace la búsqueda de alternativas sin frenar al resto.** Buscar alternativas es una llamada a un sistema externo (`buscarAlternativas()` de Partner Integration) y puede tardar o fallar. Por eso el recomendador **no busca dentro del procesamiento del evento**:

1. Al consumir `ReservaActualizada` con una cancelación, Recommendation solo anota un **pedido de alternativas** en su propia cola y termina enseguida. Así, el evento sigue su camino y el panel, los avisos y la analítica no esperan al proveedor.
2. Un grupo de hilos propio del recomendador, dentro del rol procesamiento (ADR-0021), atiende esa cola en paralelo (*Introduce Concurrency*).
3. Cada búsqueda tiene un tiempo máximo de 10 s (*Bound Execution Times*, *Timeout*) y pasa por el circuit breaker y los límites de pedidos de cada proveedor (ADR-0011). Si no responde a tiempo, esa cancelación queda sin sugerencia y el resto sigue normalmente.
4. La cola tiene un tamaño máximo (*Bound Queue Sizes*) y atiende primero los viajes más próximos (*Prioritize Events*). En una disrupción masiva, si se llena, se descartan los pedidos de viajes lejanos: el viajero que sale mañana recibe su alternativa antes que el que sale en un mes.

### Consecuencias
- (+) La alternativa a una cancelación llega en segundos, junto con el aviso.
- (+) El panel no se vuelve más lento.
- (−) Se calculan sugerencias que quizás nadie mire.
- (+) Un proveedor lento o caído no demora la actualización del panel ni los avisos: QA-13 no arrastra a QA-1.
- (−) En una disrupción masiva hay muchas búsquedas a los proveedores al mismo tiempo. Se acotan con la cola priorizada y los límites de cada proveedor (ADR-0011), así que algunas cancelaciones de viajes lejanos pueden quedarse sin sugerencia.
- (−) Hay una cola y un grupo de hilos más para configurar y monitorear.

## Alternativas descartadas

| Alternativa | Táctica / patrón | A favor | Por qué se descartó |
|---|---|---|---|
| Al abrir el panel | — | Siempre frescas | Suman tiempo a cada lectura del panel: ponen en riesgo los 800 ms de QA-2 |
| Una vez por noche, para todos los usuarios | *Schedule Resources* | Barato y simple | No es proactivo: una cancelación de la mañana recibe su alternativa al día siguiente (rompe QA-13) |

## Tradeoffs

- **Proactividad contra costo de cálculo:** se llega a tiempo, a cambio de calcular sugerencias que pueden no usarse.
- **Performance contra almacenamiento:** las sugerencias se guardan también en la vista del panel.
- **Aislamiento contra completitud:** la búsqueda aparte protege a QA-1 y QA-2, a cambio de que en un pico no todas las cancelaciones reciban sugerencia.
