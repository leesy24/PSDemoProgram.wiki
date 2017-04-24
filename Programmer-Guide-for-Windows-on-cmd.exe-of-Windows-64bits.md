# Table of Contents  
### [1. 개발환경 구축](#1.)
#### [1.1 개발 환경](#1.1)
#### [1.2 컴파일러 및 유틸리티 설치하기](#1.2)
### [2. 프로그램 컴파일 및 실행](#2.)
#### [2.1 소스코드 받기](#2.1)
#### [2.2 컴파일](#2.2)
#### [2.3 실행하기](#2.3)

___

<a name="1."/>

# 1. 개발환경 구축

<a name="1.1"/>

## 1.1 개발 환경

   Windows에서 실행할 프로그램의 소스코드를 편집하고 프로그램을 생성하기위해 Windows 64bits 호스트 시스템의 cmd.exe를 이용한다.

   동작 확인된 Windows version은 아래와 같다.

   * Windows 8.1 - 64bits

   * Windows 10 - 64bits

<a name="1.2"/>

## 1.2 컴파일러 및 유틸리티 설치하기

   Windows 호스트에서 Windows용 프로그램 만들기 위해서는 Windows용 compiler가 필요하며 MinGW(http://www.mingw.org/ )의 Windows 컴파일러를 이용한다. 또한, Makefile을 이용하기 위해서는 make 유틸리티가 필요하며 MinGW중 MSYS(http://www.mingw.org/wiki/MSYS )의 make 프로그램을 이용한다.

###   1) 아래 링크에서 MinGW 및 MSYS 설치파일을 다운로드 받아 저장하고 실행한다. 

* <https://sourceforge.net/projects/mingw/files/latest/download?source=files>

###   2) 아래의 내용을 따라 설치를 진행한다.

* MinGW 및 MSYS 설치파일을 실행하고 "Install" 버튼을 선택한다.

![](https://github.com/leesy24/MinGW_MSYS_setup_images/blob/master/MinGW_MSYS_setup_1.png)

* "Continue" 버튼을 선택한다.

![](https://github.com/leesy24/MinGW_MSYS_setup_images/blob/master/MinGW_MSYS_setup_2.png)

* 아래와 같이 진행된다.

![](https://github.com/leesy24/MinGW_MSYS_setup_images/blob/master/MinGW_MSYS_setup_3.png)

* "Continue" 버튼을 선택한다.

![](https://github.com/leesy24/MinGW_MSYS_setup_images/blob/master/MinGW_MSYS_setup_4.png)

* Package들이 표시되고 "mingw-developer-toolkit", "mingw32-base", "mingw32-gcc-g++" 및 "msys-base" package들에 대하여 "Mark for Installation"을 선택한다.

![](https://github.com/leesy24/MinGW_MSYS_setup_images/blob/master/MinGW_MSYS_setup_5.png)
![](https://github.com/leesy24/MinGW_MSYS_setup_images/blob/master/MinGW_MSYS_setup_5-1.png)
![](https://github.com/leesy24/MinGW_MSYS_setup_images/blob/master/MinGW_MSYS_setup_5-2.png)
![](https://github.com/leesy24/MinGW_MSYS_setup_images/blob/master/MinGW_MSYS_setup_5-3.png)
![](https://github.com/leesy24/MinGW_MSYS_setup_images/blob/master/MinGW_MSYS_setup_5-4.png)

* "Installation" 메뉴의 "Apply Changes" 메뉴를 선택한다.

![](https://github.com/leesy24/MinGW_MSYS_setup_images/blob/master/MinGW_MSYS_setup_6.png)

* "Apply" 버튼을 선택한다.

![](https://github.com/leesy24/MinGW_MSYS_setup_images/blob/master/MinGW_MSYS_setup_7.png)

* 아래와 같이 진행된다.

![](https://github.com/leesy24/MinGW_MSYS_setup_images/blob/master/MinGW_MSYS_setup_8.png)
![](https://github.com/leesy24/MinGW_MSYS_setup_images/blob/master/MinGW_MSYS_setup_9.png)

* "Close" 버튼을 선택한다.

![](https://github.com/leesy24/MinGW_MSYS_setup_images/blob/master/MinGW_MSYS_setup_10.png)

* 설치가 완료되면 아래와 같이 표시되고 "닫기"를 선택한다.

![](https://github.com/leesy24/MinGW_MSYS_setup_images/blob/master/MinGW_MSYS_setup_11.png)
![](https://github.com/leesy24/MinGW_MSYS_setup_images/blob/master/MinGW_MSYS_setup_12.png)

<a name="2."/>

# 2. 프로그램 컴파일 및 실행

소스코드 및 변경사항을 git(https://git-scm.com/ )으로 관리되고 있으며 이중 최종 소스코드 파일들을 다운로드 받고, 이를 위에서 설치한 컴파일러 및 유틸리티로 컴파일하고 프로그램을 생성한다. 컴파일하여 생성된 Windows에서 실행가능한 프로그램 파일을 Windows의 cmd.exe에서 실행할 수 있다.

<a name="2.1"/>

## 2.1 소스코드 받기

### 1) 아래 링크의 PSDemoProgram 사이트에 접속한다.

* <https://github.com/leesy24/PSDemoProgram>

### 2) "Clone or download"의 "Download ZIP"을 선택하여 zip 파일을 다운로드 받는다.

![](https://github.com/leesy24/PSDemoProgram_build_Windows_images/blob/master/PSDemoProgram_build_1.png)

### 3) 다운로드 받은 zip 파일을 적당한 폴더로 이동하고 압축해제한다.

![](https://github.com/leesy24/PSDemoProgram_build_Windows_images/blob/master/PSDemoProgram_build_2.png)
![](https://github.com/leesy24/PSDemoProgram_build_Windows_images/blob/master/PSDemoProgram_build_3.png)

<a name="2.2"/>

## 2.2 컴파일

### 1) Windows의 cmd.exe를 실행하고 받아놓은 소스코드 위치에 있는 폴더중 Release-windows로 이동한다.

![](https://github.com/leesy24/PSDemoProgram_build_Windows_images/blob/master/PSDemoProgram_build_4_win.png)

### 2) 커파일러 및 유틸리티를 사용할 수 있도록 PATH 환경변수를 설정하는 setenv.bat를 실행한다.

![](https://github.com/leesy24/PSDemoProgram_build_Windows_images/blob/master/PSDemoProgram_build_5_win.png)

### 3) 프로그램 생성을 위해 make를 실행한다.

![](https://github.com/leesy24/PSDemoProgram_build_Windows_images/blob/master/PSDemoProgram_build_6_win.png)

### 4) make 완료 후 PSDemoProgram.exe 프로그램이 생성되었는지 확인한다.

![](https://github.com/leesy24/PSDemoProgram_build_Windows_images/blob/master/PSDemoProgram_build_7_win.png)

<a name="2.3"/>

## 2.3 실행하기

### 1) 생성된 PSDemoProgram.exe 프로그램을 Windows의 cmd.exe에서 실행한다.

![](https://github.com/leesy24/PSDemoProgram_build_Windows_images/blob/master/PSDemoProgram_build_8_win.png)

## End of document.