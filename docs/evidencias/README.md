# Evidencias EP3

Capturas tomadas el 28-11-2026 sobre el cluster `contratos-eks` (AWS Academy, us-east-1) después del despliegue del run [46195427266](https://github.com/WhiteSouls20/contratos-svc-ep2/actions/runs/46195427266).

| IE | Evidencia | Archivo |
|---|---|---|
| IE1 | Prometheus recolecta la app (2/2 UP) y el Pushgateway | [prometheus-targets.png](prometheus-targets.png) |
| IE1 | Reglas de alerta cargadas | [prometheus-alertas.png](prometheus-alertas.png) |
| IE1 | Datasources Prometheus y Loki en Grafana | [grafana-datasources.png](grafana-datasources.png) |
| IE2 | Nodos, pods, HPA, historial y anotaciones de trazabilidad | [estado-cluster.md](estado-cluster.md) |
| IE2 / IE6 | Pipeline de `main` en verde con despliegue en EKS aprobado | [pipeline-main-verde.jpg](pipeline-main-verde.jpg) |
| IE3 / IE4 | Dashboard con las 4 métricas y logs | [grafana-dashboard.png](grafana-dashboard.png) |
| IE5 | Branch protection de `main` con 5 checks requeridos | [proteccion-main.jpg](proteccion-main.jpg) |
| IE5 | Environment `produccion` con revisor obligatorio | [environment-produccion.jpg](environment-produccion.jpg) |
| IE5 | Quality gate de SonarCloud en `main` | [sonarcloud-quality-gate.jpg](sonarcloud-quality-gate.jpg) |
| IE6 | Freno por secreto (gitleaks) | [freno-secreto.jpg](freno-secreto.jpg) |
| IE6 | Freno por CVE crítica (trivy + Snyk) | [freno-cve.jpg](freno-cve.jpg) |

Las capturas del cluster las genera el workflow [`evidencias.yml`](../../.github/workflows/evidencias.yml) con un navegador headless.

> Nota: el panel *Disponibilidad 24 h* de esta captura marca 1,04% porque la consulta contaba como caída el tiempo anterior a la creación del cluster. La consulta se corrigió después en `monitoring/dashboards/contratos-svc.json`.
