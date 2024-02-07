# A
https://hey-mozi2.tistory.com/126    
https://hey-mozi2.tistory.com/123    
https://hey-mozi2.tistory.com/119 (v1.25 -> v1.26, Master-node 만 업그레이드, ubuntu 기준으로 apt-get 활용한 업데이트 명령어 수행)    
https://hey-mozi2.tistory.com/117 ( 변칙 추가항목 : 기존 10Mi에서 70Mi로 변경시키기 추가됨 )    
https://hey-mozi2.tistory.com/115    
https://hey-mozi2.tistory.com/110    
https://hey-mozi2.tistory.com/109    
https://hey-mozi2.tistory.com/108    
https://hey-mozi2.tistory.com/107    
https://hey-mozi2.tistory.com/105    
https://hey-mozi2.tistory.com/102    
https://hey-mozi2.tistory.com/101 ( 2개 컨테이너 생성으로 변형 )    
https://hey-mozi2.tistory.com/98 (Backup 만 함. Restore 없음)    
https://hey-mozi2.tistory.com/129    
Deploy된 pods에 설정된 Replicas 3개를 5개로 변경하라는 문제    
Node01에 Cordon 시킨 후 Drain 후 Uncordon 시키기 문제    
https://cumulus.tistory.com/103?category=1022470 (reschedule 문제)    


# B
1. 사이드카 패턴으로 파드 올리기
2. 하나의 노드 drain 작업하기 
3. 노드 업그레이드 작업하기 
4. deployment 배포하고 service expose 하기, 그리고 파드들은 nodeport로 서비스 추가적으로 배포하기 
5. 보유하고 있는 파드들 중에 CPU 가장 높은 파드 찾아내기
6. 노드 중에 ready 되어있는 노드는 몇개 인지 찾기 ( 단, 8. taint 설정이 되어있는 노드는 제외해서 카운트하기) 
7. 트러블슈팅 13점 문제 - 노드가 not ready 되어있는데 원인 찾아서 해결하기 (저는 kubelet 작동이 안되어있어서 구동으로 처리)
8. network policy 작업하기 
9. service account 생성하고 clusterrole,cluster role binding 작업하기 
10. 배포되어있는 deployment의 replicas를 증설시키기
11. deployment 이미지 업그레이드하기 
12. 특정 네임스페이스에 리소스 배포하기 
13. pv, pvc 설정하기 
