# Trotamundos – Wiki de Arquitectura (Entrega 1)

Diseño de Sistemas de Software – FCE UNICEN · Método **ADD** · Decisiones en **ADRs (MADR)**

> **Aclaración (alcance):** el enunciado deja el módulo avanzado (Recomendador/Chatbot) para la 2ª entrega. Por eso esta entrega incluye solo: análisis y drivers, las 4 iteraciones de ADD, los ADRs y las vistas.

## Índice

1. [Análisis inicial y drivers](01-Analisis-y-drivers)
2. [Iteración 1 – Estructura general](02-Iteracion-1)
3. [Iteración 2 – Ingesta de reservas](03-Iteracion-2)
4. [Iteración 3 – Panel de viajes](04-Iteracion-3)
5. [Iteración 4 – Disponibilidad y seguridad](05-Iteracion-4)
6. [Vista final](06-Vista-final)

## ADRs

| ADR | Decisión | Iteración |
|---|---|---|
| [0001](ADR-0001-microservicios-y-eventos) | Microservicios comunicados por eventos | 1 |
| [0002](ADR-0002-contenedores-multi-zona) | Contenedores en la nube, en varias zonas | 1 |
| [0003](ADR-0003-correo-push-y-whitelist) | Correo: aviso del proveedor + filtro por whitelist | 2 |
| [0004](ADR-0004-adaptadores-y-modelo-comun) | Un adaptador por proveedor + modelo común de reserva | 2 |
| [0005](ADR-0005-vista-precalculada-del-panel) | Vista precalculada del panel (CQRS) | 3 |
| [0006](ADR-0006-analitica-separada) | Analítica en una base separada | 3 |
| [0007](ADR-0007-varias-regiones) | Despliegue en varias regiones | 4 |
| [0008](ADR-0008-oauth-solo-lectura) | Acceso al correo con OAuth de solo lectura | 4 |
| [0009](ADR-0009-compartir-con-permisos) | Compartir itinerarios con permisos explícitos | 4 |

## Integrantes

| Integrante | Aporte |
|---|---|
| Trapani Martina | |
| Nicolas Krohn| |
