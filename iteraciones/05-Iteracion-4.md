# Iteración 4 – Disponibilidad y seguridad

## Paso 1 – Insumos
Las iteraciones 1 a 3. Hoy todo corre en una sola región, en 3 zonas.

## Paso 2 – Objetivo
Llegar a ≤ 5 min/mes sin servicio a nivel global, proteger el acceso a los correos y a los itinerarios compartidos, y preparar el sistema para varios países.
**Drivers:** QA-4, QA-8, QA-9, QA-12, CON-3.

## Paso 3 – Elementos a refinar
Despliegue, Mail Connector y un nuevo módulo Sharing.

## Paso 4 – Conceptos de diseño

**Decisión 1 – Cómo sobrevivir a la caída de una región** (QA-4, CON-3)

| Alternativa | Táctica / patrón | Pros | Contras | Elegida |
|---|---|---|---|---|
| Una sola región con backups | *Spare* (respaldo en frío) | Barato | Si se cae la región, se tarda horas en volver | ✘ |
| Una base de datos global sobre la que escriben todas las regiones | *Active Redundancy* (entre regiones) | Los datos son siempre iguales en todo el mundo | Muy cara, y cada escritura tarda más por la distancia entre regiones | ✘ |
| **Varias regiones: cada usuario en su región, con una copia en otra región que toma el control si la primera cae** | *Passive Redundancy* + *Heartbeat* + *Reconfiguration* | Una caída afecta a pocos usuarios y se recupera en minutos; sirve para operar en varios países | Más costo; al conmutar se pueden perder unos segundos de datos | ✔ |

**Decisión 2 – Cómo acceder al correo** (QA-8)

| Alternativa | Táctica / patrón | Pros | Contras | Elegida |
|---|---|---|---|---|
| Pedir la contraseña del correo | *Authenticate Actors* (con la contraseña real) | Funciona con todo | Guardamos contraseñas: inaceptable | ✘ |
| Que el usuario genere una "contraseña de aplicación" para Trotamundos | *Authenticate Actors* | No guardamos su contraseña principal | La tiene que crear a mano, y da acceso completo al buzón, no solo de lectura | ✘ |
| **OAuth de solo lectura, con los tokens cifrados** | *Authenticate Actors* + *Limit Access* + *Encrypt Data* + *Revoke Access* | Nunca vemos la contraseña y el usuario puede revocar el acceso | Trámite de aprobación con Google/Microsoft | ✔ |

**Decisión 3 – Cómo compartir solo con personas designadas** (QA-9)

| Alternativa | Táctica / patrón | Pros | Contras | Elegida |
|---|---|---|---|---|
| Link público | — | Fácil | Si se reenvía, lo ve cualquiera | ✘ |
| Link protegido con un código | *Authenticate Actors* (con un secreto compartido) | No hace falta cuenta | Si se reenvía el link junto con el código, lo ve cualquiera | ✘ |
| **Lista de personas designadas + login obligatorio** | *Identify Actors* + *Authenticate Actors* + *Authorize Actors* + *Revoke Access* | Solo ven los designados, aunque el link circule; el link se puede publicar en redes sin exponer datos | El invitado necesita una cuenta | ✔ |

**Decisión 4 – Cómo abrir un país nuevo sin cambiar código** (QA-12)

| Alternativa | Táctica / patrón | Pros | Contras | Elegida |
|---|---|---|---|---|
| Textos, monedas y formatos escritos en el código | — (decisión fija en el código) | Nada que configurar | Cada país nuevo obliga a cambiar el código | ✘ |
| Una versión de la app por país | — (una copia del código por país) | Cada país se adapta como quiera | Muchas versiones para mantener | ✘ |
| **Textos en archivos de traducción, configuración por país (idioma, moneda, zona horaria) y horas guardadas en UTC** | *Defer Binding* (configuración al ejecutar) | Un país nuevo es agregar archivos y configuración, sin tocar código | Hay que mantener las traducciones | ✔ |

> **Aclaración (tácticas):** disponibilidad → *Active Redundancy* entre zonas, *Passive Redundancy* entre regiones y *Heartbeat* para detectar la caída. Seguridad → *Authenticate Actors*, *Authorize Actors*, *Encrypt Data* y *Revoke Access*. Internacionalización → *Defer Binding*: el idioma y el formato se eligen al ejecutar, según la configuración del país.

## Paso 5 – Instanciación

| Elemento | Responsabilidad | QA | Táctica |
|---|---|---|---|
| Ruteo global (DNS con chequeo de salud) | Mandar a cada usuario a su región y desviarlo si esa región cae | QA-4 | *Heartbeat* + *Reconfiguration* |
| Región de respaldo | Copia de los datos de otra región, lista para tomar el control | QA-4 | *Passive Redundancy* |
| Mail Connector | Conectar el correo por OAuth de solo lectura y guardar los tokens cifrados | QA-8 | *Authenticate Actors* + *Limit Access* + *Encrypt Data* |
| Sharing | Guardar quién puede ver cada viaje, verificarlo en cada acceso y generar el link para redes | QA-9 | *Authorize Actors* + *Revoke Access* |
| Configuración por país | Archivos de traducción e idioma, moneda y zona horaria de cada país | QA-12 | *Defer Binding* |

## Paso 6 – Vistas y decisiones

**Vista de despliegue**

```mermaid
flowchart TB
    U(["Viajeros"]) --> DNS["Ruteo global"]
    DNS -- "usuarios de América" --> R1["Región América<br/>(réplicas del monolito, 3 zonas)"]
    DNS -- "usuarios de Europa" --> R2["Región Europa<br/>(réplicas del monolito, 3 zonas)"]
    R1 -. "copia de datos" .-> R1b["Respaldo de América"]
    DNS -. "si cae América" .-> R1b
```

**Leyenda:** caja = región cloud (nodo de despliegue); flecha llena = tráfico normal; punteada = replicación o desvío ante una falla.

**Secuencia – Abrir un itinerario compartido**

```mermaid
sequenceDiagram
    participant P as Persona con el link
    participant GW as Gateway
    participant SH as Sharing
    P->>GW: abre el link (con login)
    GW->>SH: ¿está designada?
    alt designada
      SH-->>P: ve el itinerario
    else no designada
      SH-->>P: 403 (acceso denegado)
    end
```

**Decisiones:** [ADR-0007](ADR-0007-varias-regiones), [ADR-0008](ADR-0008-oauth-solo-lectura), [ADR-0009](ADR-0009-compartir-con-permisos).

## Paso 7 – Análisis

| Driver | Estado |
|---|---|
| QA-4, QA-8, QA-9, QA-12, CON-3 | Cubiertos |

**Tradeoffs:**
- Disponibilidad contra consistencia: la copia entre regiones no es instantánea.
- Seguridad contra usabilidad: el invitado tiene que iniciar sesión.

**Kanban de drivers (al cierre de la iteración 4)**

| No abordado | Parcialmente abordado | Abordado |
|---|---|---|
| — | — | UC-1, UC-2, UC-3, UC-4, UC-5, UC-6, UC-7, UC-8<br>QA-1, QA-2, QA-3, QA-4, QA-5, QA-6, QA-7, QA-8, QA-9, QA-10, QA-11, QA-12<br>CON-1, CON-2, CON-3<br>CRN-1, CRN-2 |

Todos los drivers quedan abordados. El módulo avanzado queda para la 2ª entrega.
