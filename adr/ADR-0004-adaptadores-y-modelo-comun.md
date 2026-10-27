# ADR-0004: Un adaptador por proveedor + modelo común de reserva

**Estado:** Aceptada · **Fecha:** 2026-10-26 · **Iteración:** [2](03-Iteracion-2)

## Contexto y problema
Cada aerolínea, hotel, rentadora y agencia tiene su propio formato (QA-6), y en el futuro se van a sumar medios de transporte nuevos (QA-10).

## Opciones consideradas
1. Que cada módulo entienda el formato de cada proveedor
2. Un adaptador por proveedor que traduce a un modelo común de reserva; cada medio de transporte entra como un plugin
3. Usar un agregador comercial que ya unifica a los proveedores

## Resultado
**Elegida: opción 2**, porque el núcleo conoce un solo formato, y un proveedor o un medio nuevo es un módulo nuevo (*Use an Intermediary*, *Tailor Interface*, *Defer Binding*).

### Consecuencias
- (+) Un cambio en la API de un proveedor solo toca su adaptador.
- (+) Para sumar trenes o autobuses no hace falta tocar el núcleo (QA-10).
- (−) Hay una traducción más en el camino.
