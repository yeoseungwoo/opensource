# Docker 기초 실습 (팀별과제)

- 11조: 조재민, 여승우, 김동윤, 박상혁
- 보고서: [doc/[도커실습] 11조, (조재민, 여승우, 김동윤, 박상혁).docx](<doc/[도커실습] 11조, (조재민, 여승우, 김동윤, 박상혁).docx>)

## 폴더 구조
```
.
└── doc/       보고서 (docx)
    └── img/   실습 스크린샷
```

## 실습 순서

| 단계 | 내용 | 주요 명령 |
|---|---|---|
| 1 | Docker 설치 확인 | `docker --version`, `docker run hello-world` |
| 2 | ubuntu:20.04 컨테이너에서 python 설치, test.py 작성, 재시작 후 유지 확인 | `docker ps -a`, `docker start`, `docker attach` |
| 3 | Dockerfile로 이미지 빌드 후 실행 | `docker build -t 20221234_ex4 .`, `docker run 20221234_ex4` |
| 4 | Docker Hub에 이미지 업로드 | `docker tag`, `docker push` |
| 5 | Docker Hub 저장소 확인 | |
| 6 | 업로드한 이미지를 받아서 실행 | `docker pull`, `docker run -it` |

## 스크린샷

1. 설치 확인

   ![설치 확인](doc/img/1-install.png)

2. 컨테이너 작업과 재시작

   ![컨테이너](doc/img/2-container.png)

3. 이미지 빌드와 실행

   ![빌드](doc/img/3-build.png)

4. Docker Hub push

   ![push](doc/img/4-push.png)

5. Docker Hub 저장소

   ![Docker Hub](doc/img/5-dockerhub.png)

6. pull 후 실행

   ![pull](doc/img/6-pull-run.png)
