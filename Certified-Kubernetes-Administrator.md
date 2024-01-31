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
![image](https://github.com/m1ck2y/kubernetes-study/assets/155122728/656464ce-48a6-4a91-8a3f-dce878df3d2f)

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
  * metadata
      name: myapp-pod
      labels:
        app: myapp
        type: front-end    # 향후 포드 필터링 가능
  * spec 
      containers:
        - name: nginx-container
          image: nginx

  kubectl create -f pod-definition.yaml      


![image](https://github.com/m1ck2y/kubernetes-study/assets/155122728/751a68e3-a18d-4bfa-96b6-77d8068541dc)




 







