# kubernetes_nks_practice

ncp credit이 남은 관계로 nks 서비스를 통해 k8s, istio 실습 진행한 걸 정리한 리포

# 1일차

📅 1일차 (Day 1) — NKS 세팅 + K8s 핵심 워크로드 심화

목표: 실제 멀티노드 클러스터에서 minikube로는 불가능한 — 실제 노드 장애 복구(Auto Healing), 실제 LB IP 발급, 실제 HPA 스케일아웃을 눈으로 확인한다.

```txt
[시간표]
09:00~10:30 STEP 1 : NKS 클러스터 생성 + kubectl 연결
10:30~12:00 STEP 2 : Pod / Deployment / ReplicaSet 심화
12:00~13:00 점심 휴식
13:00~14:30 STEP 3 : Service 유형 (ClusterIP / NodePort / LoadBalancer) + Ingress
14:30~16:00 STEP 4 : Auto Healing 실전 실습 (노드/파드 장애 주입)
16:00~17:30 STEP 5 : HPA + Cluster Autoscaler (실제 노드 증설 확인)
17:30~18:00 STEP 6 : ConfigMap / Secret / PersistentVolume
```

# 2일차

📅 2일차 (Day 2) — 고급 워크로드 + Istio 서비스 메시

목표: Job/CronJob/StatefulSet/DaemonSet 등 실무 워크로드 패턴 완성 → Helm으로 실전 배포 → Istio 서비스 메시로 클라우드 네이티브 관찰가능성(Observability) 체험

```txt
[시간표 — 총 약 6시간]
09:00~09:45  STEP 1 : Job / CronJob
09:45~10:30  STEP 2 : StatefulSet / DaemonSet
10:30~11:00  STEP 3 : RBAC + NetworkPolicy
11:00~11:45  STEP 4 : Helm 실전 배포
11:45~13:00  점심 휴식
13:00~15:30  STEP 5 : Istio 서비스 메시 (핵심)
15:30~16:00  STEP 6 : 전체 정리 + 비용 계산 + 클러스터 삭제
```
