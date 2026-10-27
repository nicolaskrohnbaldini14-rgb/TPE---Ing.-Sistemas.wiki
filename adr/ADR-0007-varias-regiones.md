# ADR-0007: Despliegue en varias regiones

**Estado:** Aceptada · **Fecha:** 2026-10-26 · **Iteración:** [4](05-Iteracion-4)

## Contexto y problema
El sistema es global y tolera como máximo 5 min/mes sin servicio (QA-3, QA-8, CON-3). Con una sola región, si la región se cae, se cae todo.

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
