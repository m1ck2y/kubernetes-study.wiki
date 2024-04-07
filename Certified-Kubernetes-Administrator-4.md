# Application Lifecycle Management
### Rollout and Versioning    

<img src="https://github.com/m1ck2y/kubernetes-study/assets/155122728/448a8e88-9d08-4d7e-b86e-5417efed5f4f" width="70%" height="70%"> <br>

### Rollout Command    
<img src="https://github.com/m1ck2y/kubernetes-study/assets/155122728/41a0c1ea-7441-4bc7-926c-7fe7e8cbf5c8" width="70%" height="70%"> <br>



### Deployment Strategy    
* Rolling Update default strategy    

<img src="https://github.com/m1ck2y/kubernetes-study/assets/155122728/85c0fe3c-43ab-40bc-984a-681d4bbf4a7b" width="70%" height="70%"> <br>

### 적용 방법    
<img src="https://github.com/m1ck2y/kubernetes-study/assets/155122728/f4e4de8b-abfb-4081-95d9-b96a7eba15f5" width="70%" height="70%"> <br>

### 비교     

<img src="https://github.com/m1ck2y/kubernetes-study/assets/155122728/5a76c9f8-de45-4d8b-b6bc-8a2a64ee71fb" width="70%" height="70%"> <br>

### Upgrades    
<img src="https://github.com/m1ck2y/kubernetes-study/assets/155122728/ead6abb0-f21b-4ce5-af53-ad771005204a" width="70%" height="70%"> <br>

### Rollback    
<img src="https://github.com/m1ck2y/kubernetes-study/assets/155122728/d294b81f-8ae9-4272-a2f7-0f022a6bd64d" width="70%" height="70%"> <br>

### 요약    

<img src="https://github.com/m1ck2y/kubernetes-study/assets/155122728/bb0cd70e-98ed-41db-be01-9cd1370ae2c9" width="70%" height="70%"> <br>


---
모의테스트

```
controlplane ~ ➜  kubectl get pod
NAME                       READY   STATUS    RESTARTS   AGE
frontend-685dfcc44-kpcd7   1/1     Running   0          32s
frontend-685dfcc44-ntqn8   1/1     Running   0          32s
frontend-685dfcc44-dznss   1/1     Running   0          32s
frontend-685dfcc44-vp5ll   1/1     Running   0          32s
```

```
controlplane ~ ➜  cat curl-test.sh 
for i in {1..35}; do
   kubectl exec --namespace=kube-public curl -- sh -c 'test=`wget -qO- -T 2  http://webapp-service.default.svc.cluster.local:8080/info 2>&1` && echo "$test OK" || echo "Failed"';
   echo ""
done
```
```
controlplane ~ ➜  ./curl-test.sh 
Hello, Application Version: v1 ; Color: blue OK
Hello, Application Version: v1 ; Color: blue OK
Hello, Application Version: v1 ; Color: blue OK
Hello, Application Version: v1 ; Color: blue OK
.
.
.
```

```
controlplane ~ ➜  kubectl get all 
NAME                           READY   STATUS    RESTARTS   AGE
pod/frontend-685dfcc44-kpcd7   1/1     Running   0          4m12s
pod/frontend-685dfcc44-ntqn8   1/1     Running   0          4m12s
pod/frontend-685dfcc44-dznss   1/1     Running   0          4m12s
pod/frontend-685dfcc44-vp5ll   1/1     Running   0          4m12s

NAME                     TYPE        CLUSTER-IP     EXTERNAL-IP   PORT(S)          AGE
service/kubernetes       ClusterIP   10.43.0.1      <none>        443/TCP          9m15s
service/webapp-service   NodePort    10.43.43.194   <none>        8080:30080/TCP   4m12s

NAME                       READY   UP-TO-DATE   AVAILABLE   AGE
deployment.apps/frontend   4/4     4            4           4m12s

NAME                                 DESIRED   CURRENT   READY   AGE
replicaset.apps/frontend-685dfcc44   4         4         4       4m12s
```

```
controlplane ~ ➜  kubectl describe deployments.apps frontend 
Name:                   frontend
Namespace:              default
CreationTimestamp:      Mon, 18 Mar 2024 14:08:23 +0000
Labels:                 <none>
Annotations:            deployment.kubernetes.io/revision: 1
Selector:               name=webapp
Replicas:               4 desired | 4 updated | 4 total | 4 available | 0 unavailable
StrategyType:           RollingUpdate
MinReadySeconds:        20
RollingUpdateStrategy:  25% max unavailable, 25% max surge
```

```
controlplane ~ ✖ kubectl describe pod/frontend-685dfcc44-vp5ll
Name:             frontend-685dfcc44-vp5ll
Namespace:        default
Priority:         0
Service Account:  default
Node:             controlplane/192.31.39.9
Start Time:       Mon, 18 Mar 2024 14:08:23 +0000
Labels:           name=webapp
                  pod-template-hash=685dfcc44
Annotations:      <none>
Status:           Running
IP:               10.42.0.10
IPs:
  IP:           10.42.0.10
Controlled By:  ReplicaSet/frontend-685dfcc44
Containers:
  simple-webapp:
    Container ID:   containerd://022aa742fb6dbfcd4c109f115fc863c138fd1fd471cd7bcca0165eb6f8316e7b
    Image:          kodekloud/webapp-color:v1
```

```
controlplane ~ ✖ kubectl logs deployments/frontend
Found 4 pods, using pod/frontend-685dfcc44-kpcd7
 This is a sample web application that displays a colored background. 
 A color can be specified in two ways. 

 1. As a command line argument with --color as the argument. Accepts one of red,green,blue,blue2,pink,darkblue 
 2. As an Environment variable APP_COLOR. Accepts one of red,green,blue,blue2,pink,darkblue 
 3. If none of the above then a random color is picked from the above list. 
 Note: Command line argument precedes over environment variable.


No Command line argument. Color from environment variable =blue
 * Serving Flask app "app" (lazy loading)
 * Environment: production
   WARNING: Do not use the development server in a production environment.
   Use a production WSGI server instead.
 * Debug mode: off
 * Running on http://0.0.0.0:8080/ (Press CTRL+C to quit)
10.42.0.1 - - [18/Mar/2024 14:09:15] "GET / HTTP/1.1" 200 -
10.42.0.1 - - [18/Mar/2024 14:09:25] "GET / HTTP/1.1" 200 -
10.42.0.9 - - [18/Mar/2024 14:10:55] "GET /info HTTP/1.1" 200 -
10.42.0.9 - - [18/Mar/2024 14:10:56] "GET /info HTTP/1.1" 200 -
10.42.0.9 - - [18/Mar/2024 14:10:57] "GET /info HTTP/1.1" 200 -
10.42.0.9 - - [18/Mar/2024 14:10:57] "GET /info HTTP/1.1" 200 -
10.42.0.9 - - [18/Mar/2024 14:10:59] "GET /info HTTP/1.1" 200 -
10.42.0.9 - - [18/Mar/2024 14:11:00] "GET /info HTTP/1.1" 200 -
10.42.0.9 - - [18/Mar/2024 14:11:01] "GET /info HTTP/1.1" 200 -
```

```
controlplane ~ ✖ kubectl logs frontend-685dfcc44-vp5ll
 This is a sample web application that displays a colored background. 
 A color can be specified in two ways. 

 1. As a command line argument with --color as the argument. Accepts one of red,green,blue,blue2,pink,darkblue 
 2. As an Environment variable APP_COLOR. Accepts one of red,green,blue,blue2,pink,darkblue 
 3. If none of the above then a random color is picked from the above list. 
 Note: Command line argument precedes over environment variable.


No Command line argument. Color from environment variable =blue
 * Serving Flask app "app" (lazy loading)
 * Environment: production
   WARNING: Do not use the development server in a production environment.
   Use a production WSGI server instead.
 * Debug mode: off
 * Running on http://0.0.0.0:8080/ (Press CTRL+C to quit)
10.42.0.1 - - [18/Mar/2024 14:09:23] "GET / HTTP/1.1" 200 -
10.42.0.1 - - [18/Mar/2024 14:09:24] "GET / HTTP/1.1" 200 -
10.42.0.9 - - [18/Mar/2024 14:10:54] "GET /info HTTP/1.1" 200 -
10.42.0.9 - - [18/Mar/2024 14:10:55] "GET /info HTTP/1.1" 200 -
10.42.0.9 - - [18/Mar/2024 14:10:55] "GET /info HTTP/1.1" 200 -
10.42.0.9 - - [18/Mar/2024 14:10:56] "GET /info HTTP/1.1" 200 -
10.42.0.9 - - [18/Mar/2024 14:10:57] "GET /info HTTP/1.1" 200 -
10.42.0.9 - - [18/Mar/2024 14:10:58] "GET /info HTTP/1.1" 200 -
10.42.0.9 - - [18/Mar/2024 14:10:58] "GET /info HTTP/1.1" 200 -
10.42.0.9 - - [18/Mar/2024 14:10:59] "GET /info HTTP/1.1" 200 -
10.42.0.9 - - [18/Mar/2024 14:10:59] "GET /info HTTP/1.1" 200 -
10.42.0.9 - - [18/Mar/2024 14:11:00] "GET /info HTTP/1.1" 200 -
10.42.0.9 - - [18/Mar/2024 14:11:00] "GET /info HTTP/1.1" 200 -
10.42.0.9 - - [18/Mar/2024 14:11:01] "GET /info HTTP/1.1" 200 -
```

```
Usage:
  kubectl set image (-f FILENAME | TYPE NAME) CONTAINER_NAME_1=CONTAINER_IMAGE_1 ...
CONTAINER_NAME_N=CONTAINER_IMAGE_N [options]

kubectl set image deployment/nginx busybox=busybox nginx=nginx:1.9.1
```

```
controlplane ~ ➜  kubectl set image deployment/frontend simple-webapp=kodekloud/webapp-color:v2 
deployment.apps/frontend image updated

controlplane ~ ➜ kubectl describe deployments.apps
.
.
  Containers:
   simple-webapp:
    Image:        kodekloud/webapp-color:v2
    Port:         8080/TCP
    Host Port:    0/TCP
    Environment:  <none>
    Mounts:       <none>
  Volumes:        <none>
Conditions:
  Type           Status  Reason
  ----           ------  ------
  Available      True    MinimumReplicasAvailable
  Progressing    True    ReplicaSetUpdated
OldReplicaSets:  frontend-685dfcc44 (1/1 replicas created)
NewReplicaSet:   frontend-dbb8f4b47 (4/4 replicas created)
Events:
  Type    Reason             Age   From                   Message
  ----    ------             ----  ----                   -------
  Normal  ScalingReplicaSet  17m   deployment-controller  Scaled up replica set frontend-685dfcc44 to 4
  Normal  ScalingReplicaSet  33s   deployment-controller  Scaled up replica set frontend-dbb8f4b47 to 1
  Normal  ScalingReplicaSet  32s   deployment-controller  Scaled down replica set frontend-685dfcc44 to 3 from 4
  Normal  ScalingReplicaSet  32s   deployment-controller  Scaled up replica set frontend-dbb8f4b47 to 2 from 1
  Normal  ScalingReplicaSet  10s   deployment-controller  Scaled down replica set frontend-685dfcc44 to 1 from 3
  Normal  ScalingReplicaSet  10s   deployment-controller  Scaled up replica set frontend-dbb8f4b47 to 4 from 2
```

```
controlplane ~ ➜  ./curl-test.sh 
Hello, Application Version: v2 ; Color: green OK
Hello, Application Version: v2 ; Color: green OK
Hello, Application Version: v2 ; Color: green OK
.
.
```

```
apiVersion: apps/v1
kind: Deployment
metadata:
  annotations:
    deployment.kubernetes.io/revision: "2"
  creationTimestamp: "2024-03-18T14:08:23Z"
  generation: 2
  name: frontend
  namespace: default
  resourceVersion: "1258"
  uid: 777b08d1-fe3e-4d6e-9947-8681b183d748
spec:
  minReadySeconds: 20
  progressDeadlineSeconds: 600
  replicas: 4
  revisionHistoryLimit: 10
  selector:
    matchLabels:
      name: webapp
  strategy:
    rollingUpdate:
      maxSurge: 25%
      maxUnavailable: 25%
    type: RollingUpdate
```

```
controlplane ~ ➜  kubectl describe deployments.apps 
Name:               frontend
Namespace:          default
CreationTimestamp:  Mon, 18 Mar 2024 14:08:23 +0000
Labels:             <none>
Annotations:        deployment.kubernetes.io/revision: 2
Selector:           name=webapp
Replicas:           4 desired | 4 updated | 4 total | 4 available | 0 unavailable
StrategyType:       Recreate
```

```
controlplane ~ ➜  kubectl set image deployment/frontend simple-webapp=kodekloud/webapp-color:v3
deployment.apps/frontend image updated
```


```
controlplane ~ ➜  kubectl describe deployments.apps 

Name:               frontend
Namespace:          default
CreationTimestamp:  Mon, 18 Mar 2024 14:08:23 +0000
Labels:             <none>
Annotations:        deployment.kubernetes.io/revision: 3
Selector:           name=webapp
Replicas:           4 desired | 4 updated | 4 total | 4 available | 0 unavailable
StrategyType:       Recreate
.
.
.
Events:
  Type    Reason             Age    From                   Message
  ----    ------             ----   ----                   -------
  Normal  ScalingReplicaSet  34m    deployment-controller  Scaled up replica set frontend-685dfcc44 to 4
  Normal  ScalingReplicaSet  17m    deployment-controller  Scaled up replica set frontend-dbb8f4b47 to 1
  Normal  ScalingReplicaSet  17m    deployment-controller  Scaled down replica set frontend-685dfcc44 to 3 from 4
  Normal  ScalingReplicaSet  17m    deployment-controller  Scaled up replica set frontend-dbb8f4b47 to 2 from 1
  Normal  ScalingReplicaSet  16m    deployment-controller  Scaled down replica set frontend-685dfcc44 to 1 from 3
  Normal  ScalingReplicaSet  16m    deployment-controller  Scaled up replica set frontend-dbb8f4b47 to 4 from 2
  Normal  ScalingReplicaSet  16m    deployment-controller  Scaled down replica set frontend-685dfcc44 to 0 from 1
  Normal  ScalingReplicaSet  2m13s  deployment-controller  Scaled down replica set frontend-dbb8f4b47 to 0 from 4
  Normal  ScalingReplicaSet  101s   deployment-controller  Scaled up replica set frontend-7d9ccf9966 to 4
```

```
controlplane ~ ➜  ./curl-test.sh 
Hello, Application Version: v3 ; Color: red OK
Hello, Application Version: v3 ; Color: red OK
Hello, Application Version: v3 ; Color: red OK
Hello, Application Version: v3 ; Color: red OK
.
.
.
```
---

### Configure Applications
 * Configuring applications comprises of understanding the following concepts:
    * Configuring Command and Arguments on applications
    * Configuring Environment Variables
    * Configuring Secrets

### Application Commands
* Ubuntu 이미지 사용 예시    
<img src="https://github.com/m1ck2y/kubernetes-study/assets/155122728/fbcd5d6c-0c59-4e52-b604-9c8dd46b5800" width="70%" height="70%"> <br>
<br><br>
<img src="https://github.com/m1ck2y/kubernetes-study/assets/155122728/d89fa67f-a6d3-469f-a64a-bfca1528c46c" width="70%" height="70%"> <br>

  * 컨테이너는 그 안의 과정이 살아 있어야만 살 수 있음
  * 컨테이너 안의 웹 서비스가 멈추거나 충돌하면 컨테이너는 나감
  * 컨테이너 내에서 실행되는 프로세스는 누가 정의하는가?
  * Docker 파일의 CMD    
<img src="https://github.com/m1ck2y/kubernetes-study/assets/155122728/3c8cbd10-918e-414f-b836-629c0eaf6e33" width="70%" height="70%"> <br>

  * Ubuntu 에서의 컨테이너 실행    
<img src="https://github.com/m1ck2y/kubernetes-study/assets/155122728/e96b93e4-8d7d-4805-bf12-26d0401c8588" width="50%" height="50%"> <br>


  * Docker를 실행하는 Ubuntu 명령을 실행하고 슬립 5 명령은 추가 옵션으로 실행
  * 이렇게 하면 컨테이너가 작동할 때 수면 프로그램을 실행하고 5초만 기다렸다가 나감    
<img src="https://github.com/m1ck2y/kubernetes-study/assets/155122728/da0b6b5b-d7ba-41fb-91b3-70869db71286" width="50%" height="50%"> <br>

  * 변화를 어떻게 영구적으로 만들려면?
  * 기본 Ubuntu 이미지로부터 고유 이미지를 생성하고 새 명령을 명시
  * 명령을 지정하는 방법
    * 셸 양식이나 JSON 배열 포맷,  JSON 배열 포맷에서 지정할 때 배열의 첫 번째 요소가 실행 가능해야 함        
<img src="https://github.com/m1ck2y/kubernetes-study/assets/155122728/ae62a048-6239-4ae1-a60c-e38c48d8e6f8" width="60%" height="60%"> <br>
    * Docker 실행 명령을 실행 : CMD 지시 사항에 따라 커맨드라인 매개 변수가 완전히 바
    * 진입점 명령 :  커맨드라인 매개 변수가 추가   
      * 슬리퍼 이미지 명령어를 추가하지 않고 실행하면 그 다음 시작 명령은 그냥 잠자는 거로 오류가 생김    
<img src="https://github.com/m1ck2y/kubernetes-study/assets/155122728/157542c8-3901-4d50-ad65-99ad1b6fd6a0" width="60%" height="60%"> <br>
    * 명령줄에 명시되지 않은 명령에 대한 기본 값을 어떻게 구성할까?
     * 진입점과 명령어를 모두 사용
       * 진입점 명령에 명령 명령이 추가
       * 매개 변수를 지정하지 않았다면 명령 명령을 무효화
       * 이걸 위해서는 진입점과 명령 지시를 항상 JSON 포맷으로 지정해야 함    
       * 런타임 동안 진입점을 수정하고 싶다면 Docker 실행 명령에서 진입 지점 옵션을 사용해 재정의할 수 있음    
<img src="https://github.com/m1ck2y/kubernetes-study/assets/155122728/6c04234e-d3a7-4761-b065-6ec874b375c7" width="60%" height="60%"> <br>

### Application - Command & Arguments  : 쿠버네테스의 명령과 인수
* 도커 실행 명령에 추가된 모든 것은 포드 정의 파일의 인수 속성으로 가지게 됨    
<img src="https://github.com/m1ck2y/kubernetes-study/assets/155122728/030fe1b6-e795-4a64-9fa9-ceb34b4b2c9a" width="60%" height="60%"> <br>
* 포드 정의 파일의 args 옵션과 함께 docker 파일의 cmd 지침을 재정의 함    
<img src="https://github.com/m1ck2y/kubernetes-study/assets/155122728/ee84dec9-deac-493d-9aef-68ea73bbd590" width="60%" height="60%"> <br>
  * 두 개의 필드가 docker 파일의 두 가지 지시와 일치    
<img src="https://github.com/m1ck2y/kubernetes-study/assets/155122728/91bcafbb-b30b-4f66-af6d-153d0f9fa98c" width="60%" height="60%"> <br>
 
---
모의테스트

* Pod command 확인    
<img src="https://github.com/m1ck2y/kubernetes-study/assets/155122728/3d771a47-7117-4bb3-aaaf-22fd6cb0ebc9" width="70%" height="70%"> <br>
 
```
spec:
  containers:
  - command:
    - sleep
    - "4800"
    image: ubuntu
```

```
apiVersion: v1
kind: Pod 
metadata:
  name: ubuntu-sleeper-2
spec:
  containers:
  - command:
    - "sleep"
    - "5000"
    name: ubuntu
    image: ubuntu
```

* 커맨드 명령어로 나타내는 방법 2가지   
![image](https://github.com/m1ck2y/kubernetes-study/assets/155122728/c1b64d86-6542-4d82-93f5-f2a0468d91be)<br>

* 커맨드와 인수 분리    
![image](https://github.com/m1ck2y/kubernetes-study/assets/155122728/f8ba4c27-cf7b-4ce4-a4f2-92fc043ebbef)<br>


```
apiVersion: v1
kind: Pod 
metadata:
  name: ubuntu-sleeper-3
spec:
  containers:
  - name: ubuntu
    image: ubuntu
    command:
      - "sleep"
      - "1200"
```

* delete -> create     
<img src="https://github.com/m1ck2y/kubernetes-study/assets/155122728/e8b111b2-9f06-42ba-a5f1-363c981eafc0" width="70%" height="70%"> <br>
 * 또는 강제 적용 replace 명령    
![image](https://github.com/m1ck2y/kubernetes-study/assets/155122728/22d48777-fd35-420d-b6f1-cce519d7e74b)<br>

 
* 도커 파일 내용 확인
```
controlplane ~/webapp-color ➜  cat Dockerfile
FROM python:3.6-alpine
RUN pip install flask
COPY . /opt/
EXPOSE 8080
WORKDIR /opt
ENTRYPOINT ["python", "app.py"]
```
```
controlplane ~/webapp-color ✖ cat Dockerfile2
FROM python:3.6-alpine
RUN pip install flask
COPY . /opt/
EXPOSE 8080
WORKDIR /opt
ENTRYPOINT ["python", "app.py"]
CMD ["--color", "red"]
```


* **What command is run at container startup?**
```
controlplane ~/webapp-color-2 ➜  cat Dockerfile 
FROM python:3.6-alpine
RUN pip install flask
COPY . /opt/
EXPOSE 8080
WORKDIR /opt
ENTRYPOINT ["python", "app.py"]
CMD ["--color", "red"]

controlplane ~/webapp-color-2 ➜  cat webapp-color-pod.yaml 
apiVersion: v1 
kind: Pod 
metadata:
  name: webapp-green
  labels:
      name: webapp-green 
spec:
  containers:
  - name: simple-webapp
    image: kodekloud/webapp-color
    command: ["--color","green"]
```


* **What command is run at container startup?**

```
controlplane ~/webapp-color-3 ➜  cat Dockerfile 
FROM python:3.6-alpine
RUN pip install flask
COPY . /opt/
EXPOSE 8080
WORKDIR /opt
ENTRYPOINT ["python", "app.py"]
CMD ["--color", "red"]

controlplane ~/webapp-color-3 ➜  cat webapp-color-pod-2.yaml 
apiVersion: v1 
kind: Pod 
metadata:
  name: webapp-green
  labels:
      name: webapp-green 
spec:
  containers:
  - name: simple-webapp
    image: kodekloud/webapp-color
    command: ["python", "app.py"]
    args: ["--color", "pink"]
```


```
Usage:
  kubectl run NAME --image=image [--env="key=value"] [--port=port] [--dry-run=server|client]
[--overrides=inline-json] [--command] -- [COMMAND] [args...] [options]

controlplane ~ ➜  cat webapp-green.yaml 
apiVersion: v1
kind: Pod
metadata:
  creationTimestamp: null
  labels:
    run: webapp-green
  name: webapp-green
spec:
  containers:
  - command:
    args: ["--color", "green"]
    image: kodekloud/webapp-color
    name: webapp-green
    resources: {}
  dnsPolicy: ClusterFirst
  restartPolicy: Always
status: {}
```
* 이런식으로 동작된는 것을 예시   
![image](https://github.com/m1ck2y/kubernetes-study/assets/155122728/3ffe082d-be9c-4728-a081-8f15056715f8)<br>
* 적용 방법    
![image](https://github.com/m1ck2y/kubernetes-study/assets/155122728/9752a5b3-e46f-490a-8843-795a00032623)<br>
---

### Configure Environment Variables in Applications

* ENV Value Types

<img src="https://github.com/m1ck2y/kubernetes-study/assets/155122728/fd92e0e9-113b-4971-923a-5f4a90d7641a" width="50%" height="50%"> <br>


### ConfigMaps
* 포드 정의 파일이 많을 경우, 쿼리 파일에 저장된 환경을 관리하기가 어려워짐
* 포드 정의 파일에서 이 정보를 갖고 와 구성지도를 이용해 중앙에서 관리할 수 있음
* 구성 맵은 쿠버네테스의 키 값 쌍의 구성 데이터를 전달
* 구성 맵 구성에는 두 단계 
  * 첫째, 구성 맵을 생성하고
  * 둘째, 그걸 포드에 주입    
 
<img src="https://github.com/m1ck2y/kubernetes-study/assets/155122728/2186ddfb-d944-40c1-a5a1-cda8e0ac634b" width="50%" height="50%"> <br>

* ConfigMap 만드는 방법 두가지    
<img src="https://github.com/m1ck2y/kubernetes-study/assets/155122728/8b375094-4fe3-4d59-94fa-f0ba720bc982" width="50%" height="50%"> <br>
<img src="https://github.com/m1ck2y/kubernetes-study/assets/155122728/c929e86c-9aac-4acb-b6a0-b9b955aac245" width="50%" height="50%"> <br>
<img src="https://github.com/m1ck2y/kubernetes-study/assets/155122728/05bd3c11-a3b7-49b3-95a9-8e0b759ec89d" width="50%" height="50%"> <br>
<img src="https://github.com/m1ck2y/kubernetes-study/assets/155122728/a95c5868-31f7-4458-8159-c51ca4b24ada" width="50%" height="50%"> <br>
<br>
<br>
<img src="https://github.com/m1ck2y/kubernetes-study/assets/155122728/5ee6cc1e-1333-46dd-a211-0a0faff68df1" width="50%" height="50%"> <br>

* ConfigMap in Pods     
<img src="https://github.com/m1ck2y/kubernetes-study/assets/155122728/7bf8c149-a953-4a51-b7cf-be7d1c3f9797" width="50%" height="50%"> <br>

---
모의 테스트   

* environment variable name & value     
<img src="https://github.com/m1ck2y/kubernetes-study/assets/155122728/cc28c7b4-f05b-4fdb-b6ca-ceedd90c15e3" width="50%" height="50%"> <br>
<img src="https://github.com/m1ck2y/kubernetes-study/assets/155122728/9162a156-e83e-4331-953f-52ff5129e6af" width="50%" height="50%"> <br>

```
/tmp/kubectl-edit-3426450093.yaml   => webapp-color.yaml     
delete pod webapp-color.yaml  
apply -f webapp-color.yaml 
```
<br>

```
controlplane ~ ➜  kubectl get configmap
NAME               DATA   AGE
kube-root-ca.crt   1      22m
db-config          3      17s

```
<br>

<img src="https://github.com/m1ck2y/kubernetes-study/assets/155122728/27eb9556-3ee7-4bf1-a945-41e5d583bce4" width="40%" height="40%"> <br>

```
Usage:
  kubectl create configmap NAME [--from-file=[key=]source] [--from-literal=key1=value1][--dry-run=server|client|none] [options]

# Create a new config map named my-config with key1=config1 and key2=config2
  kubectl create configmap my-config --from-literal=key1=config1 --from-literal=key2=config2

```
<br>

```
controlplane ~ ✖ kubectl create configmap webapp-config-map --from-literal=APP_COLOR=darkblue
                                                             --from-literal=APP_OTHER=disregard
configmap/webapp-config-map created
```
<br>

### 틀린 문제 새로 다시

```
controlplane ~ ➜  kubectl edit pod webapp-color 
error: pods "webapp-color" is invalid
A copy of your changes has been stored to "/tmp/kubectl-edit-4118688143.yaml"
error: Edit cancelled, no valid changes were saved
```

```
controlplane ~ ✖ kubectl replace --force -f /tmp/kubectl-edit-4118688143.yaml
pod "webapp-color" deleted
pod/webapp-color replaced
```

<img src="https://github.com/m1ck2y/kubernetes-study/assets/155122728/a8c25d68-e206-4179-8f93-ad8468698161" width="50%" height="50%"> <br>


https://kubernetes.io/docs/tasks/configure-pod-container/configure-pod-configmap/<br>
<img src="https://github.com/m1ck2y/kubernetes-study/assets/155122728/82c120aa-d785-43bb-b7c5-dcc38e0b049d" width="40%" height="40%"> <br>

```
apiVersion: v1
kind: Pod
metadata:
  name: dapi-test-pod
spec:
  containers:
    - name: test-container
      image: registry.k8s.io/busybox
      command: [ "/bin/sh", "-c", "env" ]
      envFrom:
      - configMapRef:
          name: special-config
  restartPolicy: Never
```


```
spec:
  containers:
  - envFrom:
      - configMapRef:
          name: webapp-config-map
    image: kodekloud/webapp-color
    imagePullPolicy: Always
    name: webapp-color
```

<img src="https://github.com/m1ck2y/kubernetes-study/assets/155122728/aad00e44-bd66-43f5-a231-42029eb2cdf3" width="30%" height="30%"> <br>
<img src="https://github.com/m1ck2y/kubernetes-study/assets/155122728/3892a089-d0f3-4000-9fd1-10e535fdd482" width="50%" height="50%"> <br>
<img src="https://github.com/m1ck2y/kubernetes-study/assets/155122728/5e4af654-41fe-4857-8a38-992ac4fc84a4" width="50%" height="50%"> <br>



### only the APP_COLOR key    

<img src="https://github.com/m1ck2y/kubernetes-study/assets/155122728/c00a03dc-a55d-44e8-9e86-c8e5c7400be4" width="50%" height="50%"> <br>


```
apiVersion: v1
kind: Pod
metadata:
  creationTimestamp: "2024-04-07T14:15:50Z"
  labels:
    name: webapp-color
  name: webapp-color
  namespace: default
  resourceVersion: "1233"
  uid: ed26bbda-be3b-43ae-917f-0887fb210e9a
spec:
  containers:
  - envFrom:
    - configMapRef:
        name: webapp-config-map
    image: kodekloud/webapp-color
    imagePullPolicy: Always
    name: webapp-color
    resources: {}
    terminationMessagePath: /dev/termination-log
    terminationMessagePolicy: File
    volumeMounts:
    - mountPath: /var/run/secrets/kubernetes.io/serviceaccount
      name: kube-api-access-94mlp
      readOnly: true
  dnsPolicy: ClusterFirst
  enableServiceLinks: true
  nodeName: controlplane
  preemptionPolicy: PreemptLowerPriority
  priority: 0
  restartPolicy: Always
  schedulerName: default-scheduler
  securityContext: {}
  serviceAccount: default
  serviceAccountName: default
  terminationGracePeriodSeconds: 30
  tolerations:
  - effect: NoExecute
    key: node.kubernetes.io/not-ready
    operator: Exists
    tolerationSeconds: 300
  - effect: NoExecute
    key: node.kubernetes.io/unreachable
    operator: Exists
    tolerationSeconds: 300
  volumes:
  - name: kube-api-access-94mlp
    projected:
      defaultMode: 420
      sources:
      - serviceAccountToken:
          expirationSeconds: 3607
          path: token
      - configMap:
          items:
          - key: ca.crt
            path: ca.crt
          name: kube-root-ca.crt
      - downwardAPI:
          items:
          - fieldRef:
              apiVersion: v1
              fieldPath: metadata.namespace
            path: namespace
status:
  conditions:
  - lastProbeTime: null
    lastTransitionTime: "2024-04-07T14:15:52Z"
    status: "True"
    type: PodReadyToStartContainers
  - lastProbeTime: null
    lastTransitionTime: "2024-04-07T14:15:50Z"
    status: "True"
    type: Initialized
  - lastProbeTime: null
    lastTransitionTime: "2024-04-07T14:15:52Z"
    status: "True"
    type: Ready
  - lastProbeTime: null
    lastTransitionTime: "2024-04-07T14:15:52Z"
    status: "True"
    type: ContainersReady
  - lastProbeTime: null
    lastTransitionTime: "2024-04-07T14:15:50Z"
    status: "True"
    type: PodScheduled
  containerStatuses:
  - containerID: containerd://f3ad79e1ce312593a0963941ec9af5230417f5a2488c95854ef2560bfd80eb43
    image: docker.io/kodekloud/webapp-color:latest
    imageID: docker.io/kodekloud/webapp-color@sha256:99c3821ea49b89c7a22d3eebab5c2e1ec651452e7675af243485034a72eb1423
    lastState: {}
    name: webapp-color
    ready: true
    restartCount: 0
    started: true
    state:
      running:
        startedAt: "2024-04-07T14:15:51Z"
  hostIP: 192.19.34.9
  hostIPs:
  - ip: 192.19.34.9
  phase: Running
  podIP: 10.42.0.12
  podIPs:
  - ip: 10.42.0.12
  qosClass: BestEffort
  startTime: "2024-04-07T14:15:50Z"
```





---










