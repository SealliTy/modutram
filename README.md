# Modutram

### Evaluación Técnica Take-Home – Ingeniero Full Stack (Ecosistema ATN)
---
#### **1. Información en Tiempo Real (<1s de latencia)**
---
**Protocolo elegido**<br/>

MQTT fue elegido para la comunicación con los vehículos debido a que está diseñado para escenarios de telemetría e IoT, consume poco ancho de banda y mantiene conexiones persistentes de forma eficiente incluso bajo conexiones inestables. Para el servicio de ingesta utilizaría Node.js con NestJS con el objetivo de validar, normalizar y transformar los datos recibidos desde los vehículos antes de ser procesados por el sistema.

**Estrategia de ingestión y procesamiento**<br/>

Posteriormente utilizaría Redis Streams como buffer y event queue para desacoplar la velocidad de ingestión de la velocidad de procesamiento y persistencia. Esto permitiría manejar escenarios de backpressure sin saturar la base de datos durante picos de tráfico o ráfagas de eventos.
Después, un procesador de eventos se encargaría de:
* Detectar anomalías.
* Transformar eventos.
* Preparar información optimizada para tiempo real.
* Distribuir los datos hacia almacenamiento y consumo frontend.

**Persistencia**<br/>

Usaría Redis como cache en memoria para almacenar el estado actual de cada vehículo, incluyendo:
* Última ubicación.
* Velocidad actual.
* Estado de batería.
* Estado operativo.

Esto permitiría que el dashboard consulte información en tiempo real con baja latencia. Para persistencia histórica utilizaría TimescaleDB sobre PostgreSQL, ya que está optimizado para series de tiempo y consultas históricas como:
* Recorridos GPS.
* Métricas.
* Eventos pasados.
* Análisis de comportamiento.

**Estrategia frontend**<br/>

Posteriormente expondría la información mediante un gateway WebSocket para enviar actualizaciones en tiempo real hacia un frontend en React/Next.js.
Para evitar re-renderizados excesivos y saturación del navegador al recibir miles de eventos por segundo, implementaría batching de actualizaciones cada 100–250ms. Esto ayudaría a:
* Reducir renders innecesarios,
* Mantener la fluidez de la UI,
* Evitar bloquear el hilo principal del navegador.

Adicionalmente, limitaría el envío de eventos únicamente a vehículos visibles o suscritos por el cliente para reducir tráfico innecesario.

**¿Qué descartaría?**<br/>

Descartaría realizar inserciones directas desde el servicio de ingesta hacia la base de datos, ya que bajo cargas altas podría provocar:
* Saturación de conexiones.
* Aumento de latencia, bloqueos.
* Degradación general del sistema.

**Cuello de botella**<br/>

Un cuello de botella que anticiparía sería el exceso de re-renderizados en el frontend al recibir miles de eventos por segundo. En sistemas realtime es común que el navegador consuma demasiada CPU si cada evento actualiza el estado global inmediatamente. Otro posible problema sería el broadcasting excesivo por WebSocket enviando todos los eventos a todos los clientes sin filtros ni segmentación.

**Validación**<br/>

Validaría la arquitectura mediante pruebas de carga simulando más de 5000 eventos por segundo, monitoreando:
* Latencia end-to-end,
* Uso de CPU y memoria,
* Estabilidad del dashboard,
* Consumo de WebSockets,
* Tiempos de persistencia en base de datos.

El objetivo sería mantener una latencia menor a 1 segundo bajo carga continua.

---
#### **2. Sincronización de Datos en Entornos con Conectividad Intermitente**
---
**Estrategia offline-first**<br/>

Implementaría una arquitectura offline-first utilizando IndexedDB para almacenar localmente:
* Diagnósticos.
* Comandos pendientes,
* Eventos críticos.

Cada operación tendría:

* CommandId único.
* Timestamp.
* Estado de sincronización.
* Versión del registro.

Un Sync Manager detectaría reconexiones y sincronizaría automáticamente los eventos pendientes.

**Reintentos y backpressure**<br/>

Usaría retries con exponential backoff y jitter: 
* 1s → 2s → 4s → 8s.
* Esto evitaría saturar el backend durante reconexiones masivas.
* En backend utilizaría Redis Streams como buffer temporal para desacoplar la sincronización de la persistencia final.

**Idempotencia y conflictos**<br/>

Para evitar ejecutar un comando dos veces, el backend validaría el commandId antes de procesarlo:
* Si ya fue ejecutado → se ignora,
* Si no existe → se procesa.

Para conflictos usaría versionado y timestamps, aplicando “last write wins” únicamente en operaciones no críticas.

**Validación y pruebas**<br/>

Validaría integridad comparando:
* Eventos enviados vs sincronizados.
* Comandos pendientes.
* Porcentaje de sincronización exitosa (sync_success_rate).

Para pruebas de fallos de red usaría:
* Playwright offline mode,
* Toxiproxy para simular latencia y desconexiones.
---
#### **3. Autenticación, RBAC y Seguridad de APIs**
---
**Estrategia de autenticación**<br/>

Utilizaría JWT con access token de corta duración y refresh token rotativo para mantener sesiones seguras y escalables. El token incluiría:
* userId
* rol (Operador, Técnico, Admin)
* permisos básicos

Las contraseñas serían almacenadas usando Argon2 o bcrypt con salt automático. 

**RBAC y permisos**<br/>

Implementaría RBAC validando permisos directamente en backend mediante guards o middleware. Cada endpoint validaría:
* autenticación
* rol requerido
* acceso permitido sobre el vehículo solicitado

Ejemplo:
* Operador → monitoreo,
* Técnico → diagnósticos/comandos,
* Admin → acceso completo.

**Seguridad y prevención**<br/>

Para evitar escalada de privilegios, los permisos se validarían siempre en backend y no únicamente en frontend. Para reducir token replay usaría:
* expiración corta de access tokens
* rotación de refresh tokens
* invalidación de sesiones
* HTTPS obligatorio

**¿Por qué esta estrategia?**<br/>

Elegiría JWT porque escala mejor para APIs distribuidas al evitar sesiones centralizadas en servidor. Descartaría sesiones en memoria por complejidad al escalar horizontalmente.

**Error común**<br/>

Un error común es confiar únicamente en restricciones frontend sin validar permisos reales en backend, permitiendo acceso indebido mediante llamadas directas a la API.

---
#### **4. Pipeline CI/CD con Integración de IA**
---

**Pipeline propuesto**
```mermaid
graph TD;
    Commit_PR-->Lint_Typecheck;
    Lint_Typecheck-->Tests_Automaticos;
    Tests_Automaticos-->Analisis_Seguridad_Calidad;
    Analisis_Seguridad_Calidad-->Build_Docker;
    Build_Docker-->Deploy_Staging;
    Deploy_Staging-->Validaciones_E2E;
    Validaciones_E2E-->Deploy_Produccion;
    Deploy_Produccion-->Monitoreo;
    Monitoreo-->Rollback_Automatico;
```

**Pipeline e integración IA**<br/>

La IA se utilizaría para:

* generación de boilerplate
* tests
* debugging
* documentación inicial

Todo cambio generado por IA pasaría por validaciones automáticas y revisión humana antes de producción.
Automatizaría principalmente:
* tests unitarios/e2e,
* lint + typecheck,
* análisis de seguridad/dependencias vulnerables.

También monitorearía:
* coverage
* complejidad
* vulnerabilidades
* fallos post deploy para detectar deuda técnica generada por IA

**Rollback y manejo de errores**<br/>

Usaría blue/green o rolling deployments para permitir rollback automático ante fallos o degradación.
Si el pipeline falla por un falso positivo de IA:
* validaría manualmente el resultado
* ajustaría reglas del pipeline
* documentaría excepciones controladas

**Error común**<br/>

Un error común es aceptar código generado por IA sin validaciones adicionales, provocando deuda técnica o tests poco confiables.

---
#### **5. Estrategia de Bases de Datos para Alta Frecuencia**
---
```mermaid
graph TD;
    API_Backend-->PostgreSQL_Usuarios_Roles;
    API_Backend-->TimescaleDB_Telemetria;
    API_Backend-->OpenSearch_Logs;

    Redis_Cache-->TimescaleDB_Telemetria;
```

**Estrategia de datos**<br/>

Utilizaría:
* PostgreSQL para usuarios, roles y vehículos
* TimescaleDB para telemetría y consultas por rango de tiempo
* OpenSearch/Elasticsearch para logs y diagnósticos

Descartaría una sola DB ya que mezclar datos transaccionales, telemetría masiva y logs puede degradar rendimiento y escalabilidad.

**Particionamiento y rendimiento**
Para telemetría usaría particionamiento por tiempo y vehículo junto con índices por:
* vehicleId
* timestamp

También aplicaría batch inserts y réplicas de lectura para separar consultas analíticas de la ingestión realtime.

**Retención**<br/>

Implementaría retención automática:
* telemetría detallada → 30-90 días,
* históricos agregados → almacenamiento frío,
* logs antiguos → archivado o purga.
* Métricas y validación

La primera métrica que monitorearía sería la latencia de escritura/ingestión.
Validaría que las consultas no afecten la ingestión mediante pruebas de carga concurrentes simulando:
* inserciones masivas
* consultas históricas
* dashboards activos simultáneamente

**Error común**<br/>

Un error común es agregar demasiados índices en tablas de alta escritura, degradando significativamente la ingestión.

---
#### **6. Debugging de Incidente Crítico**
---

**Hipótesis principales**<br/>

Saturación de workers de telemetría acumulando mensajes.
Reconexiones WebSocket por timeout o CPU alta.
Broadcasting excesivo o procesamiento pesado en backend.
Verificación

Primero usaría:
* Grafana/Prometheus,
* APM (Datadog/New Relic),
* logs centralizados.

Validaría:
* CPU
* backlog de colas
* reconexiones WebSocket
* latencia end-to-end

Correcciones inmediatas
* Escalar workers
* Implementar batching/throttling
* Reducir broadcasting innecesario
* Ajustar heartbeat/timeouts WebSocket

Prevención
* Alertas de CPU y backlog
* Backpressure controlado
* Monitoreo continuo de conexiones WebSocket
* Reproducción local

Simularía:
* miles de eventos/seg,
* conexiones WebSocket concurrentes,
* degradación de CPU/red usando k6 o Docker.

Métrica de resolución
Confirmaría:
* latencia <1s,
* backlog normalizado,
* CPU estable,
* disminución de reconexiones WebSocket.

**Error común**<br/>
Un error común es asumir que el problema son los WebSockets cuando el cuello de botella real suele estar en procesamiento o colas saturadas.

---
#### **7. Uso Real de IA en Desarrollo (Reflexión Técnica)**
---

**Stack y flujo de trabajo**<br/>

Actualmente utilizo ChatGPT, Gemini, Stitch, V0 y Claude code para:
* prototipado en diseño
* boilerplate
* debugging
* refactors
* generación inicial de tests/documentación

Normalmente trabajo con prompts específicos incluyendo:
* contexto
* restricciones técnicas
* casos edge.

**Caso real**<br/>
En una PWA con Next.js utilicé IA para generar estructura inicial, CRUDs y lógica offline-first, reduciendo el tiempo inicial de desarrollo de varios días a pocas horas.

Validé manualmente:
* lógica de negocio
* permisos
* seguridad backend
* performance
* edge cases antes de producción.

**Error y corrección**<br/>
Inicialmente la IA generó validaciones de permisos únicamente en frontend, lo que representaba un riesgo de seguridad.
La solución fue mover autorizaciones críticas al backend mediante guards/middleware y agregar tests de autorización.

**Métrica**<br/>
La principal métrica que monitoreo es reducción de tiempo de desarrollo sin aumentar bugs, vulnerabilidades o retrabajo post deploy.

---
#### **8. Adaptabilidad Startup + Entrega Iterativa**
---

**Estrategia de entrega**<br/>
Trabajaría en una rama feature aislada usando feature flags para habilitar el nuevo endpoint y dashboard sin afectar el desarrollo actual.
Dividiría la entrega en:
* endpoint
* persistencia básica
* dashboard funcional mínimo

**MVP y validaciones**<br/>
Para cumplir el plazo priorizaría:
* ingestión correcta
* estabilidad
* visualización básica.

Recortaría analytics avanzados, optimizaciones y funcionalidades secundarias.
Automatizaría:
* tests básicos del endpoint
* validación de payloads
* pruebas E2E mínimas

**Comunicación y rollback**<br/>
Mantendría comunicación constante con HW/operaciones para validar formato de telemetría y pruebas reales en pista.
Usaría feature flags o blue/green deployments para rollback rápido sin afectar el sistema actual.

**Manejo de cambios**<br/>
Si el feedback de campo invalida la solución el día 4, priorizaría corregir únicamente el flujo crítico del MVP aunque implique reducir funcionalidades no esenciales.

**Error común**<br/>
Un error común es intentar agregar demasiadas funcionalidades en poco tiempo, comprometiendo estabilidad y validación real en campo.

---
#### **9. Estrategia de Comunicación: REST + WebSockets en Tiempo Real**
---

| REST                 | WebSocket           |
| -------------------- | ------------------- |
| CRUD y configuración | Telemetría realtime |
| Reportes históricos  | Estado y alertas    |
| Auth/RBAC            | Comandos en vivo    |

REST manejaría operaciones históricas y CRUD, mientras WebSocket se usaría únicamente para comunicación realtime de baja latencia.

**Reconexión y sincronización**<br/>
Implementaría reconexión automática con exponential backoff y heartbeat.
Al reconectar:
* el cliente solicitaría un snapshot actual vía REST,
* después retomaría eventos realtime por WebSocket.

Manejo de mensajes perdidos
Cada evento tendría:
* eventId,
* timestamp,
* secuencia incremental.

Si el cliente detecta eventos faltantes, solicitaría re-sincronización parcial vía REST.

**Fallback y saturación**<br/>
Si WebSocket falla o es bloqueado por proxies/firewalls, usaría long polling temporal vía REST.
Para evitar saturación:
* históricos solo viajarían por REST,
* WebSocket enviaría únicamente cambios incrementales,
* aplicando batching y filtros por suscripción.

**Problema real**<br/>
Un problema común es el broadcasting excesivo enviando todos los eventos a todos los clientes, aumentando CPU y latencia.
La mitigación sería segmentar canales y enviar únicamente eventos relevantes por cliente.

---
#### **10. Código Limpio, Code Review y Documentación**
---

**Checklist de revisión**
Validaría:
* claridad de lógica
* separación de responsabilidades
* seguridad
* manejo de errores
* tests mínimos

También usaría IA mediante GitHub MCP/Copilot para detectar:
* code smells
* duplicación
* vulnerabilidades
* problemas de mantenibilidad

Rechazaría:
* lógica crítica sin tests
* validaciones solo frontend
* secretos hardcodeados
* código altamente acoplado

**Refactorización**<br/>
Separaría la lógica en servicios y módulos independientes, además de dividir funciones grandes y renombrar variables ambiguas.

**Tests y pipeline**<br/>
Agregaría:
* tests unitarios
* validaciones de permisos
* E2E básicos

**Automatizaría en CI/CD:**
* lint
* typecheck
* tests
* coverage
* análisis de seguridad
* revisión asistida por IA
* Documentación

Documentaría:
* flujo general
* contratos API
* decisiones técnicas
* ejemplos básicos

**Balance entrega/mantenibilidad**<br/>
Priorizaría un MVP funcional sin comprometer seguridad ni mantenibilidad, recortando funcionalidades secundarias antes que aceptar deuda técnica crítica.
