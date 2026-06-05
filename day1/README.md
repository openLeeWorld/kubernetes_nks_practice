# STEP 1 — NKS 클러스터 생성 + kubectl 연결 (09:00~10:30)

## 1-1. NCP 콘솔에서 클러스터 생성

[NCP Console 경로]

Services > Containers > Ncloud Kubernetes Service > 이용 신청 > 클러스터 생성

콘솔 설정값 (그대로 입력):

```txt
클러스터 이름 : nks-lab-cluster
쿠버네티스 버전 : 최신 안정 버전 (1.35.x 썼음)
VPC : 신규 생성 또는 기존 VPC 선택
Subnet : Private Subnet 1개 (10.0.1.0/24)
하이퍼바이저 : KVM ← 반드시 KVM 선택

[노드풀 설정]
노드풀 이름 : default-pool
서버 타입 : Standard > c2-g3 (vCPU 2, RAM 4GB)
노드 수 : 3
오토스케일링 : 활성화 (최소 2, 최대 5)

[로그인 키]
새 인증키 생성 → 이름: nks-lab-key → 다운로드 후 보관
```

클러스터 생성 완료까지 약 10~15분 소요됩니다. 이 시간 동안 로컬 환경에 kubectl 및 ncp-iam-authenticator를 설치합니다.

## 1-2. 로컬 환경 툴 설치

kubectl 설치 (공통):

```bash
# macOS (Homebrew)
brew install kubectl

# Windows WSL (Ubuntu)
curl -LO "https://dl.k8s.io/release/$(curl -L -s https://dl.k8s.io/release/stable.txt)/bin/linux/amd64/kubectl"
chmod +x kubectl
sudo mv kubectl /usr/local/bin/
kubectl version --client
```

ncp-iam-authenticator 설치 (NKS 전용 인증 도구):

https://guide.ncloud-docs.com/docs/k8s-iam-auth-ncp-iam-authenticator 참조

설치 확인

ncp-iam-authenticator help

NCP API 인증키 설정:

```
# NCP 콘솔 > 마이페이지 > 계정 관리 > 인증키 관리에서 Access Key / Secret Key 발급

mkdir -p ~/.ncloud
cat > ~/.ncloud/configure << 'EOF'
[DEFAULT]
ncloud_access_key_id = YOUR_ACCESS_KEY_HERE
ncloud_secret_access_key = YOUR_SECRET_KEY_HERE
ncloud_api_url = https://ncloud.apigw.ntruss.com
EOF
```

## 1-3. kubeconfig 다운로드 및 클러스터 연결

```bash
# https://guide.ncloud-docs.com/docs/k8s-iam-auth-kubeconfig
# create-kubeconfig 참조
# 다음 명령어 예시
# ncp-iam-authenticator create-kubeconfig --region KR --clusterUuid <your cluster uuid> --output kubeconfig.yaml
# ncp-iam-authenticator update-kubeconfig --region KR --clusterUuid <your cluster uuid>

mkdir -p ~/.kube
# 다운로드한 파일을 ~/.kube/config로 복사
cp ~/Downloads/kubeconfig.yaml ~/.kube/config

# 연결 확인
kubectl get nodes

# 예상 출력:
# NAME                    STATUS   ROLES    AGE   VERSION
# nks-lab-cluster-w-xxxx  Ready    <none>   5m    v1.29.x
# nks-lab-cluster-w-xxxy  Ready    <none>   5m    v1.29.x
# nks-lab-cluster-w-xxxz  Ready    <none>   5m    v1.29.x
```

클러스터 상태 전반 점검:

```bash
# 노드 상세 정보 (실제 NCP 인스턴스 정보 확인)
kubectl get nodes -o wide

# 노드 하나의 상세 스펙 확인 (Capacity, Allocatable 등)
kubectl describe node $(kubectl get nodes -o jsonpath='{.items[0].metadata.name}')

# 시스템 파드 확인 (Control Plane 컴포넌트들이 어떻게 떠 있는지)
kubectl get pods -n kube-system

# CoreDNS, kube-proxy 등 확인
kubectl get pods -n kube-system -o wide

# 클러스터 전체 버전 정보
kubectl version
```

📍 minikube와의 차이점 체감 포인트: kubectl get nodes -o wide에서 실제 NCP 사설 IP가 3개 노드에 각각 다르게 할당된 것을 확인할 수 있습니다. 이것이 실제 분산 인프라입니다.

# STEP 2 — Pod / Deployment / ReplicaSet 심화 (10:30~12:00)

## 2-1. Namespace 분리 (실무 기본 습관)

```bash
# 실습용 네임스페이스 생성
kubectl create namespace lab-day1

# 기본 네임스페이스 변경 (매번 -n 입력 생략)
kubectl config set-context --current --namespace=lab-day1

# 확인
kubectl config view --minify | grep namespace
```

## 2-2. Pod YAML 직접 작성 및 배포

```bash
cat > pod-nginx.yaml << 'EOF'
apiVersion: v1
kind: Pod
metadata:
  name: nginx-pod
  namespace: lab-day1
  labels:
    app: nginx
    env: lab
spec:
  containers:
  - name: nginx
    image: nginx:1.25
    ports:
    - containerPort: 80
    resources:
      requests:
        cpu: "100m"
        memory: "128Mi"
      limits:
        cpu: "200m"
        memory: "256Mi"
    readinessProbe:          # 실무 필수: 준비 완료 전 트래픽 차단
      httpGet:
        path: /
        port: 80
      initialDelaySeconds: 5
      periodSeconds: 5
    livenessProbe:           # 실무 필수: 비정상 감지 시 자동 재시작
      httpGet:
        path: /
        port: 80
      initialDelaySeconds: 10
      periodSeconds: 10
      failureThreshold: 3
EOF
# 밑에서부터는 cat ~ 이 부분 생략하고 실제 파일 참조
kubectl apply -f pod-nginx.yaml
kubectl get pod nginx-pod -w   # -w 옵션으로 상태 변화 실시간 감시
```

## 2-3. Deployment — 실제 분산 배포 확인

```bash
kubectl apply -f deployment-app.yaml

# 파드가 3개 노드에 분산 배치되었는지 확인 ← minikube에서는 절대 볼 수 없음
kubectl get pods -o wide

# ReplicaSet 자동 생성 확인
kubectl get replicaset

# Deployment 상태 확인
kubectl rollout status deployment/web-app
```

## 2-4. Rolling Update 실습

```bash
# 이미지 버전 업데이트 (v1 → v2 시뮬레이션)
kubectl set image deployment/web-app web-app=nginx:1.26

# 업데이트 과정 실시간 감시 (다른 터미널에서)
kubectl get pods -w

# 업데이트 상태 확인
kubectl rollout status deployment/web-app

# 업데이트 히스토리 확인
kubectl rollout history deployment/web-app

# 롤백 (이전 버전으로 즉시 복구)
kubectl rollout undo deployment/web-app

# 롤백 확인
kubectl rollout history deployment/web-app
```

# STEP 3 — Service 유형 + Ingress (13:00~14:30)

## 3-1. ClusterIP (내부 통신 전용)

```bash
kubectl apply -f svc-clusterip.yaml
kubectl get svc web-app-clusterip

# ClusterIP는 클러스터 내부에서만 접근 가능
# 임시 파드로 내부 DNS 및 서비스 디스커버리 테스트
kubectl run curl-test --image=curlimages/curl:latest -it --rm \
  --restart=Never -- sh -c "curl -s web-app-clusterip.lab-day1.svc.cluster.local"

# ↑ 서비스명.네임스페이스.svc.cluster.local — 이것이 쿠버네티스 서비스 디스커버리
```

## 3-2. LoadBalancer — NCP에서 실제 공인 IP 발급

```bash
kubectl apply -f svc-loadbalancer.yaml

# 공인 IP 할당 대기 (1~3분 소요) — EXTERNAL-IP가 <pending>에서 실제 IP로 변경됨
kubectl get svc web-app-lb -w

# 발급된 외부 IP로 접근 테스트
EXTERNAL_IP=$(kubectl get svc web-app-lb -o jsonpath='{.status.loadBalancer.ingress[0].hostname}')
# .status.loadbalancer.ingress[0].ip가 ncp에는 없고 .hostname임.
echo "External IP: $EXTERNAL_IP"
curl http://$EXTERNAL_IP
```

📍 핵심 체감 포인트: EXTERNAL-IP가 <pending>에서 실제 NCP 공인 IP로 바뀌는 순간 — NCP Cloud Controller Manager가 자동으로 로드밸런서를 프로비저닝한 것입니다.

## 3-3. Ingress — 경로 기반 라우팅

```bash
# Ingress Controller 설치 (NGINX Ingress)
kubectl apply -f https://raw.githubusercontent.com/kubernetes/ingress-nginx/controller-v1.9.4/deploy/static/provider/cloud/deploy.yaml

# Ingress Controller 파드 준비 대기
kubectl wait --namespace ingress-nginx \
  --for=condition=ready pod \
  --selector=app.kubernetes.io/component=controller \
  --timeout=120s

# 두 번째 애플리케이션 배포 (경로 기반 라우팅 데모용)
kubectl create deployment api-app --image=hashicorp/http-echo \
  --replicas=2 -n lab-day1 \
  -- /http-echo -text="Hello from API service"

kubectl expose deployment api-app --port=5678 --target-port=5678 -n lab-day1

# Ingress 리소스 생성
cat > ingress-app.yaml << 'EOF'
apiVersion: networking.k8s.io/v1
kind: Ingress
metadata:
  name: lab-ingress
  namespace: lab-day1
  annotations:
    nginx.ingress.kubernetes.io/rewrite-target: /
spec:
  ingressClassName: nginx
  rules:
  - http:
      paths:
      - path: /web
        pathType: Prefix
        backend:
          service:
            name: web-app-clusterip
            port:
              number: 80
      - path: /api
        pathType: Prefix
        backend:
          service:
            name: api-app
            port:
              number: 5678
EOF

kubectl apply -f ingress-app.yaml
kubectl get ingress -n lab-day1

# Ingress Controller의 외부 IP 확인 후 경로 테스트
INGRESS_IP=$(kubectl get svc -n ingress-nginx ingress-nginx-controller \
  -o jsonpath='{.status.loadBalancer.ingress[0].hostname}')
curl http://$INGRESS_IP/web
curl http://$INGRESS_IP/api
```

# STEP 4 — Auto Healing 실전 실습 (14:30~16:00)

🔥 이 섹션이 minikube와 가장 차별화되는 핵심입니다. 실제 노드를 강제 종료하고 k8s가 자동으로 복구하는 과정을 실시간으로 관찰합니다.

## 4-1. 파드 강제 삭제 → 자동 재생성

```bash
# 현재 파드 목록과 노드 배치 확인
kubectl get pods -o wide -n lab-day1

# 파드 하나를 강제 삭제
POD_NAME=$(kubectl get pods -n lab-day1 -l app=web-app \
  -o jsonpath='{.items[0].metadata.name}')
echo "삭제할 파드: $POD_NAME"

# 다른 터미널에서 실시간 감시 시작
kubectl get pods -n lab-day1 -w &

# 파드 강제 삭제
kubectl delete pod $POD_NAME -n lab-day1

# 관찰: Terminating → 새 파드 자동 생성 → Running
# ReplicaSet Controller가 desired state(6개)를 즉시 복구
kubectl get pods -n lab-day1
```

## 4-2. 컨테이너 내부 장애 주입 → Liveness Probe 자동 재시작

```bash
kubectl apply -f pod-liveness-test.yaml

# 실시간 감시: 20초 후 RESTARTS 카운터가 올라가는 것을 확인
kubectl get pod liveness-demo -n lab-day1 -w

# 이벤트 로그로 재시작 이유 확인
kubectl describe pod liveness-demo -n lab-day1 | grep -A 20 Events
```

## 4-3. 노드 장애 시뮬레이션 (핵심 실습)

```bash
# 현재 파드의 노드 분산 상태 확인
kubectl get pods -n lab-day1 -o wide

# 노드 하나를 스케줄링 불가 상태로 전환 (Cordon)
NODE_TO_DRAIN=$(kubectl get nodes -o jsonpath='{.items[0].metadata.name}')
echo "격리할 노드: $NODE_TO_DRAIN"

# 다른 터미널에서 파드 변화 감시
kubectl get pods -n lab-day1 -o wide -w &

# 노드 Cordon: 신규 파드 스케줄링 차단
kubectl cordon $NODE_TO_DRAIN
kubectl get nodes   # STATUS: Ready,SchedulingDisabled 확인

# 노드 Drain: 실행 중인 파드를 다른 노드로 강제 이주
kubectl drain $NODE_TO_DRAIN \
  --ignore-daemonsets \
  --delete-emptydir-data \
  --force

# 관찰: 해당 노드의 파드가 다른 2개 노드로 재배치됨
kubectl get pods -n lab-day1 -o wide

# 복구: 노드 다시 스케줄링 허용 (Uncordon)
kubectl uncordon $NODE_TO_DRAIN
# uncorden한다고 해서 기존 노드로 돌아가는 것은 아님
kubectl get nodes

# 파드 재분산 확인
kubectl get pods -n lab-day1 -o wide
```

# STEP 5 — HPA + Cluster Autoscaler (16:00~17:30)

## 5-1. Metrics Server 확인

```bash
# NKS는 기본적으로 metrics-server 포함 여부 확인
kubectl get deployment metrics-server -n kube-system 2>/dev/null \
  || echo "metrics-server 없음, 수동 설치 필요"

# 없는 경우 설치 (있었음)
kubectl apply -f https://github.com/kubernetes-sigs/metrics-server/releases/latest/download/components.yaml

# 현재 리소스 사용량 확인 (metrics-server 준비에 1~2분 소요)
kubectl top nodes
kubectl top pods -n lab-day1
```

## 5-2. HPA (Horizontal Pod Autoscaler) 설정

```bash
kubectl apply -f deployment-hpa-target.yaml
kubectl expose deployment php-apache --port=80 -n lab-day1

# HPA 생성: CPU 50% 초과 시 스케일아웃, 최소 1 ~ 최대 10개
kubectl autoscale deployment php-apache \
  --cpu-percent=50 \
  --min=1 \
  --max=10 \
  -n lab-day1
# 내 실험상 7개 이상 가지 않았음
kubectl get hpa -n lab-day1
```

# 5-3. 부하 주입 → 실제 스케일아웃 관찰

```bash
# 터미널 1: HPA 실시간 감시
watch -n 2 kubectl get hpa -n lab-day1

# 터미널 2: 파드 수 변화 감시
watch -n 2 kubectl get pods -n lab-day1 -l app=php-apache

# 터미널 3: 부하 주입 (무한 HTTP 요청)
kubectl run load-generator \
  --image=busybox:1.28 \
  --restart=Never \
  -n lab-day1 \
  -- /bin/sh -c "while sleep 0.001; do wget -q -O- http://php-apache.lab-day1.svc.cluster.local; done"
# 부하가 더 큰게 필요한 듯?
# 관찰 포인트:
# 1. HPA TARGETS의 CPU% 가 급격히 상승
# 2. REPLICAS 가 1 → 2 → 4 → 더 늘어남 (자동 스케일아웃)
# 3. 노드 3개의 총 가용 CPU를 초과하면 Cluster Autoscaler가 노드 증설
kubectl get nodes -w   # 새 노드가 추가되는지 관찰

# 부하 제거 후 스케일인 확인 (약 5분 후 파드 수 감소)
kubectl delete pod load-generator -n lab-day1
```

📍 핵심 체감: 파드가 늘어나다가 노드 자원이 부족해지면 NCP 콘솔에서 실제 서버 인스턴스가 새로 생성되는 것을 볼 수 있습니다. 이것이 Cluster Autoscaler입니다.

# STEP 6 — ConfigMap / Secret / PersistentVolume (17:30~18:00)

## 6-1. ConfigMap

```bash
# ConfigMap 생성
kubectl create configmap app-config \
  --from-literal=APP_ENV=production \
  --from-literal=LOG_LEVEL=info \
  --from-literal=DB_HOST=postgres.lab-day1.svc.cluster.local \
  -n lab-day1

kubectl describe configmap app-config -n lab-day1

# ConfigMap을 환경변수로 주입하는 파드
# cat > pod-with-config.yaml << 'EOF'
# <생략>

kubectl apply -f pod-with-config.yaml
kubectl logs config-demo -n lab-day1
```

## 6-2. Secret

```bash
# Secret 생성 (base64 자동 인코딩)
kubectl create secret generic db-credentials \
  --from-literal=username=admin \
  --from-literal=password=SuperSecret123! \
  -n lab-day1

# Secret 확인 (값은 base64 인코딩으로 마스킹됨)
kubectl get secret db-credentials -n lab-day1 -o yaml

# 디코딩 확인
kubectl get secret db-credentials -n lab-day1 \
  -o jsonpath='{.data.password}' | base64 --decode
```

## 6-3. PersistentVolume (NCP Block Storage)

```bash
kubectl apply -f pvc-demo.yaml

# PVC 상태 확인 (Bound가 될 때까지 대기)
kubectl get pvc -n lab-day1 -w

# 자동 생성된 PV 확인
kubectl get pv

# PVC를 사용하는 파드
# cat > pod-with-pvc.yaml << 'EOF'
# <내용 생략>

kubectl apply -f pod-with-pvc.yaml

# 데이터 쓰기 테스트
kubectl exec storage-demo -n lab-day1 -- sh -c "echo 'Hello NKS Storage' > /data/test.txt"
kubectl exec storage-demo -n lab-day1 -- cat /data/test.txt

# 파드를 재시작해도 데이터 유지 확인
kubectl delete pod storage-demo -n lab-day1
kubectl apply -f pod-with-pvc.yaml
kubectl exec storage-demo -n lab-day1 -- cat /data/test.txt   # 데이터 그대로
```

## 🌙 1일차 마무리 — 리소스 정리 (종료 전 필수)

```bash
# 오늘 실습 내용 전체 확인
kubectl get all -n lab-day1

# 클러스터는 내일도 사용하므로 네임스페이스만 정리
# (클러스터 자체는 삭제하지 않음)
kubectl delete namespace lab-day1

# 단, load generator가 남아있는 경우 확인
kubectl get pods --all-namespaces | grep -v kube-system
```
