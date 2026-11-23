# Retrospectiva del proyecto (DAKI)

Al cierre del Sprint 3 (22 de noviembre de 2026), antes de la entrega final, el equipo hizo una
retrospectiva del proyecto con el formato **DAKI**: cada integrante revisó cómo trabajó durante los sprints
y propuso qué dejar de hacer, qué empezar a hacer, qué conservar y qué mejorar. Los aportes se agruparon
por tema en un tablero de Miro, y de ahí salen los acuerdos que el equipo lleva a la entrega final y al
siguiente proyecto. Esta página recoge los aportes de cada integrante y los temas en que coincidimos.
Complementa las [Lecciones aprendidas](Lecciones-aprendidas).

**Tablero de la retrospectiva:** [Miro · Retrospectiva DAKI del proyecto](https://miro.com/app/board/uXjVEKiUvHQ=/)

## Contenido

- [El formato](#el-formato)
- [Aportes de Juan](#aportes-de-juan-cloud-pruebas-de-carga-y-caos-documentación)
- [Aportes de Sergio](#aportes-de-sergio-backend-e-integración)
- [Aportes de Harold](#aportes-de-harold-web-y-e2e-web)
- [Aportes de Edwin](#aportes-de-edwin-móvil-y-e2e-móvil)
- [En qué coincidimos](#en-qué-coincidimos)

## El formato

DAKI es un formato de retrospectiva ágil que reparte las ideas del equipo en cuatro cuadrantes: **Drop**,
**Add**, **Keep** e **Improve**. A diferencia de un simple «qué salió bien y qué salió mal», obliga a
convertir cada observación en una decisión: dejar algo, empezar algo, conservarlo o mejorarlo. Lo usamos
porque el proyecto cerraba tres sprints y queríamos salir con acuerdos concretos para la entrega final, no
solo con una lista de problemas.

**Cómo la hicimos:**

1. Cada integrante escribió sus ítems en el tablero de Miro, desde su parte del trabajo (backend, web,
   móvil o cloud), con un ejemplo real del sprint que lo respaldara.
2. Pusimos en común los cuatro cuadrantes y agrupamos los ítems que se repetían. Esos son los temas de
   [En qué coincidimos](#en-qué-coincidimos).
3. Cada integrante convirtió sus ítems en **acciones propuestas**, con un responsable y un momento de
   revisión (la daily, el planning o la entrega final), para revisarlas en la próxima retrospectiva.

| Cuadrante | Pregunta |
|---|---|
| **Drop** (dejar) | ¿Qué hicimos que no aportó y conviene dejar de hacer? |
| **Add** (agregar) | ¿Qué no hicimos y deberíamos empezar a hacer? |
| **Keep** (conservar) | ¿Qué funcionó y hay que seguir haciendo? |
| **Improve** (mejorar) | ¿Qué hicimos, pero se puede hacer mejor? |

## Aportes de Juan (cloud, pruebas de carga y caos, documentación)

### Drop (dejar)

| Qué | Por qué |
|---|---|
| Fusionar PR antes de que los revisen | #300 a #309 entraron sin aprobación y se revisaron después. Desde #310 todos se aprueban antes, y así hay que seguir |
| Correr pruebas de carga a la vez que las E2E | Una E2E revocó el consentimiento de la cuenta de prueba a mitad de k6 y el 51,9 % de las cotizaciones salió a tarifa estándar. Hoy lo impide el grupo de concurrencia `e2e-cuenta-staging` (#310) |
| Medir con datos que no representan el uso real | Las primeras corridas de k6 reutilizaban cotizaciones vigentes: "cumplían" sin escribir casi nada en la base (#312) |
| Pasar secretos por el chat | Cada integrante los lee de Secret Manager con su propia cuenta |

### Add (agregar)

| Qué | Por qué |
|---|---|
| Pruebas de carga desde la primera semana del sprint, con datos realistas | Los dos cuellos de botella de ARQ-05 (una conexión por operación y la `db-f1-micro` sin CPU) aparecieron al final del sprint |
| Una checklist antes de cada demo: Cloud SQL encendida, CD de `develop` en verde y E2E pasando | El apagado nocturno apaga la base a las 23:00 de Bogotá y el CD falla si nadie la enciende |
| Evidencia automática en el CI | Las capturas de la app las toma el emulador (#315), así la documentación no espera a que alguien las saque a mano |
| Avisar de un bloqueo el mismo día | #201 estuvo sin rama desde el 9 nov y se resolvió en la noche del cierre |

### Keep (conservar)

| Qué | Por qué |
|---|---|
| Informes con evidencia, no con supuestos | ARQ-05 cerró sus siete criterios y el caos con corridas enlazadas: sano, degradado y caído, revocación entre réplicas y auditoría alterada ([informe](https://github.com/JuanJoseRestrepo33/Proyecto_Grupo_13/blob/develop/docs/calidad/informe-arq05.md)) |
| Un PR pequeño por issue, con GitFlow, `ci-ok` y CodeQL | Cada cambio se revisa y se puede revertir solo |
| La infraestructura como workflows con aprobación del equipo | Aprovisionar, caos, auditoría alterada, apagado nocturno y producción `-prd` se repiten sin pasos a mano |
| Las revisiones con sugerencias concretas | Encontraron cosas reales: el riesgo de compartir las cuentas entre ambientes y que un CD en verde en `main` no siempre es un despliegue |

### Improve (mejorar)

| Qué | Por qué |
|---|---|
| Estimar los límites del ambiente antes de comprometer la meta | La `db-f1-micro` no aguantaba 1.000 cotizaciones por minuto y hubo que pasarla a `db-g1-small` (#314), que cuesta más |
| El tiempo de revisión de los PR | El cierre se acumuló en la última noche del sprint |
| Las dependencias entre partes de una historia | La documentación esperaba capturas de móvil, y WEB-F06 esperaba su E2E web |
| Mantener el tablero al día | Había issues en *Todo* con código ya fusionado |

### Acciones propuestas

| Acción | Responsable | Revisión |
|---|---|---|
| Correr k6 con cotizaciones nuevas en la primera semana de cada sprint | Juan | Planning del próximo sprint |
| Revisar cada PR en máximo un día hábil | Todos | Daily |
| Hacer la checklist de staging antes de cada demo | Juan | Antes de la entrega final |
| Avisar en el grupo cualquier bloqueo de más de un día | Todos | Daily |

## Aportes de Sergio (backend e integración)

### Drop (dejar)

| Qué | Por qué |
|---|---|
| Documentar todo el último día | El README raíz y la guía de la billetera se completaron en la noche del cierre (#329, #331) |
| Cerrar historias tarde | El backend de WEB-F03 quedó fusionado el 8 nov, pero la historia se cerró el 21 nov, cuando llegaron sus demás partes |

### Add (agregar)

| Qué | Por qué |
|---|---|
| Probar carga apenas se fusiona | Los problemas del pool de conexiones y de la base aparecieron en las corridas de k6 al final del sprint |
| Repartir antes las tareas de ARQ-05 | El pool de conexiones y la identidad en PostgreSQL se definieron tarde, con poco margen para la carga |
| Pedir tareas al terminar las mías | Al final no tenía issues abiertos mientras otros estaban cargados |
| Verificar cada endpoint en staging | En local con datos en memoria no se ven los errores de concurrencia, como el de #313 |

### Keep (conservar)

| Qué | Por qué |
|---|---|
| Entregar el backend temprano | Todo el backend del Sprint 3 estuvo en `develop` el 8 nov y destrabó la web y la app |
| Revisar contra código y contrato | Las revisiones comparan rutas, DTO y textos con el contrato del BFF antes de aprobar |
| Corregir rápido lo de carga | La alta concurrente en identidad (409 en vez de 500) se corrigió con pruebas en un día (#313) |
| Respetar contratos y enums cerrados | La app lee `SiguientePaso` y `EstadoSiniestro` como enums cerrados de Kotlin: agregar valores la rompe |

### Improve (mejorar)

| Qué | Por qué |
|---|---|
| Responder revisiones más rápido | Las revisiones se acumularon en los últimos días del sprint |
| Documentar decisiones técnicas al momento | Códigos nuevos como 409 `suscripcion_en_conflicto` y 422 `requerimientos_no_admitidos` no quedaron en los contratos del BFF |
| Reportar riesgos en un issue | Riesgos como el número de conexiones posibles frente al límite de la base quedaron en comentarios de PR, no en el tablero |

### Acciones propuestas

| Acción | Responsable | Revisión |
|---|---|---|
| Correr k6 sobre cada endpoint nuevo el mismo día que se fusiona | Sergio | Planning del próximo sprint |
| Verificar en staging cada endpoint entregado y dejar el enlace en el PR | Sergio | En cada PR de backend |
| Registrar en el contrato del BFF cada código de error nuevo en el mismo PR | Sergio | En cada PR de backend |
| Abrir un issue por cada riesgo técnico que aparezca en una revisión | Sergio | Daily |
| Pedir una tarea nueva en el grupo apenas cierre las mías | Sergio | Daily |

## Aportes de Harold (web y E2E web)

### Drop (dejar)

| Qué | Por qué |
|---|---|
| Empezar tareas sin el detalle escrito en la issue | El detalle se completaba a mitad de camino |
| Dejar vacías las casillas de la definición de hecho que no aplican | Se ven como trabajo incompleto |

### Add (agregar)

| Qué | Por qué |
|---|---|
| Una lista de dependencias de infraestructura (secretos, ambientes) al inicio del sprint | La #201 estuvo bloqueada casi toda la semana por un secreto |

### Keep (conservar)

| Qué | Por qué |
|---|---|
| Pruebas E2E contra staging en cada despliegue | Cada CD de `develop` recorre la web de punta a punta contra el ambiente real |
| Revisión cruzada de PR entre compañeros | Cada PR lo revisa alguien distinto de quien lo hizo |

### Improve (mejorar)

| Qué | Por qué |
|---|---|
| Unificar el formato de la definición de hecho en todos los PR desde el principio (`[x] … no aplica, razón`) | Cada PR la marcaba de una forma distinta |

### Acciones propuestas

| Acción | Responsable | Revisión |
|---|---|---|
| No empezar una tarea sin el detalle y los criterios escritos en la issue | Harold | Planning del próximo sprint |
| Llevar al planning la lista de secretos y ambientes que necesita cada historia | Harold y Juan | Planning del próximo sprint |
| Marcar en la definición de hecho lo que no aplica, con la razón (`[x] … no aplica, razón`) | Todos | En cada PR |
| Agregar ese formato a la plantilla de PR | Harold | Antes de la entrega final |

## Aportes de Edwin (móvil y E2E móvil)

### Drop (dejar)

| Qué | Por qué |
|---|---|
| Cambios de alcance de último momento | Lo que entra al final queda con poco tiempo para probarlo; MOB-F03, el *stretch*, se terminó el día del cierre |
| Reuniones innecesarias | Le quitan tiempo al desarrollo y a las pruebas |

### Add (agregar)

| Qué | Por qué |
|---|---|
| Más sesiones para compartir conocimiento | Cada integrante conoce a fondo su parte (backend, web, móvil, cloud) y poco la de los demás |
| Involucrar a QA desde el inicio | Las E2E y la verificación en staging llegaban después del código |

### Keep (conservar)

| Qué | Por qué |
|---|---|
| Buena colaboración del equipo | Nos ayudamos cuando alguien se bloqueaba |
| Comunicación abierta | Los bloqueos y los cambios se hablaron en el grupo |

### Improve (mejorar)

| Qué | Por qué |
|---|---|
| Mejor planificación y estimación del sprint | Varias partes se movieron al final del sprint |
| Revisiones de PR más rápidas | Un PR que espera revisión frena a quien depende de él |

### Acciones propuestas

| Acción | Responsable | Revisión |
|---|---|---|
| Congelar el alcance después del planning; lo nuevo va al siguiente sprint | Todos | Planning del próximo sprint |
| Decidir los *stretch* en el planning, con fecha límite para entrar | Edwin | Planning del próximo sprint |
| Una sesión corta por sprint para mostrar una parte del sistema al resto | Edwin | Cierre de cada sprint |
| Escribir los pasos de la E2E en la issue antes de empezar el código | Edwin y Harold | Planning del próximo sprint |
| Quitar o acortar las reuniones sin agenda | Todos | Retrospectiva siguiente |

## En qué coincidimos

Los temas que propuso más de un integrante, con la acción que los atiende y dónde está.

| Tema | Quiénes | Acción acordada | Responsable | Revisión |
|---|---|---|---|---|
| Revisar los PR más rápido | Juan, Sergio, Edwin | Revisar cada PR en máximo un día hábil | Todos | Daily |
| Probar la carga desde el inicio | Juan, Sergio | k6 con cotizaciones nuevas en la primera semana de cada sprint, y sobre cada endpoint nuevo al fusionarlo | Juan y Sergio | Planning del próximo sprint |
| Dependencias claras desde el inicio | Juan, Harold | Lista de secretos, ambientes y dependencias entre partes de cada historia en el planning | Harold y Juan | Planning del próximo sprint |
| Avisar a tiempo de bloqueos y riesgos | Juan, Sergio | Avisar en el grupo un bloqueo de más de un día y abrir un issue por cada riesgo técnico | Todos | Daily |
| Planificar y estimar mejor | Juan, Edwin | Congelar el alcance después del planning y decidir ahí los *stretch* | Todos | Planning del próximo sprint |
| No dejar la documentación para el final | Juan, Sergio | Capturas y documentación en el mismo PR, con evidencia automática del CI cuando se pueda | Todos | En cada PR |
| Una definición de hecho clara | Harold | Formato `[x] … no aplica, razón` en la plantilla de PR | Harold | Antes de la entrega final |
| Seguir con las revisiones cruzadas y las E2E en staging | Juan, Sergio, Harold | Se mantienen como están | Todos | Retrospectiva siguiente |

Las acciones de cada integrante están en su sección:
[Juan](#acciones-propuestas) · [Sergio](#acciones-propuestas-1) · [Harold](#acciones-propuestas-2) · [Edwin](#acciones-propuestas-3).
