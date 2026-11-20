# ADR-0018: Las sugerencias se calculan por eventos y se guardan en el panel

**Estado:** Aceptada · **Fecha:** 2026-11-20 · **Iteración:** [5](08-Iteracion-5)

## Contexto y problema
Las sugerencias tienen que ser proactivas: si se cancela un vuelo, la alternativa tiene que aparecer en ≤ 5 min (QA-13). Al mismo tiempo, el panel tiene que seguir respondiendo en ≤ 800 ms (QA-2). ¿Cuándo se calculan las sugerencias?

## Opciones consideradas
1. Al abrir el panel
2. Por eventos: cuando llega `ReservaActualizada`, se calculan las sugerencias de ese viaje, se publican como `SugerenciaGenerada` y el panel las guarda en su vista
3. Una vez por noche, para todos los usuarios

## Resultado
**Elegida: opción 2**, porque reacciona en el momento en que cambia una reserva (pub-sub) y deja la sugerencia ya lista dentro de la vista del panel (*Maintain Multiple Copies of Data*). Leer el panel sigue siendo una sola consulta, igual que en el ADR-0005.

### Consecuencias
- (+) La alternativa a una cancelación llega en segundos, junto con el aviso.
- (+) El panel no se vuelve más lento.
- (−) Se calculan sugerencias que quizás nadie mire.
- (−) En una disrupción masiva hay muchos cálculos y muchas búsquedas a los proveedores al mismo tiempo; se respetan sus límites (ADR-0011).

## Alternativas descartadas

| Alternativa | Táctica / patrón | A favor | Por qué se descartó |
|---|---|---|---|
| Al abrir el panel | — | Siempre frescas | Suman tiempo a cada lectura del panel: ponen en riesgo los 800 ms de QA-2 |
| Una vez por noche, para todos los usuarios | *Schedule Resources* | Barato y simple | No es proactivo: una cancelación de la mañana recibe su alternativa al día siguiente (rompe QA-13) |

## Tradeoffs

- **Proactividad contra costo de cálculo:** se llega a tiempo, a cambio de calcular sugerencias que pueden no usarse.
- **Performance contra almacenamiento:** las sugerencias se guardan también en la vista del panel.
