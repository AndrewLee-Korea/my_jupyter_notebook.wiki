> 이 페이지는 한국어와 영어 두 가지 버전으로 제공됩니다. / This page is provided in both Korean and English.

**언어 선택 / Language**: [한국어](#한국어) | [English](#english)

---

## 한국어

### 공통사항

R 개발환경을 세팅하기 전에, Docker를 이용해 ARM64 기반 Ubuntu 및 Python 개발환경을 먼저 구축해야 합니다. 아래 문서를 참고하세요.

- [Python 개발환경 세팅(Docker, Ubuntu ARM64, Jupyter Notebook)](/AndrewLee-Korea/my_jupyter_notebook/wiki/Python-%EA%B0%9C%EB%B0%9C%ED%99%98%EA%B2%BD-%EC%84%B8%ED%8C%85(Docker,-Ubuntu-ARM64,-Jupyter-Notebook))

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
<br> $ package_version(R.version)  // r 버전 체크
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


---
<img width="426" height="272" alt="image" src="https://github.com/user-attachments/assets/cfdad420-11a1-432a-95ff-79639dad3615" />

<img width="1215" height="746" alt="image" src="https://github.com/user-attachments/assets/b995af34-fa95-4d1d-975f-be41d871dd17" />

---


## English

### Common Prerequisite

Before setting up the R development environment, you first need to build an ARM64-based Ubuntu and Python development environment using Docker. Please refer to the document below.

- [Python 개발환경 세팅(Docker, Ubuntu ARM64, Jupyter Notebook)](/AndrewLee-Korea/my_jupyter_notebook/wiki/Python-%EA%B0%9C%EB%B0%9C%ED%99%98%EA%B2%BD-%EC%84%B8%ED%8C%85(Docker,-Ubuntu-ARM64,-Jupyter-Notebook))

# R Development Environment Setup (Ubuntu ARM64)

## 1. Install the R Development Environment
 - (Install R)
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
  >> Required to run qtconsole…

<br> $ sudo apt-get install python3-pyqt5
  >> Required to run qtconsole…

<br> $ sudo apt-get install python3-pyqt5.qtsvg
<br> $ sudo apt-get install qtcreator
<br> $ sudo apt-get install qt5-doc
<br> $ sudo apt-get install qt5-doc-html qtbase5-doc-html
<br> $ sudo apt-get install qtbase5-examples
<br> $ export QT_QPA_PLATFORM_PLUGIN_PATH=/usr/lib/qt5

## 2. Run R
 - (Run R)
<br> $ sudo R
<br> $ package_version(R.version)  // Check the R version
<br> $ install.packages(‘gert’)
<br> $ Install.packages(‘usethis’)
<br> $ install.packages(‘IRkernel’)
<br> $ install.packages(‘devtools’)

 - (If installation fails, run the following)
<br> $ sudo apt install build-essential libcurl4-gnutls-dev libxml2-dev libssl-dev
<br> $ sudo apt install r-cran-devtools


<br> $ devtools::install_github('IRkernel/IRkernel')
  >> When prompted, enter ‘1’ (all)

<br> $ IRkernel::installspec() 
  >> Go to the ~/.local/bin directory — there is a jupyter-kernelspec file there. Run R from that location and execute the command.


## 3. Set Up the R Environment for Jupyter Notebook
 - (Run in a bash shell)
<br> $ pip3 install PyGLM
<br> $ pip3 install PySide2
<br> $ pip3 install pyopengl
<br> $ jupyter qtconsole --kernel=ir
<br> $ jupyter console --kernel=ir
