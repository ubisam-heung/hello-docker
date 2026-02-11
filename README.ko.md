# 🐳 Docker + VS Code 연동 가이드

Windows 환경에서  
**Docker Desktop 설치 → WSL2 설정 → VS Code 연동 → 컨테이너 실행**까지  
전 과정을 실행하기 위한 기초 가이드입니다. 

> 목적:  
> - Docker 기본 사용법 익히기  
> - VS Code와 Docker 연동 흐름 이해  

---

## 📌 목차

- Docker Desktop 설치 및 기본 설정
- WSL2 기반 Linux 컨테이너 환경 이해
- VS Code와 Docker 연동
- 간단한 컨테이너 실행 (nginx)

---

## 🖥️ 개발 환경

| 항목 | 내용 |
|---|---|
| OS | Windows 11 |
| CPU | Intel (amd64) |
| Docker | Docker Desktop |
| WSL | WSL2 (Ubuntu) |
| Editor | Visual Studio Code |

---

## 1️⃣ Docker Desktop 설치

### 1. Docker 다운로드
- https://www.docker.com/products/docker-desktop  
![Docker 홈페이지](images/docker1.png)

- **Docker Desktop for Windows** 다운로드
![Docker 다운로드](images/docker2.png)

### 2. 설치 옵션
설치 중 아래 옵션을 선택합니다.

- ✔ **Use WSL 2 instead of Hyper-V (recommended)**
- ❌ Allow Windows Containers
- ✔ Add shortcut to desktop (선택)

---

### 3. 설치 완료 확인
Docker Desktop 실행 후 정상 구동 여부를 확인합니다.

- 작업 표시줄에 고래 아이콘이 뜨는지 확인
- Docker Desktop Dashboard에서 화면과 같은 상태인지 확인

![Docker Desktop 대시보드](images/docker4.png)

---

## 2️⃣ WSL2 설정 확인

Docker Desktop 설치 후 WSL2가 정상 동작하는지 확인합니다.

```bash
wsl --install
wsl --list --verbose
```

![WSL2 화면](images/bash.png)

### 2. WSL Integration 활성화
Docker Desktop에서 WSL 연동을 켭니다.
![WSL 사용 화면](images/usewsl2.png)

- Settings -> Resources -> WSL Integration
- Ubuntu 체크 활성화

![WSL Integration 설정](images/ubuntu.png)

---

## 3️⃣ VS Code와 Docker 연동

### 1. VS Code 확장 설치
VS Code에서 아래 확장을 설치합니다.

- **Docker (Microsoft)**
- **Remote - WSL**

![VS Code 확장 설치](images/dockerextension.png)
![VS Code 확장 설치](images/remotewsl.png)

### 2. Docker 확장 동작 확인
VS Code 왼쪽 사이드바에 Docker 아이콘이 보이면 정상입니다.

![Docker 아이콘 확인](images/dockericon.png)

---

## 4️⃣ 간단한 컨테이너 실행 (nginx)

### 1. nginx 이미지 실행

```bash
docker run -d -p 8080:80 --name webserver nginx
```

![nginx 컨테이너 실행](images/nginxdownload.png)

### 2. 브라우저에서 확인
브라우저에서 아래 주소로 접속합니다.

```
http://localhost:8080
```

정상적으로 nginx 기본 페이지가 나오면 성공입니다.

![nginx 접속 화면](images/nginxpage.png)

### 3. 컨테이너 상태 확인

```bash
docker ps
```

![docker ps 결과](images/dockerps.png)

### 4. 컨테이너 중지 및 삭제 (선택)

```bash
docker stop webserver
docker rm webserver
```
---
