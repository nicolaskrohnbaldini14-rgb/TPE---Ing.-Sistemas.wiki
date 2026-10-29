# ADR-0014: Configuración por país y textos en archivos de traducción

**Estado:** Aceptada · **Fecha:** 2026-10-29 · **Iteración:** [4](05-Iteracion-4)

## Contexto y problema
El sistema tiene que poder abrirse en un país nuevo sin modificar código y sin cortar el servicio (QA-12). Cada país tiene su idioma, su moneda y su zona horaria, y los viajes cruzan husos horarios. ¿Cómo preparamos el sistema para eso?

## Opciones consideradas
1. Textos, monedas y formatos escritos en el código
2. Textos en archivos de traducción, configuración por país (idioma, moneda, zona horaria) y horas guardadas en UTC
3. Una versión de la app por país

## Resultado
**Elegida: opción 2**, porque un país nuevo es agregar archivos de traducción y su configuración, sin tocar código (*Defer Binding*: el idioma y los formatos se eligen al ejecutar). Las horas se guardan en UTC junto con la zona horaria del lugar, así se muestran bien aunque el viaje cruce husos.

### Consecuencias
- (+) Abrir un país nuevo no requiere cambiar código ni desplegar.
- (+) Los horarios de los viajes se muestran en la hora local de cada lugar.
- (−) Hay que mantener las traducciones de todos los idiomas.
- (−) Hay que cuidar que nadie escriba textos directamente en el código.

## Alternativas descartadas

| Alternativa | Táctica / patrón | A favor | Por qué se descartó |
|---|---|---|---|
| Textos, monedas y formatos escritos en el código | — (decisión fija en el código) | Nada que configurar | Cada país nuevo obliga a cambiar el código: rompe QA-12 |
| Una versión de la app por país | — (una copia del código por país) | Cada país se adapta como quiera | Muchas versiones para mantener; un arreglo hay que repetirlo en todas |

## Tradeoffs

- **Modificabilidad contra esfuerzo de mantenimiento:** sumar un país es fácil, pero las traducciones hay que mantenerlas al día.
