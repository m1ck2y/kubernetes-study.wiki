# 1. kubeadm 으로 설치하기
![image](https://github.com/m1ck2y/kubernetes-study/assets/155122728/6b197de3-0be8-4bb3-8b70-1d3738d79010)
A. 구성 절차
1) VM 환경 구성
    M - W - W
![image](https://github.com/m1ck2y/kubernetes-study/assets/155122728/f14220e6-7447-42db-bb22-edf13bba5af7)

2) 컨테이너 런타임 설치
  - containerD
![image](https://github.com/m1ck2y/kubernetes-study/assets/155122728/afecdf54-5574-45b1-babc-5aec211e28df)
  - 참고 : https://kubernetes.io/ko/docs/setup/production-environment/container-runtimes/
   <br>
   a. IPv4를 포워딩하여 iptables가 브리지된 트래픽을 보게 하기

![image](https://github.com/m1ck2y/kubernetes-study/assets/155122728/29795337-60f6-4861-9e87-7b8a02aea19c)


# 재부팅하지 않고 sysctl 파라미터 적용하기
sudo sysctl --system
     



3) kubeadm 관리자 툴 설치
![image](https://github.com/m1ck2y/kubernetes-study/assets/155122728/b3502aeb-a338-4586-aaba-593886fb2013)
 - 참고 
    https://kubernetes.io/ko/docs/setup/production-environment/tools/kubeadm/install-kubeadm/
4) Master 서버 초기화
![image](https://github.com/m1ck2y/kubernetes-study/assets/155122728/02217127-9596-4bd5-8d91-ecf10a18d2fc)

5) 네트워킹 설정
![image](https://github.com/m1ck2y/kubernetes-study/assets/155122728/230e76c5-a25c-421c-9a25-26c84b80fb51)


6) 워커 노드 조인

![image](https://github.com/m1ck2y/kubernetes-study/assets/155122728/f1bffaed-50c9-44fd-ac30-469829e06181)



   
