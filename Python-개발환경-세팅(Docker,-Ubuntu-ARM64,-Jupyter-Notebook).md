# Python 개발환경 세팅 (Docker, Ubuntu ARM64, Jupyter Notebook)

> 이 페이지는 한국어와 영어 두 가지 버전으로 제공됩니다. / This page is provided in both Korean and English.

**[한국어](#한국어) | [English](#english)**

---

## 한국어

### 1. 목적
'Docker'를 활용하여 ARM64, Ubuntu20.04(LTS) 가상환경 기반의 주피터노트북(Python3, R) 개발환경 세팅

### 2. 글쓴이의 설치환경
- macbook air with M1 chip
- Mac OS에서 Homebrew(패키지 매니저), iTerm2(터미널 앱) 등으로 개발자 멋 뿜뿜 내고 싶은 분은 "44BITS" 미디어를 참고하세요!!
  https://www.44bits.io/ko/post/setup-apple-silicon-m1-for-developers
  위 링크에 나오는 '도커' 설치 내용은 M1맥북에서 로제타를 활용하여 x86_64 기반의 docker를 설치하는 내용입니다.
  이와 다르게 제 글에서는 Apple silicon(ARM64) 기반의 docker 환경에서 진행하였습니다.

### 3. Docker 설치
https://www.docker.com/products/docker-desktop

Apple silicon chip 인 경우, "Mac with Apple Chip" 버튼을 선택하세요.

이외 각자 컴퓨터 환경에 알맞은 desktop 버전을 다운로드하여 설치해주세요.

### 4. Docker?
https://subicura.com/2017/01/19/docker-guide-for-beginners-1.html
"subicura"님의 안내서를 참고하세요. 좋은 글 감사드립니다!

### 5. Linux Container 실행
(포트 바인딩을 적용한 컨테이너 생성 및 실행)
```
$ docker run -it -p 8888:8888 --name "컨테이너 이름" ubuntu:20.04 /bin/bash
```
포트 바인딩? host pc(저의 경우 맥북 에어)에서 http 방식으로 가상화 PC(ubuntu)에 접속할 때 port 설정을 하기 위함

host pc(저의 경우 맥북 에어)에서 크롬 등 브라우저 실행 후에 "localhost:8888" url을 접속하면 내가 실행한 컨테이너(port:8888)에 접속하고 해당 컨테이너의 8888 port로 접속하기 위함. (물론 그 '8888'은 주피터 노트북!)

ubuntu20.04 버전이 설치되어 있지 않은 경우 위 명령어 실행 시 우분투를 다운로드하여 설치까지 해준다!

--name 옵션을 통한 '컨테이너 이름'("컨테이너 이름")은 자유롭게 작성하세요! 옵션을 하지 않으면 임의의 이름이 부여됩니다.

(컨테이너 실행한 상태에서 터미널 접속)
```
$ docker exec -it "컨테이너 이름" /bin/bash
```
이후에 도커앱에서 "컨테이너 이름" 컨테이너를 실행한 후에, 터미널에서 컨테이너를 접속할 때 위 명령어를 입력하시면 됩니다.

(Container ip 확인)
```
docker inspect dea7366f7384 | grep IPAddress
```

(실행중인 도커가 있을때)
```
$ docker exec -it dragon_jupyter /bin/bash
```

(컨테이너 목록 조회)
```
$ docker ps -a
```

(컨테이너 실행)
```
$ docker start "컨테이너 이름"
```

### 6. 우분투 환경설정
(사용자 계정 추가)
```
$ sudo adduser (user name)
$ usermod -aG sudo (user name)
```

(사용자 계정 로그인)
```
$ su (user name)
```

(우분투 초기 환경설정)
```
$ apt-get update
$ apt-get install sudo
$ sudo apt-get install build-essential
```
C/C++ 컴파일러와 C/C++를 위한 라이브러리, 헤더파일, make같은 유틸리티 도구 등이 포함
```
$ apt-get install curl
$ apt-get install libxml2-dev
$ apt-get install vim
$ apt-get install git
```

(우분투 나눔폰트 설치)
```
$ cd /usr/share/fonts
$ sudo wget http://cdn.naver.com/naver/NanumFont/fontfiles/NanumFont_TTF_ALL.zip
$ sudo unzip NanumFont_TTF_ALL.zip -d NanumFont
$ sudo rm -f NanumFont_TTF_ALL.zip
```

### 7. Python, Jupyter notebook 설치
(Python3 설치)
```
$ sudo apt install python3.12
$ sudo apt install python3-pip
$ pip3 install --upgrade pip
```

(matplotlib 설치)
```
$ pip3 install jupyter
```

(jupyter notebook 실행을 위한 링크 설정)
```
$ vim ~/.bashrc
export PATH=$PATH:~/.local/bin
```

(주피터 노트북 실행, 아래 로컬 호스트 주소)
```
$ jupyter notebook --ip 172.17.0.2 --allow root
```

오류 나면 ->
```
python3 -m notebook --ip 172.17.0.2 --allow root
```
http://localhost:8888

### 마치며...
주피터 노트북에서 R 개발 환경까지 설치하실 경우 [Link](https://github.com/AndrewLee-Korea/my_jupyter_notebook/wiki/R-%EA%B0%9C%EB%B0%9C%ED%99%98%EA%B2%BD-%EC%84%B8%ED%8C%85(Jupyter-Notebook))를 클릭하세요.


---


## English

### 1. Purpose
Set up a Jupyter Notebook (Python3, R) development environment on an ARM64, Ubuntu 20.04 (LTS) virtual environment using Docker.

### 2. Author's Setup Environment
- MacBook Air with M1 chip

### 3. Installing Docker
https://www.docker.com/products/docker-desktop

If you have an Apple silicon chip, select the "Mac with Apple Chip" button.

Otherwise, download and install the Docker Desktop version that matches your computer's environment.

### 4. Running Linux Container
Open the Terminal app on macOS, or install and open another terminal app such as [iTerm2](https://iterm2.com/), then enter the prompt below.

(Create and run a container with port binding)
```
$ docker run -it -p 8888:8888 --name "container-name" ubuntu:20.04 /bin/bash
```
Why port binding? It maps a port on the host PC (in my case, a MacBook Air) so it can connect to the virtualized PC (Ubuntu) over HTTP.

After running the container, open a browser (e.g., Chrome) on the host PC and go to "localhost:8888" — this connects to your running container (port 8888), which forwards to the same port inside the container. (And of course, that "8888" is Jupyter Notebook!)

If the ubuntu:20.04 image is not already installed, running the command above will download and install it automatically.

You can name the container freely using the `--name` option ("container-name"). If you omit this option, a random name will be assigne.

(Access the terminal of a running container)
```
$ docker exec -it "container-name" /bin/bash
```
After starting the container from the Docker app, use the command above in your terminal to access it.

(Check the container's IP address)
```
docker inspect dea7366f7384 | grep IPAddress
```

(If the container is already running)
```
$ docker exec -it dragon_jupyter /bin/bash
```

(List all containers)
```
$ docker ps -a
```

(Start a container)
```
$ docker start "container-name"
```

### 5. Ubuntu Environment Setup
(Add a user account)
```
$ sudo adduser (user name)
$ usermod -aG sudo (user name)
```

(Log in as the user account)
```
$ su (user name)
```

(Initial Ubuntu environment setup)
```
$ apt-get update
$ apt-get install sudo
$ sudo apt-get install build-essential
```
Includes the C/C++ compiler, libraries and header files for C/C++, and utility tools such as `make`.
```
$ apt-get install curl
$ apt-get install libxml2-dev
$ apt-get install vim
$ apt-get install git
```

### 6. Installing Python and Jupyter Notebook
(Install Python3)
```
$ sudo apt install python3.12
$ sudo apt install python3-pip
$ pip3 install --upgrade pip
```

(Install Jupyter)
```
$ pip3 install jupyter
```

(Set up the PATH so the `jupyter` command is available)
```
$ vim ~/.bashrc
export PATH=$PATH:~/.local/bin
```

(Run Jupyter Notebook — use the local host address below)
```
$ jupyter notebook --ip 172.17.0.2 --allow root
```

If you get an error, try:
```
python3 -m notebook --ip 172.17.0.2 --allow root
```
http://localhost:8888

### Closing
If you would also like to set up the R development environment through Jupyter Notebook, click the [Link](https://github.com/AndrewLee-Korea/my_jupyter_notebook/wiki/R-%EA%B0%9C%EB%B0%9C%ED%99%98%EA%B2%BD-%EC%84%B8%ED%8C%85(Jupyter-Notebook)).