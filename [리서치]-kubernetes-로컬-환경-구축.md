## 개요
kubernetes를 클라우드 서버에 올리기 앞서서 로컬 환경으로 테스트 하기 위한 개발환경 셋팅
## kubernetes에 대한 이해
### kubernete와 관련된 용어 정리
- 워크로드(workload): Kubernetes에서 구동되는 애플리케이션을 의미하며 한 개 혹은 여러 개의 pod들로 구성됨
- 파드(pod): 쿠버네티스에서 생성하고 관리할 수 있는 배포 가능한 가장 작은 단위로 하나 이상의 컨테이너 그룹
     - 같은 pod 안에 있는 컨테이너들은 리소스를 공유함

![kuberentes](https://github.com/choorai/excuse-me-backend/assets/70303795/d584a54c-6d86-4913-b575-04d070cd8c73)

워크로드와 파드를 배달의 민족 서비스에 빗대서 살펴보면 워크로드는 배달의 민족 서비스를 의미하며 파드는 배달의 민족 서비스를 구성하는 각각의 시스템으로 결제 시스템, 주문 시스템, 배달 시스템으로 볼 수 있다.

### Kubernetes를 이용하는 이유
- 컨테이너들을 관리하고 조율 하기 위해서 Kubernetes를 이용함
    - 하나의 컨테이너가 트래픽 부하나 에러로 인해 다운이되었을 때 이를 개발자가 확인하고 재실행을 하게 되면 서비스가 중단되어 있는 시간이 길어짐
    - 즉, 컨테이너를 실시간으로 관리할 수 서비스가 필요함

### Kubernetes가 제공하는 기능
- 서비스 디스커버리와 로드 밸런싱
- 스토리지 오케스트레이션
- 자동화된 롤아웃과 롤백
- 자동화된 빈 패킹
- 자동화된 복구
- 시크릿과 구성 관리

## 로컬 환경 구축
### 사전 도구 설치
- MiniKube: 로컬 환경에서 Kubernetes를 쉽게 실행할 수 있는 도구
- Kubectl: Kubectl은 Kubernetes의 Cluster와 통신하여 다양한 Object를 관리할 수 있는 CLI 도구
```
// MiniKube 설치
brew install minikube

// kubectl 설치
brew install 
```
### Minikube 사용하기
- minikube 를 실행하는 명령어
```
// Kubernetes의 버전을 명시해 실행하는 명령어
minikube start --kubernetes-version [실행할려는 버전]

// 가장 최신버전으로 실행하는 명령어
minikube start

// 다중 노드로 실행하는 명령어
minikube start -n 2
```

![k1](https://github.com/choorai/excuse-me-backend/assets/70303795/f9ab8d01-c66a-4769-9880-00fd120b3349)
![k2](https://github.com/choorai/excuse-me-backend/assets/70303795/e1d8b075-442f-46b8-b5bb-88c77cb59f02)
![k3](https://github.com/choorai/excuse-me-backend/assets/70303795/de2f12d5-8cd8-43c5-a5ea-a5329ab34720)

위와 같이 실행 명령어를 입력하면 docker image를 다운로드 받고 이를 통해서 minikube container를 실행해 Kubernetes cluster를 생성합니다.

- minikube를 사용하는 다른 명령어
```
// minikube를 일시정지하는 명령어
minikube pause

// minikube를 재가동하는 명령어
minikube unpause

// minikube를 종료하는 명령어
minikube stop

// minikube를 삭제하는 명렁어
minikube delete --all
```
## 기대효과
- 팀원들이 로컬환경에서 쿠버네티스에 대한 다양한 실험 가능
- 쿠버네티스에 대한 숙련도 향상

## 참고자료
- [Kubernetes 공식문서](https://kubernetes.io/ko/docs/concepts/overview/)
- https://www.devkuma.com/docs/kubernetes/minikube/
