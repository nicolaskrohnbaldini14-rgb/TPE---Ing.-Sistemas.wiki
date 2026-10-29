# ADR-0001: Monolito modular con bus de eventos interno

**Estado:** Aceptada · **Fecha:** 2026-10-27 · **Iteración:** [1](02-Iteracion-1)

## Contexto y problema
Trotamundos es una startup que arranca: necesita una estructura simple de construir y operar, que separe bien las responsabilidades (ingesta, itinerario, panel) y que aguante los picos de tráfico (CRN-1, QA-5). ¿Qué estilo usamos?

## Opciones consideradas
1. Monolito en capas
2. Monolito modular con bus de eventos interno
3. Microservicios comunicados por un bus de eventos

## Resultado
**Elegida: opción 2**, porque es un solo programa (simple de desarrollar, probar y desplegar) pero dividido en módulos con fronteras claras. Para los picos se corren varias réplicas iguales del monolito (*Maintain Multiple Copies of Computations*).

Reglas de los módulos:
- Un módulo solo usa a otro a través de su **interfaz pública** o de **eventos** del bus interno.
- Cada módulo tiene sus **propias tablas** y no lee las de otro módulo.
- Dentro de cada módulo, el código se organiza en capas: `api` → `negocio` → `datos`.

### Consecuencias
- (+) Mucho más simple de operar que los microservicios.
- (+) Agregar un medio de transporte es agregar un módulo (QA-10).
- (+) Si en el futuro hace falta, un módulo se puede separar como microservicio sin rediseñar.
- (−) Todas las réplicas escalan juntas: no se puede escalar solo la ingesta.
- (−) Una falla grave del proceso afecta a todos los módulos de esa réplica (se mitiga con varias réplicas en 3 zonas, ADR-0002).
- (−) Las fronteras entre módulos se respetan por disciplina, porque el compilador no las impone.

## Alternativas descartadas

| Alternativa | Táctica / patrón | A favor | Por qué se descartó |
|---|---|---|---|
| Monolito en capas | Patrón *Layers* | Simple de construir y desplegar | Todo el código queda mezclado en tres capas, sin fronteras por responsabilidad: agregar un medio de transporte toca todo (QA-10) |
| Microservicios + bus de eventos | Patrón *Microservices* + pub-sub | Cada parte escala y falla por separado | Muchas piezas para desplegar, operar y monitorear, con llamadas por red entre todas; demasiado para una startup que arranca |

## Tradeoffs

- **Simplicidad contra escalabilidad fina:** un solo programa es fácil de operar, pero no se puede escalar la ingesta por separado. QA-5 se cumple escalando todo junto.
- **Simplicidad contra aislamiento de fallas (QA-4):** una falla grave en un módulo afecta a toda su réplica. Se compensa con varias réplicas en 3 zonas (ADR-0002).
- **Modificabilidad contra disciplina:** las fronteras entre módulos ayudan a QA-10, pero dependen de que el equipo las respete.
