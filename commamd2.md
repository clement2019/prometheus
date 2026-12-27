Minikube: Prometheus alert manager and kubernetes monitoring using prometheus and grafana

Prerequisite make sure minkube is working by running the command 
Minikube status

# And confirm helm chart is working by running the command

helm version 

version.BuildInfo{Version:"v3.14.4", GitCommit:"81c902a123462fd4052bc5e9aa9c513c4c8fc142", GitTreeState:"clean", GoVersion:"go1.21.9"}

#install help repo


helm repo add prometheus-community https://prometheus-community.github.io/helm-charts

#check if install

helm repo ls

prometheus-community    https://prometheus-community.github.io/helm-charts
grafana                 https://grafana.github.io/helm-charts       


# check helm repo update

helm repo update

#check for prometheus -community 

helm search repo prometheus-community



# Please note all the dependencies will be installed once we installed prometheus

#now we needed to install prometheus but before doing that we need to first create a file inside the prometheus folder


mkdir prometheus && cd prometheus

Vi prometheus.yaml

serverFiles:
  alerting_rules.yml:
      groups:
      - name: NodeDown
        rules:
        # Alert for any instance that is unreachable for >5 minutes.
        - alert: InstanceDown
          expr: up{job="kubernetes-nodes"} == 0
          for: 2m
          labels:
            severity: page
          annotations:
            host: "{{ $labels.kubernetes_io_hostname }}"
            summary: "Instance down"
            description: "Node {{ $labels.kubernetes_io_hostname  }}has been down for more than 5 minutes."
      - name: low_memory_alert
        rules:
        - alert: LowMemory
          expr: (node_memory_MemAvailable_bytes /  node_memory_MemTotal_bytes) * 100 < 85
          for: 2m
          labels:
            severity: warning
          annotations:
            host: "{{ $labels.kubernetes_node  }}"
            summary: "{{ $labels.kubernetes_node }} Host is low on memory.  Only {{ $value }}% left"
            description: "{{ $labels.kubernetes_node }}  node is low on memory.  Only {{ $value }}% left"
        - alert: KubePersistentVolumeErrors
          expr: kube_persistentvolume_status_phase{job="kubernetes-service-endpoints",phase=~"Failed|Pending"} > 0
          for: 2m
          labels:
            severity: critical
          annotations:
            description: The persistent volume {{ $labels.persistentvolume }} has status {{ $labels.phase }}.
            summary: PersistentVolume is having issues with provisioning.
        - alert: KubePodCrashLooping
          expr: rate(kube_pod_container_status_restarts_total{job="kubernetes-service-endpoints",namespace=~".*"}[5m]) * 60 * 5 > 0
          for: 2m
          labels:
            severity: warning
          annotations:
            description: Pod {{ $labels.namespace }}/{{ $labels.pod }} ({{ $labels.container }}) is restarting {{ printf "%.2f" $value }} times / 5 minutes.
            summary: Pod is crash looping.
        - alert: KubePodNotReady
          expr: sum by(namespace, pod) (max by(namespace, pod) (kube_pod_status_phase{job="kubernetes-service-endpoints",namespace=~".*",phase=~"Pending|Unknown"}) * on(namespace, pod)    group_left(owner_kind) topk by(namespace, pod) (1, max by(namespace, pod, owner_kind) (kube_pod_owner{owner_kind!="Job"}))) > 0
          for: 2m
          labels:
            severity: warning
          annotations:
            description: Pod {{ $labels.namespace }}/{{ $labels.pod }} has been in a non-ready state for longer than 5 minutes.
            summary: Pod has been in a non-ready state for more than 2 minutes.




# the above prometheus.yaml  containing the alert rule is now installed using helm prometheus-community  inside the prometheus folder as shown below


b. Install Prometheus

$/prometheus  

helm install prometheus prometheus-community/prometheus -f prometheus.yaml


The command above would do the following:








Install Prometheus-Server, Alert Manager, Kube-State-Metrics, Node-Exporter and PushGateway
Add configurations to the Prometheus Server to set custom alerting rules. You may add as many rules as required into the file.
#now after installing the prometheus.yaml file






C. lets get the pods
kubectl get pods


kubectl get svc


Look for a service named


Prometheus-server




Port forward prometheus 


kubectl port-forward svc/prometheus-server 9090:80






Forwarding from 127.0.0.1:9090 -> 9090
Forwarding from [::1]:9090 -> 9090
Keep this terminal running.
Step 4: Open Prometheus GUI
Open your browser and visit:
Prometheus Web UI
Local access
http://localhost:9090
Open Prometheus
You should now see the Prometheus interface, where you can execute PromQL queries and monitor your Kubernetes cluster.
Step 5: Test Prometheus
In the Prometheus GUI:
Click Graph.
Enter this query:
up
3. Click Execute.
You should see the status of monitored targets.
Important: If you installed Prometheus in a namespace
If you installed it in a namespace called monitoring, use:
kubectl port-forward -n monitoring svc/prometheus-server 9090:80
My recommendation: Start with Step 1 and Step 2 to confirm your installation.
If you encounter any errors, send me the output of:
kubectl get pods -A
kubectl get svc -A










