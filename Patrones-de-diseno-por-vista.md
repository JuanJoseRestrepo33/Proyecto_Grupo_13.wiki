# Solventa · Patrones de diseño → Requisito de calidad favorecido

Trazabilidad entre los patrones aplicados en la arquitectura, el requisito de calidad (RC) que cada uno favorece de forma principal, la vista donde puede observarse y el razonamiento. La numeración `RC-01 … RC-08` sigue la *Hoja de Trabajo — Semana 4* y el [Backlog de Arquitectura — ASR](Backlog-Arquitectura-ASR).

| QR favorecido | Patrón usado | En qué vista se puede ver | Cómo lo favorece |
|---|---|---|---|
| **RC-01 Latencia** | Cache-aside (Caché de Perfil, Redis) | Modelo de Componentes 1/3 · Despliegue 2/3 · Información (2/2) | Sirve el Perfil de Riesgo desde Redis y evita la llamada síncrona a Open Finance dentro del presupuesto p95 ≤ 250 ms (120 ms por dependencia) |
| **RC-01 Latencia** | Backend for Frontend (BFF Web / Móvil) | Modelo de Componentes 1/3 · Despliegue 1/3 | Agrega varias llamadas del núcleo en una y recorta el payload por canal (móvil), reduciendo viajes y bytes |
| **RC-01 Latencia** | Horizontal Pod Autoscaler (HPA) | Despliegue 1/3 y 2/3 | Añade réplicas del `core-monolith` al subir la demanda, sosteniendo el p95 bajo carga |
| **RC-02 Escalabilidad** | Competing Consumers + auto-escalado por cola (KEDA) | Modelo de Componentes 3/3 · Despliegue 2/3 | Instancias en paralelo por partición que escalan según la profundidad de la cola → 1.000.000 eventos / 10 min sin degradar la cotización |
| **RC-02 Escalabilidad** | Dead-Letter Queue + contrapresión (back-pressure) | Modelo de Componentes 3/3 · Información (2/2) | Absorbe la ráfaga del oráculo sin desbordar el bus y aparta lo no procesable para reproceso → 0 % de pérdida |
| **RC-02 Escalabilidad** | Idempotent Receiver / `dedup_key` | Modelo de Componentes 3/3 · Información (entidad Evento Paramétrico) | Entrega al-menos-una-vez segura: reprocesar la ráfaga no duplica siniestros ni liquidaciones |
| **RC-02 Escalabilidad** | Particionamiento / sharding de datos (por fecha, país/región, tipo de evento) | Información (2/2) | Deja Cotización y la cola listas para crecer horizontalmente sin rediseño |
| **RC-03 Disponibilidad (zona / dependencia externa)** | Circuit Breaker + timeout 700 ms + fallback a caché | Modelo de Componentes 2/3 · Despliegue 3/3 | Corta la llamada a un tercero degradado y responde con caché → journey ≥ 99,9 % con dependencia caída |
| **RC-03 Disponibilidad (zona / dependencia externa)** | Redundancia activa multi-zona + Load Balancer con health checks | Despliegue 1/3 y 3/3 | N réplicas por zona; una zona caída se retira automáticamente → RTO ≤ 10 min, RPO ≤ 30 s |
| **RC-03 Disponibilidad (zona / dependencia externa)** | Replicación síncrona multi-zona (HA regional) | Despliegue 3/3 · Información (2/2) | La caída de una zona no pierde datos: la réplica síncrona en otra zona ya los tiene |
| **RC-04 Seguridad (protección de datos)** | Tokenización + cifrado a nivel de columna (Secret Manager + KMS) | Información (2/2) · Despliegue 2/3 | PII (Cliente, Consentimiento, Perfil) se tokeniza antes de persistir; claves gestionadas y aisladas |
| **RC-04 Seguridad (protección de datos)** | Minimización / anonimización de datos (BigQuery sin PII) | Información (2/2) | La analítica solo opera sobre copias anonimizadas y agregadas |
| **RC-04 Seguridad (protección de datos)** | Service mesh con mTLS | Despliegue (1/3, 2/3, 3/3) | Autenticación mutua entre pods y cifrado del tráfico intra-clúster |
| **RC-04 Seguridad (protección de datos)** | Consentimiento como dato de primera clase (propagación de revocación) | Modelo de Componentes 1/3 · Información (entidad Consentimiento) | `estado` + `fecha_revocacion` explícitos; la revocación se propaga a los consumidores en ≤ 5 min |
| **RC-05 Facilidad de modificación** | Fachada (interfaz estable del núcleo) | Vista Funcional (C&C) · Modelo de Componentes 1/3 | Contrato versionado que oculta la reestructuración interna de los 9 módulos |
| **RC-05 Facilidad de modificación** | Monolito modular (una frontera por capacidad de negocio) | Vista Funcional (C&C) | Cambios localizados por módulo sin redesplegar el sistema completo |
| **RC-05 Facilidad de modificación** | Database per bounded context (una BD por dominio) | Información (2/2) | La evolución de esquema de un dominio no impacta a los demás |
| **RC-05 Facilidad de modificación** | Publish/Subscribe (Event Bus) | Modelo de Componentes 3/3 · Información (2/2) | Añadir un consumidor (analítica, fraude, notificaciones) no modifica al productor |
| **RC-06 Facilidad de integración** | API Gateway + versionado v1/v2 | Vista Funcional (C&C) · Despliegue 1/3 | Alta de socio con contratos estándar, OAuth2 y cuotas; v1 y v2 en simultáneo sin tocar el núcleo |
| **RC-06 Facilidad de integración** | Adapter (capa de adaptadores de integración) | Modelo de Componentes 2/3 · Despliegue 3/3 | Sustituir un proveedor externo (KYC, pagos, ACORD, firma) no propaga cambios a los módulos del núcleo |
| **RC-06 Facilidad de integración** | Modelo de "Socio de Distribución" con credenciales y cuota | Información (modelo de datos) | Aislamiento y control de consumo por socio a nivel de datos |
| **RC-07 Disponibilidad (región)** | Warm standby (región de respaldo southamerica-west1) | Despliegue 3/3 · Información (2/2) | Failover de región en ≤ 5 min sin reconstruir infraestructura desde cero |
| **RC-07 Disponibilidad (región)** | Replicación asíncrona cross-region + réplica de lectura promotable | Despliegue 3/3 · Información (2/2) | Mantiene southamerica-west1 al día con RPO acotado (≤ 30 s) y la réplica se promueve a primaria |
| **RC-08 Trazabilidad / auditoría** | Audit Log / almacén append-only (event sourcing parcial) | Modelo de Componentes 1/3 · Información (Log de Decisión) | Registro inmutable con `version_regla`, `variables_entrada`, `timestamp`; ninguna decisión se modifica, solo se versiona |
| **RC-08 Trazabilidad / auditoría** | Referencias cruzadas en el Log de Decisión (`id_cotizacion`, `id_consentimiento`) | Información (modelo de datos) | Permite reconstruir una decisión de pricing/suscripción al 100 % con su consentimiento asociado |

> **Pendiente:** revisar la parametrización canónica del timeout de Open Finance de 700 ms. [Lecciones aprendidas, sección 3.1](Lecciones-aprendidas#31-el-experimento-corrige-parámetros-no-solo-confirma-tácticas) reporta p95 de 705 ms con ese tiempo de espera en el camino del usuario y un máximo de 123 ms, sin errores, tras las correcciones D-01 a D-03. El wiki no detalla el nuevo timeout; se conservan los 700 ms hasta que el equipo documente el valor vigente.

> **Pendiente:** validar el RTO regional (meta ≤ 5 min). [Lecciones aprendidas, sección 3.5](Lecciones-aprendidas#35-la-nube-cuesta-y-algunas-pruebas-son-irreversibles) confirma el cambio de región de respaldo a `southamerica-west1`, pero la prueba de caída regional no se ejecutó: el RTO regional sigue sin validar. La implementación multirregión en el PRY2 requiere una decisión del equipo.

## Nomenclatura

- **RC-01** Latencia · **RC-02** Escalabilidad · **RC-03** Disponibilidad (dependencia externa caída / caída de zona) · **RC-04** Seguridad (protección de datos) · **RC-05** Facilidad de modificación · **RC-06** Facilidad de integración · **RC-07** Disponibilidad (failover de región) · **RC-08** Seguridad (explicabilidad / trazabilidad).
- En los archivos `.drawio` los rótulos `ASR-07.x` corresponden a **RC-03** (zona) y **RC-07** (región); los rótulos `ASR-08.x` corresponden a **RC-04** (cifrado / consentimiento) y **RC-08** (audit trail inmutable).
- "Modelo de Componentes 1/3–3/3" y "Despliegue 1/3–3/3" son los sub-diagramas de la Semana 5; "Vista Funcional (C&C)" y "Información (2/2)" son las vistas de la Semana 4.
