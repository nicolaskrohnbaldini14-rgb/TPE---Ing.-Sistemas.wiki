# ADR-0001: Microservicios comunicados por eventos

**Estado:** Aceptada · **Fecha:** 2026-10-26 · **Iteración:** [1](02-Iteracion-1)

## Contexto y problema
La ingesta (leer correos y APIs todo el tiempo) y la lectura del panel (picos de usuarios) tienen cargas muy distintas. ¿Qué estructura permite escalarlas por separado? (CRN-1, QA-4)

## Opciones consideradas
1. Monolito en capas
2. Microservicios comunicados por un bus de eventos (Kafka)

## Resultado
**Elegida: opción 2**, porque cada servicio escala y falla por separado, y los eventos desacoplan la ingesta del panel.

### Consecuencias
- (+) Se escala solo lo que hace falta (QA-4).
- (+) Si se cae la ingesta, el panel sigue funcionando.
- (−) Hay más piezas para operar.
- (−) Los datos tardan unos segundos en propagarse entre servicios.
