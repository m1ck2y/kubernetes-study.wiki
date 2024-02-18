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



































































