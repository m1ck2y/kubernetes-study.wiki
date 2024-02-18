# Scheduling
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


# Labels & Selector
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

    controlplane ~ ✖ kubectl get pod -l env=dev
    NAME          READY   STATUS    RESTARTS   AGE
    app-1-dk8mq   1/1     Running   0          4m28s
    db-1-zs5fl    1/1     Running   0          4m28s
    db-1-m65rh    1/1     Running   0          4m28s
    app-1-rpbpk   1/1     Running   0          4m28s
    db-1-vtzz9    1/1     Running   0          4m28s
    app-1-d2bdl   1/1     Running   0          4m28s
    db-1-szxn6    1/1     Running   0          4m28s

bu=finance

    controlplane ~ ➜  kubectl get pod -l bu=finance
    NAME          READY   STATUS    RESTARTS   AGE
    db-2-5fkzc    1/1     Running   0          6m14s
    app-1-dk8mq   1/1     Running   0          6m14s
    app-1-rpbpk   1/1     Running   0          6m14s
    app-1-d2bdl   1/1     Running   0          6m14s
    app-1-zzxdf   1/1     Running   0          6m14s
    auth          1/1     Running   0          6m14s

How many objects are in the prod environment including PODs, ReplicaSets and any other objects?

    controlplane ~ ➜  kubectl get pod -l bu=finance -o wide
    NAME          READY   STATUS    RESTARTS   AGE    IP           NODE           NOMINATED NODE   READINESS GATES
    app-1-zzxdf   1/1     Running   0          2m5s   10.42.0.18   controlplane   <none>           <none>
    db-2-qmz77    1/1     Running   0          2m6s   10.42.0.17   controlplane   <none>           <none>
    app-1-kgjn6   1/1     Running   0          2m6s   10.42.0.12   controlplane   <none>           <none>
    app-1-8ctnl   1/1     Running   0          2m6s   10.42.0.11   controlplane   <none>           <none>
    app-1-fpxvj   1/1     Running   0          2m6s   10.42.0.10   controlplane   <none>           <none>
    auth          1/1     Running   0          2m6s   10.42.0.16   controlplane   <none>           <none>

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


    controlplane ~ ➜  kubectl get pod -l env=prod
    NAME          READY   STATUS    RESTARTS   AGE
    db-2-5fkzc    1/1     Running   0          20m
    app-2-ptnqz   1/1     Running   0          20m
    app-1-zzxdf   1/1     Running   0          20m
    auth          1/1     Running   0          20m

    controlplane ~ ➜  kubectl get pod -l bu=finance
    NAME          READY   STATUS    RESTARTS   AGE
    db-2-5fkzc    1/1     Running   0          20m
    app-1-dk8mq   1/1     Running   0          20m
    app-1-rpbpk   1/1     Running   0          20m
    app-1-d2bdl   1/1     Running   0          20m
    app-1-zzxdf   1/1     Running   0          20m
    auth          1/1     Running   0          20m

    controlplane ~ ➜  kubectl get pod -l tier=frontend
    NAME          READY   STATUS    RESTARTS   AGE
    app-2-ptnqz   1/1     Running   0          20m
    app-1-dk8mq   1/1     Running   0          20m
    app-1-rpbpk   1/1     Running   0          20m
    app-1-d2bdl   1/1     Running   0          20m
    app-1-zzxdf   1/1     Running   0          20m







---
































































