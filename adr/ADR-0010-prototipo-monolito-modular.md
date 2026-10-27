# ADR-0010: El prototipo se implementa como monolito modular

**Estado:** Aceptada · **Fecha:** 2026-10-27 · **Relacionado con:** [ADR-0001](ADR-0001-microservicios-y-eventos)

## Contexto y problema
La arquitectura objetivo son microservicios comunicados por eventos (ADR-0001). Pero el prototipo tiene que tener un alcance acotado, ser trazable a la arquitectura y entrar en el cronograma. Montar varios servicios con Kafka y Kubernetes es demasiado esfuerzo para un prototipo. ¿Con qué estilo lo implementamos?

## Opciones consideradas
1. Microservicios, igual que la arquitectura objetivo
2. Monolito en capas (una sola capa de presentación, negocio y datos para todo el sistema)
3. Monolito modular: un solo desplegable con un módulo por cada servicio del diseño, y capas dentro de cada módulo

## Resultado
**Elegida: opción 3**, porque cada módulo corresponde a un servicio de la arquitectura, así que el código sigue siendo trazable, y se puede construir y correr como un solo programa.

Reglas para mantener las fronteras:
- Un módulo solo usa a otro a través de su **interfaz pública** o de **eventos**. Nunca accede a sus clases internas.
- Cada módulo tiene su **propio esquema** en la base de datos y no lee tablas de otro módulo.
- Kafka se reemplaza por un **bus de eventos en memoria**, con los mismos nombres de eventos.

### Consecuencias
- (+) Es mucho más simple de desarrollar, probar y desplegar.
- (+) Respeta la estructura del diseño, así que cada módulo se puede separar después en un microservicio.
- (+) Los adaptadores por proveedor (ADR-0004) y la vista precalculada del panel (ADR-0005) se pueden demostrar igual.
- (−) No se puede demostrar el escalado ni el aislamiento de fallas por servicio (QA-3, QA-4): si se cae el proceso, se cae todo.
- (−) Hay que respetar las reglas de fronteras por disciplina, porque el compilador no las impone.
