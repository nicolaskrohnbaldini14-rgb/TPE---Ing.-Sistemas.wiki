# ADR-0007: Despliegue en varias regiones

**Estado:** Aceptada · **Fecha:** 2026-10-26 · **Iteración:** [4](05-Iteracion-4)

## Contexto y problema
El sistema es global y tolera como máximo 5 min/mes sin servicio (QA-4, CON-3). Con una sola región, si la región se cae, se cae todo.

## Opciones consideradas
1. Una región con backups en otra
2. Varias regiones activas: cada usuario tiene su región, y los datos se copian a una región de respaldo que toma el control si la primera cae
3. Una base de datos global sobre la que escriben todas las regiones

## Resultado
**Elegida: opción 2**, porque una caída afecta solo a los usuarios de esa región y se conmuta en minutos (*Passive Redundancy*, *Heartbeat*). Además, deja al sistema preparado para operar en varios países.

### Consecuencias
- (+) Se recupera en minutos y no en horas.
- (+) Cada usuario es atendido cerca de donde está.
- (−) Cuesta más, porque hay regiones de respaldo.
- (−) Al conmutar se pueden perder unos segundos de datos.

## Alternativas descartadas

| Alternativa | Táctica / patrón | A favor | Por qué se descartó |
|---|---|---|---|
| Una región con backups en otra | *Spare* (respaldo en frío) | Barato | Si se cae la región, se tarda horas en volver: rompe QA-4 |
| Una base de datos global sobre la que escriben todas las regiones | *Active Redundancy* (entre regiones) | Los datos son siempre iguales en todo el mundo | Muy cara, y cada escritura tarda más por la distancia entre regiones (afecta QA-2) |

## Tradeoffs

- **Disponibilidad contra costo:** se pagan regiones de respaldo que casi nunca se usan.
- **Disponibilidad contra consistencia:** la copia a la región de respaldo no es instantánea, así que al conmutar se pueden perder unos segundos de datos.
