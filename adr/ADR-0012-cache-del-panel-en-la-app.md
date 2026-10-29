# ADR-0012: La app guarda el último panel y lo muestra al abrir

**Estado:** Aceptada · **Fecha:** 2026-10-29 · **Iteración:** [3](04-Iteracion-3)

## Contexto y problema
En el móvil, el primer contenido tiene que aparecer en menos de 1,4 s (QA-3). Los viajeros abren la app en aeropuertos y estaciones, muchas veces con mala señal. Si la app tiene que esperar la respuesta del servidor para mostrar algo, la red decide si se cumple o no. ¿Cómo mostramos contenido rápido aunque la red sea lenta?

## Opciones consideradas
1. Pedir el panel completo al servidor cada vez que se abre la app
2. La app guarda el último panel y lo muestra al abrir; después lo actualiza
3. Una API reducida para móvil que manda solo lo necesario

## Resultado
**Elegida: opción 2**, porque el primer contenido sale de lo que ya está guardado en el teléfono, sin esperar a la red (*Maintain Multiple Copies of Data*, en el cliente). Apenas llega la respuesta del servidor, la pantalla se actualiza.

### Consecuencias
- (+) El primer contenido aparece al instante, aun sin señal.
- (+) La app sigue mostrando el itinerario aunque no haya conexión.
- (−) Por unos segundos puede mostrar datos viejos; la pantalla indica cuándo se actualizó por última vez.
- (−) La primera vez que se abre la app no hay nada guardado, así que ese caso depende de la red.

## Alternativas descartadas

| Alternativa | Táctica / patrón | A favor | Por qué se descartó |
|---|---|---|---|
| Pedir el panel completo al servidor cada vez que se abre la app | — | Siempre muestra el dato más nuevo | Con mala señal tarda en mostrar algo: QA-3 queda en manos de la red |
| Una API reducida para móvil que manda solo lo necesario | *Reduce Computational Overhead* (patrón *Backend for Frontend*) | Viajan menos datos por la red | Hay que mantener otra API, y sigue dependiendo de la red |

## Tradeoffs

- **Performance contra frescura:** el primer contenido aparece al instante, pero puede tener unos segundos de atraso.
- **Performance contra espacio en el teléfono:** el panel queda guardado en el dispositivo.
