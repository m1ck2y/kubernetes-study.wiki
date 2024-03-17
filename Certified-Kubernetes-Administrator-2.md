# Scheduling

## Manual Scheduling

![image](https://github.com/m1ck2y/kubernetes-study/assets/155122728/786d5fea-433f-4154-a42e-ba7014a77b5c)

- 스케줄러는 바인딩 개체를 생성하고 포드의 바인딩 API에 게시 요청
- 바인딩 개체에서 노드 이름을 가진 대상 노드를 지정
- 포드의 바인딩 API에 POST 요청
- JSON 포맷의 바인딩 개체에 데이터셋 사용
- Yaml 파일은 동등한 JSON 형식으로 변  
![image](https://github.com/m1ck2y/kubernetes-study/assets/155122728/43c92893-8e87-4fbc-b022-636bca6a461a)



---
모의 테스트

    nodeName: 수동 지정

Why is Pending?

    controlplane ~ ➜  kubectl get pod -n kube-system 
    NAME                                   READY   STATUS    RESTARTS   AGE
    coredns-69f9c977-w7px8                 1/1     Running   0          6m53s
    coredns-69f9c977-x8lzx                 1/1     Running   0          6m53s
    etcd-controlplane                      1/1     Running   0          7m11s
    kube-apiserver-controlplane            1/1     Running   0          7m6s
    kube-controller-manager-controlplane   1/1     Running   0          7m6s
    kube-proxy-c2wrr                       1/1     Running   0          6m25s
    kube-proxy-llbsq                       1/1     Running   0          6m53s


=> No Scheduler Present

    controlplane ~ ✖ kubectl replace --force -f nginx.yaml 
    pod "nginx" deleted
    pod/nginx replaced

---


## Labels & Selector
<!--[image](https://github.com/m1ck2y/kubernetes-study/assets/155122728/ebeb82a5-7b1d-4a47-bfff-665edfa79dbd) -->
<img src="https://github.com/m1ck2y/kubernetes-study/assets/155122728/ebeb82a5-7b1d-4a47-bfff-665edfa79dbd" width="50%" height="50%"> <br>
<!--[image](https://github.com/m1ck2y/kubernetes-study/assets/155122728/6bbf398c-b99c-4dfa-8a9d-413ee1b8b397)-->
<img src="https://github.com/m1ck2y/kubernetes-study/assets/155122728/6bbf398c-b99c-4dfa-8a9d-413ee1b8b397" width="50%" height="50%"> <br>

<br>
<!--[image](https://github.com/m1ck2y/kubernetes-study/assets/155122728/75c6cc28-e202-4bb7-90a8-48fa55cce44c) -->
<img src="https://github.com/m1ck2y/kubernetes-study/assets/155122728/75c6cc28-e202-4bb7-90a8-48fa55cce44c" width="50%" height="50%"> <br>
<br>
<!--[image](https://github.com/m1ck2y/kubernetes-study/assets/155122728/417cbdba-e68e-4880-8b75-2e3868d4f71d) -->
<img src="https://github.com/m1ck2y/kubernetes-study/assets/155122728/417cbdba-e68e-4880-8b75-2e3868d4f71d" width="50%" height="50%"> <br>
<br>
Annotations : 이름, 버전, 빌드 정보, 전화 번호, 이메일ID 

<!--![image](https://github.com/m1ck2y/kubernetes-study/assets/155122728/24f2259c-6d0b-4bab-9ecb-524f5ac57570)-->
<img src="https://github.com/m1ck2y/kubernetes-study/assets/155122728/24f2259c-6d0b-4bab-9ecb-524f5ac57570" width="50%" height="50%"> <br>


---
모의테스트

env=dev

    controlplane ~ ➜  kubectl get pods --selector env=dev
    NAME          READY   STATUS    RESTARTS   AGE
    app-1-ncx49   1/1     Running   0          3m3s
    db-1-mn66t    1/1     Running   0          3m3s
    app-1-2krtk   1/1     Running   0          3m3s
    app-1-kslpm   1/1     Running   0          3m3s
    db-1-gpn4l    1/1     Running   0          3m3s
    db-1-m8cnm    1/1     Running   0          3m3s
    db-1-plclq    1/1     Running   0          3m3s

    controlplane ~ ➜  kubectl get pods --selector env=dev --no-headers | wc -l
    7


bu=finance

    controlplane ~ ➜  kubectl get pods -l bu=finance
    NAME          READY   STATUS    RESTARTS   AGE
    app-1-ncx49   1/1     Running   0          7m28s
    app-1-2krtk   1/1     Running   0          7m28s
    app-1-kslpm   1/1     Running   0          7m28s
    app-1-zzxdf   1/1     Running   0          7m28s
    db-2-7qjpr    1/1     Running   0          7m28s
    auth          1/1     Running   0          7m28s

    controlplane ~ ✖ kubectl get pods --selector bu=finance
    NAME          READY   STATUS    RESTARTS   AGE
    app-1-ncx49   1/1     Running   0          5m50s
    app-1-2krtk   1/1     Running   0          5m50s
    app-1-kslpm   1/1     Running   0          5m50s
    app-1-zzxdf   1/1     Running   0          5m50s
    db-2-7qjpr    1/1     Running   0          5m50s
    auth          1/1     Running   0          5m50s

How many objects are in the prod environment including PODs, ReplicaSets and any other objects?

    controlplane ~ ➜  kubectl get all --selector env=prod
    NAME              READY   STATUS    RESTARTS   AGE
    pod/app-2-gdfch   1/1     Running   0          10m
    pod/app-1-zzxdf   1/1     Running   0          10m
    pod/db-2-7qjpr    1/1     Running   0          10m
    pod/auth          1/1     Running   0          10m

    NAME            TYPE        CLUSTER-IP     EXTERNAL-IP   PORT(S)    AGE
    service/app-1   ClusterIP   10.43.221.52   <none>        3306/TCP   10m

    NAME                    DESIRED   CURRENT   READY   AGE
    replicaset.apps/app-2   1         1         1       10m
    replicaset.apps/db-2    1         1         1       10m

    controlplane ~ ➜  kubectl get all --selector env=prod --no-headers | wc -l
    7

    controlplane ~ ➜  kubectl get all -l env=prod
    NAME              READY   STATUS    RESTARTS   AGE
    pod/app-1-zzxdf   1/1     Running   0          2m52s
    pod/db-2-qmz77    1/1     Running   0          2m53s
    pod/app-2-qhjrf   1/1     Running   0          2m53s
    pod/auth          1/1     Running   0          2m53s

    NAME            TYPE        CLUSTER-IP      EXTERNAL-IP   PORT(S)    AGE
    service/app-1   ClusterIP   10.43.216.105   <none>        3306/TCP   2m52s

    NAME                    DESIRED   CURRENT   READY   AGE
    replicaset.apps/db-2    1         1         1       2m53s
    replicaset.apps/app-2   1         1         1       2m53s


3가지 요건 해당 되는 대상


    controlplane ~ ➜  kubectl get all --selector env=prod,bu=finance,tier=frontend
    NAME              READY   STATUS    RESTARTS   AGE
    pod/app-1-zzxdf   1/1     Running   0          13m

    controlplane ~ ➜  kubectl get all -l env=prod,bu=finance,tier=frontend
    NAME              READY   STATUS    RESTARTS   AGE
    pod/app-1-zzxdf   1/1     Running   0          14m






---

## Taints and Tolerations
- 한노드에 어떤 포드로 스케줄링 할 수 있는지 제한을 설정하기 위해 사용
  - Taint : 노드 설정
  - Toleration : 포드 설정

<!--[image](https://github.com/m1ck2y/kubernetes-study/assets/155122728/c9dc7267-2da5-432c-9bbc-2bdc2cef1c41) -->
<img src="https://github.com/m1ck2y/kubernetes-study/assets/155122728/c9dc7267-2da5-432c-9bbc-2bdc2cef1c41)" width="50%" height="50%"> <br>


### Taints - Node
- NoSchedule : 포드에 올릴 예정이 없다
- PreferNoSchedule : 노드에 포드를 설치하는 걸 피하려 하겠지만 장담할 수 없다
- NoExecute : 실행 불가, 새포드가 노드에서 지정되지 않고 노드 위의 기존 포드가 있다면 사용자가 거부하면 퇴거해야 한다

<!--[image](https://github.com/m1ck2y/kubernetes-study/assets/155122728/f077c1d0-0c9b-4da1-914f-05b8ff7c21fa)-->
<img src="https://github.com/m1ck2y/kubernetes-study/assets/155122728/f077c1d0-0c9b-4da1-914f-05b8ff7c21fa)" width="50%" height="50%"> <br>

### Tolerations - PODs
<!--[image](https://github.com/m1ck2y/kubernetes-study/assets/155122728/3c626a7a-bb0f-4c01-8680-90590eb6872e)-->
<img src="https://github.com/m1ck2y/kubernetes-study/assets/155122728/3c626a7a-bb0f-4c01-8680-90590eb6872e)" width="30%" height="30%"> <br>
<!--[image](https://github.com/m1ck2y/kubernetes-study/assets/155122728/c0b5d438-8d35-4e0b-b2ab-d93a9b679d5f)-->
<img src="https://github.com/m1ck2y/kubernetes-study/assets/155122728/c0b5d438-8d35-4e0b-b2ab-d93a9b679d5f)" width="20%" height="20%"> <br>

### Taint - NoExecute
<!--[image](https://github.com/m1ck2y/kubernetes-study/assets/155122728/36abc9df-f02f-4492-99d8-5f8ffb25be88)-->
<img src="https://github.com/m1ck2y/kubernetes-study/assets/155122728/36abc9df-f02f-4492-99d8-5f8ffb25be88)" width="30%" height="30%"> <br>
<!--[image](https://github.com/m1ck2y/kubernetes-study/assets/155122728/a648d54d-0a49-4ffb-b1c0-565a71d3c8fc)-->
<img src="https://github.com/m1ck2y/kubernetes-study/assets/155122728/a648d54d-0a49-4ffb-b1c0-565a71d3c8fc)" width="30%" height="30%"> <br>

### Master Node 
- 포드 지정을 막아 둠
<!--[image](https://github.com/m1ck2y/kubernetes-study/assets/155122728/3d4d82d4-19ce-4d0c-8ec2-cdf2de3d08bf)-->
<img src="https://github.com/m1ck2y/kubernetes-study/assets/155122728/3d4d82d4-19ce-4d0c-8ec2-cdf2de3d08bf)" width="50%" height="50%"> <br>

---
모의테스트

<!--[image](https://github.com/m1ck2y/kubernetes-study/assets/155122728/28ad3c5f-2937-4313-a988-c1276726c8e5)-->
<img src="https://github.com/m1ck2y/kubernetes-study/assets/155122728/28ad3c5f-2937-4313-a988-c1276726c8e5)" width="50%" height="50%"> <br>


Taint 설정

    Usage:
     kubectl taint NODE NAME KEY_1=VAL_1:TAINT_EFFECT_1 ... KEY_N=VAL_N:TAINT_EFFECT_N [options]

    controlplane ~ ➜  kubectl taint node node01 spray=mortein:NoSchedule
    node/node01 tainted

<!--[image](https://github.com/m1ck2y/kubernetes-study/assets/155122728/fbfa25df-139d-4501-b669-e18e03ca11f5)-->
<img src="https://github.com/m1ck2y/kubernetes-study/assets/155122728/fbfa25df-139d-4501-b669-e18e03ca11f5)" width="50%" height="50%"> <br>


    Usage:
      kubectl run NAME --image=image [--env="key=value"] [--port=port] [--dry-run=server|client] [--overrides=inline-json]
      [--command] -- [COMMAND] [args...] [options]

     controlplane ~ ➜  kubectl run mosquito --image=nginx
     pod/mosquito created

<!--[image](https://github.com/m1ck2y/kubernetes-study/assets/155122728/57c950c4-ab49-4cb5-a7a7-c5c59e74ad43)-->
<img src="https://github.com/m1ck2y/kubernetes-study/assets/155122728/57c950c4-ab49-4cb5-a7a7-c5c59e74ad43)" width="50%" height="50%"> <br>
     


    apiVersion: v1
    kind: Pod
    metadata:
      creationTimestamp: null
      labels:
        run: bee
      name: bee
    spec:
      containers:
      - image: nginx
        name: bee
        resources: {}
      tolerations:
        - key: "spray"
          operator: "Equal"
          value: "mortein"
          effect: "NoSchedule"


<!--[image](https://github.com/m1ck2y/kubernetes-study/assets/155122728/c5074772-c3db-4a29-9595-9bb76297fc93) -->
<img src="https://github.com/m1ck2y/kubernetes-study/assets/155122728/c5074772-c3db-4a29-9595-9bb76297fc93)" width="50%" height="50%"> <br>


Controlplane Taints

<!--[image](https://github.com/m1ck2y/kubernetes-study/assets/155122728/8f80dca9-b343-4f7f-8dd3-b198f26d741f)-->
<img src="https://github.com/m1ck2y/kubernetes-study/assets/155122728/8f80dca9-b343-4f7f-8dd3-b198f26d741f)" width="50%" height="50%"> <br>


    controlplane ~ ➜  kubectl taint node controlplane node-role.kubernetes.io/control-plane:NoSchedule-
    node/controlplane untainted


<!--[image](https://github.com/m1ck2y/kubernetes-study/assets/155122728/1ed9e6e6-58e8-411b-b651-773d88f2c1e6)-->
<img src="https://github.com/m1ck2y/kubernetes-study/assets/155122728/1ed9e6e6-58e8-411b-b651-773d88f2c1e6)" width="40%" height="40%"> <br>


---


## Node Selectors
- 포드의 한계 정의
 - nodeSelector : 가장 쉬운 방법
   * 포드를 만들기 전에 노드에 먼저 라벨을 설
<!-- [image](https://github.com/m1ck2y/kubernetes-study/assets/155122728/4315e026-849c-43d6-aab9-c93064c9ac7b) -->
<img src="https://github.com/m1ck2y/kubernetes-study/assets/155122728/4315e026-849c-43d6-aab9-c93064c9ac7b)" width="40%" height="40%"> <br>


### Label Nodes

    kubectl label nodes <node-name> <label-key>=<label-value>
    kubectl label nodes node-1 size-Large

* 사이즈에 대해 중간, 스몰 크기등 복잡한 경우는 nodeSelector 로 해결할 수 없다

## Node Affinity
* 포드가 특정 노드에 호스트 될 수 있도록 한다

<!-- [image](https://github.com/m1ck2y/kubernetes-study/assets/155122728/fb1b3e8e-d9b5-45ce-a34e-10716124e04c)--><img src="https://github.com/m1ck2y/kubernetes-study/assets/155122728/fb1b3e8e-d9b5-45ce-a34e-10716124e04c)" width="30%" height="30%">
<!-- [image](https://github.com/m1ck2y/kubernetes-study/assets/155122728/779a4572-f3fb-43e5-ac82-43897b15fcbe)--><img src="https://github.com/m1ck2y/kubernetes-study/assets/155122728/779a4572-f3fb-43e5-ac82-43897b15fcbe)" width="30%" height="30%"><br>
<!-- [image](https://github.com/m1ck2y/kubernetes-study/assets/155122728/842a5227-f0d6-4072-aeaf-4125b5359420)--><img src="https://github.com/m1ck2y/kubernetes-study/assets/155122728/842a5227-f0d6-4072-aeaf-4125b5359420)" width="30%" height="30%">
<!-- [image](https://github.com/m1ck2y/kubernetes-study/assets/155122728/59a8ee6f-7abf-44f1-af22-021adc9ae7b7)--><img src="https://github.com/m1ck2y/kubernetes-study/assets/155122728/59a8ee6f-7abf-44f1-af22-021adc9ae7b7)" width="30%" height="30%">

### Node Affinity Type

* Availabe

  required**DuringScheduling**Ignored**DuringExecution**

  preferred**DuringScheduling**Ignored**DurigExecution**


     * required : 지정된 선호도 규칙과 함께 포드를 노드에 놓도록 지시 => 포드를 못 찾으면 스케줄링 안함

     * preffered : 일치하는 노드가 없을 경우, 모든 가능한 노드에 배치 

     * DuringExecution : 스케줄이 정해지면 조건이 바뀌어도 영향을 미치지 않도록 함


* Planed : 스케줄링 하는 동안 만족하면 좋은, 실행 중에 노드 조건 변경을 감지해서 조건을 만족하는 다른 노드로 옮

  required**DuringScheduling**Required**DuringExecution**
   
<!--[image](https://github.com/m1ck2y/kubernetes-study/assets/155122728/8971271d-3684-4259-bacb-99877ed1aae6)-->
<img src="https://github.com/m1ck2y/kubernetes-study/assets/155122728/8971271d-3684-4259-bacb-99877ed1aae6)" width="35%" height="35%">

---
모의 테스트
* node label 확인

![image](https://github.com/m1ck2y/kubernetes-study/assets/155122728/790d00b7-613b-45c6-81a7-9d8b823dee33)

    Usage:
    kubectl label [--overwrite] (-f FILENAME | TYPE NAME) KEY_1=VAL_1 ... KEY_N=VAL_N [--resource-version=version][options]
    kubectl label node node01 color=blue


deployment 만들기

    kubectl create deployment blue --image=nginx --replicas=3 --dry-run=client -o yaml

    apiVersion: apps/v1
    kind: Deployment
    metadata:
      labels:
        app: blue
      name: blue
    spec:
      replicas: 3
      selector:
        matchLabels:
          app: blue
      template:
        metadata:
          labels:
            app: blue
        spec:
          containers:
          - image: nginx
            name: nginx

<img src="https://github.com/m1ck2y/kubernetes-study/assets/155122728/1a143dd0-75bd-4cf5-9957-d9a64448c9a7)" width="45%" height="45%"><img src="https://github.com/m1ck2y/kubernetes-study/assets/155122728/d7a90539-ad2a-4afa-9a02-1842e4541182)" width="45%" height="45%"><br>
<img src="https://github.com/m1ck2y/kubernetes-study/assets/155122728/61f2e231-6fc0-40c0-9bdc-cb2ed840b83b)" width="45%" height="45%"><br>





_Set Affinity_

명령적 방식

    kubectl edit deployment blue

선언적 방식  
참고 : https://kubernetes.io/docs/tasks/configure-pod-container/assign-pods-nodes-using-node-affinity/

    apiVersion: apps/v1
    kind: Deployment
    metadata:
      labels:
        app: blue
      name: blue
    spec:
      replicas: 3
      selector:
        matchLabels:
          app: blue
      template:
        metadata:
          labels:
            app: blue
        spec:
          containers:
          - image: nginx
            name: nginx
          affinity:
            nodeAffinity:
              requiredDuringSchedulingIgnoredDuringExecution:
                nodeSelectorTerms:
                - matchExpressions:
                  - key: color
                    operator: In
                    values:
                    - blue


<img src="https://github.com/m1ck2y/kubernetes-study/assets/155122728/b43d74d7-87c2-4400-8873-49a3b7f97fc7)" width="45%" height="45%"><br>


    apiVersion: apps/v1
    kind: Deployment
    metadata:
      labels:
        app: red
      name: red
    spec:
      replicas: 3
      selector:
        matchLabels:
          app: red
      template:
        metadata:
          labels:
            app: red
        spec:
          containers:
          - image: nginx
            name: nginx
          affinity:
            nodeAffinity:
              requiredDuringSchedulingIgnoredDuringExecution:
                nodeSelectorTerms:
                - matchExpressions:
                  - key: color
                    operator: Exists



<img src="https://github.com/m1ck2y/kubernetes-study/assets/155122728/5972ca6e-c431-46dc-8137-8fb3700efd41)" width="45%" height="45%"><br>

---

### Taints and Tolerations vs Node Affinity




<img src="https://github.com/m1ck2y/kubernetes-study/assets/155122728/28813444-64de-4ebc-8ab2-e7d4a3b05a41)" width="30%" height="30%"><br>  
* 반드시 레드가 레드 노드에 간다는 보장은 없다  
<br>

<img src="https://github.com/m1ck2y/kubernetes-study/assets/155122728/fa2d7221-b911-4e73-8630-244a6b808cdc)" width="30%" height="30%"> <br> 
* 다른 포드가 올 가능성이 있다  

<br>
<img src="https://github.com/m1ck2y/kubernetes-study/assets/155122728/9a175fed-1767-4f97-b548-3d721e33f5bd)" width="45%" height="45%"> <br> 


## Resource Requirement and Limits
* 스케줄러가 항상 체크하여 포드가 갈 노드를 결정한다


<img src="https://github.com/m1ck2y/kubernetes-study/assets/155122728/feef47ba-1032-4ab7-b802-74aa82e27b99)" width="45%" height="45%"> <br>

<img src="https://github.com/m1ck2y/kubernetes-study/assets/155122728/da56ff73-9b76-451e-91e7-a223d860132b)" width="45%" height="45%"> <br>


<img src="https://github.com/m1ck2y/kubernetes-study/assets/155122728/c9fc10fe-78a2-474c-816f-454c0f2d25d3)" width="45%" height="45%"> <br>

### Resource 용량 표현
* CPU : 1, 0.1(100m) , 1m 이하는 안됨
* Memory : 256Mb(mebibyte), 268435456, 268M

<img src="https://github.com/m1ck2y/kubernetes-study/assets/155122728/0d373f9b-3176-4f9f-be3d-9e034565d81c)" width="25%" height="25%"> <br>

### Resource Limits


<img src="https://github.com/m1ck2y/kubernetes-study/assets/155122728/835823e9-736f-485c-a816-0afa194fa63f)" width="45%" height="45%"> <br>

* Exceed Limits
  * 포드가 지정된 한도 이상의 자원을 초과하면?
    * CPU 는 넘지 않도록 조정함
    * Memory 는 그렇지 않음, OOM (Out of Memory) 발생함

* Default Behavior
  * 쿠버네티스는 기본적으로 제한 설정이 없음 
 
<img src="https://github.com/m1ck2y/kubernetes-study/assets/155122728/a3c5e62e-8bb4-49ae-911c-c8881424ce2d)" width="45%" height="45%"> <br>
   
<img src="https://github.com/m1ck2y/kubernetes-study/assets/155122728/36a35d37-49e2-42f3-8b52-783f0184d462)" width="45%" height="45%"> <br>


* limit 설정 방법

<img src="https://github.com/m1ck2y/kubernetes-study/assets/155122728/684e2a4a-d09b-412b-b199-a8ac0e15c287)" width="45%" height="45%"> <br>

### Resource Quotas
* namespace 레벨

<img src="https://github.com/m1ck2y/kubernetes-study/assets/155122728/2c57785f-9adb-47ac-9878-7f8c13b11b68)" width="45%" height="45%"> <br>

---
모의테스트  

<img src="https://github.com/m1ck2y/kubernetes-study/assets/155122728/c6d63ef1-c0be-4ba1-80b9-67ef28f11251)" width="30%" height="30%"> <br>
<img src="https://github.com/m1ck2y/kubernetes-study/assets/155122728/1dd81d2b-967b-4294-95ca-d4b3af7b9a25)" width="45%" height="45%"> <br>
<img src="https://github.com/m1ck2y/kubernetes-study/assets/155122728/6196fde3-3967-4281-8d84-d99f0261c62e)" width="30%" height="30%"> <br>

    kubectl edit pod 수정 ==> /tmp/kubectl-edit-2005000544.yaml ==> --force -f 또는 기존 pod 삭제 후 apply

<img src="https://github.com/m1ck2y/kubernetes-study/assets/155122728/ba8490d5-035d-4d56-8c5c-a9a646267edc)" width="30%" height="30%"> <br>

<img src="https://github.com/m1ck2y/kubernetes-study/assets/155122728/2a43f1a5-bca2-49ba-9fd9-86bc4e12d99f)" width="45%" height="45%"> <br>

---

## Daemon Sets
* 노드마다 존재 , 실행  

<img src="https://github.com/m1ck2y/kubernetes-study/assets/155122728/8946b0b7-4b02-4eea-b51b-0ac5b13bd247)" width="45%" height="45%"> <br>

<img src="https://github.com/m1ck2y/kubernetes-study/assets/155122728/5181780b-1eb3-4b0c-af78-acdf0d08b0ef)" width="45%" height="45%"> <br>

<img src="https://github.com/m1ck2y/kubernetes-study/assets/155122728/b9397c9e-4d54-45bf-822c-88450a8c3178)" width="45%" height="45%"> <br>

<img src="https://github.com/m1ck2y/kubernetes-study/assets/155122728/d92babef-52f4-4d1a-abf9-471f5d949651)" width="45%" height="45%"> <br>

<img src="https://github.com/m1ck2y/kubernetes-study/assets/155122728/6c7d2c27-2c52-4a13-808c-7de97639e9b0)" width="45%" height="45%"> <br>

<img src="https://github.com/m1ck2y/kubernetes-study/assets/155122728/5b7cfde6-beac-498d-ac59-444d84138300)" width="45%" height="45%"> <br>

<img src="https://github.com/m1ck2y/kubernetes-study/assets/155122728/d170eb8e-e383-49d5-86fc-81a3bf952f8a)" width="45%" height="45%"> <br>


---
모의 테스트

namespace 에서 데몬셋 찾기

    kubectl get daemonsets -A

<img src="https://github.com/m1ck2y/kubernetes-study/assets/155122728/321668b5-3d22-46ad-911b-07e911276c74)" width="50%" height="50%"> <br>

<img src="https://github.com/m1ck2y/kubernetes-study/assets/155122728/d0fe2765-e843-4187-a6fe-e5a895bc0a34)" width="50%" height="50%"> <br>


How many node?


<img src="https://github.com/m1ck2y/kubernetes-study/assets/155122728/84ab9f80-d0fb-4b25-b9b3-c64773f8793d)" width="50%" height="50%"> <br>
What is image?


<img src="https://github.com/m1ck2y/kubernetes-study/assets/155122728/608ae0f3-3741-4a53-bf2e-6b53b5924327)" width="50%" height="50%"> <br>








namesapce 변경


    kubectl config set-context --current --namespace=<insert-namespace-name-here>

<img src="https://github.com/m1ck2y/kubernetes-study/assets/155122728/039a64d4-265c-47d8-b43e-1ddc67c923a2)" width="50%" height="50%"> <br>

<img src="https://github.com/m1ck2y/kubernetes-study/assets/155122728/b3b3fa31-a2e4-4ec2-a338-1e8839e0ffb8)" width="50%" height="50%"> <br>

<img src="https://github.com/m1ck2y/kubernetes-study/assets/155122728/fa2bf08f-7913-4bd1-b480-be6000351edf)" width="50%" height="50%"> <br>

<img src="https://github.com/m1ck2y/kubernetes-study/assets/155122728/b4b94191-26ee-4c1e-b324-554901cb7225)" width="50%" height="50%"> <br>

<img src="https://github.com/m1ck2y/kubernetes-study/assets/155122728/f1a40c4a-9b6b-4154-a16a-e4e9853df6c7)" width="50%" height="50%"> <br>

<img src="https://github.com/m1ck2y/kubernetes-study/assets/155122728/209ac716-5b80-4dea-a191-0fcc422f425d)" width="50%" height="50%"> <br>


DaemonSet 만들기

    kubectl create deployment elasticsearch -n kube-system --image=registry.k8s.io/fluentd-elasticsearch:1.20 --dry-run=client -o yaml > fluentd.yaml


    apiVersion: apps/v1
    kind: DaemonSet
    metadata:
      labels:
        app: elasticsearch
      name: elasticsearch
      namespace: kube-system
    spec:
      selector:
        matchLabels:
          app: elasticsearch
      template:
        metadata:
          labels:
            app: elasticsearch
        spec:
          containers:
          - image: registry.k8s.io/fluentd-elasticsearch:1.20
            name: fluentd-elasticsearch


<img src="https://github.com/m1ck2y/kubernetes-study/assets/155122728/c51d56bc-abca-4fbb-a0e2-fa2dae276771)" width="50%" height="50%"> <br>

---


## Static PODS

* kubelet을 설정하면 포드에 관한 정보를 저장하는 디렉토리에 포드 정의 파일 읽어 들임
  * kubelet 은 주기적으로 이 디렉토리에 파일을 확인하고 읽어 호스트에 Pod를 만듬   

![image](https://github.com/m1ck2y/kubernetes-study/assets/155122728/1f152a76-5330-410c-b6a5-a0c046f88bbb)
<img src="https://github.com/m1ck2y/kubernetes-study/assets/155122728/c9430433-ec15-497d-ace7-1a346d2decae)" width="50%" height="50%"> <br>

* kubeconfig 파일을 지정 할 수도 있음    
<img src="https://github.com/m1ck2y/kubernetes-study/assets/155122728/4aa06aad-f3b2-45fd-8dc6-c6c01f82ac81)" width="50%" height="50%"> <br>


* Use Case    

<img src="https://github.com/m1ck2y/kubernetes-study/assets/155122728/69b8fda9-42b9-4af5-b050-c53c27c58fcd)" width="50%" height="50%"> <br>
<img src="https://github.com/m1ck2y/kubernetes-study/assets/155122728/0cea6ad6-cebe-4bc8-a43f-829a9decc432)" width="50%" height="50%"> <br>
  * kubeadm 툴이 이렇게 설치함

*  Static Pods와  DaemonSets 차이    
<img src="https://github.com/m1ck2y/kubernetes-study/assets/155122728/8986debd-ec19-474d-ab4e-a37f413d1b92)" width="50%" height="50%"> <br>

---
모의테스트

* How many Static PODs : 이름으로 구분, yaml에서 소유자 정보 확인 
```
kube-system    etcd-controlplane                      1/1     Running   0          2m27s
kube-system    kube-apiserver-controlplane            1/1     Running   0          2m25s
kube-system    kube-controller-manager-controlplane   1/1     Running   0          2m28s
kube-system    kube-scheduler-controlplane            1/1     Running   0          2m29s
```

```
kube-system    etcd-controlplane                      1/1     Running   0          10m     192.13.141.6   controlplane
kube-system    kube-apiserver-controlplane            1/1     Running   0          10m     192.13.141.6   controlplane
kube-system    kube-controller-manager-controlplane   1/1     Running   0          10m     192.13.141.6   controlplane
kube-system    kube-scheduler-controlplane            1/1     Running   0          10m     192.13.141.6   controlplane
```
* yaml 파일에서 확인 방법 : 소유자 정보 확인 => kind: Node

```
kubectl get pod kube-apiservice-controlplane -n kube-system -o yaml

ownerReferences:
  - apiVersion: v1
    controller: true
    kind: Node
    name: controlplane

controlplane ~ ✖ kubectl get pod kube-flannel-ds-fwsb8 -n kube-flannel -o yaml
apiVersion: v1
kind: Pod
metadata:
  creationTimestamp: "2024-03-14T10:11:18Z"
  generateName: kube-flannel-ds-
  labels:
    app: flannel
    controller-revision-hash: c46b99f7f
    k8s-app: flannel
    pod-template-generation: "1"
    tier: node
  name: kube-flannel-ds-fwsb8
  namespace: kube-flannel
  ownerReferences:
  - apiVersion: apps/v1
    blockOwnerDeletion: true
    controller: true
    kind: DaemonSet
    name: kube-flannel-ds
```
![image](https://github.com/m1ck2y/kubernetes-study/assets/155122728/42143f72-e2c0-4636-8787-0c6d77d89b21)<br>

---



* Static pod 디렉토리 경로 확인
  * kubelet config    
![image](https://github.com/m1ck2y/kubernetes-study/assets/155122728/4f5baf49-2d47-4e7b-a0a1-9e3e2c9998db)<br>
![image](https://github.com/m1ck2y/kubernetes-study/assets/155122728/fa577f68-0b23-474e-8fb3-490adda957e6)<br>

```
controlplane /etc/kubernetes/manifests ➜  ls
etcd.yaml  kube-apiserver.yaml  kube-controller-manager.yaml  kube-scheduler.yaml
```
```
kubectl describe pod kube-apiserver-controlplane  -n kube-system
.
.
.
kube-apiserver:
    Container ID:  containerd://6675c0fedff87188f52998152c457683a135ed8ec5008d37f4ad04469487b9b4
    Image:         registry.k8s.io/kube-apiserver:v1.29.0
    Image ID:      registry.k8s.io/kube-apiserver@sha256:921d9d4cda40bd481283375d39d12b24f51281682ae41f6da47f69cb072643bc
```
* cat kube-apiserver.yaml    
![image](https://github.com/m1ck2y/kubernetes-study/assets/155122728/8aed8dc1-6573-4a60-986c-d09554b237fd)




```
Usage:
  kubectl run NAME --image=image [--env="key=value"] [--port=port] [--dry-run=server|client]
[--overrides=inline-json] [--command] -- [COMMAND] [args...] [options]

kubectl run static-busybox --image=busybox --dry-run=client -o=yaml --command -- sleep 1000 > static-busybox.yaml 


cat static-busybox.yaml
    
apiVersion: v1
kind: Pod
metadata:
  creationTimestamp: null
  labels:
    run: static-busybox
  name: static-busybox
spec:
  containers:
  - command:
    - sleep
    - "1000"
    image: busybox
    name: static-busybox
    resources: {}
  dnsPolicy: ClusterFirst
  restartPolicy: Always
status: {}


cp static-busybox.yaml /etc/kubernetes/manifests/
```
<img src="https://github.com/m1ck2y/kubernetes-study/assets/155122728/3ad0d1e5-9893-42d7-8611-ba68733364ef)" width="60%" height="60%"> <br>

```
vi /etc/kubernetes/manifests/static-busybox.yaml
```
<img src="https://github.com/m1ck2y/kubernetes-study/assets/155122728/47ea8021-849b-4745-a886-861b2ba6df09)" width="70%" height="70%"> <br>
<img src="https://github.com/m1ck2y/kubernetes-study/assets/155122728/679cdf36-3bcd-4b98-abc8-4666ef42a170)" width="70%" height="70%"> <br>




* Static Pod 위치 찾기
```
default        static-greenbox-node01                 1/1     Running   0          48s     10.244.1.2      node01     

cat /var/lib/kubelet/config.yaml
```
![image](https://github.com/m1ck2y/kubernetes-study/assets/155122728/75fb6c22-6826-4d1e-a211-a241ad522c07)

<img src="https://github.com/m1ck2y/kubernetes-study/assets/155122728/c4203afe-a244-4989-a169-8c593b2661e1)" width="30%" height="30%"> <br>
![image](https://github.com/m1ck2y/kubernetes-study/assets/155122728/91be21b7-fa50-47fd-aef7-44be0055e582)

```
node01 /etc/just-to-mess-with-you ➜  rm greenbox.yaml 
```
![image](https://github.com/m1ck2y/kubernetes-study/assets/155122728/c95f506f-7b79-4cb6-8fc4-d7ce57a2bf5a)


## Multiple Schedulers
<img src="https://github.com/m1ck2y/kubernetes-study/assets/155122728/d807517c-238a-4a87-b6a5-f8fe3462134d)" width="60%" height="60%"> <br>

* 이름이 달라야 한다     

<img src="https://github.com/m1ck2y/kubernetes-study/assets/155122728/7ad5d47f-c41a-42e1-be8e-832e43637b46)" width="60%" height="60%"> <br>
<img src="https://github.com/m1ck2y/kubernetes-study/assets/155122728/ccf365ea-373c-48b6-ba22-45fabc06342f)" width="60%" height="60%"> <br>

* 파드를 이용한 스케줄러 배포 

<img src="https://github.com/m1ck2y/kubernetes-study/assets/155122728/8d31ea60-b4fc-42dc-a2bd-3eef7b0bfaf3)" width="60%" height="60%"> <br>
<br>
>https://kubernetes.io/ko/docs/tasks/extend-kubernetes/configure-multiple-schedulers/
<br>

* 사용   
 
<img src="https://github.com/m1ck2y/kubernetes-study/assets/155122728/749f64b2-3a58-447a-92ac-018d4cf708de)" width="60%" height="60%"> <br>
<br>

* 이벤트 / 로그 확인    

<img src="https://github.com/m1ck2y/kubernetes-study/assets/155122728/d7416c06-49e8-46b0-ae09-e7c15e42f48b)" width="60%" height="60%"> <br>
<br>
<img src="https://github.com/m1ck2y/kubernetes-study/assets/155122728/a152f638-d09c-46f3-846c-e25676307877)" width="60%" height="60%"> <br>
<br>

---
모의 테스트

```
controlplane ~ ➜  kubectl get pod -A -o wide
NAMESPACE      NAME                                   READY   STATUS    RESTARTS   AGE     IP             NODE           NOMINATED NODE   READINESS GATES
kube-flannel   kube-flannel-ds-kfpqx                  1/1     Running   0          5m55s   192.13.138.9   controlplane   <none>           <none>
kube-system    coredns-69f9c977-z4rpl                 1/1     Running   0          5m54s   10.244.0.3     controlplane   <none>           <none>
kube-system    coredns-69f9c977-zsw26                 1/1     Running   0          5m54s   10.244.0.2     controlplane   <none>           <none>
kube-system    etcd-controlplane                      1/1     Running   0          6m6s    192.13.138.9   controlplane   <none>           <none>
kube-system    kube-apiserver-controlplane            1/1     Running   0          6m6s    192.13.138.9   controlplane   <none>           <none>
kube-system    kube-controller-manager-controlplane   1/1     Running   0          6m6s    192.13.138.9   controlplane   <none>           <none>
kube-system    kube-proxy-582cf                       1/1     Running   0          5m55s   192.13.138.9   controlplane   <none>           <none>
kube-system    kube-scheduler-controlplane            1/1     Running   0          6m6s    192.13.138.9   controlplane   <none>           <none>
```

```
kubectl describe pod kube-scheduler-controlplane -n kube-system

.
.
.
Containers:
  kube-scheduler:
    Container ID:  containerd://23dcb0358ba0f74665da47697ed5fc6df35971be2647be302f98400a26494b76
    Image:         registry.k8s.io/kube-scheduler:v1.29.0
    Image ID:      registry.k8s.io/kube-scheduler@sha256:5df310234e4f9463b15d166778d697830a51c0037ff28a1759daaad2d3cde991
```

```
cat my-scheduler.yaml
apiVersion: v1
kind: Pod
metadata:
  labels:
    run: my-scheduler
  name: my-scheduler
  namespace: kube-system
spec:
  serviceAccountName: my-scheduler
  containers:
  - command:
    - /usr/local/bin/kube-scheduler
    - --config=/etc/kubernetes/my-scheduler/my-scheduler-config.yaml
    image: <use-correct-image>
    livenessProbe:
      httpGet:
        path: /healthz
        port: 10259
        scheme: HTTPS
      initialDelaySeconds: 15
    name: kube-second-scheduler
    readinessProbe:
      httpGet:
        path: /healthz
        port: 10259
        scheme: HTTPS
    resources:
      requests:
        cpu: '0.1'
    securityContext:
      privileged: false
    volumeMounts:
      - name: config-volume
        mountPath: /etc/kubernetes/my-scheduler
  hostNetwork: false
  hostPID: false
  volumes:
    - name: config-volume
      configMap:
        name: my-scheduler-config
```

```
cat my-scheduler-config.yaml
apiVersion: kubescheduler.config.k8s.io/v1
kind: KubeSchedulerConfiguration
profiles:
  - schedulerName: my-scheduler
leaderElection:
  leaderElect: false
```

```
cat my-scheduler-configmap.yaml 
apiVersion: v1
data:
  my-scheduler-config.yaml: |
    apiVersion: kubescheduler.config.k8s.io/v1
    kind: KubeSchedulerConfiguration
    profiles:
      - schedulerName: my-scheduler
    leaderElection:
      leaderElect: false
kind: ConfigMap
metadata:
  creationTimestamp: null
  name: my-scheduler-config
  namespace: kube-system
```

```
kubectl get serviceaccount -n kube-system
NAME                                   SECRETS   AGE
attachdetach-controller                0         24m
bootstrap-signer                       0         24m
certificate-controller                 0         24m
clusterrole-aggregation-controller     0         24m
coredns                                0         24m
cronjob-controller                     0         24m
daemon-set-controller                  0         24m
default                                0         24m
deployment-controller                  0         24m
disruption-controller                  0         24m
endpoint-controller                    0         24m
endpointslice-controller               0         24m
endpointslicemirroring-controller      0         24m
ephemeral-volume-controller            0         24m
expand-controller                      0         24m
generic-garbage-collector              0         24m
horizontal-pod-autoscaler              0         24m
job-controller                         0         24m
kube-proxy                             0         24m
legacy-service-account-token-cleaner   0         24m
my-scheduler                           0         10m
namespace-controller                   0         24m
node-controller                        0         24m
persistent-volume-binder               0         24m
pod-garbage-collector                  0         24m
pv-protection-controller               0         24m
pvc-protection-controller              0         24m
replicaset-controller                  0         24m
replication-controller                 0         24m
resourcequota-controller               0         24m
root-ca-cert-publisher                 0         24m
service-account-controller             0         24m
service-controller                     0         24m
statefulset-controller                 0         24m
token-cleaner                          0         24m
ttl-after-finished-controller          0         24m
ttl-controller                         0         24m
```

<img src="https://github.com/m1ck2y/kubernetes-study/assets/155122728/ab32306d-1acc-4266-8364-32aba217f6ee)" width="50%" height="50%"> <br>

```
kubectl get clusterrolebinding
NAME                                                     ROLE                                                                               AGE
cluster-admin                                            ClusterRole/cluster-admin                                                          25m
flannel                                                  ClusterRole/flannel                                                                25m
kubeadm:cluster-admins                                   ClusterRole/cluster-admin                                                          25m
kubeadm:get-nodes                                        ClusterRole/kubeadm:get-nodes                                                      25m
kubeadm:kubelet-bootstrap                                ClusterRole/system:node-bootstrapper                                               25m
kubeadm:node-autoapprove-bootstrap                       ClusterRole/system:certificates.k8s.io:certificatesigningrequests:nodeclient       25m
kubeadm:node-autoapprove-certificate-rotation            ClusterRole/system:certificates.k8s.io:certificatesigningrequests:selfnodeclient   25m
kubeadm:node-proxier                                     ClusterRole/system:node-proxier                                                    25m
my-scheduler-as-kube-scheduler                           ClusterRole/system:kube-scheduler                                                  11m
my-scheduler-as-volume-scheduler                         ClusterRole/system:volume-scheduler                                                11m
system:basic-user                                        ClusterRole/system:basic-user                                                      25m
system:controller:attachdetach-controller                ClusterRole/system:controller:attachdetach-controller                              25m
system:controller:certificate-controller                 ClusterRole/system:controller:certificate-controller                               25m
system:controller:clusterrole-aggregation-controller     ClusterRole/system:controller:clusterrole-aggregation-controller                   25m
system:controller:cronjob-controller                     ClusterRole/system:controller:cronjob-controller                                   25m
system:controller:daemon-set-controller                  ClusterRole/system:controller:daemon-set-controller                                25m
system:controller:deployment-controller                  ClusterRole/system:controller:deployment-controller                                25m
system:controller:disruption-controller                  ClusterRole/system:controller:disruption-controller                                25m
system:controller:endpoint-controller                    ClusterRole/system:controller:endpoint-controller                                  25m
system:controller:endpointslice-controller               ClusterRole/system:controller:endpointslice-controller                             25m
system:controller:endpointslicemirroring-controller      ClusterRole/system:controller:endpointslicemirroring-controller                    25m
system:controller:ephemeral-volume-controller            ClusterRole/system:controller:ephemeral-volume-controller                          25m
system:controller:expand-controller                      ClusterRole/system:controller:expand-controller                                    25m
system:controller:generic-garbage-collector              ClusterRole/system:controller:generic-garbage-collector                            25m
system:controller:horizontal-pod-autoscaler              ClusterRole/system:controller:horizontal-pod-autoscaler                            25m
system:controller:job-controller                         ClusterRole/system:controller:job-controller                                       25m
system:controller:legacy-service-account-token-cleaner   ClusterRole/system:controller:legacy-service-account-token-cleaner                 25m
system:controller:namespace-controller                   ClusterRole/system:controller:namespace-controller                                 25m
system:controller:node-controller                        ClusterRole/system:controller:node-controller                                      25m
system:controller:persistent-volume-binder               ClusterRole/system:controller:persistent-volume-binder                             25m
system:controller:pod-garbage-collector                  ClusterRole/system:controller:pod-garbage-collector                                25m
system:controller:pv-protection-controller               ClusterRole/system:controller:pv-protection-controller                             25m
system:controller:pvc-protection-controller              ClusterRole/system:controller:pvc-protection-controller                            25m
system:controller:replicaset-controller                  ClusterRole/system:controller:replicaset-controller                                25m
system:controller:replication-controller                 ClusterRole/system:controller:replication-controller                               25m
system:controller:resourcequota-controller               ClusterRole/system:controller:resourcequota-controller                             25m
system:controller:root-ca-cert-publisher                 ClusterRole/system:controller:root-ca-cert-publisher                               25m
system:controller:route-controller                       ClusterRole/system:controller:route-controller                                     25m
system:controller:service-account-controller             ClusterRole/system:controller:service-account-controller                           25m
system:controller:service-controller                     ClusterRole/system:controller:service-controller                                   25m
system:controller:statefulset-controller                 ClusterRole/system:controller:statefulset-controller                               25m
system:controller:ttl-after-finished-controller          ClusterRole/system:controller:ttl-after-finished-controller                        25m
system:controller:ttl-controller                         ClusterRole/system:controller:ttl-controller                                       25m
system:coredns                                           ClusterRole/system:coredns                                                         25m
system:discovery                                         ClusterRole/system:discovery                                                       25m
system:kube-controller-manager                           ClusterRole/system:kube-controller-manager                                         25m
system:kube-dns                                          ClusterRole/system:kube-dns                                                        25m
system:kube-scheduler                                    ClusterRole/system:kube-scheduler                                                  25m
system:monitoring                                        ClusterRole/system:monitoring                                                      25m
system:node                                              ClusterRole/system:node                                                            25m
system:node-proxier                                      ClusterRole/system:node-proxier                                                    25m
system:public-info-viewer                                ClusterRole/system:public-info-viewer                                              25m
system:service-account-issuer-discovery                  ClusterRole/system:service-account-issuer-discovery                                25m
system:volume-scheduler                                  ClusterRole/system:volume-scheduler 
```

<img src="https://github.com/m1ck2y/kubernetes-study/assets/155122728/9ffd5f6d-e18c-46f8-80e8-d86e0518fbff)" width="60%" height="60%"> <br>
<br>

* configmap 만들기
```
controlplane ~ ➜  kubectl create configmap my-scheduler2-config --from-file=/root/my-scheduler-config.yaml  -n kube-system --dry-run=client -o yaml
apiVersion: v1
data:
  my-scheduler-config.yaml: |
    apiVersion: kubescheduler.config.k8s.io/v1
    kind: KubeSchedulerConfiguration
    profiles:
      - schedulerName: my-scheduler
    leaderElection:
      leaderElect: false
kind: ConfigMap
metadata:
  creationTimestamp: null
  name: my-scheduler2-config
  namespace: kube-system
```

<img src="https://github.com/m1ck2y/kubernetes-study/assets/155122728/5e21f246-5c1d-4407-a934-7bf18dbd73ac)" width="60%" height="60%"> <br>


* default kubernetes scheduler 동일 이미지 적용 : registry.k8s.io/kube-scheduler:v1.29.0  
```
controlplane ~ ➜  kubectl describe pod kube-scheduler-controlplane -n kube-system | grep Image:
    Image:         registry.k8s.io/kube-scheduler:v1.29.0
```
<img src="https://github.com/m1ck2y/kubernetes-study/assets/155122728/7a9eac4c-77b8-4432-98f0-bb45d85e87b7)" width="60%" height="60%"> <br>   
<img src="https://github.com/m1ck2y/kubernetes-study/assets/155122728/4eea4150-af30-4730-b11a-1f8f9dbc88f1)" width="60%" height="60%"> <br>
<br>

* scheduler 이용하여 파드 만들기 

<img src="https://github.com/m1ck2y/kubernetes-study/assets/155122728/afd2c43b-0cc4-4eee-aa19-6788083afc80)" width="20%" height="20%"> <br>

---

## Scheduler Profile
* Scheduling Queue -> Filtering -> Scoring -> Binding    
<img src="https://github.com/m1ck2y/kubernetes-study/assets/155122728/a7bc3020-6c1c-4251-88e6-be77cb4685d0)" width="50%" height="50%"> <br>
<img src="https://github.com/m1ck2y/kubernetes-study/assets/155122728/d08f6c61-0e4b-485b-8c1f-55cda33cbbfa)" width="50%" height="50%"> <br>
<img src="https://github.com/m1ck2y/kubernetes-study/assets/155122728/e7aae3fc-59c5-424c-9bec-401f14807c1c)" width="50%" height="50%"> <br>
<img src="https://github.com/m1ck2y/kubernetes-study/assets/155122728/8e3b2856-e66e-4272-aaad-37b7676d0900)" width="50%" height="50%"> <br>

* Scheduling Plugins    
<img src="https://github.com/m1ck2y/kubernetes-study/assets/155122728/c88f7b42-0867-4b57-8bda-510f43700df8)" width="50%" height="50%"> <br>
<img src="https://github.com/m1ck2y/kubernetes-study/assets/155122728/60afa82b-8792-40ed-99da-dcefa576f89e)" width="50%" height="50%"> <br>
<img src="https://github.com/m1ck2y/kubernetes-study/assets/155122728/ca11ab0c-db3c-4fbb-b81f-5a84edee6481)" width="50%" height="50%"> <br>

* Extension Pints    
<img src="https://github.com/m1ck2y/kubernetes-study/assets/155122728/36198d24-db30-44c2-99da-643f0340df97)" width="50%" height="50%"> <br>


* Scheduler Profiles    
  * 서로 다른 스케줄러 프로파일을 어떻게 다르게 구성할까요?    
<img src="https://github.com/m1ck2y/kubernetes-study/assets/155122728/f4f49cf6-6ab0-4968-a0c3-c5727ef78e96)" width="50%" height="50%"> <br>
<img src="https://github.com/m1ck2y/kubernetes-study/assets/155122728/d83a496f-444d-4608-94bc-5343091dddde)" width="50%" height="50%"> <br>
 
## 참조

> https://github.com/kubernetes/community/blob/master/contributors/devel/sig-scheduling/scheduling_code_hierarchy_overview.md
> https://kubernetes.io/blog/2017/03/advanced-scheduling-in-kubernetes/
> https://jvns.ca/blog/2017/07/27/how-does-the-kubernetes-scheduler-work/
> https://stackoverflow.com/questions/28857993/how-does-kubernetes-scheduler-work





































