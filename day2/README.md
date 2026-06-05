# STEP 1 — Job / CronJob (09:00~09:45)

왜 중요한가: 웹 서버처럼 계속 떠 있는 워크로드가 아닌, "한 번 실행하고 끝나는" 배치성 작업의 쿠버네티스 표준 패턴입니다. 데이터 마이그레이션, ML 학습 파이프라인, 야간 정산 배치 등 실무에서 매우 빈번하게 사용됩니다.

## 1-1. 네임스페이스 생성

```bash
kubectl create namespace lab-day2
kubectl config set-context --current --namespace=lab-day2
```

## 1-2. 단순 Job

```bash
kubectl apply -f job-simple.yaml

# Job 진행 상태 감시: COMPLETIONS 카운터 증가 확인
kubectl get job pi-calculator -n lab-day2 -w

# 병렬 실행 중인 파드 확인 (동시에 2개 뜨는 것 확인)
kubectl get pods -n lab-day2 -l job-name=pi-calculator

# 완료된 파드 로그 확인
POD=$(kubectl get pods -n lab-day2 -l job-name=pi-calculator \
  -o jsonpath='{.items[0].metadata.name}')
kubectl logs $POD -n lab-day2
```

## 1-3. 실패 처리 확인용 Job

```bash
kubectl apply -f job-fail-test.yaml

# 재시도 과정 관찰 (파드가 3번 생성되다 Failed로 끝남)
kubectl get pods -n lab-day2 -l job-name=fail-test -w

# Job 실패 상태 및 이벤트 확인
kubectl describe job fail-test -n lab-day2
```

## 1-4. CronJob — 주기적 배치 작업

```bash
kubectl apply -f cronjob-cleanup.yaml

# CronJob 등록 확인
kubectl get cronjob -n lab-day2

# 2분 대기 후 자동 생성된 Job 확인
kubectl get jobs -n lab-day2 -w

# 생성된 Job의 파드 로그 확인
kubectl logs -n lab-day2 <실제 pod 이름>

# 수동 즉시 실행 (테스트용)
kubectl create job manual-run --from=cronjob/log-cleanup -n lab-day2
kubectl logs -l job-name=manual-run -n lab-day2
```

# STEP 2 — StatefulSet / DaemonSet (09:45~10:30)

## 2-1. StatefulSet — 상태 보존이 필요한 워크로드

왜 중요한가: 데이터베이스, 메시지 큐, 분산 스토리지처럼 각 인스턴스가 고유한 정체성과 스토리지를 가져야 하는 워크로드에 사용합니다. Deployment와 달리 파드 이름이 app-0, app-1, app-2로 고정되고, 각자 독립적인 PVC를 가집니다.

```bash
kubectl apply -f statefulset-redis.yaml

# 파드가 순서대로 생성되는 것 관찰 (redis-0 → redis-1 → redis-2 순서)
kubectl get pods -n lab-day2 -l app=redis -w

# 파드 이름이 고정됨을 확인 (Deployment와 가장 큰 차이)
kubectl get pods -n lab-day2 -l app=redis

# 각 파드마다 독립 PVC 자동 생성 확인
kubectl get pvc -n lab-day2

# Headless DNS 확인: 각 파드에 개별 DNS 주소 부여
# redis-0.redis-headless.lab-day2.svc.cluster.local
# redis-1.redis-headless.lab-day2.svc.cluster.local
kubectl run dns-test --image=busybox:1.28 --restart=Never -n lab-day2 \
  -- nslookup redis-headless.lab-day2.svc.cluster.local
kubectl logs dns-test -n lab-day2

# StatefulSet 스케일 다운 시 역순 삭제 확인 (redis-2 → redis-1 순서)
kubectl scale statefulset redis --replicas=1 -n lab-day2
kubectl get pods -n lab-day2 -l app=redis -w

# 다시 스케일 업
kubectl scale statefulset redis --replicas=3 -n lab-day2
```

## 2-2. DaemonSet — 모든 노드에 1개씩 배포

왜 중요한가: 로그 수집 에이전트(Fluentd), 모니터링 에이전트(Node Exporter), 네트워크 플러그인처럼 클러스터의 모든 노드에 반드시 1개씩 떠 있어야 하는 인프라성 컴포넌트에 사용합니다.

```bash
kubectl apply -f daemonset-monitor.yaml

# 노드 3개 = 파드 3개 자동 생성 확인 (1:1 대응)
kubectl get pods -n lab-day2 -l app=node-monitor -o wide

# 각 파드가 어느 노드에서 실행 중인지 확인
kubectl get daemonset node-monitor -n lab-day2

# 특정 노드의 에이전트 로그 확인
POD=$(kubectl get pods -n lab-day2 -l app=node-monitor \
  -o jsonpath='{.items[0].metadata.name}')
kubectl logs $POD -n lab-day2 --tail=5
```

# STEP 3 — RBAC + NetworkPolicy (10:30~11:00)

## 3-1. RBAC — 역할 기반 접근 제어

왜 중요한가: 멀티팀 환경에서 개발자가 실수로 프로덕션 네임스페이스를 건드리거나, CI/CD 파이프라인이 필요 이상의 권한을 가지는 것을 방지합니다. 실무에서 보안 감사의 핵심 항목입니다.

```bash
# 1. ServiceAccount 생성 (애플리케이션 또는 CI/CD 봇용 계정)
kubectl create serviceaccount dev-robot -n lab-day2

# 2. Role 생성 (lab-day2 네임스페이스 내 읽기 전용 권한)
# cat > role-readonly.yaml << 'EOF'

kubectl apply -f role-readonly.yaml

# 3. RoleBinding — ServiceAccount에 Role 부여
# cat > rolebinding-dev.yaml << 'EOF'

kubectl apply -f rolebinding-dev.yaml

# 4. 권한 검증 (can-i)
# dev-robot이 파드 조회 가능한지?
kubectl auth can-i get pods -n lab-day2 \
  --as=system:serviceaccount:lab-day2:dev-robot
# → yes

# dev-robot이 파드 삭제 가능한지?
kubectl auth can-i delete pods -n lab-day2 \
  --as=system:serviceaccount:lab-day2:dev-robot
# → no

# dev-robot이 다른 네임스페이스에서 파드 조회 가능한지?
kubectl auth can-i get pods -n kube-system \
  --as=system:serviceaccount:lab-day2:dev-robot
# → no  (Role은 해당 네임스페이스에만 유효)

# 현재 사용자의 전체 권한 확인
kubectl auth can-i --list -n lab-day2
```

## 3-2. NetworkPolicy — 파드 간 트래픽 격리

```bash
# 테스트용 파드 2개 배포
kubectl run frontend --image=nginx -n lab-day2 --labels="tier=frontend"
kubectl run backend --image=nginx -n lab-day2 --labels="tier=backend"
kubectl run db --image=nginx -n lab-day2 --labels="tier=db"

# NetworkPolicy 적용 전: 모든 파드 간 통신 가능 확인
kubectl exec frontend -n lab-day2 -- curl -s --max-time 3 \
  $(kubectl get pod db -n lab-day2 -o jsonpath='{.status.podIP}') \
  && echo "통신 성공" || echo "통신 실패"

# DB 파드에 대한 NetworkPolicy: backend에서만 접근 허용
# cat > netpolicy-db.yaml << 'EOF'

kubectl apply -f netpolicy-db.yaml

# backend → db: 허용
kubectl exec backend -n lab-day2 -- curl -s --max-time 3 \
  $(kubectl get pod db -n lab-day2 -o jsonpath='{.status.podIP}') \
  && echo "✅ backend → db: 허용됨" || echo "❌ 차단됨"

# frontend → db: 차단
kubectl exec frontend -n lab-day2 -- curl -s --max-time 3 \
  $(kubectl get pod db -n lab-day2 -o jsonpath='{.status.podIP}') \
  && echo "❌ 차단 실패 (취약)" || echo "✅ frontend → db: 올바르게 차단됨"
```

# STEP 4 — Helm 실전 배포 (11:00~11:45)

Helm(헬름)은 복잡한 쿠버네티스(Kubernetes) 애플리케이션의 정의, 설치, 업그레이드 및 관리를 자동화해 주는 쿠버네티스용 패키지 관리자입니다.

왜 실제 클라우드에서 해야 하는가: Helm으로 설치하는 Prometheus/Grafana는 실제 PVC, LoadBalancer 서비스, 수십 개 파드를 생성합니다. 이 규모의 배포는 minikube에서 자원 부족으로 제대로 동작하지 않습니다.

## 4-1. Helm 설치

```bash
# macOS
brew install helm

# WSL/Linux
curl https://raw.githubusercontent.com/helm/helm/main/scripts/get-helm-3 | bash

helm version
```

## 4-2. Prometheus + Grafana 스택 배포

```bash
# Helm 저장소 추가
helm repo add prometheus-community https://prometheus-community.github.io/helm-charts
helm repo update

# kube-prometheus-stack 설치 (Prometheus + Grafana + AlertManager 올인원)
helm install monitoring prometheus-community/kube-prometheus-stack \
  --namespace monitoring \
  --create-namespace \
  --set grafana.service.type=LoadBalancer \
  --set prometheus.prometheusSpec.retention=6h \
  --set alertmanager.enabled=false \
  --set prometheus.prometheusSpec.resources.requests.cpu=200m \
  --set prometheus.prometheusSpec.resources.requests.memory=512Mi \
  --wait --timeout=300s

# 배포된 리소스 전체 확인 (Helm이 얼마나 많은 것을 자동 생성하는지)
kubectl get all -n monitoring

# Grafana 외부 IP 확인
kubectl get svc -n monitoring monitoring-grafana -w
GRAFANA_IP=$(kubectl get svc -n monitoring monitoring-grafana \
  -o jsonpath='{.status.loadBalancer.ingress[0].hostname}')
echo "Grafana URL: http://$GRAFANA_IP"
echo "ID: admin / PW: prom-operator"

# Helm 릴리즈 관리 명령어
helm list -n monitoring          # 설치된 릴리즈 목록
helm status monitoring -n monitoring   # 릴리즈 상태
helm get values monitoring -n monitoring  # 적용된 values 확인
```

## 4-3. Grafana에서 실제 클러스터 메트릭 확인

```txt
브라우저에서 http://$GRAFANA_IP 접속 후:
- Dashboards > Kubernetes > Compute Resources > Cluster
  → 실제 노드 3개의 CPU/Memory 사용량 실시간 확인
- Dashboards > Kubernetes > Networking
  → 네임스페이스별 트래픽 확인
```

## 4-4. Helm Upgrade / Rollback

```bash
# 설정값 변경하여 업그레이드 (replicas 조정 예시)
helm upgrade monitoring prometheus-community/kube-prometheus-stack \
  --namespace monitoring \
  --reuse-values \
  --set grafana.replicas=2

# 업그레이드 히스토리
helm history monitoring -n monitoring

# 이전 버전으로 롤백
helm rollback monitoring 1 -n monitoring
helm history monitoring -n monitoring
```

# STEP 5 — Istio 서비스 메시 (13:00~15:30)

Istio는 쿠버네티스(Kubernetes) 환경에서 마이크로서비스 간의 통신을 안전하게 연결, 제어 및 관측할 수 있게 해주는 오픈소스 서비스 메시(Service Mesh) 솔루션입니다

왜 실제 클라우드에서 해야 하는가: Istio는 사이드카 프록시(Envoy)를 모든 파드에 자동 주입하고, 실제 LB IP로 외부 트래픽을 받아 가중치 기반 라우팅을 수행합니다. 이 모든 것이 실제 노드 간 네트워크 트래픽으로 동작해야 의미가 있습니다.

## 5-1. Istio 설치

https://istio.io/latest/docs/releases/supported-releases/#support-status-of-istio-releases

여기 보고 k8s, istio 호환성 참고해야함

```bash
# Istioctl 설치
curl -L https://istio.io/downloadIstio | ISTIO_VERSION=1.30.0 sh -
cd istio-1.30.0
export PATH=$PWD/bin:$PATH
echo 'export PATH=$HOME/istio-1.30.0/bin:$PATH' >> ~/.bashrc

# 설치 전 클러스터 호환성 확인
istioctl x precheck

# demo 프로파일로 설치 (Kiali, Jaeger 포함)
istioctl install --set profile=demo -y

# 설치 확인
kubectl get pods -n istio-system
# istiod, istio-ingressgateway, istio-egressgateway 확인
kubectl get svc -n istio-system
```

## 5-2. 사이드카 자동 주입 설정 + 샘플 앱 배포

```bash
# lab-istio 네임스페이스 생성 + 사이드카 자동 주입 활성화
kubectl create namespace lab-istio
kubectl label namespace lab-istio istio-injection=enabled
kubectl get namespace lab-istio --show-labels

# Istio 공식 샘플 앱 (bookinfo) 배포
# productpage → reviews(v1/v2/v3) → ratings 구조의 MSA 앱
kubectl apply -f https://raw.githubusercontent.com/istio/istio/release-1.30/samples/bookinfo/platform/kube/bookinfo.yaml \
  -n lab-istio

### 디버깅!
# kubectl edit deploy productpage-v1 -n lab-istio로 들어가서
# ipv6 바인딩을 다음과 같이 강제로 overriding해야함
# command:
# - gunicorn
# - --bind
# - 0.0.0.0:9080
# - productpage:app
# ㄴ nks는 다른 클라우드랑 다르게 ipv4만 허용하는 체계같음.
###

# 파드 확인 (READY 2/2 = 앱 컨테이너 + Envoy 사이드카)
kubectl get pods -n lab-istio -w
# 예상: productpage-xxx   2/2   Running
#       reviews-v1-xxx    2/2   Running
#       reviews-v2-xxx    2/2   Running  ← 별 없는 리뷰
#       reviews-v3-xxx    2/2   Running  ← 빨간 별 리뷰

# 앱 내부 동작 확인
kubectl exec -it \
  $(kubectl get pod -n lab-istio -l app=ratings -o jsonpath='{.items[0].metadata.name}') \
  -n lab-istio -c ratings \
  -- curl -s productpage:9080/productpage | grep -o "<title>.*</title>"
```

## 5-3. Istio Gateway + VirtualService — 외부 트래픽 진입

```bash
kubectl apply -f istio-gateway.yaml

# IngressGateway 외부 IP 확인
INGRESS_IP=$(kubectl get svc istio-ingressgateway \
  -n istio-system \
  -o jsonpath='{.status.loadBalancer.ingress[0].hostname}')
echo "BookInfo URL: http://$INGRESS_IP/productpage"

# 브라우저에서 접속 후 새로고침 반복 → reviews v1/v2/v3가 랜덤 라우팅됨
# (별 없음 / 검은 별 / 빨간 별이 번갈아 나타남)
```

## 5-4. 트래픽 가중치 분산 (Canary / Blue-Green)

핵심 실습: 새 버전 배포 시 트래픽의 일부만 신버전으로 흘려보내는 Canary 배포 전략입니다.

```bash
# DestinationRule 생성 (버전별 서브셋 정의)
cat > destination-rule.yaml << 'EOF'
apiVersion: networking.istio.io/v1alpha3
kind: DestinationRule
metadata:
  name: reviews
  namespace: lab-istio
spec:
  host: reviews
  trafficPolicy:
    connectionPool:
      tcp:
        maxConnections: 100
  subsets:
  - name: v1
    labels:
      version: v1
  - name: v2
    labels:
      version: v2
  - name: v3
    labels:
      version: v3
EOF

kubectl apply -f destination-rule.yaml

# 1단계: v1에 100% 트래픽 (초기 안정 상태)
cat > vs-all-v1.yaml << 'EOF'
apiVersion: networking.istio.io/v1alpha3
kind: VirtualService
metadata:
  name: reviews
  namespace: lab-istio
spec:
  hosts:
  - reviews
  http:
  - route:
    - destination:
        host: reviews
        subset: v1
      weight: 100
EOF

kubectl apply -f vs-all-v1.yaml
echo "브라우저에서 확인: 별이 항상 없어야 함 (v1만)"
sleep 10

# 2단계: Canary — v1:v3 = 80:20 (신버전 20% 검증)
cat > vs-canary.yaml << 'EOF'
apiVersion: networking.istio.io/v1alpha3
kind: VirtualService
metadata:
  name: reviews
  namespace: lab-istio
spec:
  hosts:
  - reviews
  http:
  - route:
    - destination:
        host: reviews
        subset: v1
      weight: 80
    - destination:
        host: reviews
        subset: v3
      weight: 20       # 트래픽 20%만 v3(빨간 별)로
EOF

kubectl apply -f vs-canary.yaml
echo "브라우저 반복 새로고침: 약 5회 중 1회 빨간 별이 보여야 함"

# 3단계: 점진적 전환 — 50:50
cat > vs-half.yaml << 'EOF'
apiVersion: networking.istio.io/v1alpha3
kind: VirtualService
metadata:
  name: reviews
  namespace: lab-istio
spec:
  hosts:
  - reviews
  http:
  - route:
    - destination:
        host: reviews
        subset: v1
      weight: 50
    - destination:
        host: reviews
        subset: v3
      weight: 50
EOF

kubectl apply -f vs-half.yaml

# 4단계: 완전 전환 — v3 100%
cat > vs-all-v3.yaml << 'EOF'
apiVersion: networking.istio.io/v1alpha3
kind: VirtualService
metadata:
  name: reviews
  namespace: lab-istio
spec:
  hosts:
  - reviews
  http:
  - route:
    - destination:
        host: reviews
        subset: v3
      weight: 100
EOF

kubectl apply -f vs-all-v3.yaml
echo "브라우저 확인: 항상 빨간 별 (v3 100%)"
```

## 5-5. 헤더 기반 라우팅 (사용자별 A/B 테스트)

```bash
# jason 사용자만 v2로 라우팅, 나머지는 v1
kubectl apply -f vs-header-routing.yaml

# 브라우저에서 bookinfo 페이지 우상단 로그인 → jason / jason으로 로그인
# jason: 검은 별 표시 (v2)
# 로그아웃 상태: 별 없음 (v1)
```

## 5-6. Circuit Breaker (장애 전파 차단)

```bash
# ratings 서비스의 DestinationRule에 Circuit Breaker 설정
kubectl apply -f dr-circuit-breaker.yaml

# 부하 테스트로 Circuit Breaker 동작 확인
kubectl run fortio --image=fortio/fortio:latest --restart=Never \
  -n lab-istio \
  -- load -c 10 -qps 100 -n 200 \
  http://ratings:9080/ratings/1

kubectl logs fortio -n lab-istio | tail -20
# Code 200/503 비율로 Circuit Breaker 동작 확인
```

## 5-7. mTLS (상호 TLS 인증) 확인

```bash
# 현재 mTLS 상태 확인
istioctl x describe pod \
  $(kubectl get pod -n lab-istio -l app=productpage \
    -o jsonpath='{.items[0].metadata.name}') \
  -n lab-istio

# Peer Authentication으로 네임스페이스 전체 STRICT mTLS 강제
kubectl apply -f mtls-strict.yaml

# mTLS 적용 확인
istioctl x describe pod \
  $(kubectl get pod -n lab-istio -l app=productpage \
    -o jsonpath='{.items[0].metadata.name}') \
  -n lab-istio
```

## 5-8. Kiali — 서비스 메시 토폴로지 대시보드

```bash
# Kiali 설치
kubectl apply -f https://raw.githubusercontent.com/istio/istio/release-1.30/samples/addons/kiali.yaml
kubectl apply -f https://raw.githubusercontent.com/istio/istio/release-1.30/samples/addons/prometheus.yaml
kubectl apply -f https://raw.githubusercontent.com/istio/istio/release-1.30/samples/addons/jaeger.yaml

kubectl rollout status deployment/kiali -n istio-system --timeout=120s

# Kiali를 외부 접근 가능하도록 LoadBalancer로 변경
kubectl patch svc kiali -n istio-system \
  -p '{"spec":{"type":"LoadBalancer"}}'

KIALI_IP=$(kubectl get svc kiali -n istio-system \
  -o jsonpath='{.status.loadBalancer.ingress[0].hostname}')
echo "Kiali URL: http://$KIALI_IP:20001/kiali"

# 트래픽 생성 (Kiali에 그래프가 표시되도록)
for i in $(seq 1 50); do
  curl -s "http://$INGRESS_IP/productpage" > /dev/null
  sleep 0.3
done

echo "Kiali 대시보드에서 확인:"
echo "1. Graph > Namespace: lab-istio 선택"
echo "2. 서비스 간 실시간 트래픽 흐름 시각화"
echo "3. 각 엣지의 요청/초, 에러율, 레이턴시 확인"
```

# STEP 6 — 전체 정리 + 비용 계산 + 클러스터 삭제 (15:30~16:00)

```bash
# 이틀간 사용한 주요 리소스 확인
kubectl get all --all-namespaces | grep -v kube-system

# 노드 최종 상태
kubectl get nodes
kubectl top nodes
```

⚠️ 최종 단계: NCP 콘솔에서 클러스터 삭제

```txt
NCP 콘솔 > Services > Containers > NKS
클러스터 선택 > 삭제

콘솔에서 다음 리소스도 수동 확인 후 삭제:

Load Balancer (Services > Load Balancer) — kubectl delete svc로 삭제 안 된 LB 잔존 가능
Block Storage (Storage > Block Storage) — PVC 삭제 후에도 잔존할 수 있음
Public IP — LB에 연결된 공인 IP
```

이 커리큘럼을 완수하시면 클라우드 네이티브 엔지니어링의 실무 핵심 레이어 — 오케스트레이션, 관찰가능성, 보안, 서비스 메시까지 실제 인프라로 체험하신 것입니다.

### grafana 참고사항

```txt
Get Grafana 'admin' user password by running:
kubectl --namespace monitoring get secrets monitoring-grafana -o jsonpath="{.data.admin-password}" | base64 -d ; echo

Access Grafana local instance:

export POD_NAME=$(kubectl --namespace monitoring get pod -l "app.kubernetes.io/name=grafana,app.kubernetes.io/instance=monitoring" -oname)
kubectl --namespace monitoring port-forward $POD_NAME 3000

Get your grafana admin user password by running:

kubectl get secret --namespace monitoring -l app.kubernetes.io/component=admin-secret -o jsonpath="{.items[0].data.admin-password}" | base64 --decode ; echo

Visit https://github.com/prometheus-operator/kube-prometheus for instructions on how to create & configure Alertmanager and Prometheus instances using the Operator.
```
