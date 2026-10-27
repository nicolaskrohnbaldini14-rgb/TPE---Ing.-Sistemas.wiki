# ADR-0002: Contenedores en la nube, en varias zonas

**Estado:** Aceptada · **Fecha:** 2026-10-26 · **Iteración:** [1](02-Iteracion-1)

## Contexto y problema
Los servicios tienen que poder agregar capacidad sola ante picos (QA-4) y reemplazar las instancias que se caen. ¿Dónde corren?

## Opciones consideradas
1. Máquinas virtuales con autoescalado
2. Contenedores en Kubernetes gestionado, repartidos en 3 zonas

## Resultado
**Elegida: opción 2**, porque escala más rápido, reemplaza solo los contenedores caídos y deja varias réplicas en zonas distintas (*Increase Resources*, *Active Redundancy*).

### Consecuencias
- (+) Autoescalado rápido.
- (+) Si se cae una zona, las otras siguen atendiendo.
- (−) Hay que aprender Kubernetes.
