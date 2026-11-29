# EP3 — Observabilidad, Kubernetes en la nube y cumplimiento

EP3 se construye **sobre** el pipeline de EP2: no se reemplazó ningún job. Se agregaron gates de cumplimiento (SonarCloud y auditoría propia), el despliegue real en **Amazon EKS** (AWS Academy Learner Lab) y la observabilidad desplegada por el mismo pipeline.

## 1. Mapa del pipeline (EP2 + bloques nuevos)

```mermaid
flowchart LR
    A[push / PR] --> T[test<br/>JUnit + Cucumber<br/>JaCoCo 100%]
    A --> S[security<br/>Snyk deps + code]
    A --> Q[sonar<br/>quality gate]:::nuevo
    A --> AU[audit<br/>gitleaks + trivy<br/>+ politicas]:::nuevo
    A --> R[dependency-review<br/>solo PR]
    T --> B[build<br/>imagen + Snyk Container<br/>GHCR]
    S --> B
    Q --> B
    AU --> B
    B --> D[deploy<br/>kind: prueba]
    B --> C[compose-smoke]
    D --> E{{environment<br/>produccion<br/>aprobacion}}:::nuevo
    E --> K[deploy-eks<br/>Prometheus, Grafana,<br/>Loki, Pushgateway<br/>+ app en EKS]:::nuevo
    K --> P[(Pushgateway<br/>cobertura +<br/>tiempo de deploy)]:::nuevo
    classDef nuevo fill:#e8f4ff,stroke:#1f6feb;
```

Workflow aparte: [`infra-eks.yml`](../.github/workflows/infra-eks.yml) crea / elimina el cluster EKS (`k8s/eks/*.sh`). Nadie ejecuta `kubectl apply` ni crea el cluster a mano.

| Carpeta | Contenido |
|---|---|
| [`k8s/`](../k8s/) | Manifiestos de la app (EP2) + [`k8s/eks/`](../k8s/eks/) scripts de creación/eliminación del cluster |
| [`monitoring/`](../monitoring/) | Valores Helm de kube-prometheus-stack, Loki y Pushgateway, ServiceMonitor, reglas de alerta y [dashboard](../monitoring/dashboards/contratos-svc.json) |
| [`audit/`](../audit/) | [`auditoria.sh`](../audit/auditoria.sh) y reglas de secretos [`gitleaks.toml`](../audit/gitleaks.toml) |

## 2. IE1 — Monitoreo: las 4 señales

La app expone métricas propias en `/actuator/prometheus` (Micrometer) y escribe logs JSON (formato ECS) por stdout. **No se monitorea solo el contenedor**: se combinan métricas de la aplicación (HTTP, JVM) con las del cluster (cgroup / kube-state-metrics).

| Señal | Fuente | Dónde se ve | Cómo verificarlo |
|---|---|---|---|
| **Uso** (CPU, memoria) | cAdvisor (cgroup) + `jvm_memory_*` | Grafana › fila *Uso* | `kubectl top pods -n contratos`; Prometheus: `container_cpu_usage_seconds_total{namespace="contratos"}` |
| **Errores** (5xx) | `http_server_requests_seconds_count{status=~"5.."}` | Grafana › *Errores registrados*; alerta `ContratosErrores5xx` | Prometheus › Graph con esa consulta |
| **Disponibilidad** | `up{job="contratos-svc"}`, `kube_deployment_status_replicas_available`, probes | Grafana › *Disponibilidad*; alertas `ContratosCaido`, `ContratosReinicios` | Prometheus › Status › Targets: `contratos-svc` en UP |
| **Logs** | stdout JSON → Promtail → Loki | Grafana › *Logs (Loki)* o Explore › Loki `{namespace="contratos"}` | `kubectl -n contratos logs -l app=contratos-svc` |

Microservicios monitoreados: `contratos-svc` (único microservicio del repositorio). El ServiceMonitor selecciona por la etiqueta `app`, así que cada microservicio nuevo que se despliegue con su Service etiquetado queda monitoreado sin cambiar Prometheus.

Configuración versionada: [`application.yml`](../src/main/resources/application.yml), [`application-prod.yml`](../src/main/resources/application-prod.yml), [`monitoring/servicemonitor.yaml`](../monitoring/servicemonitor.yaml), [`monitoring/alertas.yaml`](../monitoring/alertas.yaml).

## 3. IE2 — Kubernetes en la nube

| Elemento | Valor |
|---|---|
| Nube | AWS Academy Learner Lab — Amazon EKS, `us-east-1` |
| Cluster | `contratos-eks`, nodegroup `nodos` (3 × t3.medium), rol `LabRole` |
| Quién lo crea | workflow *Infraestructura EKS* → [`crear-cluster.sh`](../k8s/eks/crear-cluster.sh) |
| Quién despliega | job `deploy-eks` del pipeline (solo `main`, con aprobación del environment `produccion`) |
| Trazabilidad | anotaciones `app.duoc.cl/git-sha`, `app.duoc.cl/pipeline-run`, `app.duoc.cl/desplegado-por` y `kubectl rollout history` |
| Observabilidad | namespace `monitoring` del **mismo cluster**: Prometheus, Alertmanager, Grafana, Loki + Promtail, Pushgateway (Helm, instalado por el pipeline) |

Al iniciar cada sesión del Learner Lab: *Start Lab* → actualizar los secretos `AWS_*` → *Infraestructura EKS › crear*. El script reemplaza los nodos que el lab apagó (al volver a encenderse no se reincorporan al cluster) y espera a que queden `Ready`.

Evidencia: [estado del cluster](evidencias/estado-cluster.md), [targets de Prometheus](evidencias/prometheus-targets.png), [alertas](evidencias/prometheus-alertas.png), [datasources de Grafana](evidencias/grafana-datasources.png), [pipeline de `main` con aprobación](evidencias/pipeline-main-verde.jpg).

Acceso a Grafana (la clave la genera el pipeline y queda en un Secret, no en el repo):

```bash
aws eks update-kubeconfig --name contratos-eks --region us-east-1
kubectl -n monitoring get secret grafana-admin -o jsonpath='{.data.admin-password}' | base64 -d; echo
kubectl -n monitoring port-forward svc/kube-prometheus-stack-grafana 3000:80   # http://localhost:3000
```

> **Presupuesto del Learner Lab (50 USD):** el control plane de EKS cobra por hora aunque la sesión esté cerrada. Al terminar de trabajar, ejecutar *Infraestructura EKS › eliminar*; para volver, *crear* y relanzar el pipeline de `main`.
> **Credenciales temporales:** las de AWS Academy duran lo que dura la sesión (4 h). Al iniciar cada sesión hay que actualizar los secretos `AWS_ACCESS_KEY_ID`, `AWS_SECRET_ACCESS_KEY` y `AWS_SESSION_TOKEN` (Learner Lab › AWS Details › Show).

## 4. IE3 — Dashboard con las 4 métricas

Dashboard como código: [`monitoring/dashboards/contratos-svc.json`](../monitoring/dashboards/contratos-svc.json). El pipeline lo publica como ConfigMap con la etiqueta `grafana_dashboard=1` y el sidecar de Grafana lo carga.

| Métrica exigida | Panel | Consulta (resumen) | Origen |
|---|---|---|---|
| CPU / memoria | *CPU usada (% del límite)*, *CPU por pod*, *Memoria por pod*, *Heap JVM* | `container_cpu_usage_seconds_total`, `container_memory_working_set_bytes` | cluster (cgroup) + app |
| Errores registrados | *Errores 5xx (%)*, *Tasa de errores 5xx*, *Respuestas por código* | `http_server_requests_seconds_count{status=~"5.."}` | app (Micrometer) |
| Cobertura de pruebas | *Cobertura de pruebas (JaCoCo)*, *Cobertura por despliegue* | `ci_jacoco_line_coverage_percent` | job `test` → `deploy-eks` → Pushgateway |
| Tiempo de despliegue | *Tiempo de despliegue*, *Duración del despliegue* | `ci_deploy_duration_seconds` | job `deploy-eks` → Pushgateway |

Paneles adicionales: réplicas disponibles, disponibilidad 24 h, latencia p95 y logs (Loki).

## 5. IE4 — Cómo se decide con los datos

### 5.1 Por qué cada herramienta

| Herramienta | Qué hace en el proyecto | Por qué se eligió |
|---|---|---|
| Prometheus + Micrometer | Recolecta métricas de la app y del cluster cada 15 s | Spring Boot ya trae Micrometer, así que exponer `/actuator/prometheus` es solo una dependencia. Prometheus descubre las réplicas solo con un ServiceMonitor, y así se mide la app (peticiones, 5xx, latencia, JVM) y no solo el contenedor. Es el estándar de facto en Kubernetes y es gratis. |
| Grafana | Dashboard versionado con las 4 métricas | El dashboard vive como JSON en el repo y el pipeline lo publica, así que no depende de configurarlo a mano. Junta en una vista métricas de Prometheus, del Pushgateway y logs de Loki. |
| Loki + Promtail | Centraliza los logs JSON de todas las réplicas | Con varias réplicas, `kubectl logs` pod por pod no sirve para investigar un error. Loki indexa solo etiquetas (namespace, pod), por lo que consume poco en un cluster chico, y se consulta desde el mismo Grafana. |
| Pushgateway | Recibe métricas del pipeline (cobertura, tiempo de deploy) | La cobertura y el tiempo de despliegue nacen en GitHub Actions, que es un proceso corto que Prometheus no puede consultar. El Pushgateway guarda el último valor empujado para que quede en el mismo dashboard que las métricas de la app. |
| Alertmanager / PrometheusRule | Alertas de caída, 5xx, CPU, heap y reinicios | Un dashboard solo sirve si alguien lo está mirando. Las reglas convierten los umbrales del dashboard en alertas versionadas en `monitoring/alertas.yaml`. |
| Amazon EKS | Cluster Kubernetes gestionado | Es el Kubernetes gestionado disponible en AWS Academy. AWS administra el control plane y el pipeline solo necesita credenciales para desplegar. Los mismos manifiestos de EP2 (`k8s/`) funcionan sin cambios. |
| SonarCloud | Quality gate de calidad y seguridad | Es gratis para repos públicos, se integra con los PR y su quality gate bloquea el pipeline. En la práctica frenó tres veces por problemas reales (acciones sin SHA, token expandido en `run`, `pip install` inseguro). |
| gitleaks / trivy | Auditoría de secretos y CVE críticas | Son herramientas abiertas que corren en Docker dentro del pipeline sin cuentas extra. gitleaks cubre secretos (que Snyk no revisa) y trivy da una segunda opinión independiente de Snyk sobre CVE críticas. |

### 5.2 Panel → decisión → acción (ejemplos reales del proyecto)

Datos observados en el cluster el 28-11-2026 ([captura del dashboard](evidencias/grafana-dashboard.png)).

| Panel / alerta | Umbral configurado | Lo que se observó (dato real) | Decisión | Acción tomada |
|---|---|---|---|---|
| CPU usada (% del límite) | 60% naranja · 80% rojo (alerta 10 min) | 1,0% del límite; HPA en 1%/70% con 2 réplicas (28-11-2026) | Hay capacidad de sobra; no hace falta escalar ni subir límites. | Se mantienen 2 réplicas mínimas por disponibilidad (no por carga) y el HPA hasta 5. Si la alerta `ContratosCPUAlta` se dispara 10 min, revisar si el HPA ya llegó a 5 réplicas antes de subir el límite en `k8s/deployment.yaml`. |
| Memoria por pod / Heap JVM | límite 512Mi · heap 85% | ~265 MiB de 512 MiB por pod; heap entre 36 y 56 MiB | El límite de 512 MiB tiene ~48% de margen; no hay riesgo de OOMKilled. | Sin cambios. Si `ContratosHeapAlto` persiste, primero buscar fuga (heap que no baja tras GC) antes de subir el límite. |
| Errores 5xx (%) | 1% naranja · 5% rojo | 0,00% de 5xx; respuestas 200, 201 y 404 (las 404 son la prueba con id inexistente) | La versión desplegada es sana; los 404 son esperados (no son error del servicio). | Se deja el panel separando 4xx de 5xx para no confundirlos. Si `ContratosErrores5xx` se dispara tras un deploy: `kubectl -n contratos rollout undo deployment/contratos-svc` (el historial guarda el commit y run de cada revisión). |
| Cobertura de pruebas | gate de JaCoCo en 100% | 100,0% en el commit desplegado `1eb30ea` | Lo que llega a producción está completamente probado. | Se mantiene el gate en 100%: cualquier código nuevo sin pruebas frena el pipeline antes de construir la imagen. |
| Tiempo de despliegue | 300 s naranja · 600 s rojo | 257 s (4,28 min) en el run 46195427266 | Está bajo el umbral, pero cerca; la mayor parte (2m49s) es instalar el stack de observabilidad. | Se observará la tendencia: si sube de 300 s, separar la instalación de Prometheus/Grafana/Loki a un job que corra solo cuando cambien `monitoring/*-values.yaml`. |
| Disponibilidad / réplicas | < 2 réplicas naranja | 2 réplicas disponibles; latencia p95 ~5 ms (12,5 ms al arrancar); targets 2/2 UP | El servicio está disponible y responde rápido; el pico de 12,5 ms es el arranque de la JVM. | El panel de disponibilidad 24 h mostraba 1,04% porque contaba el tiempo previo al cluster: se corrigió la consulta para no tomar una decisión sobre un dato falso. |

## 6. IE5 — Cumplimiento en 3 vías

| Política | Herramienta | Verificación (dónde está la evidencia) |
|---|---|---|
| Calidad y seguridad del código sobre el umbral | **SonarCloud quality gate** (job `sonar`, `sonar.qualitygate.wait=true`) | Ejecución en Actions + proyecto en sonarcloud.io |
| Ningún cambio llega a `main` sin PR ni checks en verde | **Branch protection** en `main` (PR obligatorio + status checks requeridos) | *Settings › Branches* (captura) |
| Sin secretos en el repositorio | **gitleaks** con reglas por defecto + regla propia (`audit/gitleaks.toml`) | Job `audit` › reporte en el resumen y artefacto `auditoria-<sha>` |
| Sin CVE críticas con parche disponible | **trivy** (`audit/auditoria.sh`, P2) + Snyk (EP2) | Job `audit` y job `security` |
| Contenedor sin root, con límites y sin `:latest` | **script propio** (`audit/auditoria.sh`, P3–P5) | Job `audit` |
| Producción solo con aprobación | **Environment `produccion`** con revisor requerido | *Settings › Environments* + historial de *Deployments* |

## 7. IE6 — Demostración del freno

1. **Gates secuenciales:** `build` necesita `test`, `security`, `sonar` y `audit`; `deploy-eks` necesita `build` y la prueba en kind. Si cualquiera falla, los siguientes quedan **skipped**.
2. **Producción protegida:** `deploy-eks` usa el environment `produccion`, que exige aprobación manual.
3. **Fallas inyectadas** (ramas que **no** se fusionan):

| Rama | Falla inyectada | Gate que frena | Ejecución (evidencia) |
|---|---|---|---|
| `demo/freno-secreto` | Clave de API falsa en `application-demo.yml` | `audit` (gitleaks, P1) | [run 46147278539](https://github.com/WhiteSouls20/contratos-svc-ep2/actions/runs/46147278539) |
| `demo/freno-cve` | `commons-text 1.9` (CVE-2022-42889 "Text4Shell", crítica) | `audit` (trivy, P2) y `security` (Snyk) | [run 46147292329](https://github.com/WhiteSouls20/contratos-svc-ep2/actions/runs/46147292329) |

En ambas ejecuciones: el gate queda en rojo, `build` / `deploy` / `deploy-eks` quedan en **skipped** y no se publica imagen en GHCR. Capturas en [`docs/evidencias/`](evidencias/).

### 7.1 Frenos reales (no inyectados) durante la puesta en marcha de EP3

| Dónde | Gate | Qué encontró | Corrección |
|---|---|---|---|
| PR #23 | `security` (Snyk) | Vulnerabilidad HIGH en `spring-boot-actuator 4.1.2` | Spring Boot 4.1.3 (commit `c5e1be1`) |
| PR #23 | `sonar` (quality gate) | Acciones de terceros sin fijar por SHA en los workflows nuevos | Fijadas por SHA (commit `20e8373`) |
| `main` tras el merge de #23 | `sonar` (quality gate) | 9 acciones heredadas de EP2 sin SHA y `GITHUB_TOKEN` expandido dentro de `run` | PR #24 |

Las imágenes de esas ejecuciones no se construyeron ni se desplegaron hasta que se corrigió cada hallazgo.

> **Límite del plan Free de SonarCloud:** solo analiza `main` y los pull requests. En los push a otras ramas (`develop`, `demo/*`) el job `sonar` deja un aviso y el quality gate se aplica en el PR hacia `main` (PR #25).

## 8. Uso de IA (declaración)

Según la guía de la biblioteca (bibliotecas.duoc.cl/ia).

| Herramienta | Uso | Validación |
|---|---|---|
| Claude (Anthropic) | Código y configuración de EP3: manifiestos, valores Helm, workflows, script de auditoría, dashboard JSON, scripts de EKS y capturas de evidencia | Cada cambio pasó por PR con los 5 checks en verde (pruebas, Snyk, SonarCloud, auditoría, dependencias); el despliegue en EKS se verificó en el cluster (pods `Running`, targets `UP`, dashboard con datos). |
| Claude (Anthropic) | Redacción de las justificaciones (5.1), decisiones y acciones (5.2) y borrador de reflexión (9), a partir de los datos reales del proyecto | Revisado por los integrantes contra el dashboard y los runs enlazados. La EP3 se trabajó como guía (no evaluada) por indicación del docente. |

## 9. Reflexión individual

- **Matías Orostica** *(borrador redactado con Claude a partir de lo ocurrido; ajustar con experiencia propia)*: Lo que más me enseñó EP3 fue que un gate solo vale si de verdad frena. Lo vimos con fallas que no planeamos: Snyk detuvo el PR por una vulnerabilidad en Spring Boot 4.1.2 y SonarCloud bloqueó `main` por acciones sin fijar que venían desde EP2. También aprendí que la nube real trae problemas que kind no muestra: las credenciales de AWS Academy vencen cada 4 horas, y los nodos que el lab apaga no vuelven a unirse al cluster. Ambas cosas obligaron a automatizar el procedimiento en vez de arreglarlo a mano. El dashboard me sirvió para notar que un dato puede estar mal (la disponibilidad de 1,04%) y que hay que revisar la consulta antes de decidir.
- **Integrante 2:** *(pendiente: escribir con su experiencia)*
