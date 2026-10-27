# ADR-0009: Compartir itinerarios con permisos explícitos

**Estado:** Aceptada · **Fecha:** 2026-10-26 · **Iteración:** [4](05-Iteracion-4)

## Contexto y problema
Se tienen que poder compartir itinerarios (incluso en redes sociales) y que solo los vean las personas designadas (QA-6).

## Opciones consideradas
1. Link público
2. Lista de personas designadas + login obligatorio para ver el itinerario
3. Link protegido con un código

## Resultado
**Elegida: opción 2**, porque aunque el link circule, solo ven el itinerario las personas que están en la lista (*Authorize Actors*).

### Consecuencias
- (+) El dueño puede revocar el acceso cuando quiera.
- (−) El invitado necesita una cuenta.
