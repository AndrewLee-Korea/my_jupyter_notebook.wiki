# Python 개발환경 세팅(Docker, Ubuntu ARM64, Jupyter)<br>

## 1. 목적
 - 'Docker'를 활용하여 ARM64, Ubuntu20.04(LTS) 가상환경 기반의 주피터노트북(Python3, R) 개발환경 세팅
<br><br>
## 2. 글쓴이의 설치환경
 - macbook air with M1 chip
 - Mac OS에서 Homebrew(패키지 매니저), iTerm2(터미널 앱) 등으로 개발자 멋 뿜뿜 내고 싶은 분은 "44BITS" 미디어를 참고하세요!!<br>
   https://www.44bits.io/ko/post/setup-apple-silicon-m1-for-developers
   **위 링크에 나오는 '도커'설치 내용은 M1맥북에서 로제타를 활용하여 x86_64 기반의 docker를 설치하는 내용입니다.**<br>
   **이와 다르게 제 글에서는 Apple silicon(ARM64) 기반의 docker 환경에서 진행하였습니다.** 
<br><br>
## 3. 도커설치
 - https://www.docker.com/products/docker-desktop
  >> * Apple silicon chip 인 경우, "Mac with Apple Chip" 버튼을 선택하세요.<br>
  >> * 이외 각자 컴퓨터 환경에 알맞은 desktop 버전을 다운로드하여 설치해주세요.
<br><br>
## 4. 도커?
 - https://subicura.com/2017/01/19/docker-guide-for-beginners-1.html
  >> * "subicura"님의 안내서를 참고하세요. 좋은 글 감사드립니다!
<br><br>
## 5. 도커 설치 및 실행
 - (포트 바인딩을 적용한 컨테이너 생성 및 실행)
<br> $ docker run -it -p 8888:8888 --name _"컨테이너 이름"_ ubuntu:20.04 /bin/bash
  >> * 포트 바인딩? host pc(저의 경우 맥북 에어)에서 http 방식으로 가상화 PC(ubuntu)에 접속할 때 port 설정을 하기 위함<br>
  >> * host pc(저의 경우 맥북 에어)에서 크롬 등 브라우저 실행 후에 "localhost:8888" url을 접속하면 내가 실행한 컨테이너(port:8888)에 접속하고 해당 컨테이너의 8888 port로 접속하기 위함. (물론 그 '8888'은 주피터노트북!)<br>
  >> * ubuntu20.04 버전이 설치되어 있지 않은 경우 위 명령어 실행 시 우분투를 다운로드하여 설치까지 해준다!<br>
  >> * --name 옵션을 통한 '컨테이너 이름'(_"컨테이너 이름"_)은 자유롭게 작성하세요! 옵션을 하지 않으면 임의의 이름이 부여됩니다.(과학자 이름 랜덤 조합) 
 - (컨테이너 실행한 상태에서 터미널 접속)
<br> $ docker exec -it _"컨테이너 이름"_ /bin/bash
  >> * 이후에 도커앱에서 _"컨테이너 이름"_ 컨테이너를 실행한 후에, 터미널에서 컨테이너를 접속할 때 위 명령어를 입력하시면 됩니다.
 - (Container ip 확인)
<br> docker inspect dea7366f7384 | grep IPAddress
 - ((실행중인 도커가 있을때)
<br> $ docker exec -it dragon_jupyter /bin/bash
 - ((컨테이너 목록 조회)
<br> $ docker ps -a
 - ((컨테이너 실행)
<br> $ docker start “컨테이너 이름”
<br><br>
## 6. 우분투 환경설정
 - (사용자 계정 추가)
<br> $ sudo adduser (user name)
<br> $ usermod -aG sudo (user name)
 - (사용자 계정 로그인)
<br> $ su (user name)
 - (우분투 초기 환경설정)
<br> $ apt-get update
<br> $ apt-get install sudo
<br> $ sudo apt-get install build-essential
  >> * C/C++ 컴파일러와 C/C++를 위한 라이브러리, 헤더파일, make같은 유틸리티 도구 등이 포함
<br> $ apt-get install curl
<br> $ apt-get install libxml2-dev
<br> $ apt-get install vim
<br> $ apt-get install git

 - (우분투 나눔폰트 설치)
<br> $$ cd /usr/share/fonts
<br> $$ sudo wget http://cdn.naver.com/naver/NanumFont/fontfiles/NanumFont_TTF_ALL.zip
<br> $$ sudo unzip NanumFont_TTF_ALL.zip -d NanumFont
<br> $$ sudo rm -f NanumFont_TTF_ALL.zip

## 7. Python, Jupyter notebook 설치
 - (Python3 설치)
<br> $ sudo apt install python3.12
<br> $ sudo apt install python3-pip
<br> $ pip3 install --upgrade pip
 - (matplotlib 설치)
<br> $ pip3 install jupyter
 - (jupyher notebook 실행을 위한 링크 설정)
<br> $ vim ~/.bashrc
  >> export PATH=$PATH:~/.local/bin
 - (주피터 노트북 실행, 아래 로컬 호스트 주소)
<br> $ jupyter notebook --ip 172.17.0.2 --allow root
  >> 오류 나면 -> python3 -m notebook --ip 172.17.0.2 --allow root
  >> http://localhost:8888