# ADR-0010: Outbox para no perder eventos

**Estado:** Aceptada · **Fecha:** 2026-10-28 · **Iteración:** [4](05-Iteracion-4)

## Contexto y problema
El bus de eventos del monolito es interno (ADR-0001). Si una réplica se cae justo después de guardar un cambio, los eventos que todavía no se habían procesado se pierden. Eso rompe la medida "0 eventos perdidos" de QA-5 y pone en riesgo QA-1 (el cambio no llega al panel). ¿Cómo hacemos que los eventos sean durables?

## Opciones consideradas
1. Bus de eventos solo en memoria
2. Outbox: el evento se guarda en la base en la misma transacción que el cambio, y un publicador lo envía al bus
3. Un broker externo (por ej. Kafka gestionado)

## Resultado
**Elegida: opción 2**, porque el cambio y su evento se guardan juntos o no se guarda ninguno (*Transactions*): si la réplica se cae, el evento queda en la tabla outbox y otra réplica lo publica (*Retry*). No suma infraestructura nueva, a diferencia del broker externo.

**Si un evento falla siempre:** se reintenta en las vueltas siguientes del publicador; después de 5 intentos pasa a una tabla de **eventos fallidos** para revisarlo a mano. Mientras tanto, los eventos que vienen atrás se siguen publicando, así un evento con problemas no traba a todo el sistema.

### Consecuencias
- (+) No se pierde ningún evento aunque se caiga una réplica (QA-5).
- (+) La base ya está replicada entre zonas, así que el outbox también.
- (−) Un evento puede publicarse dos veces (si se cae la réplica después de publicarlo y antes de marcarlo como enviado): los módulos que lo consumen tienen que ignorar los repetidos.
- (−) Los eventos tardan un poco más en publicarse (segundos, nada frente a los 5 min de QA-1).
- (−) Un evento que se reintenta puede llegar después de otro más nuevo. Los módulos que lo consumen usan la versión de cada reserva para ignorar los cambios más viejos que lo que ya tienen.
- (−) Los eventos fallidos hay que revisarlos y reenviarlos a mano.

## Alternativas descartadas

| Alternativa | Táctica / patrón | A favor | Por qué se descartó |
|---|---|---|---|
| Bus de eventos solo en memoria | Pub-sub | Lo más simple y rápido | Si se cae la réplica, se pierden los eventos que estaban en camino: rompe "0 eventos perdidos" (QA-5) |
| Un broker externo (por ej. Kafka gestionado) | Pub-sub + *Active Redundancy* (broker replicado) | Guarda los eventos y escala mucho | Otra pieza para operar, monitorear y pagar; más de lo que necesita una startup |

## Tradeoffs

- **Durabilidad contra latencia:** ningún evento se pierde, pero tardan un poco más en publicarse.
- **Durabilidad contra simplicidad de los consumidores:** un evento puede llegar dos veces, así que cada módulo que lo consume tiene que ignorar los repetidos.
