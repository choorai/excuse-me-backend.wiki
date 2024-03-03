# CI/CD Github Action, Docker hub 배포

- 저자 : 홍석주
- 문서 종류 : 가이드

## 배경 및 목적

Github Action을 활용하여 빌드된 스프링 산출물을 Docker 이미지로 push하여 EC2에 배포

### 배포 플로우

1. 지정한 브랜치로 github에 push가 되면 Github Action이 수행
2. Github Action을 통해 build가 진행되고, jar 산출물을 Docker 이미지로 만들어 Docker hub에 배포
3. Code Deploy OR SSH 명령어를 통해 EC2에서 컨테이너를 재기동하는 방식 사용

![image](https://github.com/choorai/excuse-me-backend/assets/24751937/25a473ee-8cec-4fb8-9800-3ac9a6225a45)

### 적용해보기 (아직 계정도 없고해서 나중에 정리해볼 예정)