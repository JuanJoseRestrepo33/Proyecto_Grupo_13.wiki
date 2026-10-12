# Backlog de Arquitectura - Proyecto Grupo 13 (Solventa)

A continuación se presentan los **8 escenarios de calidad (RC-01 a RC-08)** que dirigen la arquitectura de Solventa, junto con las **restricciones**, **tácticas**, **modelos por vista**, **diseño detallado** y **experimentos** que los sustentan, según la *Hoja de Trabajo — Semana 4* (v1.0, 30 de agosto de 2026).

> Los enunciados de escenario de esta página son una consolidación derivada de la Hoja de Trabajo — Semana 4, que referencia RC-01 a RC-08 como ya definidos. La redacción autoritativa de cada escenario vive en la ficha de escenarios de calidad de las semanas previas; aquí se conservan las métricas explicitadas en la S4 (tabla de tácticas y experimentos).

## 1. ASR — Escenarios de calidad (RC-01 … RC-08)

| Id | Escenario de calidad (historia de arquitectura) | Atributo de calidad | Respuesta / métrica esperada |
|----|--------------------------------------------------|---------------------|------------------------------|
| RC-01 | Como asesor/cliente, cuando solicito una cotización dado que el sistema opera normalmente, quiero recibir la oferta dentro del presupuesto de latencia del journey para no abandonar el flujo. | Latencia | Journey de cotización p95 ≤ 250 ms y p99 ≤ 500 ms. Presupuesto de 120 ms por dependencia externa y timeout duro de 700 ms. |
| RC-02 | Como operador del canal de siniestros paramétricos, cuando un oráculo externo (clima/vuelos) dispara una ráfaga masiva de eventos, quiero que el sistema los absorba y procese sin pérdida y sin degradar el canal transaccional síncrono. | Escalabilidad | Ráfaga de hasta 1.000.000 de eventos en 10 minutos, 0% de pérdida; el canal de cotización mantiene p95 ≤ 250 ms durante la ráfaga. |
| RC-03 | Como cliente, cuando uso el journey de cotización/suscripción dado que una dependencia externa se degrada o cae, o se pierde una zona de disponibilidad, quiero que el servicio siga disponible para completar mi operación. | Disponibilidad | Disponibilidad del journey ≥ 99,9% con dependencia externa caída. Caída de zona: RTO ≤ 10 min, RPO ≤ 30 s. |
| RC-04 | Como cliente / oficial de cumplimiento, cuando otorgo o revoco el consentimiento de Open Finance, quiero que mis datos sensibles estén protegidos y que la revocación se propague a todos los sistemas consumidores. | Seguridad | Cifrado en tránsito y reposo; tokenización de PII antes de persistir. Propagación de la revocación de consentimiento ≤ 5 min. |
| RC-05 | Como actuario, cuando necesito cambiar las fórmulas del motor de rating o añadir un nuevo ramo, quiero aplicar el cambio acotado a su módulo sin redesplegar el sistema completo. | Facilidad de modificación | El motor de rating queda detrás de un contrato estable; el cambio no propaga modificaciones a otras capacidades ni exige redespliegue global. |
| RC-06 | Como socio de distribución embebida, cuando quiero integrarme a la plataforma, quiero ser dado de alta y consumir la API mediante contratos estándar sin que se toque el núcleo. | Facilidad de integración | Alta de un nuevo socio embebido en ≤ 1 semana. Sustitución de proveedores externos (KYC, pagos) detrás de adaptadores sin propagar cambios. API con versionado semántico (v1, v2) soportadas en simultáneo. |
| RC-07 | Como responsable de operación, cuando se pierde una región completa, quiero que el servicio conmute a la región de respaldo con pérdida mínima de información. | Disponibilidad | Failover a región en warm-standby con RTO ≤ 5 min; réplica de datos asíncrona hacia la región de respaldo. |
| RC-08 | Como auditor, cuando reviso una decisión de pricing/suscripción, quiero reconstruirla al 100% con sus variables de entrada, la versión de regla aplicada y el consentimiento asociado. | Seguridad (explicabilidad / trazabilidad) | Registro de auditoría inmutable (append-only); reconstrucción de la decisión al 100%; ninguna decisión registrada puede modificarse, solo añadirse una nueva versión con referencia a la anterior. |

> **Pendiente:** revisar la parametrización canónica del timeout de Open Finance de 700 ms. [Lecciones aprendidas, sección 3.1](Lecciones-aprendidas#31-el-experimento-corrige-parámetros-no-solo-confirma-tácticas) reporta p95 de 705 ms con ese tiempo de espera en el camino del usuario y un máximo de 123 ms, sin errores, tras las correcciones D-01 a D-03. El wiki no detalla el nuevo timeout; se conservan los 700 ms hasta que el equipo documente el valor vigente.

> **Pendiente:** validar el RTO regional (meta ≤ 5 min). [Lecciones aprendidas, sección 3.5](Lecciones-aprendidas#35-la-nube-cuesta-y-algunas-pruebas-son-irreversibles) confirma el cambio de región de respaldo a `southamerica-west1`, pero la prueba de caída regional no se ejecutó: el RTO regional sigue sin validar. La implementación multirregión en el PRY2 requiere una decisión del equipo.

## 2. Restricciones (RN / RT)

| Id | Restricción | Impacto en la arquitectura |
|----|-------------|----------------------------|
| RN-02 | Dependencia de oráculos externos impredecibles (fuentes paramétricas: clima, vuelos). | Justifica el canal orientado a eventos con colas y contrapresión para absorber la variabilidad de la fuente externa (RC-02). |
| RN-03 | Greenfield con equipo reducido: 4 desarrolladores full-stack y 8 semanas. | Descarta microservicios como estilo general; se adopta monolito modular para minimizar complejidad operativa (RC-05). |
| RT-02 | Soporte multicanal especializado: el cliente móvil requiere payloads reducidos y capacidades propias (offline, biometría) sin equivalente pleno en web. | Justifica API Gateway + un BFF por canal y almacenamiento local seguro en el cliente móvil. |

> RN-01, RT-01 y RT-03 se referencian en la Hoja S4 pero no se detallan allí; ver la ficha de restricciones de las semanas previas.

## 3. Decisiones estructurales (estilos de arquitectura)

| Decisión | Descripción | ASR que sustenta |
|----------|-------------|------------------|
| Monolito modular como núcleo transaccional | Módulos por capacidad de negocio (cotización, suscripción, pólizas, siniestros, pagos, identidad/consentimiento, perfilamiento, distribución, analítica) con fronteras internas explícitas (bounded contexts). | RN-03, RC-05, RC-01 |
| Arquitectura orientada a eventos (EDA) para siniestros paramétricos | Cola de eventos con consumidores auto-escalados; único subsistema verdaderamente asíncrono y desacoplado. | RC-02, RN-02, RC-01 |
| API Gateway + Backend-for-Frontend (BFF) | Exposición del núcleo a los tres consumidores (web, móvil, socios embebidos) mediante Gateway y BFFs diferenciados por canal; versionado de API. | RC-06, RT-02 |

## 4. Tácticas de arquitectura aplicadas

| Atributo (RC) | Táctica | Razonamiento |
|---------------|---------|--------------|
| Latencia (RC-01) | Gestión de recursos: presupuesto de latencia + timeout duro | Cada dependencia externa tiene un límite de 120 ms y un timeout duro de 700 ms, evitando que una llamada lenta consuma todo el presupuesto del journey. |
| Latencia (RC-01) | Circuit Breaker + Caché (mantenimiento de múltiples copias) | Ante degradación de Open Finance, se sirve un perfil en caché en vez de esperar o fallar, protegiendo el p95/p99 de cotización. |
| Escalabilidad (RC-02) | Auto-escalado horizontal (introducir concurrencia) | El núcleo y los consumidores de eventos escalan horizontalmente ante picos de tráfico (campañas, eventos paramétricos). |
| Escalabilidad (RC-02) | Nivelación de carga por colas (queue-based load leveling) | El canal de siniestros paramétricos usa una cola para absorber ráfagas sin transmitir la presión al canal transaccional síncrono. |
| Disponibilidad (RC-03, RC-07) | Redundancia activa multi-zona + monitor de salud | Instancias activas en al menos 2 zonas con healthcheck periódico permiten detectar y aislar fallas antes de que afecten a los usuarios. |
| Disponibilidad (RC-03, RC-07) | Retiro de servicio fallido + recuperación multi-región | Un servicio que falla se retira de la rotación y se reintenta; ante pérdida de una región completa, se activa failover hacia la región de respaldo (RTO ≤ 5 min). |
| Seguridad (RC-04, RC-08) | Cifrado + tokenización de PII | Los datos sensibles (financieros, identidad) se cifran en tránsito/reposo y se tokenizan antes de persistir, reduciendo la superficie de exposición. |
| Seguridad (RC-04, RC-08) | Registro de auditoría inmutable (append-only) | Toda decisión de pricing/suscripción queda trazada con sus variables de entrada y versión de regla, permitiendo reconstrucción al 100%. |
| Facilidad de modificación (RC-05) | Encapsulación por módulos + uso de intermediario (adaptador) | El motor de rating se aísla detrás de un contrato estable, permitiendo a actuaría cambiar fórmulas sin redesplegar el sistema completo. |
| Facilidad de integración (RC-06) | Adaptador + API Gateway + versionado semántico | Los proveedores externos (KYC, pagos) se integran detrás de adaptadores reemplazables; los socios consumen una API versionada y estable. |

## 5. Modelos de arquitectura por vista

| Vista | Familia de modelo | Estilo | Táctica(s) | Patrón(es) | ASR |
|-------|-------------------|--------|------------|------------|-----|
| Funcional — modelo de componentes | Vista C&C (componentes y conectores) | Monolito modular + EDA (canal eventos) + Cliente-Servidor multicapa | Encapsulación por módulos; nivelación de carga por colas; auto-escalado horizontal | BFF; API Gateway; Adapter; Publish-Subscribe | RC-01, RC-02, RC-05, RC-06 |
| Despliegue | Vista de Asignación (allocation) | Cliente-Servidor multi-nivel con redundancia geográfica | Redundancia activa; monitor de salud; recuperación multi-región | Load Balancer; Health Check; Warm Standby; Read Replica | RC-03, RC-07 |
| Información — modelo de datos | Vista de Módulos (modelo de datos) | Modelo relacional + segregación de almacén de auditoría append-only | Registro de auditoría inmutable; cifrado y tokenización de PII | Audit Log; Event Sourcing parcial; Data Transfer Object | RC-04, RC-08, RC-05 |

## 6. Diseño detallado por táctica

| # | Táctica / mecanismo | Cadena de decisión | ASR |
|---|---------------------|--------------------|-----|
| 4.1 | Circuit Breaker + Caché (fallback a perfil en caché) | Familia C&C → Monolito Modular → Circuit Breaker + Caché → Circuit Breaker / Cache-Aside | RC-01, RC-03 |
| 4.2 | Cola de eventos (webhook idempotente, cola particionada, consumidores auto-escalados, DLQ) | Familia C&C → EDA → Nivelación de carga por colas + Auto-escalado → Publish-Subscribe / Competing Consumers | RC-02 |
| 4.3 | Redundancia activa + monitor de salud + failover | Familia de Asignación → Cliente-Servidor redundante → Redundancia activa + Monitor de salud + Recuperación multi-región → Health Check / Warm Standby | RC-03, RC-07 |
| 4.4 | Gestión de consentimiento + auditoría inmutable + tokenización | Familia de Módulos → Relacional segregado → Cifrado/Tokenización + Registro de auditoría inmutable → Audit Log / Event Sourcing parcial | RC-04, RC-08 |
| 4.5 | API Gateway + BFF + Adaptador | Familia C&C → Cliente-Servidor multicapa → Encapsulación por módulos + Uso de intermediario → API Gateway / BFF / Adapter | RC-05, RC-06 |

## 7. Experimentos de arquitectura

| Id | Hipótesis de diseño | ASR / incertidumbre | Criterio de éxito | Issue |
|----|---------------------|---------------------|-------------------|-------|
| EXP-01 | Circuit Breaker + Caché de perfil mantiene el journey de cotización dentro del presupuesto de latencia aun con Open Finance degradado o caído. | RC-01, RC-03 — ¿son correctos el timeout de 700 ms y el umbral de apertura (>10% de fallos)? | En (b) 800 ms + 15% error: p95 ≤ 250 ms y p99 ≤ 500 ms. En (c) proveedor caído: journey ≥ 99,9% usando caché. | [#77](https://github.com/JuanJoseRestrepo33/Proyecto_Grupo_13/issues/77) |
| EXP-02 | La cola + consumidores auto-escalados absorben 1.000.000 de eventos en 10 minutos sin pérdida y sin degradar el canal transaccional. | RC-02 — ¿bastan el particionamiento y el nº de consumidores? ¿la verificación de idempotencia es cuello de botella? | ≥ 1.000.000 de eventos en ≤ 10 min, 0% de pérdida, canal de cotización p95 ≤ 250 ms durante la prueba. | [#78](https://github.com/JuanJoseRestrepo33/Proyecto_Grupo_13/issues/78) |
| EXP-03 | La topología multi-zona con región de respaldo cumple RTO/RPO objetivo sin penalizar la latencia normal. | RC-03/RC-07, RC-01 — ¿qué proveedor/región da la mejor relación latencia-costo? ¿el failover real cumple? | RTO ≤ 10 min (zona) / ≤ 5 min (región), RPO ≤ 30 s, y la región primaria elegida ofrece el mejor p95. | [#79](https://github.com/JuanJoseRestrepo33/Proyecto_Grupo_13/issues/79) |
| EXP-04 | Auditoría: verificación de la cadena de hashes bajo concurrencia real. | RC-08 — integridad del registro de auditoría. | No especificado en el wiki. [Lecciones aprendidas, sección 3.2](Lecciones-aprendidas#32-el-entorno-define-qué-se-puede-concluir) reporta 80 eslabones "rotos" sin alteración de datos y la corrección D-06. | No documentado en el wiki. |

> **Pendiente:** completar la hipótesis y el criterio de éxito de EXP-04; las lecciones describen el problema de concurrencia y D-06, pero no detallan el diseño del experimento.

> **Pendiente:** documentar los puntos geográficos de EXP-03: Bogotá y Cali, según la indicación de revisión. El wiki no describe las pruebas ni sus resultados por ciudad.

## 8. Trazabilidad ASR → Táctica → Modelo → Experimento

| ASR | Tácticas | Vista / modelo | Diseño detallado | Experimento |
|-----|----------|----------------|------------------|-------------|
| RC-01 Latencia | Presupuesto de latencia + timeout; Circuit Breaker + Caché | Funcional (C&C) | 4.1, 4.5 | EXP-01, EXP-03 |
| RC-02 Escalabilidad | Auto-escalado horizontal; nivelación de carga por colas | Funcional (C&C) | 4.2 | EXP-02 |
| RC-03 Disponibilidad | Redundancia activa multi-zona + monitor de salud; retiro de servicio fallido | Despliegue | 4.1, 4.3 | EXP-01, EXP-03 |
| RC-04 Seguridad | Cifrado + tokenización de PII; propagación de revocación de consentimiento | Información | 4.4 | — |
| RC-05 Modificabilidad | Encapsulación por módulos + adaptador | Funcional / Información | 4.5 | — |
| RC-06 Integración | Adaptador + API Gateway + versionado semántico | Funcional (C&C) | 4.5 | — |
| RC-07 Disponibilidad (multi-región) | Recuperación multi-región; warm standby | Despliegue | 4.3 | EXP-03 |
| RC-08 Seguridad / explicabilidad | Registro de auditoría inmutable (append-only) | Información | 4.4 | EXP-04 |

---


