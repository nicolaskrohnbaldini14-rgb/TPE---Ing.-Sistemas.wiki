# ADR-0002: Contenedores en la nube, en varias zonas

**Estado:** Aceptada · **Fecha:** 2026-10-26 · **Iteración:** [1](02-Iteracion-1)

## Contexto y problema
El monolito (ADR-0001) tiene que poder agregar réplicas solo ante picos (QA-5) y seguir atendiendo si se cae una réplica o una zona (QA-4). ¿Dónde corre?

## Opciones consideradas
1. Máquinas virtuales con autoescalado
2. Contenedores en Kubernetes gestionado, repartidos en 3 zonas
3. Un solo servidor grande

## Resultado
**Elegida: opción 2**, porque escala más rápido, reemplaza solo los contenedores caídos y deja varias réplicas en zonas distintas (*Maintain Multiple Copies of Computations*, *Active Redundancy*).

### Consecuencias
- (+) Autoescalado rápido.
- (+) Si se cae una zona, las otras siguen atendiendo.
- (−) Hay que aprender Kubernetes.
