# ADR-0015: Base de datos con réplica sincrónica en otra zona

**Estado:** Aceptada · **Fecha:** 2026-10-29 · **Iteración:** [4](05-Iteracion-4)

## Contexto y problema
Todas las réplicas del monolito usan la misma base de datos (ADR-0001). Si la base se cae, se cae todo el sistema, aunque las réplicas del programa sigan funcionando. Con un presupuesto de ≤ 5 min/mes sin servicio (QA-4), la base no puede ser un punto único de falla. ¿Cómo hacemos que la base siga disponible si se cae su zona?

## Opciones consideradas
1. Una sola base
2. Base gestionada con una réplica sincrónica en otra zona y cambio automático si se cae la principal
3. Una sola base con backups periódicos

## Resultado
**Elegida: opción 2**, porque cada escritura se guarda en las dos zonas antes de confirmarse, así que la réplica está siempre al día. Si la principal deja de responder, se detecta (*Heartbeat*) y la réplica pasa a ser la principal en menos de un minuto, sin perder datos (*Active Redundancy*).

### Consecuencias
- (+) La caída de una zona cuesta menos de 1 minuto sin servicio.
- (+) No se pierden datos al cambiar de base.
- (+) El outbox (ADR-0010) también queda replicado, porque es una tabla de la misma base.
- (−) Cuesta el doble que una sola base.
- (−) Cada escritura tarda un poco más, porque espera la confirmación de la otra zona.

## Alternativas descartadas

| Alternativa | Táctica / patrón | A favor | Por qué se descartó |
|---|---|---|---|
| Una sola base | — | Barata y simple | Si se cae, se cae todo el sistema: rompe QA-4 |
| Una sola base con backups periódicos | *Spare* (respaldo en frío) | Barata y recupera los datos | Restaurar un backup lleva horas, y se pierde lo escrito desde el último backup |

## Tradeoffs

- **Disponibilidad contra costo:** se paga una base que normalmente solo copia datos.
- **Disponibilidad contra performance:** cada escritura espera a la otra zona (milisegundos), pero las lecturas del panel no se ven afectadas porque salen de la vista precalculada (ADR-0005).
