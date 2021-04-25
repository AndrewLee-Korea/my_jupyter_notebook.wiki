# 데이터사이언스 초보의 도커를 활용한 주피터노트북 개발환경 세팅

안녕하세요. 
<br><br>
IT, 데이터분석 업계가 아닌 금융-공공권 개발자로서 점점 개발역량이 도태되어감에 따른 불안감?이 휩싸였습니다. 그래서 요새 매우 핫 하다는 데이터사이언스를 파이썬과 R을 통해 공부해보고 싶었습니다. 일반적으로 윈도우, 맥OS의 GUI환경에서 아나콘다 설치 후에 주피터노트북(jupyter notebook)을 즐기는 것으로 알고 있습니다. 그러나 무언가 Docker, Ubuntu를 통해 환경을 세팅해보고 싶은 모험심?이 생겼습니다. 
<br><br>
저처럼 프로그래밍 및 리눅스를 다루는 것에 미숙한 초보 개발자분들이 docker와 ubuntu를 활용했다라는 자기만족과 함께 주피터노트북 개발환경을 세팅해 보고 싶으신분들께 시행착오를 줄여들이고자 공유드립니다.
<br><br><br><br>
## 1. 목적
 - 'Docker'를 활용하여 ARM64, Ubuntu20.04(LTS) 가상환경 기반의 주피터노트북(Python3, R) 개발환경 세팅
  >> ARM64? : 제 랩탑이 M1 chip 맥북이어서 ^^
 - why Docker?
  >> * 저의 사랑스런 맥북을 깨끗하게 유지하고 싶어서요.(앱등!)<br>
  >> * 리눅스를 살짝 사용해보고 싶어서요.<br>
  >> * 최신 개발 트렌드를 조금이나마 접하고 싶어서요.(devops, 가상화 플랫폼?? 금융권 특히 공공권 개발자에게 그딴거 없다 ^^ 10~20년 또는 그 이상 뒤쳐진 기술만... )
<br><br>
## 2. 글쓴이의 설치환경
 - macbook air with M1 chip
 - Mac OS에서 Homebrew(패키지 매니저), iTerm2(터미널 앱) 등으로 개발자 멋 뿜뿜 내고 싶은 분은 "44BITS" 미디어를 참고하세요!!<br>
   https://www.44bits.io/ko/post/setup-apple-silicon-m1-for-developers
   ### 위 링크에 나오는 '도커'설치 내용은 M1맥북에서 로제타를 활용하여 x86_64 기반의 docker를 설치하는 내용입니다.<br>
   ### 이와 다르게 제 글에서는 Apple silicon(ARM64) 기반의 docker 환경에서 진행하였습니다. 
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