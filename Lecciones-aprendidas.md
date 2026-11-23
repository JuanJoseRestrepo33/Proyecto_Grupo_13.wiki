> **Actualizado al 23 nov 2026.** Las secciones 1 a 10 son las lecciones del Proyecto Final I, tal como se
> escribieron al cierre de la semana 8. La [sección 11](#11-lecciones-del-proyecto-final-2-sprints-1-a-3)
> agrega lo que aprendimos en los tres sprints del Proyecto Final 2 y cómo nos fue con las recomendaciones
> de la sección 9.1. La retrospectiva del equipo está en [Retrospectiva del proyecto (DAKI)](Retrospectiva-DAKI).

## 1. Introducción

Este documento recoge las lecciones que dejó el Proyecto Final I, las ocho semanas en las que diseñamos la arquitectura de Solventa, la validamos con experimentos y construimos el prototipo navegable web y móvil que guiará la implementación del Proyecto Final 2.

Lo planteamos como una retrospectiva basada en evidencia y no en impresiones. Cada lección se apoya en algo verificable: la retroalimentación del tutor, el repositorio **Proyecto_Grupo_13**, el tablero de GitHub Projects y el informe de resultados de experimentación de la semana 7. Para cada lección describimos qué pasó, qué consecuencia tuvo y qué aprendimos. Al final, las convertimos en acciones para el Proyecto Final 2 y en recomendaciones para los grupos que empiecen el curso.

## 2. Recorrido del Proyecto

### 2.1 Recorrido semana a semana

| Semana | Qué se pidió? | Qué entregamos? |
|---|---|---|
| 1 | Épicas y features web y móvil; acta de constitución | 4 épicas, 20 features como issues de GitHub con plantillas; acta de constitución |
| 2 | Alcance (EDT), hoja de trabajo (objetivos, restricciones, ASR), estrategia de pruebas, visión de arquitectura, tablero | Documento de alcance, hoja de trabajo, estrategia de pruebas v1, visión de arquitectura |
| 3 | Escenarios de calidad, historias de usuario priorizadas, estrategia de pruebas, frameworks y ambientes | Hoja de trabajo actualizada, historias, estrategia v2, definición de frameworks |
| 4 | Modelos de arquitectura, diseño detallado y diseño del experimento | Hoja de trabajo de la semana 4 con modelos y diseño del experimento |
| 5 | Documento de arquitectura refinado (vistas funcional, de despliegue y de información), diseño final de experimentos, estrategia v3 | Documento de arquitectura, diseño de 4 experimentos, estrategia de pruebas v3 |
| 6 | Avance de experimentos y del prototipo | Primera iteración de los experimentos en local; primeros mockups |
| 7 | Prototipo final, resultados de experimentación, arquitectura ajustada, plan inicial del PRY2 | Prototipo web y móvil en GitHub Pages, informe con 4 experimentos y ejecución en Google Cloud, arquitectura ajustada, Project 4 con el plan del PRY2 |
| 8 | Cierre: arquitectura final, historias del sprint 1, prototipo con documentación técnica y guía de usuario, lecciones aprendidas, tablero cerrado | Este documento y los demás entregables de cierre |

### 2.2 Entregables consolidados

- **Arquitectura**: documento con vistas funcional, de despliegue y de información; catálogo de patrones con su trazabilidad hacia los requisitos de calidad.
- Experimentación: cuatro experimentos (EXP-01 a EXP-04); infraestructura en Google Cloud aprovisionada con Terraform (GKE, Cloud SQL, Memorystore, Pub/Sub); ocho decisiones corregidas o propuestas (D-01 a D-08).
- Prototipo: 20 pantallas web y 21 móviles publicadas en GitHub Pages; Design System v1 y v2; sistema de navegación; catálogo de patrones UI/UX; guía de usuario por rol.
- Gestión: backlog de 20 features (154 puntos) en issues de GitHub; Project 3 para el PRY1; Project 4 con 47 elementos para los tres sprints del PRY2.

## 3. Lecciones de arquitectura y experimentación

### 3.1 El experimento corrige parámetros, no solo confirma tácticas

**Qué pasó**. La primera iteración de EXP-01 (Circuit Breaker con caché ante la degradación de Open Finance) refutó la hipótesis: el p95 se quedó en 705 ms en todos los escenarios degradados, casi tres veces la meta. El análisis mostró que la táctica era correcta y que los parámetros eran los equivocados:

- el tiempo de espera de 700 ms estaba en el camino del usuario;
- el mínimo de 10 llamadas impedía que el circuito abriera con tráfico bajo;
- el sondeo de recuperación bloqueaba solicitudes reales.
- Con las correcciones D-01 a D-03, el p95 bajó a un máximo de 123 ms, sin errores.

**Aprendizaje**. Un resultado negativo no implica descartar la decisión de arquitectura. Antes de cambiar de táctica hay que separar la decisión (el patrón) de su parametrización (umbrales, tiempos de espera, ubicación de cada llamada). Por eso conviene que la hipótesis de un experimento incluya desde el principio los puntos de sensibilidad que se van a ajustar.

### 3.2 El entorno define qué se puede concluir

**Qué pasó**. La verificación de desarrollo se hizo en una máquina virtual de un solo núcleo. Esto tuvo dos efectos:

- En EXP-02 no se podía concluir nada sobre escalamiento, porque cualquier número de procesos se turnaba el mismo procesador.
- Ocultó un error de concurrencia en la cadena de hashes de auditoría (EXP-04). Al ejecutar con concurrencia real, el verificador reportó 80 eslabones "rotos" sin que nadie hubiera alterado datos (corrección D-06).

Además, las corridas de 30 segundos no mostraron la oscilación del circuito, que solo apareció en las corridas oficiales de 5 minutos (D-07).

**Aprendizaje**. Cada entorno valida algo distinto. Lo local sirve para la lógica y la corrección; la nube, para el escalamiento, la topología, la recuperación y la latencia de red. Hay que declarar por escrito qué valida cada entorno antes de ejecutar, para no confundir un artefacto del entorno con una propiedad de la arquitectura. También aprendimos que las corridas cortas esconden comportamientos que solo aparecen con el tiempo.

### 3.3 Validar el instrumento antes de medir

**Qué pasó**. Dos veces el problema estuvo en el instrumento de medición y no en el sistema:

- La primera versión del medidor de EXP-02 reprobaba la reentrega legítima de Pub/Sub (entrega "al menos una vez").
- El criterio original de vaciado de EXP-02 era imposible de cumplir por construcción: el generador publica hasta el segundo 60, así que el vaciado nunca puede terminar antes. Por eso, corridas con 10 ms de retraso aparecían como no cumplidas (D-08).

En cambio, el verificador de RPO de EXP-03 se probó primero con una pérdida simulada de 5 transacciones y las detectó todas.

**Aprendizaje**. Un instrumento de medición también es software y también tiene defectos. Antes de medir, hay que probarlo contra situaciones conocidas: una corrida limpia, un duplicado, una pérdida y un caso límite. Así se evitan conclusiones falsas en cualquiera de las dos direcciones.

### 3.4 Leer el requisito en su semántica completa

**Qué pasó**. La primera versión de la revocación de consentimiento (RC-04/RC-08) se basaba en la expiración pasiva de la caché, lo que dejaba el dato accesible hasta 300 s. Al probar con servicios reales apareció un segundo problema: después de revocar, la siguiente cotización volvía a consultar al proveedor y guardaba el dato de nuevo en caché (D-04). Al preparar el despliegue en la región de respaldo también descubrimos que el registro de revocaciones solo vivía en la caché regional. Ante una caída de la región primaria, el sistema habría "olvidado" las revocaciones (D-05, propuesta).

**Aprendizaje**. "Revocar" significa dejar de usar el dato, no solo borrarlo de la caché. En los requisitos de seguridad y cumplimiento conviene preguntarse qué pasa con cada copia del dato y qué pasa ante una falla. El propio informe de la semana 7 lo resume así: lo más valioso del proceso fue detectar a tiempo decisiones que habrían incumplido los ASR en producción, entre ellas una que habría dejado datos personales en uso después de que el cliente retirara su consentimiento.

### 3.5 La nube cuesta y algunas pruebas son irreversibles

**Qué pasó**. La topología multizona se estimó en unos USD 1.331 al mes y la multirregión, en unos USD 1.910. Por eso los experimentos corrieron con tamaños reducidos (Cloud SQL de 2 vCPU, cachés de 1 GB) y con dos zonas en lugar de tres. La región de respaldo cambió de *us-east1* a *southamerica-west1*. La prueba de caída de región no se ejecutó, porque promover la réplica es irreversible y obliga a recrear la infraestructura; con un margen proyectado de solo 24 s frente a la meta de 300 s, quedó priorizada para la siguiente iteración.

**Aprendizaje**. El costo y la reversibilidad son restricciones de diseño del experimento, no detalles operativos. Hay que planear el presupuesto y el orden de las pruebas destructivas desde el diseño, y documentar en qué se diferencia la infraestructura del experimento del diseño original. El tutor lo confirmó para el PRY2: el esquema multirregión queda a discreción del equipo precisamente por su impacto en la facturación.

### 3.6 Precisión en los ASR y en las vistas

**Qué pasó**. En la semana 2 la hoja de trabajo perdió puntos porque varios escenarios de calidad tenían más de una medida de respuesta. La visión de arquitectura perdió puntos porque faltaban el diagrama de concurrencia, la notación y convenciones de las vistas y los protocolos en la vista de despliegue, y porque la vista de contexto incluía detalle interno de Solventa.

**Aprendizaje**. Un ASR debe tener una sola medida de respuesta verificable; si tiene varias, son varios ASR. Cada vista debe declarar su notación y cada nivel de abstracción debe mostrar solo lo suyo. Estos detalles hacen que después un experimento pueda validar o refutar un escenario concreto.

## 4. Lecciones de gestión del proyecto

### 4.1 El tablero de actividades no es el backlog de producto

**Qué pasó**. El tablero obtuvo 0/10 en la semana 2 y otra vez 0/10 en la semana 7. En la semana 2 el tutor lo explicó: "el product backlog del proyecto es diferente al tablero del proyecto donde se registran las actividades a entregar semana a semana". Aun así, el Project 3 siguió funcionando como backlog de producto:

- 20 features de desarrollo repartidas en 4 sprints, con tareas por persona y horas;
- 55 de sus 77 elementos seguían en To do al cierre;
- había features de producto marcadas como Done (por ejemplo, WEB-F03 y MOB-F01) aunque en el PRY1 no se implementó el producto;
- las tareas se cerraron en bloque el 7 y el 14 de septiembre;
- varias tareas tenían en el título el nombre de un integrante y estaban asignadas a otro.

En conjunto, el tablero no reflejaba el trabajo real del PRY1: arquitectura, experimentos, prototipo y documentos.

**Aprendizaje**. Son dos herramientas con propósitos distintos. El backlog de producto describe qué se va a construir. El tablero del proyecto registra las actividades y los entregables de cada semana, con su responsable y su estado real. Un tablero solo sirve como evidencia si se actualiza a medida que avanza el trabajo y si cada elemento corresponde a algo verificable. Además, un comentario del tutor que se repite indica que la retroalimentación no se convirtió en una acción concreta.

### 4.2 Planear sobre el calendario real

**Qué pasó**. El plan inicial (backlog-sprint-plan.md, 16 de agosto) repartía 154 puntos en 4 sprints de 2 semanas y dejaba 70 puntos en el último sprint, el de menos margen. Ese modelo no correspondía a la estructura del PRY2, que tiene tres sprints de 2, 2 y 3 semanas. En la semana 7 rehicimos el plan en el Project 4:

- tres sprints con 21, 34 y 47 puntos (13 de ellos marcados como Stretch);
- tareas de arranque (esqueleto del sistema, CI/CD, infraestructura como código) en el sprint 1;
- el desarrollo móvil desde el primer sprint.

**Aprendizaje**. El plan debe construirse sobre el calendario y la estructura reales del curso, no sobre una cadencia genérica. El replanteamiento siguió las recomendaciones del profesor: menos carga en el sprint 1 porque concentra la preparación del entorno, y el móvil desde el inicio porque es lo que los grupos suelen no alcanzar a terminar. También redujimos el alcance a 11 features (102 puntos), priorizando los recorridos críticos.

### 4.3 Una historia "detallada" debe ser autocontenida

**Qué pasó**. En la semana 7, el criterio "versión inicial del plan de trabajo del Proyecto Final 2", que agrupa el plan de sprints y el detalle de las historias del sprint 1, obtuvo 12/20, con este comentario: "adjuntar a las historias de sprint 1 los mockups asociados y criterios de aceptación". Los issues originales sí tenían criterios de aceptación completos (por ejemplo, WEB-F02). Sin embargo, los elementos del Project 4 eran borradores resumidos, las tareas del sprint 1 tenían descripciones de unos 50 caracteres y ninguna historia enlazaba sus mockups, aunque el prototipo ya estaba publicado.

**Aprendizaje**. El detalle de una historia debe estar donde el evaluador y el equipo la van a leer. Una historia lista para desarrollarse incluye descripción, criterios de aceptación verificables, escenarios de prueba, el enlace a su mockup, los ASR asociados como criterios (por ejemplo, "revocación en ≤ 5 min") y las tareas con responsable. Tener la información repartida entre issues, tableros y documentos equivale, en la práctica, a no tenerla.

### 4.4 La retroalimentación se atiende en la semana siguiente

**Qué pasó**. Algunos comentarios se resolvieron: la estrategia de pruebas evolucionó a v2 y v3, y la arquitectura se refinó hasta obtener 20/20 en la semana 7. Otros se repitieron, como el del tablero.

**Aprendizaje**. Cada retroalimentación debe convertirse en un elemento del tablero, con responsable y fecha, dentro de la semana siguiente. El tutor lo hizo explícito al cierre: los comentarios de la semana 7 se validan en la semana 8.

## 5. Lecciones sobre la documentación del proyecto

### 5.1 Un solo lugar para cada cosa

**Qué pasó**. Encontramos dos síntomas de dispersión:

- Los documentos de arquitectura, las hojas de trabajo y la estrategia de pruebas quedaron en SharePoint, mientras el código y la documentación UX están en GitHub.
- El README conserva secciones TODO (estilo arquitectónico, cómo ejecutar, enlace al tablero) y texto de plantilla.

**Aprendizaje**. La documentación dispersa cuesta tiempo en cada entrega y confunde a quien revisa. Cada artefacto debe tener un único lugar oficial, y el README debe servir como índice actualizado que enlace todo, incluida la documentación que viva fuera del repositorio.

> **Al 23 nov 2026:** el README ya no tiene secciones TODO. Describe la arquitectura, cómo ejecutar cada componente y el enlace al tablero, y sirve de índice de la documentación del repositorio (#329). Las decisiones de arquitectura quedaron como ADR en `docs/adr/` y el informe de calidad en `docs/calidad/`.

## 6. Lecciones de experiencia de usuario y prototipo

### 6.1 El design system da coherencia y velocidad

**Qué pasó**. El prototipo pasó del Design System v1 al v2 (paleta índigo/violeta, botones en píldora, componentes reutilizables) y se complementó con un sistema de navegación para web, tableta y móvil y con un catálogo de patrones UI/UX trazados a los requisitos de calidad. El resultado fueron 20 pantallas web y 21 móviles coherentes entre sí, y el prototipo obtuvo 20/20 en la semana 7.

**Aprendizaje**. Definir primero los tokens, los componentes y la navegación y después construir las pantallas evita rehacer trabajo y garantiza la coherencia entre canales. Además, ese sistema de diseño es un insumo directo para el desarrollo del PRY2.

### 6.2 Accesibilidad e internacionalización se prueban juntas

**Qué pasó**. El prototipo aplica criterios WCAG 2.2 AA: contraste, navegación por teclado, gestión del foco, mensajes de estado y objetivos táctiles de al menos 44 px. Además, se ajustaron los tokens de texto a contraste AAA (7:1). Al combinar accesibilidad e internacionalización apareció un defecto: el contexto oculto para lectores de pantalla se volvía visible al traducir la página. Se corrigió con aria-describedby.

**Aprendizaje**. La accesibilidad y la internacionalización interactúan: un cambio de idioma puede romper una técnica de accesibilidad. Las pruebas de accesibilidad deben repetirse en cada idioma soportado.

### 6.3 Roles y mínimo privilegio desde el prototipo

**Qué pasó**. El prototipo incorporó una "puerta de rol" (patrón P19). El tablero operacional y el back-office de socios no se muestran con una sesión de cliente, y un socio que consulta una póliza de otro canal recibe "403 · Acceso denegado". La guía de usuario también está organizada por perfil: clientes, equipos internos y app móvil. Sin embargo, el rol se elige en la demo ("Ingresar como"), y el plan del PRY2 no incluye todavía historias habilitadoras de autenticación web ni de gestión de roles y permisos.

**Aprendizaje**. Mostrar pantallas por rol en el prototipo no basta si el backlog no contiene las historias que las hacen posibles. El tutor lo señaló como requisito implícito en el DoD de otras historias.

### 6.4 Registrar la validación con usuarios

**Qué pasó**. La validación del prototipo con usuarios era parte del trabajo de las semanas 6 y 7, y el profesor la planteó como el mecanismo para confirmar la funcionalidad y la navegación elegidas. Sin embargo, el repositorio y la documentación del prototipo no conservan un registro de esa validación: participantes, tareas, hallazgos y cambios derivados.

**Aprendizaje**. La validación con usuarios solo sirve como evidencia si queda registrada y trazada a los cambios que produjo. Un documento breve por ronda de validación (quién participó, qué tareas hizo, qué observó y qué se cambió) permite justificar las decisiones de diseño frente al tutor y en la sustentación.

## 7. Riesgos previstos frente a riesgos materializados

| Riesgo del acta (dueño) | ¿Se materializó? | Evidencia | Respuesta y lección |
|---|---|---|---|
| Latencia excesiva en el perfilamiento por dependencias externas (Sergio Barrera) | Sí, en la primera iteración | EXP-01: p95 de 705 ms con el proveedor degradado | Corregido con D-01 a D-03 (p95 ≤ 123 ms). El riesgo estaba bien identificado y el experimento cumplió su función. |
| Complejidad de simular integraciones externas de forma realista (Juan José Restrepo) | Parcialmente | El proveedor de Open Finance está simulado en ambos entornos; la revocación se midió sobre el emulador de Pub/Sub | Declarado como limitación. EXP-01 valida la lógica del circuito, no la latencia de un proveedor real. |
| Manejo inadecuado de datos sensibles (Harold Bartolo) | Sí, detectado a tiempo | D-04 (el dato seguía en uso tras revocar) y D-05 (revocaciones solo en la caché regional) | Invalidación por evento y bloqueo del uso del dato; persistencia de revocaciones propuesta para el PRY2. |
| Curva de aprendizaje en resiliencia y pruebas de caos (Edwin Hurtado) | Parcialmente | Parámetros iniciales erróneos del circuito; la prueba de caída de región no se ejecutó | Iteración rápida en EXP-01; la caída de región queda priorizada, con automatización de la promoción como mitigación. |
| Cambios de alcance por retroalimentación (Erick Coral) | Sí | Replanteamiento del plan (4 sprints → 3); ajustes de vistas y ASR después de la semana 2 | Los ajustes se absorbieron, pero la retroalimentación del tablero no se atendió a tiempo. |
| Restricción: equipo de 4 personas con disponibilidad variable | Sí | El tablero se actualizaba en bloque, cerca de las fechas de entrega (tareas cerradas en conjunto el 7 y el 14 de septiembre) | En el PRY2 la mitigación es trabajo continuo, revisión cruzada y tablero actualizado. |

## 8. Qué haríamos distinto

- Separar desde la semana 1 el backlog de producto del tablero de actividades semanales, y actualizar el tablero cada vez que avanza el trabajo, no el día de la entrega.
- Convertir cada comentario del tutor en un elemento del tablero con responsable y fecha.
- Planear el PRY2 desde el inicio con su estructura real (sprints de 2, 2 y 3 semanas).
- Declarar, en el diseño de cada experimento, qué valida el entorno local y qué solo puede validar la nube, y probar los instrumentos de medición antes de la primera corrida oficial.
- Mantener un solo lugar oficial para cada artefacto y un README que funcione como índice.
- Registrar cada ronda de validación con usuarios y enlazar los mockups a sus historias desde el momento en que se publican.

## 9. Recomendaciones

### 9.1 Para el Proyecto Final 2

| Acción | Motivo | Fuente |
|---|---|---|
| Alinear el backlog con todos los componentes de las vistas de arquitectura y resolver la tensión entre ARQ-01 (que deja fuera de alcance Kubernetes, Terraform de producción y autoescalado) y la topología con la que se validaron los experimentos | La visión de arquitectura es un contrato: sus componentes se evalúan en el PRY2 | Correo del tutor; Project 4 |
| Decidir y documentar si se implementa el esquema multirregión | Es opcional por su costo, pero la decisión debe quedar explícita | Correo del tutor; lección 3.5 |
| Agregar historias habilitadoras: autenticación web, gestión de roles y permisos, cierre de sesión | Están implícitas en el DoD de otras historias y hoy no existen en el plan | Correo del tutor; lección 6.3 |
| Implementar pantallas y acciones separadas por rol, con mínimo privilegio | El enunciado contempla múltiples roles | Correo del tutor |
| Completar las historias del sprint 1 con mockup, criterios de aceptación, escenarios de prueba y ASR como criterio | Fue la causa de los 12/20 de la semana 7 | Retroalimentación de la semana 7; encuentro del 21 de septiembre |
| Comprometer por sprint solo lo que el equipo puede terminar | El carry over se penaliza en varios ítems de la rúbrica | Correo del tutor |
| Desplegar en la nube desde el sprint 1 (CI/CD e infraestructura como código) | No se aceptan implementaciones en ambiente local | Correo del tutor; Project 4 (ARQ-01) |
| Llevar el tablero de actividades separado del backlog y actualizarlo cada semana | 0/10 dos veces en el PRY1 | Retroalimentación de las semanas 2 y 7 |
| Ejecutar la prueba pendiente de caída de región | Margen proyectado de solo 24 s frente a la meta de 300 s | Informe de experimentación |
| Mantener la cobertura de pruebas unitarias por encima del 70 % en backend, web y móvil | Compromiso de la estrategia de pruebas | Retroalimentación de la semana 2 |

### 9.2 Para futuros grupos

- Lean la rúbrica cada semana y cumplan cada ítem literalmente. Un criterio de 10 puntos mal entendido (como el tablero) cuesta lo mismo que un error técnico grave.
- Experimenten temprano y esperen equivocarse en los parámetros. El valor del experimento está en lo que corrige, no en confirmar la hipótesis a la primera.
- Prueben primero sus instrumentos de medición. Un medidor defectuoso puede hacer que un sistema correcto parezca fallar, o al revés.
- Construyan el design system antes que las pantallas. Ahorra retrabajo y da coherencia entre web y móvil.
- No dejen el móvil para el final. Es lo que más tiempo consume y lo que los grupos suelen no terminar.
- Todo en un solo repositorio y todo enlazado desde el README. El revisor no debería tener que buscar.

## 10. Conclusión

El Proyecto Final I nos deja un balance claro. En lo técnico, el enfoque de diseñar, experimentar y corregir funcionó: los experimentos detectaron a tiempo decisiones que habrían incumplido los ASR en producción, y el prototipo obtuvo el puntaje completo con una base sólida de diseño y accesibilidad. En la gestión, en cambio, repetimos errores que la retroalimentación ya había señalado, sobre todo en el tablero y en el nivel de detalle de las historias.

La lección que resume el ciclo es que el trabajo técnico bien hecho no basta si no queda registrado, integrado y trazado donde el equipo y el evaluador lo pueden ver. El Proyecto Final 2 exige exactamente eso: código desplegado, sprints sin arrastre y una arquitectura que se cumple tal como se prometió. Estas lecciones son nuestro punto de partida para lograrlo.

## 11. Lecciones del Proyecto Final 2 (sprints 1 a 3)

### 11.1 Cómo nos fue

| Sprint | Fechas | Comprometido | Release |
|---|---|---|---|
| 1 | 5 – 18 oct | 32 puntos (arquitectura base, cotización y consentimiento) | Sin release propio |
| 2 | 19 oct – 1 nov | 36 puntos (cinco historias de punta a punta) | `v0.1.0`, el primero en `main` (19 oct). `v0.2.0` no existe |
| 3 | 2 – 22 nov | 42 puntos, más MOB-F03 como *stretch* (13) | `v0.3.0` (22 nov) |
| Entrega final | 23 – 29 nov | Sin funcionalidades nuevas | `v1.0.0`, en curso |

En el PRY2 se fusionaron unos 130 PR. Al cierre del Sprint 3 todas las historias comprometidas y el *stretch*
quedaron cerradas, sin issues abiertos en el Project 4. ARQ-05 cumplió sus siete criterios en *staging*.

### 11.2 Seguimiento de las recomendaciones de la sección 9.1

| Recomendación | Qué pasó |
|---|---|
| Resolver la tensión entre ARQ-01 y la topología de los experimentos | Resuelta con la [ADR 0003](https://github.com/JuanJoseRestrepo33/Proyecto_Grupo_13/blob/develop/docs/adr/0003-topologia-de-despliegue-cloud-run.md): Cloud Run y Cloud SQL en una región, sin Kubernetes |
| Decidir y documentar la multirregión | Decidido en la ADR 0003: no se implementa por su costo. RC-07 queda como limitación declarada |
| Historias habilitadoras de autenticación y roles | Cumplida en parte. La sesión del cliente en web y app (WEB-F13, MOB-F01) entró en el Sprint 2. Los roles internos (operaciones y socios) siguen solo en el prototipo |
| Historias del sprint con mockup, criterios, escenarios y ASR | Cumplida: cada sprint tiene su documento de historias con criterios, partes, responsables y capturas |
| Comprometer solo lo que se puede terminar | Cumplida en lo comprometido. MOB-F03 se dejó como *stretch* y entró el último día |
| Desplegar en la nube desde el sprint 1 | Cumplida: CD a Cloud Run en cada merge a `develop`, con prueba de humo y E2E web |
| Tablero separado y al día | Mejoró frente al PRY1, pero hubo issues en *Todo* con código ya fusionado |
| Prueba de caída de región | No se hizo, porque no hay multirregión (ADR 0003). En su lugar se probó el caos con una réplica menos a mitad de la carga, sin errores |
| Cobertura de pruebas por encima del 70 % | Cumplida: el CI la exige en backend, BFF, web y app, también sobre el código nuevo |

### 11.3 La carga muestra lo que las pruebas unitarias no

**Qué pasó**. Las pruebas unitarias y las E2E pasaban, pero k6 a 1.000 cotizaciones por minuto destapó dos
cuellos de botella al final del Sprint 3: el núcleo abría una conexión nueva a PostgreSQL por cada
operación, y la `db-f1-micro` no tenía CPU suficiente. Se resolvieron con un pool por módulo (#300) y con
una `db-g1-small` (#314). Además, dos veces el problema estuvo en la medición: una E2E revocaba el
consentimiento de la cuenta de prueba a mitad de la carga (#310), y las primeras corridas reutilizaban
cotizaciones vigentes, así que casi no escribían en la base (#312).

**Aprendizaje**. Es la lección 3.3 otra vez: hay que validar el instrumento y los datos antes de medir. Y la
carga tiene que correr desde la primera semana del sprint, no cuando ya está todo integrado. El detalle
está en el [informe de ARQ-05](https://github.com/JuanJoseRestrepo33/Proyecto_Grupo_13/blob/develop/docs/calidad/informe-arq05.md).

### 11.4 Los contratos primero permiten trabajar en paralelo

**Qué pasó**. Los contratos OpenAPI del BFF (`bff-web` y `bff-movil`) y el BFF único con dos routers
([ADR 0001](https://github.com/JuanJoseRestrepo33/Proyecto_Grupo_13/blob/develop/docs/adr/0001-bff-unico-dos-routers.md))
dejaron que backend, web y móvil avanzaran al tiempo. La web y la app trabajaron contra mocks del contrato
mientras el backend se terminaba. El backend del Sprint 3 quedó completo el 8 nov y la integración fue
directa.

**Aprendizaje**. Un contrato acordado temprano vale más que un backend terminado temprano. Lo que no está en
el contrato se rompe: los enums cerrados de la app (`SiguientePaso`, `EstadoSiniestro`) no admiten valores
nuevos, y algunos códigos de error del núcleo no llegaron a los contratos.

### 11.5 Las dependencias de infraestructura bloquean más que el código

**Qué pasó**. Las E2E móviles estuvieron listas semanas antes de poder correrlas, porque el environment
`staging` no tenía `WEB_URL`, `NUCLEO_URL` ni el token interno. La E2E web del seguimiento (#201) estuvo
bloqueada casi toda una semana por un secreto. El primer aprovisionamiento de producción falló en un bucket
recién creado, un caso que *staging* ya no mostraba (#334).

**Aprendizaje**. Los secretos, las variables y los ambientes que necesita cada historia se listan en el
planning, con responsable. Un ambiente nuevo encuentra errores que el ambiente viejo esconde: hay que
aprovisionarlo antes del último día.

### 11.6 Un ambiente apagado parece un error

**Qué pasó**. Para ahorrar costos, Cloud SQL se apaga cada noche. Con la base apagada, el CD de `develop`
quedaba en rojo en la prueba de humo, aunque el código estuviera bien, y había que revisar el log para
saberlo.

**Aprendizaje**. Ahorrar en la nube también es una decisión de diseño (como en la lección 3.5), y su costo
operativo tiene que estar a la vista: el CD avisa si la base está apagada, y antes de cada demo hay una
lista de chequeo (base encendida, CD en verde y E2E pasando).

### 11.7 Lo que se deja para el cierre se acumula

**Qué pasó**. El código se fusionaba a tiempo, pero las capturas, la guía de usuario, el README y el cierre
de las historias se concentraron en los últimos días del sprint. El *stretch* MOB-F03 entró el día del
cierre. Hubo issues en *Todo* con código ya fusionado. Un «Cierra #134» en un PR no cerró el issue, porque
GitHub solo reconoce `Closes`, `Fixes` o `Resolves`.

**Aprendizaje**. Una historia está terminada cuando su documentación y su evidencia están en el repositorio,
no cuando su código está fusionado. La evidencia automática del CI (las capturas que toma el emulador) quita
trabajo manual del cierre.

### 11.8 Qué nos llevamos

- Experimentar, medir y corregir sigue funcionando, ahora con código desplegado y no solo con experimentos.
- GitFlow con `ci-ok`, CodeQL y revisión cruzada dio un historial que se puede revisar y revertir PR por PR.
- La infraestructura como workflows con aprobación (aprovisionar, encender o apagar la base, caos y auditoría alterada) hizo que las pruebas se pudieran repetir.
- Lo que falta mejorar es el ritmo: carga y documentación desde el inicio del sprint, revisiones en un día y dependencias claras en el planning. Los acuerdos están en la [retrospectiva DAKI](Retrospectiva-DAKI).

## 12. Fuentes

- Retroalimentación del tutor a las entregas.

> **Pendiente:** precisar las semanas de esta fuente. La referencia original terminaba en "a las entregas de las"; el contexto menciona varias semanas, pero no determina el alcance completo.

- Rúbricas Proyecto 1 v5 y enunciados de las entregas de las semanas 1 a 8.
- Acta de constitución del proyecto Solventa (riesgos, restricciones e interesados).
- Resultados Experimentación — Semana 7, grupo 13 (hipótesis, veredictos, decisiones D-01 a D-08 y limitaciones).
- Documento de arquitectura, semana 7 (vistas funcional, de despliegue y de información).
- Repositorio JuanJoseRestrepo33/Proyecto_Grupo_13: issues #1 a #79, README.md, docs/backlog-sprint-plan.md, docs/patrones-ui-ux.md, docs/guia-de-usuario/, DesignSystem/ y solventa-experiments/.
- GitHub Project 3, "Proyecto Grupo013" (tablero del PRY1), y GitHub Project 4, "Capstone project Dashboard" (plan del PRY2).
- Correo de recomendaciones del tutor Erick Julián Coral Crespo para las semanas 7 y 8.
- Para la sección 11: los documentos de historias de los sprints 1 a 3 (`docs/HistoriasUsuarioSprint1.md` a `docs/HistoriasUsuarioSprint3.md`), las ADR de `docs/adr/`, el informe de ARQ-05 (`docs/calidad/informe-arq05.md`), `docs/devops.md`, los PR del PRY2 (en especial #300, #310, #312, #314, #325, #328 a #334), los releases `v0.1.0` y `v0.3.0` y el Project 4.
