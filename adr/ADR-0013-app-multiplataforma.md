# ADR-0013: App móvil multiplataforma

**Estado:** Aceptada · **Fecha:** 2026-10-29 · **Iteración:** [3](04-Iteracion-3)

## Contexto y problema
El enunciado pide una interfaz rica que aproveche capacidades del celular como el GPS (QA-11: ver la ruta a la próxima reserva en ≤ 2 toques), en web y en móvil (CON-1). Una startup no puede mantener muchos códigos distintos. ¿Con qué tecnología hacemos la app?

## Opciones consideradas
1. Solo una web adaptada al celular
2. Una app multiplataforma (por ej. Flutter o React Native)
3. Dos apps nativas (una para iOS y otra para Android)

## Resultado
**Elegida: opción 2**, porque con un solo código se cubren iOS y Android y se accede al GPS y a las notificaciones del celular (*Abstract Common Services*: una capa común sobre las dos plataformas).

### Consecuencias
- (+) Un solo código para mantener en móvil.
- (+) Acceso al GPS, a las notificaciones y al almacenamiento local (que usa ADR-0012).
- (−) Algo menos fluida que una app nativa.
- (−) Dependemos de que el framework siga las novedades de iOS y Android.

## Alternativas descartadas

| Alternativa | Táctica / patrón | A favor | Por qué se descartó |
|---|---|---|---|
| Solo una web adaptada al celular | — | Un único código para todo | El acceso al GPS y a las notificaciones es limitado: no alcanza para QA-11 |
| Dos apps nativas (una para iOS y otra para Android) | — (un código por plataforma) | Acceso completo al celular y la mejor fluidez | Dos códigos para mantener: demasiado para una startup |

## Tradeoffs

- **Modificabilidad y costo contra experiencia de uso:** un solo código es más barato de mantener, a cambio de un poco menos de fluidez que una app nativa.
