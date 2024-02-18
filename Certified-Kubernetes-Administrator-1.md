# 시작하기 전에
### Topic
Auto scaling a cluster    
Horizontal POD autoscalers    
Stateful Sets    
Kubernetes Federation    
Admission Controllers    

### 참고
https://github.com/mmumshad/kubernetes-the-hard-way    
https://github.com/kodekloudhub/certified-kubernetes-administrator-course    
 
# Kubernetes Architecture        
<!-- [image](https://github.com/m1ck2y/kubernetes-study/assets/155122728/656464ce-48a6-4a91-8a3f-dce878df3d2f) --> <br>
<img src="https://github.com/m1ck2y/kubernetes-study/assets/155122728/656464ce-48a6-4a91-8a3f-dce878df3d2f" width="50%" height="50%"> <br>

    
* 마스터 노드 - 워커노드 비교 설명    
* 마스터 노드 : 컨테이너 화물선 비유    
  * 정보 저장 : etcd    
  * 크레인 비유 : kube-scheduler    
  * 카고팀/사무실 : controller-manager / Node-controller / Replication-controller => controller-manager    
  * 각각의 컴포넌트간의 통신 : kube-apiserver    
  * 네트워킹 솔루션 : DNS 서비스     
  * 컨테이너 런타임 엔진 : Docker    
  * 각 배의 캡틴 : kubelet    
  * 각 워커 노드에 필요한 규칙을 시행: kube-proxy    

* Kube Proxy    
  * POD Network    
  * 서비스 : 쿠버네티스 메모리    
  * kube-proxy :  각 노드의 실행되는 프로세스    
    * 새서비스를 찾음, 전달     
    * iptable 규칙 룰 생성    
   
  ![image](https://github.com/m1ck2y/kubernetes-study/assets/155122728/e54d71e6-198c-40c3-a56f-01e05c73d6c6)   



* Pod    
  * kubectl run nginx --image nginx    
  * kubectl get pods    
     
* YAML    
  * apiVersion: v1    
  * kind: Pod    
  * metadata:    
      name: myapp-pod    
      labels:    
        app: myapp    
        type: front-end    # 향후 포드 필터링 가능    
  * spec:         
      containers:    
        - name: nginx-container    
            image: nginx  

  kubectl create -f pod-definition.yaml      


![image](https://github.com/m1ck2y/kubernetes-study/assets/155122728/751a68e3-a18d-4bfa-96b6-77d8068541dc)
<img src="https://github.com/m1ck2y/kubernetes-study/assets/155122728/751a68e3-a18d-4bfa-96b6-77d8068541dc)" width="60%" height="60%"><br>
---
### 모의테스트
1. controlplane ~ ➜ kubectl run nginx --image nginx    
2. 파드 상세 이미지 확인  

controlplane ~ ➜  kubectl describe pod newpods-bnncs
    
    Name:             newpods-bnncs
    Namespace:        default
    Priority:         0 
    Service Account:  default  
    Node:             controlplane/192.2.87.9 
    Start Time:       Sat, 03 Feb 2024 00:35:11 +0000
    Labels:           tier=busybox 
    Annotations:      <none>  
    Status:           Running  
    IP:               10.42.0.12 
    IPs: 
     IP:           10.42.0.12 
    Controlled By:  ReplicaSet/newpods
    Containers: 
      busybox: 
        Container ID:  containerd://5481e267b839ae95c5493a200a9c368adb41f39d2ffc05a76d973100e01bd769 
        Image:         busybox 
        Image ID:      docker.io/library/busybox@sha256:6d9ac9237a84afe1516540f40a0fafdc86859b2141954b4d643af7066d598b74 

3.노드 확인 방법 <br>

controlplane ~ ➜  kubectl describe pod newpods

    Name:             newpods-5x2mx
    Namespace:        default
    Priority:         0
    Service Account:  default
    Node:             controlplane/192.2.87.9

controlplane ~ ➜  kubectl get all -o wide

    NAME                READY   STATUS    RESTARTS   AGE     IP           NODE           NOMINATED NODE   READINESS GATES
    pod/nginx           1/1     Running   0          6m17s   10.42.0.9    controlplane   <none>           <none>
    pod/newpods-bnncs   1/1     Running   0          5m42s   10.42.0.12   controlplane   <none>           <none>
    pod/newpods-5x2mx   1/1     Running   0          5m42s   10.42.0.11   controlplane   <none>           <none>
    pod/newpods-95qrh   1/1     Running   0          5m42s   10.42.0.10   controlplane   <none>           <none>

    NAME                 TYPE        CLUSTER-IP   EXTERNAL-IP   PORT(S)   AGE   SELECTOR 
    service/kubernetes   ClusterIP   10.43.0.1    <none>        443/TCP   29m   <none> 

    NAME                      DESIRED   CURRENT   READY   AGE     CONTAINERS   IMAGES    SELECTOR 
    replicaset.apps/newpods   3         3         3       5m42s   busybox      busybox   tier=busybox 

<br>

4. 파드 상태    

  controlplane ~ ➜  kubectl get pods
    
    NAME            READY   STATUS             RESTARTS   AGE
    nginx           1/1     Running            0          7m16s
    newpods-bnncs   1/1     Running            0          6m41s
    newpods-5x2mx   1/1     Running            0          6m41s
    newpods-95qrh   1/1     Running            0          6m41s
    webapp          **1/2 **    ImagePullBackOff   0          28s


5. 
controlplane ~ ✖ kubectl describe pod webapp

    Name:             webapp 
    Namespace:        default 
    Priority:         0 
    Service Account:  default 
    Node:             controlplane/192.2.87.9 
    Start Time:       Sat, 03 Feb 2024 00:41:24 +0000 
    Labels:           <none> 
    Annotations:      <none> 
    Status:           Pending 
    IP:               10.42.0.13 
    IPs: 
     IP:  10.42.0.13 
    Containers: 
    nginx: 
     Container ID:   containerd://bef1078321a05794f5c74a426a343a95811ca5b615b4428cc7b3dbfda4171269 
      **Image:          nginx** 
       Image ID:       docker.io/library/nginx@sha256:6eb953446a36ad7aaa1624ff7b0fba5c8f8742e13fbef572cda3cac202fcf4aa 
       Port:           <none> 
       Host Port:      <none> 
       State:          Running 
         Started:      Sat, 03 Feb 2024 00:41:25 +0000 
      Ready:          True 
      Restart Count:  0 
      Environment:    <none> 
      Mounts: <br>
       /var/run/secrets/kubernetes.io/serviceaccount from kube-api-access-p2b5w (ro) 

     agentx: <br>
        Container ID:    <br>
        **Image:          agentx** 
        Image ID:       <br> 
        Port:           <none> 
        Host Port:      <none> 
        State:          Waiting 
          Reason:       ErrImagePull 
        Ready:          False 
        Restart Count:  0 
        Environment:    <none> 
        Mounts: 
          /var/run/secrets/kubernetes.io/serviceaccount from kube-api-access-p2b5w (ro) 
   
6. 에러 상태

* webapp          **1/2 **    ImagePullBackOff   0          28s


*  Warning  Failed     64s (x3 over 103s)  kubelet            Failed to pull image "agentx": rpc error: code = Unknown desc = failed to pull and unpack image "docker.io/library/agentx:latest": failed to resolve reference "docker.io/library/agentx:latest": pull access denied, repository does not exist or may require authorization: server message: insufficient_scope: authorization failed
 <br>

7. controlplane ~ ➜  kubectl delete pod webapp <br>
pod "webapp" deleted <br>
containers: 하위 입력 방식은 배열  <br>
![image](https://github.com/m1ck2y/kubernetes-study/assets/155122728/70b9226b-3e69-4c90-bfc9-d848969ba08c)
 <br>

8. 주어진 이름으로 기입하기!!!  <br>
![image](https://github.com/m1ck2y/kubernetes-study/assets/155122728/798df00b-d31b-432e-adbf-974d06a83738)

---

 
* ReplicaSets
  
<!--[image](https://github.com/m1ck2y/kubernetes-study/assets/155122728/d65cbfdc-0f11-4d19-8e99-b7fb3849ed77)-->
<img src="https://github.com/m1ck2y/kubernetes-study/assets/155122728/d65cbfdc-0f11-4d19-8e99-b7fb3849ed77" width="40%" height="40%"> <br>


  * Replication Controller  vs  Replica Set 차이

[Replication Controller]
       
    apiVersion: v1
    kind: ReplicationController
    metadata:
       name: myapp-rc
       labels:
           app: myapp
           type: front-end
    spec:
       templete:
          <POD 내용> 
       replicas: 3
         
<!--[image](https://github.com/m1ck2y/kubernetes-study/assets/155122728/8eeba3e9-7eec-4afc-b839-5a6c83ded3d6) -->
<img src="https://github.com/m1ck2y/kubernetes-study/assets/155122728/8eeba3e9-7eec-4afc-b839-5a6c83ded3d6" width="25%" height="25%">
<!--![image](https://github.com/m1ck2y/kubernetes-study/assets/155122728/b6591c6a-95b3-4ca7-a74b-b1caaabc6e14)-->
<img src="https://github.com/m1ck2y/kubernetes-study/assets/155122728/b6591c6a-95b3-4ca7-a74b-b1caaabc6e14" width="25%" height="25%"><br>

[Replica Set]

    apiVersion: apps/v1
    kind: ReplicaSet
    metadata:
       name: myapp-replicaset
       labels:
           app: myapp
           type: front-end
    spec:
      templete:
         metadata:
           name: myapp-pod
           labels:
              app: myapp
              type: front-end
         spec:
            containers:
              - name: nginx-container
                image: nginx
      replicas: 3
      selector: 
         matchLabels:
            type: front-end

<!--[image](https://github.com/m1ck2y/kubernetes-study/assets/155122728/e518cde4-736e-4713-a3d6-d4bd5331b161) -->
<img src="https://github.com/m1ck2y/kubernetes-study/assets/155122728/e518cde4-736e-4713-a3d6-d4bd5331b161" width="25%" height="25%"><br>

[Labels and Selectors]
    * 복제 상태 모니터링 
<!--![image](https://github.com/m1ck2y/kubernetes-study/assets/155122728/5f0d92d3-21d4-40d2-be8d-ff1f581aec3f)-->
<img src="https://github.com/m1ck2y/kubernetes-study/assets/155122728/5f0d92d3-21d4-40d2-be8d-ff1f581aec3f" width="60%" height="60%"><br>

    * Scale 방법
         > replicaset.yaml 파일 내용 변경  "replicas: 숫자"
         > kubectl **scale --replicas=6 -f replicaset.yaml**
         > kubectl **scale --replicas=6 replicaset myapp-replicaset**

     * 명령어
         > kubectl create -f replicaset-definition.yaml
         > kubectl get replicaset 
         > kubectl delete replicaset myapp-replicaset 
         > kubectl replace -f replicaset-definition.yaml   현재 변경분에 대해서만 업데이트 
         > kubectl scale --replicas=6 replicaset-definition.yaml 
         > kubectl explain replicaset


* Deployments
  
<!--[image](https://github.com/m1ck2y/kubernetes-study/assets/155122728/1193ceeb-0ea7-478e-b968-b1c5f0249a6b)-->
<img src="https://github.com/m1ck2y/kubernetes-study/assets/155122728/1193ceeb-0ea7-478e-b968-b1c5f0249a6b" width="60%" height="60%"><br>
<!--![image](https://github.com/m1ck2y/kubernetes-study/assets/155122728/4350a65d-da86-4ba6-ad85-4f28661e4b3c)-->
<img src="https://github.com/m1ck2y/kubernetes-study/assets/155122728/4350a65d-da86-4ba6-ad85-4f28661e4b3c" width="20%" height="20%"><br>

[command]    

     kubectl get all

     kubectl run nginx --image=nginx   : Create an NGINX Pod

     kubectl run nginx --image=nginx --dry-run=client -o yaml : Generate POD Manifest YAML file (-o yaml). Don't create it(--dry-run)

     kubectl create deployment --image=nginx nginx : Create a deployment

     kubectl create deployment --image=nginx nginx --dry-run=client -o yaml : Generate Deployment YAML file (-o yaml). Don't create it(--dry-run)

     kubectl create deployment --image=nginx nginx --dry-run=client -o yaml > nginx-deployment.yaml : Generate Deployment YAML file (-o yaml). Don’t create it(–dry-run) and save it to a file.

     kubectl create -f nginx-deployment.yaml : Make necessary changes to the file (for example, adding more replicas) and then create the deployment.

     kubectl create deployment --image=nginx nginx --replicas=4 --dry-run=client -o yaml > nginx-deployment.yaml : In k8s version 1.19+, we can specify the --replicas option to create a deployment with 4 replicas.

---
모의 테스트

[Deployment 작성] kubectl create deployment httdp --image=httpd:2.4-alpine --replicas=3 --dry-run=client -o yaml

    apiVersion: apps/v1
    kind: Deployment
    metadata:
      creationTimestamp: null
      labels:
        app: httdp
      name: httdp
    spec:
      replicas: 3
      selector:
        matchLabels:
          app: httdp
      strategy: {}
      template:
        metadata:
          creationTimestamp: null
          labels:
            app: httdp
        spec:
          containers:
          - image: httpd:2.4-alpine
            name: httpd
            resources: {}
    status: {}


[VI 작성]  오타 주의!!!    replicas , template, containers, 

    apiVersion: apps/v1
    kind: Deployment
    metadata:
      name: httpd-frontend
    spec:
      replicas: 3
      selector:
        matchLabels:
          name: httpd-frontend
      template:
         metadata:
           labels:
             name: httpd-frontend
         spec:
            containers:
              - name: httpd-frontend
                image: httpd:2.4-alpine
---

* Service

   * NodePort
<!--[image](https://github.com/m1ck2y/kubernetes-study/assets/155122728/dc57e0bd-1823-463a-983b-b4f99ce5d5cc) -->
<img src="https://github.com/m1ck2y/kubernetes-study/assets/155122728/dc57e0bd-1823-463a-983b-b4f99ce5d5cc" width="60%" height="60%"><br>
<!--[image](https://github.com/m1ck2y/kubernetes-study/assets/155122728/b05a4f75-69df-47bb-869a-7c1c1f5fff77)-->
<img src="https://github.com/m1ck2y/kubernetes-study/assets/155122728/b05a4f75-69df-47bb-869a-7c1c1f5fff77" width="60%" height="60%"><br>
    
   * Cluster IP
<!--[image](https://github.com/m1ck2y/kubernetes-study/assets/155122728/3327a21e-de5a-49bc-9611-d4f852f441e9)-->
<img src="https://github.com/m1ck2y/kubernetes-study/assets/155122728/3327a21e-de5a-49bc-9611-d4f852f441e9" width="40%" height="40%"><br>
<!--[image](https://github.com/m1ck2y/kubernetes-study/assets/155122728/351e8075-5a37-48d1-8c4b-698575e58a79)-->
<img src="https://github.com/m1ck2y/kubernetes-study/assets/155122728/351e8075-5a37-48d1-8c4b-698575e58a79" width="70%" height="70%"><br>


   * Load Balancer
      * CSP 지원시
<!--[image](https://github.com/m1ck2y/kubernetes-study/assets/155122728/28e1bb2a-e3bf-47b1-882d-d4756a8d6a45)-->
<img src="https://github.com/m1ck2y/kubernetes-study/assets/155122728/28e1bb2a-e3bf-47b1-882d-d4756a8d6a45" width="70%" height="70%"><br>

---
### 모의 시험

Service yaml 만들기


    apiVersion: v1
    kind: Service
    metadata:
       name: xxx-service
    spec:
      type: NordPort
      ports:
        - nodeport:
        - port:
        - targetport:
      selector:
         Labels:
            app: xxx

    
       
* Endpoints
  * Service 가 selector labels 명시되어 바라보는 대상 정보 포인
     * 파드의 정보와 맞지 않으면 Endpoint 정보는 0 이 될 수 있다
<!--[image](https://github.com/m1ck2y/kubernetes-study/assets/155122728/98226f74-1fdf-4062-bbff-b5a9de35bd43)-->
<img src="https://github.com/m1ck2y/kubernetes-study/assets/155122728/98226f74-1fdf-4062-bbff-b5a9de35bd43)" width="50%" height="50%"><br>

---
 
  * Namespace : 기업, 엔터프라이즈 경우 네임스페이스 분리
    * default: 
    * kube-system : 네트워킹, DNS 등 사용자 접근 차
    * kube-public : 모든 사용자의 리소스 생성되는 곳

    * 분리 예시 : Dev,  Prod
      * Resource Limits  : 누가 무엇을 할수 있을지 정의

    * DNS
      * mysql.connect("db-service)
      * mysql.connect("db-service.dev.svc.cluster.local")

      
<!--[image](https://github.com/m1ck2y/kubernetes-study/assets/155122728/9c3b01b7-dd26-4f59-a374-94e2ee524dc0) -->
<img src="https://github.com/m1ck2y/kubernetes-study/assets/155122728/9c3b01b7-dd26-4f59-a374-94e2ee524dc0)" width="50%" height="50%"><br>
<!--[image](https://github.com/m1ck2y/kubernetes-study/assets/155122728/29a580bc-156b-42ad-aabf-fb594596ac52)-->
<img src="https://github.com/m1ck2y/kubernetes-study/assets/155122728/29a580bc-156b-42ad-aabf-fb594596ac52)" width="50%" height="50%"><br>

   
    kubectl get pods -namespace=kube-system 
    kubectl create -f pod-definition.yaml --namespace=dev  or yaml 팡일  metadata 섹션에 명시 namespace: dev
    kubectl config set-context $(kubectl config current-context) --namespace=dev

<!--[image](https://github.com/m1ck2y/kubernetes-study/assets/155122728/48503114-e34c-4082-b6de-efe1e2af0f2f)-->
<img src="https://github.com/m1ck2y/kubernetes-study/assets/155122728/48503114-e34c-4082-b6de-efe1e2af0f2f)" width="60%" height="60%"><br>

  * 네임스페이스 변경
   
<!--[image](https://github.com/m1ck2y/kubernetes-study/assets/155122728/f17c768f-55c8-4903-b7f8-fe5fa3fda846)-->
<img src="https://github.com/m1ck2y/kubernetes-study/assets/155122728/f17c768f-55c8-4903-b7f8-fe5fa3fda846)" width="60%" height="60%"><br>

   * Resource Quota
<!--[image](https://github.com/m1ck2y/kubernetes-study/assets/155122728/1e09cb05-779c-45a6-ab10-bd8ce8cc222a)-->
<img src="https://github.com/m1ck2y/kubernetes-study/assets/155122728/1e09cb05-779c-45a6-ab10-bd8ce8cc222a)" width="60%" height="60%"><br>

---
### 모의 시험

    1. controlplane ~  kubectl get pods --all-namespaces
    NAMESPACE       NAME                                     READY   STATUS             RESTARTS       AGE
    kube-system     coredns-77ccd57875-m6tsq                 1/1     Running            0              46m
    kube-system     local-path-provisioner-957fdf8bc-9x54g   1/1     Running            0              46m
    kube-system     helm-install-traefik-crd-zrlws           0/1     Completed          0              46m
    kube-system     helm-install-traefik-t2th9               0/1     Completed          1              46m
    kube-system     svclb-traefik-e8068ce0-2thxc             2/2     Running            0              46m
    kube-system     traefik-84745cf649-p2ps8                 1/1     Running            0              46m
    kube-system     metrics-server-54dc485875-98vkp          1/1     Running            0              46m
    marketing       redis-db                                 1/1     Running            0              37m
    dev             redis-db                                 1/1     Running            0              37m
    marketing       blue                                     1/1     Running            0              37m
    finance         payroll                                  1/1     Running            0              37m
    manufacturing   red-app                                  1/1     Running            0              37m
    finance         redis                                    1/1     Running            0              30m
    finance         redis2                                   1/1     Running            0              3m1s
    finance         redis3                                   1/1     Running            0              2m6s
    finance         pod                                      0/1     CrashLoopBackOff   11 (89s ago)   33m
    research        dna-1                                    0/1     CrashLoopBackOff   12 (63s ago)   37m
    research        dna-2                                    0/1     CrashLoopBackOff   12 (54s ago)   37m



    2. controlplane ~ ➜  kubectl get pods -A
    NAMESPACE       NAME                                     READY   STATUS             RESTARTS         AGE
    kube-system     coredns-77ccd57875-m6tsq                 1/1     Running            0                49m
    kube-system     local-path-provisioner-957fdf8bc-9x54g   1/1     Running            0                49m
    kube-system     helm-install-traefik-crd-zrlws           0/1     Completed          0                49m
    kube-system     helm-install-traefik-t2th9               0/1     Completed          1                49m
    kube-system     svclb-traefik-e8068ce0-2thxc             2/2     Running            0                49m
    kube-system     traefik-84745cf649-p2ps8                 1/1     Running            0                49m
    kube-system     metrics-server-54dc485875-98vkp          1/1     Running            0                49m
    marketing       redis-db                                 1/1     Running            0                40m
    dev             redis-db                                 1/1     Running            0                40m
    marketing       blue                                     1/1     Running            0                40m
    finance         payroll                                  1/1     Running            0                40m
    manufacturing   red-app                                  1/1     Running            0                40m
    finance         redis                                    1/1     Running            0                33m
    finance         redis2                                   1/1     Running            0                5m31s
    finance         redis3                                   1/1     Running            0                4m36s
    finance         pod                                      0/1     CrashLoopBackOff   11 (3m59s ago)   35m
    research        dna-1                                    0/1     CrashLoopBackOff   12 (3m33s ago)   40m
    research        dna-2                                    0/1     CrashLoopBackOff   12 (3m24s ago)   40m



    3. kubectl get svc -n=marketing    " 서비스를 확인 했어야 함!!!"
    NAME           TYPE       CLUSTER-IP      EXTERNAL-IP   PORT(S)          AGE
    blue-service   NodePort   10.43.247.189   <none>        8080:30082/TCP   43m
    db-service     NodePort   10.43.60.44     <none>        6379:30893/TCP   43m



    4. kubectl get all -n=dev
    NAME           READY   STATUS    RESTARTS   AGE
    pod/redis-db   1/1     Running   0          45m

    NAME                 TYPE        CLUSTER-IP      EXTERNAL-IP   PORT(S)    AGE
    service/db-service   ClusterIP   10.43.160.216   <none>        6379/TCP   45m


---

* Imperative vs Declarative
  * Imperative : 명령형
    
<!--[image](https://github.com/m1ck2y/kubernetes-study/assets/155122728/46b2f658-b2e4-4e29-a67b-0221f3679241) -->
<img src="https://github.com/m1ck2y/kubernetes-study/assets/155122728/46b2f658-b2e4-4e29-a67b-0221f3679241)" width="30%" height="30%"><br>
<br>
<!--[image](https://github.com/m1ck2y/kubernetes-study/assets/155122728/627f70ab-a8f7-431f-a661-c36798117175)-->
<img src="https://github.com/m1ck2y/kubernetes-study/assets/155122728/627f70ab-a8f7-431f-a661-c36798117175)" width="30%" height="30%"><br>

    니패스트 , 에디트로 응용
    에디트시 메모리만 변환되므로 주의를 해야 한다
    다만 edit 로 진행 후 
    kubectl replace -f nginx.yaml 방식으로 설정을 기록한다
    kubectl repplace --force -f nginx.yaml


<!--[image](https://github.com/m1ck2y/kubernetes-study/assets/155122728/2768b4af-ee26-4d6a-83f0-cc28302394e0)-->
<img src="https://github.com/m1ck2y/kubernetes-study/assets/155122728/2768b4af-ee26-4d6a-83f0-cc28302394e0)" width="50%" height="50%"><br>

   * Declarative : 선언형
     * 오류가 나지 않는다 

     kubectl apply -f nginx.yaml
   
<!--[image](https://github.com/m1ck2y/kubernetes-study/assets/155122728/26f0b41e-a9af-4001-9697-46dfc7e1a415)-->
<img src="https://github.com/m1ck2y/kubernetes-study/assets/155122728/26f0b41e-a9af-4001-9697-46dfc7e1a415)" width="50%" height="50%"><br>
    
    
---
### 모의 시험
Tip!

    --dry-run
    --dry-run=client : 테스트로 돌려보는 경우
    -o yaml          : yaml 포맷으로 보여주기

## POD
### Create an NGINX Pod

    kubectl run nginx --image=nginx



### Generate POD Manifest YAML file (-o yaml). Don't create it(--dry-run)

    kubectl run nginx --image=nginx --dry-run=client -o yaml



## Deployment
### Create a deployment

    kubectl create deployment --image=nginx nginx



### Generate Deployment YAML file (-o yaml). Don't create it(--dry-run)

    kubectl create deployment --image=nginx nginx --dry-run=client -o yaml



### Generate Deployment with 4 Replicas

    kubectl create deployment nginx --image=nginx --replicas=4
    kubectl scale deployment nginx --replicas=4

### Another way to do this is to save the YAML definition to a file and modify

    kubectl create deployment nginx --image=nginx --dry-run=client -o yaml > nginx-deployment.yaml


## Service
### Create a Service named redis-service of type ClusterIP to expose pod redis on port 6379

    kubectl expose pod redis --port=6379 --name redis-service --dry-run=client -o yaml
    kubectl create service clusterip redis --tcp=6379:6379 --dry-run=client -o yaml 

### Create a Service named nginx of type NodePort to expose pod nginx's port 80 on port 30080 on the nodes:

    kubectl expose pod nginx --type=NodePort --port=80 --name=nginx-service --dry-run=client -o yaml
    kubectl create service nodeport nginx --tcp=80:80 --node-port=30080 --dry-run=client -o yaml

[Lab : Service]

    1. kubectl run nginx-pod --image=nginx:alpine

    2. kubectl run redis --image=redis:alpine --labels="tier=db"
       sample : kubectl run hazelcast --image=hazelcast/hazelcast --labels="app=hazelcast,env=prod"

    3. Usage: kubectl create service clusterip NAME [--tcp=<port>:<targetPort>] [--dry-run=server|client|none][options]
       kubectl create service clusterip redis-service --tcp=6379

       expose 명령어도 가능 : labels 과 selector 를 맞출수 있
       kubectl expose pod  redis --port 6379 --name redis-service


 pod (po), service (svc), replicationcontroller (rc), deployment (deploy), replicaset (rs)

    4. Usage:  kubectl create deployment NAME --image=image -- [COMMAND] [args...] [options]
       kubectl create deployment webapp --image=kodekloud/webapp-color --replicas=3

    5. Usage:   kubectl run NAME --image=image [--env="key=value"] [--port=port] [--dry-run=server|client][--overrides=inline-json] [--command] -- [COMMAND] [args...] [options]
       kubectl run custom-nginx --image=nginx --port=8080

    6. Usage:  kubectl create namespace NAME [--dry-run=server|client|none] [options]
       kubectl create deployment redis-deploy --image=redis --replicas=2 --namespace=dev-ns

    7. 0) run 명령어 옵션에 expose=true 설정하면 자동으로 ClusterIP 생김
          kubectl run httpd --image=httpd:alpine --port=80 --expose=true
       1) kubectl run httpd --image=httpd:alpine --namespace=default
       2) Usage: kubectl create service clusterip NAME [--tcp=<port>:<targetPort>] [--dry-run=server|client|none][options]
          kubectl create service clusterip httpd --tcp=80:80 -o yaml > clusterip_svc.yaml
          yaml 로 전환 후 selector 의 labels 값을 수정 후 apply 적용

<!--[image](https://github.com/m1ck2y/kubernetes-study/assets/155122728/c97e4344-220b-4ba5-8915-3687b16353e8) -->
<img src="https://github.com/m1ck2y/kubernetes-study/assets/155122728/c97e4344-220b-4ba5-8915-3687b16353e8)" width="30%" height="30%"><br>





---

* Kubectl Apply
  * 라이브 구성 정보는 메모리에 있음
<!--[image](https://github.com/m1ck2y/kubernetes-study/assets/155122728/1055555f-a178-4323-a0bc-0a613fdd323a)-->
<img src="https://github.com/m1ck2y/kubernetes-study/assets/155122728/1055555f-a178-4323-a0bc-0a613fdd323a)" width="70%" height="70%"><br>
  * 마지막 업데이트된 구성 정보는 라이브 수정 정보에 주석으로 저장 되어 있음. Apply 적용시만 해당 됨
<!--![image](https://github.com/m1ck2y/kubernetes-study/assets/155122728/cf8bd781-92cb-40f1-a744-85456aabd4c9)-->
<img src="https://github.com/m1ck2y/kubernetes-study/assets/155122728/cf8bd781-92cb-40f1-a744-85456aabd4c9)" width="70%" height="70%"><br>







 





