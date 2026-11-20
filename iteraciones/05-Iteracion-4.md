# Iteración 4 – Disponibilidad y seguridad

## Paso 1 – Insumos
Las iteraciones 1 a 3. Hoy todo corre en una sola región, en 3 zonas.

## Paso 2 – Objetivo
Llegar a ≤ 5 min/mes sin servicio a nivel global sin perder eventos, proteger el acceso a los correos y a los itinerarios compartidos, y preparar el sistema para varios países.
**Drivers:** QA-4, QA-5 (0 eventos perdidos), QA-8, QA-9, QA-12, CON-3.

## Paso 3 – Elementos a refinar
Despliegue, base de datos, bus de eventos, Mail Connector y un nuevo módulo Sharing.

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

**Decisión 5 – Cómo no perder eventos si se cae una réplica** (QA-5, QA-4)

| Alternativa | Táctica / patrón | Pros | Contras | Elegida |
|---|---|---|---|---|
| Bus de eventos solo en memoria | Pub-sub | Lo más simple | Si se cae la réplica, se pierden los eventos que estaban en camino | ✘ |
| Un broker externo (por ej. Kafka gestionado) | Pub-sub + *Active Redundancy* (broker replicado) | Los eventos se guardan en el broker | Otra pieza para operar; para una startup es más de lo necesario | ✘ |
| **Outbox: el evento se guarda en la base en la misma transacción que el cambio, y después se publica en el bus** | Patrón *Transactional Outbox* + *Transactions* + *Retry* | No se pierde ningún evento y no suma infraestructura | Los eventos tardan un poco más en publicarse | ✔ |

**Decisión 6 – Cómo evitar que la base de datos sea un punto único de falla** (QA-4)

| Alternativa | Táctica / patrón | Pros | Contras | Elegida |
|---|---|---|---|---|
| Una sola base | — | Barata | Si se cae, se cae todo el sistema | ✘ |
| Una sola base con backups periódicos | *Spare* (respaldo en frío) | Barata y recupera los datos | Recuperar lleva horas | ✘ |
| **Base gestionada con una réplica sincrónica en otra zona y cambio automático si se cae la principal** | *Active Redundancy* + *Heartbeat* | Se recupera en menos de 1 min sin perder datos | Cuesta el doble | ✔ |

**Decisión 7 – Cómo desplegar versiones nuevas sin dejar de atender** (QA-4)

| Alternativa | Táctica / patrón | Pros | Contras | Elegida |
|---|---|---|---|---|
| Apagar, desplegar y volver a prender | — | Lo más simple | Cada versión nueva corta el servicio: se come el presupuesto de 5 min/mes | ✘ |
| *Blue-green*: dos entornos completos, y se cambia todo el tráfico de golpe | *Rollback* | Volver atrás es inmediato | Hay que pagar dos entornos completos | ✘ |
| **Rolling update: se reemplazan las réplicas de a una, y se vuelve atrás sola si la nueva falla** | *Scale Rollouts* + *Rollback* | Sin corte y sin duplicar el entorno | Durante unos minutos conviven las dos versiones | ✔ |

> **Aclaración (tácticas):** disponibilidad → *Active Redundancy* entre zonas, *Passive Redundancy* entre regiones, *Heartbeat* para detectar la caída, *Transactions* para no perder eventos y *Rollback* para los despliegues. Internacionalización → *Defer Binding*: el idioma y el formato se eligen al ejecutar, según la configuración del país.

## Paso 5 – Instanciación

| Elemento | Responsabilidad | QA | Táctica |
|---|---|---|---|
| Ruteo global (DNS con chequeo de salud) | Mandar a cada usuario a su región y desviarlo si esa región cae | QA-4 | *Heartbeat* + *Reconfiguration* |
| Región de respaldo | Copia de los datos de otra región, lista para tomar el control | QA-4 | *Passive Redundancy* |
| Mail Connector | Conectar el correo por OAuth de solo lectura y guardar los tokens cifrados | QA-8 | *Authenticate Actors* + *Limit Access* + *Encrypt Data* |
| Sharing | Guardar quién puede ver cada viaje, verificarlo en cada acceso y generar el link para redes | QA-9 | *Authorize Actors* + *Revoke Access* |
| Configuración por país | Archivos de traducción e idioma, moneda y zona horaria de cada país | QA-12 | *Defer Binding* |
| Tabla outbox + publicador | Guardar cada evento junto con el cambio y publicarlo en el bus; reintentar si falla y, después de 5 intentos, pasarlo a eventos fallidos sin trabar a los demás | QA-5, QA-4 | *Transactional Outbox* + *Retry* |
| Base principal con réplica sincrónica | Guardar los datos en dos zonas y pasar a la réplica si se cae la principal | QA-4 | *Active Redundancy* + *Heartbeat* |
| Pipeline de despliegue | Reemplazar las réplicas de a una y volver atrás si la nueva versión falla | QA-4 | *Scale Rollouts* + *Rollback* |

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

**Vista de despliegue – Dentro de una región**

```mermaid
flowchart TB
    GW["API Gateway / balanceador"]
    subgraph ZA["Zona A"]
      M1["Réplica del monolito"]
      DBP[("Base principal<br/>(con outbox)")]
    end
    subgraph ZB["Zona B"]
      M2["Réplica del monolito"]
      DBR[("Réplica sincrónica")]
    end
    subgraph ZC["Zona C"]
      M3["Réplica del monolito"]
    end
    GW --> M1 & M2 & M3
    M1 & M2 & M3 --> DBP
    DBP -. "replicación sincrónica" .-> DBR
```

**Leyenda:** recuadro = zona de disponibilidad (nodo de despliegue); cilindro = base de datos; flecha llena = pedidos; punteada = replicación. Si se cae la zona A, la réplica de la zona B pasa a ser la principal. El View Store está replicado de la misma forma (no dibujado para no recargar).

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

**Documentación de decisiones:** [ADR-0007](ADR-0007-varias-regiones), [ADR-0008](ADR-0008-oauth-solo-lectura), [ADR-0009](ADR-0009-compartir-con-permisos), [ADR-0010](ADR-0010-outbox-de-eventos), [ADR-0014](ADR-0014-configuracion-por-pais), [ADR-0015](ADR-0015-base-con-replica-sincronica), [ADR-0016](ADR-0016-rolling-update).

## Paso 7 – Análisis

| Driver | Estado |
|---|---|
| QA-8, QA-9, QA-12, CON-3 | Cubiertos |
| QA-4 | Parcial: se cubren las caídas de réplica, de zona y de región, y los despliegues. Pero una sola caída de región puede consumir casi todo el presupuesto del mes (ver la cuenta de abajo). Falta medirlo. |
| QA-5 | Parcial: con el outbox ya no se pierden eventos. Falta la prueba de carga que muestre que el tiempo no sube más del 10 % con 4 M de usuarios. |
| QA-1 | Parcial: sigue dependiendo de los proveedores sin webhooks (iteración 3). |

**Presupuesto aproximado de los 5 min/mes**

| Falla | Qué pasa | Tiempo sin servicio |
|---|---|---|
| Se cae una réplica | Las otras réplicas siguen atendiendo | 0 |
| Se cae una zona | La réplica de la base pasa a ser la principal | < 1 min |
| Despliegue de una versión nueva | Rolling update: nunca se apagan todas las réplicas | 0 |
| Se cae una región | Detectar la caída + cambiar el DNS + activar el respaldo | 3 a 4 min |

**Tradeoffs:**
- Disponibilidad contra consistencia: la copia entre regiones no es instantánea.
- Disponibilidad contra costo: la base replicada y las regiones de respaldo duplican el gasto en infraestructura.
- Seguridad contra usabilidad: el invitado tiene que iniciar sesión.

**Riesgos abiertos:**
- Dos caídas de región en el mismo mes superan los 5 min.
- Proveedores sin webhooks pueden hacer que un cambio tarde más de 5 min (QA-1).
- QA-4 y QA-5 se tienen que validar con pruebas en el prototipo.

**Kanban de drivers (al cierre de la iteración 4)**

| No abordado | Parcialmente abordado | Abordado |
|---|---|---|
| UC-9, UC-10<br>QA-13, QA-14<br>CRN-3 | QA-1, QA-4, QA-5 | UC-1, UC-2, UC-3, UC-4, UC-5, UC-6, UC-7, UC-8<br>QA-2, QA-3, QA-6, QA-7, QA-8, QA-9, QA-10, QA-11, QA-12<br>CON-1, CON-2, CON-3<br>CRN-1, CRN-2 |

Todos los drivers de la 1ª entrega tienen decisiones de diseño. QA-1, QA-4 y QA-5 quedan parciales hasta validarlos con el prototipo. Los drivers del recomendador (UC-9, UC-10, QA-13, QA-14 y CRN-3) se atacan en la [Iteración 5](08-Iteracion-5).
