# ADR-0006: Analítica en una base separada

**Estado:** Aceptada · **Fecha:** 2026-10-26 · **Iteración:** [3](04-Iteracion-3)

## Contexto y problema
El equipo de datos va a correr consultas analíticas pesadas (UC-8), y esas consultas no pueden frenar a los usuarios (CRN-2).

## Opciones consideradas
1. Consultar las bases del sistema
2. Copiar los eventos a un data warehouse separado
3. Una réplica de la base solo para analítica

## Resultado
**Elegida: opción 2**, porque las consultas pesadas corren en otra infraestructura y no afectan al panel.

Los datos llegan **pseudonimizados**: se reemplaza el identificador del usuario por otro que no permite saber quién es. Desde la Iteración 5, el Data Warehouse también recibe las respuestas a las sugerencias y es donde se reentrena cada noche el modelo general del recomendador (ADR-0017, ADR-0020).

### Consecuencias
- (+) No hay impacto en los usuarios.
- (+) El entrenamiento del recomendador reusa la misma infraestructura, sin competir con el panel.
- (−) Los datos analíticos llegan con unos minutos de atraso.

## Alternativas descartadas

| Alternativa | Táctica / patrón | A favor | Por qué se descartó |
|---|---|---|---|
| Consultar las bases del sistema | — | Datos al instante | Las consultas pesadas frenan a los usuarios (CRN-2, QA-2) |
| Una réplica de la base solo para analítica | *Maintain Multiple Copies of Data* (réplica de lectura) | Aísla la carga | Las tablas operativas no están pensadas para análisis: las consultas quedan lentas y complicadas |

## Tradeoffs

- **Aislamiento contra frescura:** las consultas pesadas no afectan a los usuarios, pero los datos llegan con minutos de atraso. Para tendencias y destinos, alcanza.
- **Aislamiento contra costo:** hay una base más para pagar y mantener.
