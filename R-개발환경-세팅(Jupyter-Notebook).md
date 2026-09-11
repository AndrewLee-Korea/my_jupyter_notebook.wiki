# R 개발환경 세팅(Ubuntu ARM64)

## 1. R 개발환경 설치
 - (R 설치)
<br> $ sudo apt-get install r-base r-base-dev
<br> $ sudo apt-get install r-cran-rstudioapi
<br> $ sudo apt-get update -y
<br> $ sudo apt-get install -y r-cran-httr
<br> $ sudo apt install libgit2-dev
 >> For installing ‘gert’

<br> $ sudo apt-get install libxcb-xinerama0
<br> $ sudo apt-get install libxcb-xinerama0-dev
<br> $ export QT_DEBUG_PLUGINS=1
<br> $ sudo apt-get install mesa-common-dev
  >> qtconsole 실행을 위해 필요…

<br> $ sudo apt-get install python3-pyqt5
  >> qtconsole 실행을 위해 필요… 

<br> $ sudo apt-get install python3-pyqt5.qtsvg
<br> $ sudo apt-get install qtcreator
<br> $ sudo apt-get install qt5-doc
<br> $ sudo apt-get install qt5-doc-html qtbase5-doc-html
<br> $ sudo apt-get install qtbase5-examples
<br> $ export QT_QPA_PLATFORM_PLUGIN_PATH=/usr/lib/qt5

## 2. R 실행
 - (R 실행)
<br> $ sudo R
<br> $ package_version(R.version)  // r 버전 체크
<br> $ install.packages(‘gert’)
<br> $ Install.packages(‘usethis’)
<br> $ install.packages(‘IRkernel’)
<br> $ install.packages(‘devtools’)

 - (설치에 문제가 있다면 아래를 실행)
<br> $ udo apt install build-essential libcurl4-gnutls-dev libxml2-dev libssl-dev
<br> $ sudo apt install r-cran-devtools


<br> $ devtools::install_github('IRkernel/IRkernel')
  >> 중간에 enter ‘1’(all)

<br> $ IRkernel::installspec() 
  >> ~/.local/bin 경로에 가면 jupyter-kernelspec 파일이 있다. 거기서 R을 실행해서 명령어 실행


## 3. Jupiter notebook R 개발환경 구축
 - (bash shell에서 실행)
<br> $ pip3 install PyGLM
<br> $ pip3 install PySide2
<br> $ pip3 install pyopengl
<br> $ jupyter qtconsole --kernel=ir
<br> $ jupyter console --kernel=ir