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
