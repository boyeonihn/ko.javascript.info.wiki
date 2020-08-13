# 로컬서버 생성하기(Docker)

본 글에선 Docker를 활용한 로컬서버 세팅 방법을 설명합니다.

## 선행필수사항
[Docker 설치](https://www.docker.com/products/docker-desktop) 

## 세팅방법

1. Docker 이미지 받아오기
```Bash
docker pull hkle2000/modern-javascript-server
```
2. 서버 저장소 클론하기
```Bash
git clone https://github.com/<your-github-id>/ko.javascript.info.git
```

3. Docker cli 를 활용하여 실행
```Bash
# -v : git clone 으로 받은 소스폴더의 절대경로를 Docker 컨테이너의 /ko.javascript.info 경로에 마운트 해줍니다.
# -p 는 바인딩할 포트 입니다.ex) 8888:3000
docker run -v <your-local-absolute-path>/ko.javascript.info/:/ko.javascript.info -p 8888:3000 -d hkle2000/modern-javascript-server
```
4. 정상 실행 확인 
ex) http://localhost:8888
```Bash
# Docker CLI 를 통한 컨테이너 확인도 가능합니다.
docker ps
```