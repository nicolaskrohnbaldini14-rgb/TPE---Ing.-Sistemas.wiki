# ADR-0020: Las respuestas del usuario ajustan sus pesos al instante y entrenan el modelo general cada noche

**Estado:** Aceptada · **Fecha:** 2026-11-20 · **Iteración:** [5](08-Iteracion-5)

## Contexto y problema
El enunciado pide un esquema *human-in-the-loop*: el usuario acepta, rechaza o ajusta las sugerencias (UC-10), y eso tiene que refinar el modelo de forma continua (CRN-3). Con millones de usuarios, hay que decidir cómo y cuándo se aprende de cada respuesta.

## Opciones consideradas
1. Ignorar las respuestas
2. Cada respuesta es un evento `SugerenciaRespondida`: ajusta al instante los pesos de ese usuario y además alimenta el reentrenamiento periódico del modelo general en el Data Warehouse
3. Reentrenar el modelo general con cada respuesta

## Resultado
**Elegida: opción 2**, porque aprende en dos niveles. Los **pesos del usuario** cambian al instante: si dice "prefiero sin escalas", la próxima sugerencia ya lo tiene en cuenta. El **modelo general**, que usan los usuarios nuevos, se reentrena cada noche con las respuestas de todos, que llegan al Data Warehouse por evento (pub-sub, *Maintain Multiple Copies of Data*).

### Consecuencias
- (+) El usuario ve enseguida que su respuesta sirvió.
- (+) El modelo general mejora sin costo por cada clic.
- (+) Las respuestas se guardan y se pueden revisar o usar para evaluar el modelo.
- (−) El modelo general aprende con horas de atraso.
- (−) Las respuestas son datos personales: viajan al Data Warehouse pseudonimizadas (ADR-0006).

## Alternativas descartadas

| Alternativa | Táctica / patrón | A favor | Por qué se descartó |
|---|---|---|---|
| Ignorar las respuestas | — | Nada que guardar | No hay *human-in-the-loop*: no cumple CRN-3 |
| Reentrenar el modelo general con cada respuesta | — | Aprende al instante | Carísimo con millones de usuarios, y un clic raro cambia lo que ven todos |

## Tradeoffs

- **Personalización inmediata contra estabilidad del modelo general:** lo individual cambia al instante, lo general cambia despacio y con los datos de todos.
- **Aprendizaje contra privacidad:** aprender requiere guardar respuestas; se pseudonimizan para entrenar y el usuario puede ver y borrar sus preferencias.
