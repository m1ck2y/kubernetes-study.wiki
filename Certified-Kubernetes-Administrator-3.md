# Logging & Monitoring

## Monitor
<img src="https://github.com/m1ck2y/kubernetes-study/assets/155122728/ad6d4a6c-1982-4bb0-9e8a-60d1d975f702" width="40%" height="40%"> <br>

<img src="https://github.com/m1ck2y/kubernetes-study/assets/155122728/b392e73c-76b1-48c6-bd50-b5ab24ba2c5c" width="40%" height="40%"> <br>

## Heapster vs Metrics Server
* Heapster 초기 프로젝트로 사라짐
* 쿠버네티스 클러스터당 메트릭 서버 1개
* 메트릭 서버는 인메모리 방식으로 디스크에 저장하지 않음    
<img src="https://github.com/m1ck2y/kubernetes-study/assets/155122728/3e4a4d00-8373-498e-b4c6-61c8eaf9e4b9" width="40%" height="40%"> <br>

* Kubelet - cAdvisor    
  * CAdvisor는 포드에서 성능 메트릭을 회수하고 쿠벨렛 API를 통해 메트릭을 공개해 메트릭 서버에서 메트릭이 사용 가능하게 함    
<img src="https://github.com/m1ck2y/kubernetes-study/assets/155122728/783814d6-68e9-4e7a-9353-09d55dd5ab9f" width="40%" height="40%"> <br>

## Metrics Server - Getting Started    

<img src="https://github.com/m1ck2y/kubernetes-study/assets/155122728/3c23e1cf-59d4-4100-90e7-83faa9804474" width="40%" height="40%"> <br>

### View    
<img src="https://github.com/m1ck2y/kubernetes-study/assets/155122728/ed4879d4-256e-4a21-8090-5483ffb2dfe4" width="40%" height="40%"> <br>

---
모의 테스트

```
controlplane ~ ✖ kubectl get pod
NAME       READY   STATUS    RESTARTS   AGE
elephant   1/1     Running   0          79s
lion       1/1     Running   0          79s
rabbit     1/1     Running   0          79s
```

```
git clone https://github.com/kodekloudhub/kubernetes-metrics-server.git
```

<img src="https://github.com/m1ck2y/kubernetes-study/assets/155122728/c5b0fd5a-02d8-40b9-9456-4defd3e931ff" width="60%" height="60%"> <br>

```
controlplane kubernetes-metrics-server on  master ➜  kubectl create -f .
clusterrole.rbac.authorization.k8s.io/system:aggregated-metrics-reader created
clusterrolebinding.rbac.authorization.k8s.io/metrics-server:system:auth-delegator created
rolebinding.rbac.authorization.k8s.io/metrics-server-auth-reader created
apiservice.apiregistration.k8s.io/v1beta1.metrics.k8s.io created
serviceaccount/metrics-server created
deployment.apps/metrics-server created
service/metrics-server created
clusterrole.rbac.authorization.k8s.io/system:metrics-server created
clusterrolebinding.rbac.authorization.k8s.io/system:metrics-server created
```
```
controlplane kubernetes-metrics-server on  master ➜  kubectl top node
NAME           CPU(cores)   CPU%   MEMORY(bytes)   MEMORY%   
controlplane   254m         0%     1108Mi          0%        
node01         27m          0%     283Mi           0%  
```
```
controlplane kubernetes-metrics-server on  master ➜  kubectl top pod
NAME       CPU(cores)   MEMORY(bytes)   
elephant   15m          32Mi            
lion       1m           17Mi            
rabbit     107m         252Mi   
```
---
## Application Logs
### Logs - Docker    
<img src="https://github.com/m1ck2y/kubernetes-study/assets/155122728/0d4f1213-45de-4182-9672-5a4cdb3d9c03" width="40%" height="40%"> <br>

* 백그라운드 실행 후 로그 보기    
<img src="https://github.com/m1ck2y/kubernetes-study/assets/155122728/cc3091ad-3e44-4529-9866-b6bddbe7498c" width="40%" height="40%"> <br>

### Logs - Kubernetes
* 파드로 실행 후 로그 보기    
<img src="https://github.com/m1ck2y/kubernetes-study/assets/155122728/9a69ca41-73b3-49ca-8909-33aeeac6f43f" width="60%" height="60%"> <br>

* 멀티 컨테이너인 경우, 컨테이너 명칭을 지정해야 볼수 있다    
<img src="https://github.com/m1ck2y/kubernetes-study/assets/155122728/4cdac558-b395-4a5f-bd77-8d8ce6e12dd8" width="60%" height="60%"> <br>

---
모의테스트

```
controlplane ~ ➜  kubectl get pod -A -o wide
NAMESPACE     NAME                                      READY   STATUS      RESTARTS   AGE     IP          NODE           NOMINATED NODE   READINESS GATES
kube-system   local-path-provisioner-84db5d44d9-4ndbn   1/1     Running     0          9m17s   10.42.0.2   controlplane   <none>           <none>
kube-system   coredns-6799fbcd5-f9mgm                   1/1     Running     0          9m17s   10.42.0.6   controlplane   <none>           <none>
kube-system   helm-install-traefik-crd-5qw7p            0/1     Completed   0          9m17s   10.42.0.3   controlplane   <none>           <none>
kube-system   svclb-traefik-09af65a0-csh7n              2/2     Running     0          8m57s   10.42.0.7   controlplane   <none>           <none>
kube-system   helm-install-traefik-snj4l                0/1     Completed   1          9m17s   10.42.0.4   controlplane   <none>           <none>
kube-system   traefik-f4564c4f4-d4g55                   1/1     Running     0          8m57s   10.42.0.8   controlplane   <none>           <none>
kube-system   metrics-server-67c658944b-tfgbf           1/1     Running     0          9m17s   10.42.0.5   controlplane   <none>           <none>
default       webapp-1                                  1/1     Running     0          101s    10.42.0.9   controlplane   <none>           <none>
```
```
Usage:
  kubectl logs [-f] [-p] (POD | TYPE/NAME) [-c CONTAINER] [options]

kubectl logs nginx
kubectl logs nginx --all-containers=true
```

```
controlplane ~ ➜  kubectl logs webapp-1 | grep USER5
[2024-03-18 13:12:20,012] WARNING in event-simulator: USER5 Failed to Login as the account is locked due to MANY FAILED ATTEMPTS.
[2024-03-18 13:12:25,015] WARNING in event-simulator: USER5 Failed to Login as the account is locked due to MANY FAILED ATTEMPTS.
[2024-03-18 13:12:30,021] WARNING in event-simulator: USER5 Failed to Login as the account is locked due to MANY FAILED ATTEMPTS.
```
* 컨테이너 2개     

<img src="https://github.com/m1ck2y/kubernetes-study/assets/155122728/6b4308d4-4f76-45f4-b33e-80917c44e171" width="60%" height="60%"> <br>

```
 simple-webapp:
    Container ID:   containerd://cafad4506cffb31e2957cfa59ad4618c839d6e3381278e557acaf881fc86e0c1
    Image:          kodekloud/event-simulator
    Image ID:       docker.io/kodekloud/event-simulator@sha256:1e3e9c72136bbc76c96dd98f29c04f298c3ae241c7d44e2bf70bcc209b030bf9
    Port:           <none>
    Host Port:      <none>
    State:          Running
      Started:      Mon, 18 Mar 2024 13:31:09 +0000
    Ready:          True
    Restart Count:  0
    Environment:
      OVERRIDE_USER:  USER30
    Mounts:
      /var/run/secrets/kubernetes.io/serviceaccount from kube-api-access-x7lg6 (ro)
  db:
    Container ID:  containerd://f3164eaeac5f720269cd1a876f2975253e9d7dfdc5e74d400a46dd8d906104cb
    Image:         busybox
    Image ID:      docker.io/library/busybox@sha256:650fd573e056b679a5110a70aabeb01e26b76e545ec4b9c70a9523f2dfaf18c6
    Port:          <none>
    Host Port:     <none>
    Command:
      sleep
```

<img src="https://github.com/m1ck2y/kubernetes-study/assets/155122728/03426ea3-47d4-429a-8267-9290db862f70" width="60%" height="60%"> <br>

---











