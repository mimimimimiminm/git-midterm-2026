
# 08. Kubernetes

## 1. 학습 목표
- Kubernetes의 기본 개념과 컨테이너 오케스트레이션의 필요성 이해
- minikube 또는 kind를 설치하고 Kubernetes 클러스터 실행
- kubectl 명령어를 사용하여 클러스터 및 리소스 확인
- Pod, Deployment, ReplicaSet의 관계 이해
- Deployment의 자가 치유와 스케일링 실습
- 직접 만든 이미지를 Kubernetes에서 실행

## 2. Kubernetes란?

Kubernetes는 여러 컨테이너를 관리하고 배포하기 위한 오케스트레이션 도구이다. Docker Compose가 여러 컨테이너를 함께 실행하고 관리하는 데 사용된다면, Kubernetes는 여러 서버와 컨테이너의 상태를 관리하고 원하는 상태를 유지하는 데 활용된다.

### 주요 개념
- **Cluster**: Kubernetes가 컨테이너를 관리하는 전체 환경
- **Pod**: Kubernetes에서 컨테이너를 실행하는 기본 단위
- **Deployment**: 원하는 Pod 개수와 업데이트 방식을 관리
- **ReplicaSet**: 지정한 개수의 Pod가 유지되도록 관리
- **kubectl**: Kubernetes 클러스터를 제어하고 상태를 확인하는 명령어 도구

## 3. kubectl 주요 명령어

| 명령어 | 설명 |
|---|---|
| kubectl get nodes | 클러스터 노드 확인 |
| kubectl cluster-info | 클러스터 정보 확인 |
| kubectl get pods | Pod 목록 확인 |
| kubectl get pods -A | 모든 네임스페이스의 Pod 확인 |
| kubectl get deployments | Deployment 확인 |
| kubectl get replicasets | ReplicaSet 확인 |
| kubectl describe pod 이름 | Pod 상세 정보 확인 |
| kubectl logs 이름 | 컨테이너 로그 확인 |
| kubectl delete pod 이름 | Pod 삭제 |

## 4. 주요 실습 내용

### 4-1. 클러스터 확인

kubectl을 이용하여 현재 연결된 클러스터와 노드의 상태를 확인하였다.

```bash
kubectl config current-context
kubectl get nodes -o wide
kubectl cluster-info
kubectl get pods -A
```

### 4-2. Pod 실행

nginx 이미지를 이용하여 Pod를 생성하고 실행 상태를 확인하였다.

```bash
kubectl run mynginx --image=nginx
kubectl get pods
```

### 4-3. Deployment와 자가 치유

Pod를 직접 생성하는 방식과 Deployment를 이용하는 방식의 차이를 학습하였다. Deployment는 ReplicaSet을 관리하고 ReplicaSet은 지정된 개수의 Pod를 유지한다. Deployment가 관리하는 Pod를 삭제하면 새로운 Pod가 생성되는 자가 치유 기능을 확인할 수 있다.

```bash
kubectl create deployment mynginx --image=nginx
kubectl get deploy,rs,pods
kubectl scale deployment mynginx --replicas=5
kubectl get pods
kubectl scale deployment mynginx --replicas=2
```

### 4-4. 내 이미지 배포하기

기존에 생성한 Guestbook 이미지를 Kubernetes에서 실행하고 포트 포워딩을 통해 브라우저로 접속하는 실습을 진행하였다.

```bash
kubectl create deployment guestbook --image=ghcr.io/내아이디/guestbook:v1
kubectl get pods -w
kubectl logs -l app=guestbook
kubectl port-forward deployment/guestbook 8080:5000
```

브라우저에서 http://localhost:8080 으로 접속하여 실행 결과를 확인한다.

## 5. 실습 중 확인한 문제 상황

- **ImagePullBackOff**: 이미지 이름이나 태그 오류, 저장소 접근 권한 등을 확인한다.
- **Pending**: 노드 자원 부족 여부를 확인한다.
- **address already in use**: 이미 사용 중인 포트를 확인하고 다른 포트를 사용한다.
- **port-forward 연결 종료**: 연결된 Pod가 삭제된 경우 다시 실행한다.
