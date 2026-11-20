# ADR-0017: El recomendador es un módulo del monolito, con entrenamiento aparte

**Estado:** Aceptada · **Fecha:** 2026-11-20 · **Iteración:** [5](08-Iteracion-5)

## Contexto y problema
Para la entrega final elegimos el Sistema de Recomendación (UC-9, UC-10). Tiene dos partes con cargas muy distintas: **servir** sugerencias (rápido, por usuario, cada vez que cambia una reserva) y **entrenar** el modelo general (pesado, con los datos de todos los usuarios). El modelo tiene que aprender del feedback (CRN-3) y poder cambiarse sin tocar el resto (QA-14). ¿Dónde corre cada parte?

## Opciones consideradas
1. Un microservicio aparte
2. Módulo Recommendation dentro del monolito para servir las sugerencias + entrenamiento del modelo general aparte, en la infraestructura de analítica
3. Un servicio comercial de recomendaciones

## Resultado
**Elegida: opción 2**, porque sigue el estilo del sistema (ADR-0001) y separa lo pesado: el módulo sirve las sugerencias con sus propias tablas y se comunica por eventos (*Encapsulate*), mientras que el entrenamiento corre sobre la copia de los datos del Data Warehouse (ADR-0006, *Maintain Multiple Copies of Data*), sin competir con el panel.

### Consecuencias
- (+) No suma infraestructura nueva para servir sugerencias.
- (+) El entrenamiento pesado no afecta a los usuarios.
- (+) Como tiene su fachada, sus eventos y sus tablas, se puede separar más adelante con el patrón *Strangler*.
- (−) Si el cálculo de sugerencias crece mucho, consume recursos de las mismas réplicas que el panel.

## Alternativas descartadas

| Alternativa | Táctica / patrón | A favor | Por qué se descartó |
|---|---|---|---|
| Un microservicio aparte | Patrón *Microservices* | Escala y se despliega por separado | Otra pieza para operar; el ADR-0001 dice separar un módulo solo ante un disparador, y hoy no hay ninguno |
| Un servicio comercial de recomendaciones | *Use an Intermediary* (externo) | Listo para usar | Los datos personales salen del sistema, se paga por consulta y no aprende de nuestro feedback como queremos |

## Tradeoffs

- **Simplicidad contra escalabilidad fina:** servir dentro del monolito es simple, pero escala junto con el resto. Es el primer candidato a separarse si aparece el disparador del ADR-0001.
- **Aislamiento contra frescura:** entrenar en el Data Warehouse no afecta a los usuarios, pero el modelo general se actualiza con horas de atraso.
