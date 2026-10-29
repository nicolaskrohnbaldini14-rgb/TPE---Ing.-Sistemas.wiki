# ADR-0003: Correo: aviso del proveedor + filtro por whitelist

**Estado:** Aceptada · **Fecha:** 2026-10-26 · **Iteración:** [2](03-Iteracion-2)

## Contexto y problema
Hay que escanear el correo de millones de usuarios y que las reservas aparezcan en ≤ 5 min (UC-2, UC-3, QA-1, QA-7). La mayoría de los correos no son de viajes.

## Opciones consideradas
1. Revisar todos los buzones periódicamente y procesar todos los correos
2. Usar el aviso de correo nuevo del proveedor (revisando periódicamente solo cuando no hay aviso) y filtrar por remitente (whitelist) antes de leer el correo
3. Que el usuario reenvíe sus correos a una casilla de Trotamundos
4. Leer cada correo entero y clasificarlo por su contenido

## Resultado
**Elegida: opción 2**, porque nos enteramos en segundos y solo procesamos los correos de viaje (*Limit Event Response*). Además, el filtro es justamente el requerimiento de whitelists.

### Consecuencias
- (+) Menos consultas y menos procesamiento.
- (+) Se leen menos correos personales.
- (−) Se puede escapar un correo de un remitente que no está en la lista.

## Alternativas descartadas

| Alternativa | Táctica / patrón | A favor | Por qué se descartó |
|---|---|---|---|
| Revisar todos los buzones periódicamente y procesar todos los correos | *Schedule Resources* (consulta periódica) | Funciona con cualquier proveedor y no se pierde nada | Muchísimas consultas, que los proveedores limitan; se procesan millones de correos que no son de viajes; el cambio tarda lo que dure el período de revisión (QA-1) |
| Que el usuario reenvíe sus correos a una casilla de Trotamundos | — (carga manual) | Muy simple; no hace falta acceder al buzón | No es automático: no cumple UC-2 |
| Leer cada correo entero y clasificarlo por su contenido | *Introduce Concurrency* (procesar en paralelo) | Detecta reservas de remitentes nuevos | Caro, y más invasivo con la privacidad (QA-8): hay que leer todo el buzón |

## Tradeoffs

- **Performance y privacidad contra completitud:** el filtro baja muchísimo lo que se procesa y lo que se lee, pero puede dejar afuera reservas de remitentes desconocidos. Se mitiga con la whitelist del usuario (UC-3).
- **Latencia contra complejidad:** el aviso push avisa en segundos, pero hay que mantener dos mecanismos (push y revisión periódica de respaldo).
