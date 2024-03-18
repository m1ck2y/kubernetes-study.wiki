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













