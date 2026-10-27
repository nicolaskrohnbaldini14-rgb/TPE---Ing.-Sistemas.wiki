# ADR-0008: Acceso al correo con OAuth de solo lectura

**Estado:** Aceptada · **Fecha:** 2026-10-26 · **Iteración:** [4](05-Iteracion-4)

## Contexto y problema
Hay que garantizar un acceso seguro y autorizado a los correos de los usuarios (QA-6).

## Opciones consideradas
1. Pedir el usuario y la contraseña del correo
2. OAuth con permiso de solo lectura, guardando los tokens cifrados
3. Una "contraseña de aplicación" que genera el usuario para Trotamundos

## Resultado
**Elegida: opción 2**, porque nunca manejamos la contraseña, el permiso es el mínimo necesario y el usuario puede revocarlo cuando quiera (*Authenticate Actors*, *Encrypt Data*, *Revoke Access*).

### Consecuencias
- (+) Si alguien roba un token, solo sirve para leer, y se puede revocar.
- (−) Google y Microsoft exigen un trámite de aprobación.
