# 1. kubeadm 으로 설치하기
 ![image](https://github.com/m1ck2y/kubernetes-study/assets/155122728/6b197de3-0be8-4bb3-8b70-1d3738d79010)
## 1-1 구성 절차

### 1-1-1) VM 환경 구성
    M - W - W
  ![image](https://github.com/m1ck2y/kubernetes-study/assets/155122728/f14220e6-7447-42db-bb22-edf13bba5af7)
  ![image](https://github.com/m1ck2y/kubernetes-study/assets/155122728/f87d1eb9-a3db-4ea3-afe4-52e9b933bec0)
 
### 1-1-2) 컨테이너 런타임 설치
  - containerD
    ![image](https://github.com/m1ck2y/kubernetes-study/assets/155122728/afecdf54-5574-45b1-babc-5aec211e28df)
  - 참고 : https://kubernetes.io/ko/docs/setup/production-environment/container-runtimes/
   <br>
   a. IPv4를 포워딩하여 iptables가 브리지된 트래픽을 보게 하기 :   모든 노드에 적용
   
```
cat <<EOF | sudo tee /etc/modules-load.d/k8s.conf
overlay
br_netfilter
EOF

sudo modprobe overlay
sudo modprobe br_netfilter

# 필요한 sysctl 파라미터를 설정하면, 재부팅 후에도 값이 유지된다.
cat <<EOF | sudo tee /etc/sysctl.d/k8s.conf
net.bridge.bridge-nf-call-iptables  = 1
net.bridge.bridge-nf-call-ip6tables = 1
net.ipv4.ip_forward                 = 1
EOF

# 재부팅하지 않고 sysctl 파라미터 적용하기
sudo sysctl --system
```

b. 모듈 적용 확인 
```
 lsmod | grep br_netfilter
 lsmod | grep overlay
```


c. containd

참고 : https://github.com/containerd/containerd/blob/main/docs/getting-started.md

 * Option 2: From apt-get or dnf
   * Ubuntu
     * https://docs.docker.com/engine/install/ubuntu/
      * Install using the apt repository
        1) Set up Docker's apt repository.
        2) Install the Docker packages
        3) Verify that the Docker Engine installation is successful by running the hello-world image
  * cgroup driver 섹션 확인
    * 두 가지의 cgroup 드라이버가 이용 가능
       * cgroupfs
       * systemd
    * cgroupfs 드라이버는 kubelet의 기본 cgroup 드라이버
      * systemd를 cgroup 드라이버로 사용하기 위해서는, KubeletConfiguration를 수정하여 cgroupDriver 옵션을 systemd로 지정

### 1-1-3) kubeadm 관리자 툴 설치
 ![image](https://github.com/m1ck2y/kubernetes-study/assets/155122728/b3502aeb-a338-4586-aaba-593886fb2013)
 - 참고 
    https://kubernetes.io/ko/docs/setup/production-environment/tools/kubeadm/install-kubeadm/

 * kubeadm,  kubelet 및 kubectl 설치
   * 버전에 대해 체크 필수!!!

    ![image](https://github.com/m1ck2y/kubernetes-study/assets/155122728/d7653ddd-c2de-4f52-8c88-a279c50bfe6a)

### 1-1-4) Master 서버 초기화
 ![image](https://github.com/m1ck2y/kubernetes-study/assets/155122728/02217127-9596-4bd5-8d91-ecf10a18d2fc)

참고 : https://kubernetes.io/docs/setup/production-environment/tools/kubeadm/create-cluster-kubeadm/
* 사전 체크

    ![image](https://github.com/m1ck2y/kubernetes-study/assets/155122728/11cd65b9-4e88-4c3d-8c66-1e9f025f7512)

* Initializing your contron-plane node
  * kubeadm init
    
   ![image](https://github.com/m1ck2y/kubernetes-study/assets/155122728/20773fa2-bccd-473e-8af7-7c50599a2528)
   
   ![image](https://github.com/m1ck2y/kubernetes-study/assets/155122728/4c3ba04b-572b-4e0e-838b-bf86c936565b)
  
  * 관리자 접속 환경 설정
    
   ![image](https://github.com/m1ck2y/kubernetes-study/assets/155122728/822d83cf-15e5-4c0c-8a51-c78173da519a)

  

### 1-1-5) 네트워킹 설정
 ![image](https://github.com/m1ck2y/kubernetes-study/assets/155122728/230e76c5-a25c-421c-9a25-26c84b80fb51)
 ![image](https://github.com/m1ck2y/kubernetes-study/assets/155122728/ef4a16b1-4b8f-4879-b5df-1c43cddc3197)
* https://kubernetes.io/ko/docs/concepts/cluster-administration/addons/
 
   ![image](https://github.com/m1ck2y/kubernetes-study/assets/155122728/b0f15632-8c5f-48e8-a246-0a52fd3542ef)
    * https://www.weave.works/docs/net/latest/kubernetes/kube-addon/
```
kubectl apply -f https://github.com/weaveworks/weave/releases/download/v2.8.1/weave-daemonset-k8s.yaml
```     


   * 설정시 파드 대역 설정 정보 확인 <br> 
    
       ![image](https://github.com/m1ck2y/kubernetes-study/assets/155122728/a8715fe1-7e5e-4e30-bc10-38b19e337157)

       ![image](https://github.com/m1ck2y/kubernetes-study/assets/155122728/239d1a32-5a3a-40ef-974c-ccc8db01a457)



### 1-1-8) 워커 노드 조인

   ![image](https://github.com/m1ck2y/kubernetes-study/assets/155122728/f1bffaed-50c9-44fd-ac30-469829e06181)

   
   ![image](https://github.com/m1ck2y/kubernetes-study/assets/155122728/b865e89f-f59f-4313-bfcb-ab75c3af848b)


# 2. Minikube
![image](https://github.com/m1ck2y/kubernetes-study/assets/155122728/c06c8529-bb8d-4047-bad9-fb56c4b9e0c9)
![image](https://github.com/m1ck2y/kubernetes-study/assets/155122728/369f48c9-19ea-4ba9-8264-a56d0cc98f7f)


   
