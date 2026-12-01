# 09. Kubernetes 배포와 서비스

## 1. 학습 목표

- Deployment, ReplicaSet, Pod의 관계 이해
- Kubernetes Service가 필요한 이유 이해
- Label과 Selector의 연결 원리 이해
- deployment.yaml과 service.yaml 작성 및 배포
- 스케일링, 롤링 업데이트, 롤백 실습

## 2. Kubernetes 핵심 개념

### Deployment
- 원하는 Pod 개수와 업데이트 방식을 관리한다.
- ReplicaSet을 관리한다.

### ReplicaSet
- 지정한 개수의 Pod가 유지되도록 관리한다.

### Pod
- Kubernetes에서 컨테이너가 실행되는 기본 단위이다.

### 구조
Deployment → ReplicaSet → Pod

## 3. Service와 Label / Selector

- Pod는 교체될 때 IP 주소가 변경될 수 있다.
- Service는 안정적인 접근 주소를 제공하고 여러 Pod로 요청을 전달한다.
- Label은 Kubernetes 오브젝트를 구분하는 표시이다.
- Selector는 특정 Label을 가진 Pod를 선택한다.

이번 실습에서는 app: guestbook을 사용하였다.

레이블이 일치해야 하는 위치:
- Deployment의 selector.matchLabels
- Deployment의 template.metadata.labels
- Service의 selector

## 4. Service의 포트 구조

이번 실습에서는 NodePort를 사용하였다.

- nodePort: 30080 - 외부에서 접근하는 포트
- port: 80 - Service가 요청을 받는 포트
- targetPort: 5000 - Pod 내부 애플리케이션 포트

요청 흐름:
브라우저 → NodePort → Service → Pod

## 5. 주요 실습 및 명령어

### Deployment 배포

```bash
kubectl apply -f k8s/deployment.yaml
kubectl get deployments
kubectl get replicasets
kubectl get pods
