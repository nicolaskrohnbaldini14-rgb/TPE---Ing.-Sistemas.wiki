# ADR-0009: Compartir itinerarios con permisos explícitos

**Estado:** Aceptada · **Fecha:** 2026-10-26 · **Iteración:** [4](05-Iteracion-4)

## Contexto y problema
Se tienen que poder compartir itinerarios (incluso en redes sociales) y que solo los vean las personas designadas (QA-9).

## Opciones consideradas
1. Link público
2. Lista de personas designadas + login obligatorio para ver el itinerario
3. Link protegido con un código

## Resultado
**Elegida: opción 2**, porque aunque el link circule, solo ven el itinerario las personas que están en la lista (*Authorize Actors*).

### Consecuencias
- (+) El dueño puede revocar el acceso cuando quiera.
- (−) El invitado necesita una cuenta.

## Alternativas descartadas

| Alternativa | Táctica / patrón | A favor | Por qué se descartó |
|---|---|---|---|
| Link público | — | Lo más fácil de compartir | Si se reenvía, lo ve cualquiera: rompe QA-9 |
| Link protegido con un código | *Authenticate Actors* (con un secreto compartido) | No hace falta cuenta | Si se reenvía el link junto con el código, lo ve cualquiera; y no se le puede quitar el acceso a una sola persona |

## Tradeoffs

- **Seguridad contra usabilidad:** solo ven el viaje las personas designadas, pero el invitado tiene que crear una cuenta e iniciar sesión.
