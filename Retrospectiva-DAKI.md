# Retrospectiva del proyecto (DAKI)

Al cierre del Sprint 3 (noviembre de 2026), antes de la entrega final, el equipo hizo una retrospectiva
del proyecto con el formato **DAKI**: cada integrante revisó cómo trabajó durante los sprints y propuso qué
dejar de hacer, qué empezar a hacer, qué conservar y qué mejorar. Los aportes se agruparon por tema en un
tablero de Miro, y de ahí salen los acuerdos que el equipo lleva a la entrega final y al siguiente
proyecto. Complementa las [Lecciones aprendidas](Lecciones-aprendidas).

**Tablero de la retrospectiva:** [Miro · Retrospectiva DAKI del proyecto](https://miro.com/app/board/uXjVEKiUvHQ=/)

## El formato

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
