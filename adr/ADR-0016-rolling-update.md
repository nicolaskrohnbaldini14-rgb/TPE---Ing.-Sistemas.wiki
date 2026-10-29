# ADR-0016: Despliegues con rolling update

**Estado:** Aceptada · **Fecha:** 2026-10-29 · **Iteración:** [4](05-Iteracion-4)

## Contexto y problema
En un monolito, cada versión nueva redespliega todos los módulos juntos. Si cada despliegue corta el servicio, unas pocas versiones por mes alcanzan para pasarse de los 5 min/mes de QA-4. ¿Cómo desplegamos versiones nuevas sin dejar de atender?

## Opciones consideradas
1. Apagar, desplegar y volver a prender
2. Rolling update: se reemplazan las réplicas de a una, y se vuelve atrás sola si la nueva versión falla
3. *Blue-green*: dos entornos completos, y se cambia todo el tráfico de golpe

## Resultado
**Elegida: opción 2**, porque siempre quedan réplicas atendiendo mientras se cambia la versión (*Scale Rollouts*). Si las réplicas nuevas fallan los chequeos de salud, el despliegue se frena y se vuelve a la versión anterior (*Rollback*). Kubernetes (ADR-0002) ya trae este mecanismo.

### Consecuencias
- (+) Desplegar no consume el presupuesto de 5 min/mes.
- (+) Si una versión sale mal, solo la ven algunos usuarios por unos minutos y se vuelve atrás sola.
- (−) Durante unos minutos conviven las dos versiones: los cambios en la base y en los eventos tienen que ser compatibles con la versión anterior.

## Alternativas descartadas

| Alternativa | Táctica / patrón | A favor | Por qué se descartó |
|---|---|---|---|
| Apagar, desplegar y volver a prender | — | Lo más simple | Cada versión nueva corta el servicio y se come el presupuesto de 5 min/mes (QA-4) |
| *Blue-green*: dos entornos completos, y se cambia todo el tráfico de golpe | *Rollback* | Volver atrás es inmediato | Hay que pagar dos entornos completos |

## Tradeoffs

- **Disponibilidad contra simplicidad de los cambios:** no hay corte, pero cada cambio de base de datos o de evento tiene que funcionar con la versión vieja y con la nueva a la vez.
- **Costo contra velocidad de vuelta atrás:** sale más barato que *blue-green*, pero volver atrás tarda unos minutos en lugar de ser inmediato.
