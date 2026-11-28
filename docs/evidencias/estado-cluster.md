# Estado del cluster (2026-11-28T23:37Z)
```
NAME                            STATUS   ROLES    AGE   VERSION               INTERNAL-IP     EXTERNAL-IP     OS-IMAGE                        KERNEL-VERSION                            CONTAINER-RUNTIME
ip-172-31-3-135.ec2.internal    Ready    <none>   79m   v1.37.1-eks-9adbfea   172.31.3.135    32.200.246.76   Amazon Linux 2023.12.20261118   6.18.62-127.179.amzn2023.x86_64 (amd64)   containerd://2.3.7+unknown
ip-172-31-67-210.ec2.internal   Ready    <none>   77m   v1.37.1-eks-9adbfea   172.31.67.210   100.48.48.247   Amazon Linux 2023.12.20261118   6.18.62-127.179.amzn2023.x86_64 (amd64)   containerd://2.3.7+unknown
ip-172-31-86-33.ec2.internal    Ready    <none>   81m   v1.37.1-eks-9adbfea   172.31.86.33    3.82.156.163    Amazon Linux 2023.12.20261118   6.18.62-127.179.amzn2023.x86_64 (amd64)   containerd://2.3.7+unknown

NAME                            READY   UP-TO-DATE   AVAILABLE   AGE   CONTAINERS      IMAGES                                           SELECTOR
deployment.apps/contratos-svc   2/2     2            2           10m   contratos-svc   ghcr.io/whitesouls20/contratos-svc:sha-1eb30ea   app=contratos-svc

NAME                                 READY   STATUS    RESTARTS   AGE   IP              NODE                            NOMINATED NODE   READINESS GATES
pod/contratos-svc-5bfcc874b9-2xpmn   1/1     Running   0          10m   172.31.64.143   ip-172-31-67-210.ec2.internal   <none>           <none>
pod/contratos-svc-5bfcc874b9-tl599   1/1     Running   0          10m   172.31.83.215   ip-172-31-86-33.ec2.internal    <none>           <none>

NAME                    TYPE        CLUSTER-IP      EXTERNAL-IP   PORT(S)   AGE   SELECTOR
service/contratos-svc   ClusterIP   10.100.179.40   <none>        80/TCP    10m   app=contratos-svc

NAME                                                REFERENCE                  TARGETS       MINPODS   MAXPODS   REPLICAS   AGE
horizontalpodautoscaler.autoscaling/contratos-svc   Deployment/contratos-svc   cpu: 1%/70%   2         5         2          10m

deployment.apps/contratos-svc 
REVISION  CHANGE-CAUSE
1         <none>
2         commit 1eb30eae49b5b66db1a3816b62330a76afe83512 run 46195427266


{"app.duoc.cl/desplegado-por":"github-actions (WhiteSouls20)","app.duoc.cl/git-sha":"1eb30eae49b5b66db1a3816b62330a76afe83512","app.duoc.cl/pipeline-run":"https://github.com/WhiteSouls20/contratos-svc-ep2/actions/runs/46195427266","deployment.kubernetes.io/revision":"2","kubectl.kubernetes.io/last-applied-configuration":"{\"apiVersion\":\"apps/v1\",\"kind\":\"Deployment\",\"metadata\":{\"annotations\":{},\"labels\":{\"app\":\"contratos-svc\"},\"name\":\"contratos-svc\",\"namespace\":\"contratos\"},\"spec\":{\"replicas\":2,\"revisionHistoryLimit\":5,\"selector\":{\"matchLabels\":{\"app\":\"contratos-svc\"}},\"strategy\":{\"rollingUpdate\":{\"maxSurge\":1,\"maxUnavailable\":0},\"type\":\"RollingUpdate\"},\"template\":{\"metadata\":{\"labels\":{\"app\":\"contratos-svc\"}},\"spec\":{\"automountServiceAccountToken\":false,\"containers\":[{\"envFrom\":[{\"configMapRef\":{\"name\":\"contratos-svc-config\"}}],\"image\":\"contratos-svc:local\",\"imagePullPolicy\":\"IfNotPresent\",\"livenessProbe\":{\"httpGet\":{\"path\":\"/actuator/health/liveness\",\"port\":\"http\"},\"periodSeconds\":10},\"name\":\"contratos-svc\",\"ports\":[{\"containerPort\":8080,\"name\":\"http\"}],\"readinessProbe\":{\"httpGet\":{\"path\":\"/actuator/health/readiness\",\"port\":\"http\"},\"periodSeconds\":5},\"resources\":{\"limits\":{\"cpu\":\"1\",\"memory\":\"512Mi\"},\"requests\":{\"cpu\":\"250m\",\"memory\":\"256Mi\"}},\"securityContext\":{\"allowPrivilegeEscalation\":false,\"capabilities\":{\"drop\":[\"ALL\"]},\"readOnlyRootFilesystem\":true},\"startupProbe\":{\"failureThreshold\":24,\"httpGet\":{\"path\":\"/actuator/health/liveness\",\"port\":\"http\"},\"periodSeconds\":5},\"volumeMounts\":[{\"mountPath\":\"/tmp\",\"name\":\"tmp\"}]}],\"securityContext\":{\"runAsGroup\":10001,\"runAsNonRoot\":true,\"runAsUser\":10001,\"seccompProfile\":{\"type\":\"RuntimeDefault\"}},\"volumes\":[{\"emptyDir\":{},\"name\":\"tmp\"}]}}}}\n","kubernetes.io/change-cause":"commit 1eb30eae49b5b66db1a3816b62330a76afe83512 run 46195427266"}

NAME                                                        READY   STATUS    RESTARTS   AGE
alertmanager-kube-prometheus-stack-alertmanager-0           2/2     Running   0          12m
kube-prometheus-stack-grafana-644d5d8c6-6mhf5               3/3     Running   0          12m
kube-prometheus-stack-kube-state-metrics-6744764d97-2gz7n   1/1     Running   0          12m
kube-prometheus-stack-operator-6bd8895578-bkfk2             1/1     Running   0          12m
kube-prometheus-stack-prometheus-node-exporter-9lbkr        1/1     Running   0          12m
kube-prometheus-stack-prometheus-node-exporter-qvx9c        1/1     Running   0          12m
kube-prometheus-stack-prometheus-node-exporter-v9wqm        1/1     Running   0          12m
loki-0                                                      1/1     Running   0          11m
loki-promtail-c2pjg                                         1/1     Running   0          11m
loki-promtail-c8lb7                                         1/1     Running   0          11m
loki-promtail-twscn                                         1/1     Running   0          11m
prometheus-kube-prometheus-stack-prometheus-0               2/2     Running   0          12m
pushgateway-prometheus-pushgateway-c8487c9cc-5fxz4          1/1     Running   0          10m

NAMESPACE    NAME                                                                                  AGE
contratos    servicemonitor.monitoring.coreos.com/contratos-svc                                    10m
monitoring   servicemonitor.monitoring.coreos.com/kube-prometheus-stack-alertmanager               12m
monitoring   servicemonitor.monitoring.coreos.com/kube-prometheus-stack-apiserver                  12m
monitoring   servicemonitor.monitoring.coreos.com/kube-prometheus-stack-coredns                    12m
monitoring   servicemonitor.monitoring.coreos.com/kube-prometheus-stack-grafana                    12m
monitoring   servicemonitor.monitoring.coreos.com/kube-prometheus-stack-kube-controller-manager    12m
monitoring   servicemonitor.monitoring.coreos.com/kube-prometheus-stack-kube-etcd                  12m
monitoring   servicemonitor.monitoring.coreos.com/kube-prometheus-stack-kube-proxy                 12m
monitoring   servicemonitor.monitoring.coreos.com/kube-prometheus-stack-kube-scheduler             12m
monitoring   servicemonitor.monitoring.coreos.com/kube-prometheus-stack-kube-state-metrics         12m
monitoring   servicemonitor.monitoring.coreos.com/kube-prometheus-stack-kubelet                    12m
monitoring   servicemonitor.monitoring.coreos.com/kube-prometheus-stack-operator                   12m
monitoring   servicemonitor.monitoring.coreos.com/kube-prometheus-stack-prometheus                 12m
monitoring   servicemonitor.monitoring.coreos.com/kube-prometheus-stack-prometheus-node-exporter   12m
monitoring   servicemonitor.monitoring.coreos.com/pushgateway-prometheus-pushgateway               10m

NAMESPACE    NAME                                                                                                   AGE
contratos    prometheusrule.monitoring.coreos.com/contratos-svc                                                     10m
monitoring   prometheusrule.monitoring.coreos.com/kube-prometheus-stack-alertmanager.rules                          12m
monitoring   prometheusrule.monitoring.coreos.com/kube-prometheus-stack-config-reloaders                            12m
monitoring   prometheusrule.monitoring.coreos.com/kube-prometheus-stack-etcd                                        12m
monitoring   prometheusrule.monitoring.coreos.com/kube-prometheus-stack-general.rules                               12m
monitoring   prometheusrule.monitoring.coreos.com/kube-prometheus-stack-k8s.rules.container-cpu-usage-seconds-tot   12m
monitoring   prometheusrule.monitoring.coreos.com/kube-prometheus-stack-k8s.rules.container-memory-cache            12m
monitoring   prometheusrule.monitoring.coreos.com/kube-prometheus-stack-k8s.rules.container-memory-rss              12m
monitoring   prometheusrule.monitoring.coreos.com/kube-prometheus-stack-k8s.rules.container-memory-swap             12m
monitoring   prometheusrule.monitoring.coreos.com/kube-prometheus-stack-k8s.rules.container-memory-working-set-by   12m
monitoring   prometheusrule.monitoring.coreos.com/kube-prometheus-stack-k8s.rules.container-resource                12m
monitoring   prometheusrule.monitoring.coreos.com/kube-prometheus-stack-k8s.rules.pod-owner                         12m
monitoring   prometheusrule.monitoring.coreos.com/kube-prometheus-stack-kube-apiserver-availability.rules           12m
monitoring   prometheusrule.monitoring.coreos.com/kube-prometheus-stack-kube-apiserver-burnrate.rules               12m
monitoring   prometheusrule.monitoring.coreos.com/kube-prometheus-stack-kube-apiserver-histogram.rules              12m
monitoring   prometheusrule.monitoring.coreos.com/kube-prometheus-stack-kube-apiserver-slos                         12m
monitoring   prometheusrule.monitoring.coreos.com/kube-prometheus-stack-kube-prometheus-general.rules               12m
monitoring   prometheusrule.monitoring.coreos.com/kube-prometheus-stack-kube-prometheus-node-recording.rules        12m
monitoring   prometheusrule.monitoring.coreos.com/kube-prometheus-stack-kube-scheduler.rules                        12m
monitoring   prometheusrule.monitoring.coreos.com/kube-prometheus-stack-kube-state-metrics                          12m
monitoring   prometheusrule.monitoring.coreos.com/kube-prometheus-stack-kubelet.rules                               12m
monitoring   prometheusrule.monitoring.coreos.com/kube-prometheus-stack-kubernetes-apps                             12m
monitoring   prometheusrule.monitoring.coreos.com/kube-prometheus-stack-kubernetes-resources                        12m
monitoring   prometheusrule.monitoring.coreos.com/kube-prometheus-stack-kubernetes-storage                          12m
monitoring   prometheusrule.monitoring.coreos.com/kube-prometheus-stack-kubernetes-system                           12m
monitoring   prometheusrule.monitoring.coreos.com/kube-prometheus-stack-kubernetes-system-apiserver                 12m
monitoring   prometheusrule.monitoring.coreos.com/kube-prometheus-stack-kubernetes-system-controller-manager        12m
monitoring   prometheusrule.monitoring.coreos.com/kube-prometheus-stack-kubernetes-system-kube-proxy                12m
monitoring   prometheusrule.monitoring.coreos.com/kube-prometheus-stack-kubernetes-system-kubelet                   12m
monitoring   prometheusrule.monitoring.coreos.com/kube-prometheus-stack-kubernetes-system-scheduler                 12m
monitoring   prometheusrule.monitoring.coreos.com/kube-prometheus-stack-node-exporter                               12m
monitoring   prometheusrule.monitoring.coreos.com/kube-prometheus-stack-node-exporter.rules                         12m
monitoring   prometheusrule.monitoring.coreos.com/kube-prometheus-stack-node-network                                12m
monitoring   prometheusrule.monitoring.coreos.com/kube-prometheus-stack-node.rules                                  12m
monitoring   prometheusrule.monitoring.coreos.com/kube-prometheus-stack-prometheus                                  12m
monitoring   prometheusrule.monitoring.coreos.com/kube-prometheus-stack-prometheus-operator                         12m
```
