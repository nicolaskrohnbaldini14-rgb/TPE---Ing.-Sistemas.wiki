# Trotamundos – Wiki de Arquitectura (Entrega final)

Diseño de Sistemas de Software – FCEx UNICEN 


## Índice

1. [Análisis inicial y drivers](01-Analisis-y-drivers)
2. [Iteración 1 – Estructura general](02-Iteracion-1)
3. [Iteración 2 – Ingesta de reservas](03-Iteracion-2)
4. [Iteración 3 – Panel de viajes](04-Iteracion-3)
5. [Iteración 4 – Disponibilidad y seguridad](05-Iteracion-4)
6. [Iteración 5 – Sistema de recomendación](08-Iteracion-5)
7. [Vistas finales (módulos y C&C)](06-Vista-final)
8. [Prototipo](07-Prototipo)

## ADRs

| ADR | Decisión | Iteración |
|---|---|---|
| [0001](ADR-0001-monolito-modular) | Monolito modular con bus de eventos interno | 1 |
| [0002](ADR-0002-contenedores-multi-zona) | Contenedores en la nube, en varias zonas | 1 |
| [0003](ADR-0003-correo-push-y-whitelist) | Correo: aviso del proveedor + filtro por whitelist | 2 |
| [0004](ADR-0004-adaptadores-y-modelo-comun) | Un adaptador por proveedor + modelo común de reserva | 2 |
| [0005](ADR-0005-vista-precalculada-del-panel) | Vista precalculada del panel (CQRS) | 3 |
| [0006](ADR-0006-analitica-separada) | Analítica en una base separada | 3 |
| [0007](ADR-0007-varias-regiones) | Despliegue en varias regiones | 4 |
| [0008](ADR-0008-oauth-solo-lectura) | Acceso al correo con OAuth de solo lectura | 4 |
| [0009](ADR-0009-compartir-con-permisos) | Compartir itinerarios con permisos explícitos | 4 |
| [0010](ADR-0010-outbox-de-eventos) | Outbox para no perder eventos | 4 |
| [0011](ADR-0011-tolerancia-a-fallas-de-terceros) | Reintentos y circuit breaker con los sistemas externos | 2 |
| [0012](ADR-0012-cache-del-panel-en-la-app) | La app guarda el último panel y lo muestra al abrir | 3 |
| [0013](ADR-0013-app-multiplataforma) | App móvil multiplataforma | 3 |
| [0014](ADR-0014-configuracion-por-pais) | Configuración por país y textos en archivos de traducción | 4 |
| [0015](ADR-0015-base-con-replica-sincronica) | Base de datos con réplica sincrónica en otra zona | 4 |
| [0016](ADR-0016-rolling-update) | Despliegues con rolling update | 4 |
| [0017](ADR-0017-recomendador-dentro-del-monolito) | El recomendador es un módulo del monolito, con entrenamiento aparte | 5 |
| [0018](ADR-0018-sugerencias-por-eventos) | Las sugerencias se calculan por eventos y se guardan en el panel | 5 |
| [0019](ADR-0019-puntaje-por-preferencias) | Recomendación por puntaje de preferencias, detrás de una interfaz | 5 |
| [0020](ADR-0020-feedback-human-in-the-loop) | Las respuestas del usuario ajustan sus pesos y entrenan el modelo general | 5 |
| [0021](ADR-0021-roles-de-despliegue) | El monolito se despliega en dos roles, web y procesamiento | 4 |


## Integrantes

1. Trapani Martina 
2. Nicolas Krohn
