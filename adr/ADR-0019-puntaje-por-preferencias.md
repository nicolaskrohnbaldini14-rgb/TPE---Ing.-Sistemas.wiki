# ADR-0019: Recomendación por puntaje de preferencias, detrás de una interfaz

**Estado:** Aceptada · **Fecha:** 2026-11-20 · **Iteración:** [5](08-Iteracion-5)

## Contexto y problema
Hay que elegir qué técnica decide qué alternativa sugerir (UC-9). Tiene que poder aprender de lo que responde el usuario (CRN-3), y el equipo de datos tiene que poder cambiarla sin tocar otros módulos (QA-14). Al principio hay pocos datos de feedback.

## Opciones consideradas
1. Reglas fijas (por ejemplo, "si se cancela un vuelo, ofrecer el siguiente de la misma aerolínea")
2. Puntaje por preferencias: cada alternativa se puntúa según precio, horario, escalas y cadena, con pesos propios de cada usuario que se ajustan; el algoritmo queda detrás de una interfaz
3. Un modelo de aprendizaje automático complejo

## Resultado
**Elegida: opción 2**, porque es simple, se puede explicar ("te lo sugerimos porque no tiene escalas") y aprende ajustando los pesos de cada usuario. Además, el algoritmo queda detrás de la interfaz `Recomendador` y los pesos generales se cargan al ejecutar (*Defer Binding*, *Encapsulate*): se puede cambiar por un modelo más sofisticado más adelante sin tocar el resto del sistema (QA-14).

### Consecuencias
- (+) Funciona con pocos datos: los usuarios nuevos usan los pesos generales.
- (+) Cada sugerencia se puede explicar al usuario.
- (+) El algoritmo se puede reemplazar sin modificar otros módulos.
- (−) Es menos preciso que un modelo complejo cuando hay muchos datos.

## Alternativas descartadas

| Alternativa | Táctica / patrón | A favor | Por qué se descartó |
|---|---|---|---|
| Reglas fijas | — | Simple y predecible | No aprende: no hay *human-in-the-loop* |
| Un modelo de aprendizaje automático complejo | — | Puede ser el más preciso | Necesita muchos datos, cuesta explicar por qué sugiere algo y es caro de entrenar |

## Tradeoffs

- **Explicabilidad y simplicidad contra precisión:** se gana un modelo que se entiende y aprende desde el primer día, a cambio de algo de precisión. Como está detrás de una interfaz, se puede mejorar después.
