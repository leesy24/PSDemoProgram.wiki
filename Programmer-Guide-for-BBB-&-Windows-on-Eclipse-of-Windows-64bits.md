# Table of Contents  
### [1. 개발환경 구축](#1.)
#### [1.1 개발 환경](#1.1)
#### [1.2 통합 개발 환경 Eclipse 설치하기](#1.2)
#### [1.3 BBB용 컴파일러 및 유틸리티 설치하기](#1.3)
#### [1.4 Windows용 컴파일러 및 유틸리티 설치하기](#1.4)
### [2. 프로그램 컴파일 및 실행](#2.)
#### [2.1 소스코드 받기](#2.1)
#### [2.2 Eclipse에서 소스코드 및 프로젝트 가져오기](#2.2)
#### [2.3 BBB용 컴파일](#2.3)
##### [2.3.1 Debug version](#2.3.1)
##### [2.3.2 Release version](#2.3.2)
#### [2.4 Windows용 컴파일](#2.4)
##### [2.4.1 Debug version](#2.4.1)
##### [2.4.2 Release version](#2.4.2)
#### [2.5 BBB용 실행하기](#2.5)
#### [2.6 Windows용 실행하기](#2.6)
##### [2.6.1 Eclipse에서 실행하기](#2.6.1)
##### [2.6.2 cmd.exe에서 실행하기](#2.6.2)

___

<a name="1."/>

# 1. 개발환경 구축

<a name="1.1"/>

## 1.1 개발 환경

   BBB 및 Windows 에서 실행할 프로그램의 소스코드를 편집하고 프로그램을 생성하기위해 Windows 64bits 호스트 시스템에 Eclipse(https://eclipse.org/ )를 설치하여 이용한다.

   동작 확인된 Windows version은 아래와 같다.

   * Windows 8.1 - 64bits

   * Windows 10 - 64bits

<a name="1.2"/>

## 1.2 통합 개발 환경 Eclipse 설치하기

Eclipse는 IDE(통합 개발 환경)으로 debugging, multi platform build, 등등의 다양한 기능을 제공한다.

### 1) Download&run eclipse-inst-win64.exe file below link and following steps

* Click "DOWNLOAD 64 BIT" button on <https://eclipse.org/downloads/>

![](https://github.com/leesy24/PSDemoProgram_build_Eclipse_images/blob/master/PSDemoProgram_build_1.png)

![](https://github.com/leesy24/PSDemoProgram_build_Eclipse_images/blob/master/PSDemoProgram_build_2.png)

![](https://github.com/leesy24/PSDemoProgram_build_Eclipse_images/blob/master/PSDemoProgram_build_3.png)

![](https://github.com/leesy24/PSDemoProgram_build_Eclipse_images/blob/master/PSDemoProgram_build_4.png)

![](https://github.com/leesy24/PSDemoProgram_build_Eclipse_images/blob/master/PSDemoProgram_build_5.png)

![](https://github.com/leesy24/PSDemoProgram_build_Eclipse_images/blob/master/PSDemoProgram_build_6.png)

![](https://github.com/leesy24/PSDemoProgram_build_Eclipse_images/blob/master/PSDemoProgram_build_7.png)

![](https://github.com/leesy24/PSDemoProgram_build_Eclipse_images/blob/master/PSDemoProgram_build_8.png)

![](https://github.com/leesy24/PSDemoProgram_build_Eclipse_images/blob/master/PSDemoProgram_build_9.png)

<a name="1.3"/>

## 1.3 BBB용 컴파일러 및 유틸리티 설치하기

Eclipse 에서 BBB용 프로그램 만들기 위해서는 BBB용 Cross compiler가 필요하며 Linaro(https://www.linaro.org/ )의 ARM 컴파일러를 이용한다.

또한, 프로그램을 생성하기 위해서는 make 유틸리티가 필요하며 Cygwin(https://www.cygwin.com/ )의 make 유틸리티를 이용한다.

###   1) 아래 링크에서 Linaro ARM cross compiler 파일을 다운로드 받아 저장한다.

* <https://releases.linaro.org/components/toolchain/binaries/4.9-2017.01/arm-linux-gnueabihf/gcc-linaro-4.9.4-2017.01-i686-mingw32_arm-linux-gnueabihf.tar.xz>

###   2) 7zip(http://www.7-zip.org/ )등의 압축해제 프로그램을 이용하여 다운로드 받은 파일의 압축을 해제한다.

* gcc-linaro-4.9.4-2017.01-i686-mingw32_arm-linux-gnueabihf.tar.xz을 압축해제하면 gcc-linaro-4.9.4-2017.01-i686-mingw32_arm-linux-gnueabihf.tar이 생성되고,

* gcc-linaro-4.9.4-2017.01-i686-mingw32_arm-linux-gnueabihf.tar을 압축해제하면 gcc-linaro-4.9.4-2017.01-i686-mingw32_arm-linux-gnueabihf 디렉토리가 생성된다.

* 이때 아래와 같은 창이 표시되게 되는데 "Yes to All"를 선택하여 압축해제를 마무리한다.

 ![](https://github.com/leesy24/Linaro-gcc_setup_images/blob/master/Linaro-gcc_setup_3.png)

###   3) 압축해제된 gcc-linaro-4.9.4-2017.01-i686-mingw32_arm-linux-gnueabihf 디렉토리를 c:\에 이동하고 디렉토리 이름을 "Linaro-gcc"로 변경한다.

* c:\gcc-linaro-4.9.4-2017.01-i686-mingw32_arm-linux-gnueabihf 를 c:\Linaro-gcc 로 변경한다.

###   4) 아래 link에서 Cygwin 설치파일을 다운로드 받아 저장하고 실행한다.

* Cygwin for 64-bit versions of Windows: <https://cygwin.com/setup-x86_64.exe>

###   5) 아래의 내용을 따라 설치를 진행한다.

* Cygwin setup 파일을 실행하고 "다음(N) >" 버튼을 선택한다.

![](https://github.com/leesy24/Cygwin_setup-x86_64_images/blob/master/Cygwin_setup_1.png)

* "Install from Internet" 버튼을 선택하고 "다음(N) >" 버튼을 선택한다.

![](https://github.com/leesy24/Cygwin_setup-x86_64_images/blob/master/Cygwin_setup_2.png)

* Root Directory 부분에 "C:\cygwin"을 입력하고 "다음(N) >" 버튼을 선택한다.

![](https://github.com/leesy24/Cygwin_setup-x86_64_images/blob/master/Cygwin_setup_3.png)

* Local Package Directory 부분에 "C:\Users\Public\Downloads"를 입력하고 "다음(N) >" 버튼을 선택한다.

![](https://github.com/leesy24/Cygwin_setup-x86_64_images/blob/master/Cygwin_setup_4.png)

* Direct Connection 버튼을 선택하고 "다음(N) >" 버튼을 선택한다.

![](https://github.com/leesy24/Cygwin_setup-x86_64_images/blob/master/Cygwin_setup_5.png)

* Available Download Sites:의 가장 위의것을 선택하고 "다음(N) >" 버튼을 선택한다.

![](https://github.com/leesy24/Cygwin_setup-x86_64_images/blob/master/Cygwin_setup_6.png)

* 아래와 같이 진행된다.

![](https://github.com/leesy24/Cygwin_setup-x86_64_images/blob/master/Cygwin_setup_6-1.png)

* make 유틸리티를 설치하기 위해 Search 부분에 "make"를 입력하면 표시되는 Devel의 make: 부분의 skip을 선택하여 아래와 같이 표시되도록 하고 "다음(N) >" 버튼을 선택한다.

![](https://github.com/leesy24/Cygwin_setup-x86_64_images/blob/master/Cygwin_setup_7_make.png)

* 아래와 같이 진행된다.

![](https://github.com/leesy24/Cygwin_setup-x86_64_images/blob/master/Cygwin_setup_7-1.png)

* "다음(N) >" 버튼을 선택한다.

![](https://github.com/leesy24/Cygwin_setup-x86_64_images/blob/master/Cygwin_setup_8.png)

* 아래와 같이 진행된다.

![](https://github.com/leesy24/Cygwin_setup-x86_64_images/blob/master/Cygwin_setup_8-2.png)

* "마침" 버튼을 선택한다.

![](https://github.com/leesy24/Cygwin_setup-x86_64_images/blob/master/Cygwin_setup_9.png)

<a name="1.4"/>

## 1.4 Windows용 컴파일러 및 유틸리티 설치하기

   Eclipse에서 Windows용 프로그램 만들기 위해서는 Windows용 compiler가 필요하며 MinGW(http://www.mingw.org/ )의 Windows 컴파일러를 이용한다. 또한, Makefile을 이용하기 위해서는 make 유틸리티가 필요하며 MinGW중 MSYS(http://www.mingw.org/wiki/MSYS )의 make 프로그램을 이용한다.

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

소스코드 및 변경사항을 git(https://git-scm.com/ )으로 관리되고 있으며 이중 최종 소스코드 파일들을 다운로드 받고, 이를 위에서 설치한 컴파일러 및 유틸리티로 컴파일하고 프로그램을 생성한다. 컴파일하여 생성된 BBB에서 실행가능한 프로그램 파일을 BBB에 복사하고 BBB에서 실행할 수 있다.

<a name="2.1"/>

## 2.1 소스코드 받기

### 1) 아래 링크의 PSDemoProgram 사이트에 접속한다.

* <https://github.com/leesy24/PSDemoProgram>

### 2) "Clone or download"의 "Download ZIP"을 선택하여 zip 파일을 다운로드 받는다.

![](https://github.com/leesy24/PSDemoProgram_build_Windows_images/blob/master/PSDemoProgram_build_1.png)

### 3) 다운로드 받은 zip 파일을 적당한 폴더로 이동하고 압축해제한다.

   -> 아래와는 달리 본 설명에서는 "C:\"에 압축을 해제하여 "C:\PSDemoProgram-master"를 만드는것으로 한다.

![](https://github.com/leesy24/PSDemoProgram_build_Windows_images/blob/master/PSDemoProgram_build_2.png)
![](https://github.com/leesy24/PSDemoProgram_build_Windows_images/blob/master/PSDemoProgram_build_3.png)

<a name="2.2"/>

## 2.2 Eclipse에서 소스코드 및 프로젝트 가져오기

* Open Eclipse and Click mouse right button on Project Explorer window.

![](https://github.com/leesy24/PSDemoProgram_build_Eclipse_images/blob/master/PSDemoProgram_build_20.png)

* Click on "Projects from Folder or Archive".

![](https://github.com/leesy24/PSDemoProgram_build_Eclipse_images/blob/master/PSDemoProgram_build_21.png)

* Click "Directory" button.

![](https://github.com/leesy24/PSDemoProgram_build_Eclipse_images/blob/master/PSDemoProgram_build_22.png)

* Move to "C:\PSDemoProgram-mastrer" and click "OK"("확인") button.

![](https://github.com/leesy24/PSDemoProgram_build_Eclipse_images/blob/master/PSDemoProgram_build_23.png)

* Click "Finish" button.

![](https://github.com/leesy24/PSDemoProgram_build_Eclipse_images/blob/master/PSDemoProgram_build_24.png)

* Check "PSDemoProgram" item on Project Explorer window.

![](https://github.com/leesy24/PSDemoProgram_build_Eclipse_images/blob/master/PSDemoProgram_build_25.png)

<a name="2.3"/>

## 2.3 BBB용 컴파일

<a name="2.3.1"/>

### 2.3.1 Debug version

![](https://github.com/leesy24/PSDemoProgram_build_Eclipse_images/blob/master/PSDemoProgram_build_30.png)

![](https://github.com/leesy24/PSDemoProgram_build_Eclipse_images/blob/master/PSDemoProgram_build_31.png)

![](https://github.com/leesy24/PSDemoProgram_build_Eclipse_images/blob/master/PSDemoProgram_build_32.png)

![](https://github.com/leesy24/PSDemoProgram_build_Eclipse_images/blob/master/PSDemoProgram_build_33.png)

<a name="2.3.2"/>

### 2.3.2 Release version

![](https://github.com/leesy24/PSDemoProgram_build_Eclipse_images/blob/master/PSDemoProgram_build_40.png)

![](https://github.com/leesy24/PSDemoProgram_build_Eclipse_images/blob/master/PSDemoProgram_build_41.png)

![](https://github.com/leesy24/PSDemoProgram_build_Eclipse_images/blob/master/PSDemoProgram_build_42.png)

![](https://github.com/leesy24/PSDemoProgram_build_Eclipse_images/blob/master/PSDemoProgram_build_43.png)

<a name="2.4"/>

## 2.4 Windows용 컴파일

<a name="2.4.1"/>

### 2.4.1 Debug version

![](https://github.com/leesy24/PSDemoProgram_build_Eclipse_images/blob/master/PSDemoProgram_build_50.png)

![](https://github.com/leesy24/PSDemoProgram_build_Eclipse_images/blob/master/PSDemoProgram_build_51.png)

![](https://github.com/leesy24/PSDemoProgram_build_Eclipse_images/blob/master/PSDemoProgram_build_52.png)

![](https://github.com/leesy24/PSDemoProgram_build_Eclipse_images/blob/master/PSDemoProgram_build_53.png)

<a name="2.4.2"/>

### 2.4.2 Release version

![](https://github.com/leesy24/PSDemoProgram_build_Eclipse_images/blob/master/PSDemoProgram_build_60.png)

![](https://github.com/leesy24/PSDemoProgram_build_Eclipse_images/blob/master/PSDemoProgram_build_61.png)

![](https://github.com/leesy24/PSDemoProgram_build_Eclipse_images/blob/master/PSDemoProgram_build_62.png)

![](https://github.com/leesy24/PSDemoProgram_build_Eclipse_images/blob/master/PSDemoProgram_build_63.png)

<a name="2.5"/>

## 2.5 BBB용 실행하기

위 "BBB용 컴파일"에서 생성된 프로그램은 Windows에서는 실행할 수 없고 BBB에서 실행할 수 있다.

따라서, 프로그램을 BBB에 복사하여야 하며 BBB의 console에 접속하여 실행하여야 한다. 이를 위해 Eclipse의 Remote System을 이용한다.

아래 설명에서는 Eclipse의 Remote System으로 BBB에 접속할 수 있는 IP를 192.168.7.2로 가정하고, Login ID/Password는 debian/temppwd이다.

* Search and click "Remote Systems" on Show View menu of Window menu.

![](https://github.com/leesy24/PSDemoProgram_build_Eclipse_images/blob/master/PSDemoProgram_build_70.png)

![](https://github.com/leesy24/PSDemoProgram_build_Eclipse_images/blob/master/PSDemoProgram_build_71.png)

![](https://github.com/leesy24/PSDemoProgram_build_Eclipse_images/blob/master/PSDemoProgram_build_72.png)

* Define connection to BBB though SSH.

![](https://github.com/leesy24/PSDemoProgram_build_Eclipse_images/blob/master/PSDemoProgram_build_73.png)

![](https://github.com/leesy24/PSDemoProgram_build_Eclipse_images/blob/master/PSDemoProgram_build_74.png)

![](https://github.com/leesy24/PSDemoProgram_build_Eclipse_images/blob/master/PSDemoProgram_build_75.png)

![](https://github.com/leesy24/PSDemoProgram_build_Eclipse_images/blob/master/PSDemoProgram_build_76.png)

* Connect to "My Home" of BBB through SSH with User ID = debian and Password = temppwd.

![](https://github.com/leesy24/PSDemoProgram_build_Eclipse_images/blob/master/PSDemoProgram_build_77.png)

![](https://github.com/leesy24/PSDemoProgram_build_Eclipse_images/blob/master/PSDemoProgram_build_78.png)

![](https://github.com/leesy24/PSDemoProgram_build_Eclipse_images/blob/master/PSDemoProgram_build_79.png)

![](https://github.com/leesy24/PSDemoProgram_build_Eclipse_images/blob/master/PSDemoProgram_build_80.png)

![](https://github.com/leesy24/PSDemoProgram_build_Eclipse_images/blob/master/PSDemoProgram_build_81.png)

* Copy built executable file PSDemoProgram on "Drives" on Local to "My Home" on BBB.

![](https://github.com/leesy24/PSDemoProgram_build_Eclipse_images/blob/master/PSDemoProgram_build_82.png)

![](https://github.com/leesy24/PSDemoProgram_build_Eclipse_images/blob/master/PSDemoProgram_build_83.png)

![](https://github.com/leesy24/PSDemoProgram_build_Eclipse_images/blob/master/PSDemoProgram_build_84.png)

![](https://github.com/leesy24/PSDemoProgram_build_Eclipse_images/blob/master/PSDemoProgram_build_85.png)

* Set PSDemoProgram permissions to executable.

![](https://github.com/leesy24/PSDemoProgram_build_Eclipse_images/blob/master/PSDemoProgram_build_86.png)

![](https://github.com/leesy24/PSDemoProgram_build_Eclipse_images/blob/master/PSDemoProgram_build_87.png)

![](https://github.com/leesy24/PSDemoProgram_build_Eclipse_images/blob/master/PSDemoProgram_build_88.png)

* Execute PSDemoProgram on BBB through SSH shell.

![](https://github.com/leesy24/PSDemoProgram_build_Eclipse_images/blob/master/PSDemoProgram_build_89.png)

![](https://github.com/leesy24/PSDemoProgram_build_Eclipse_images/blob/master/PSDemoProgram_build_90.png)

![](https://github.com/leesy24/PSDemoProgram_build_Eclipse_images/blob/master/PSDemoProgram_build_91.png)

![](https://github.com/leesy24/PSDemoProgram_build_Eclipse_images/blob/master/PSDemoProgram_build_92.png)

<a name="2.6"/>

## 2.6 Windows용 실행하기

<a name="2.6.1"/>

### 2.6.1 Eclipse에서 실행하기

![](https://github.com/leesy24/PSDemoProgram_build_Eclipse_images/blob/master/PSDemoProgram_build_100.png)

![](https://github.com/leesy24/PSDemoProgram_build_Eclipse_images/blob/master/PSDemoProgram_build_101.png)

<a name="2.6.2"/>

### 2.6.2 Windows cmd.exe에서 실행하기

* Open cmd.exe of Windows

![](https://github.com/leesy24/PSDemoProgram_build_Eclipse_images/blob/master/PSDemoProgram_build_102.png)

![](https://github.com/leesy24/PSDemoProgram_build_Eclipse_images/blob/master/PSDemoProgram_build_103.png)

![](https://github.com/leesy24/PSDemoProgram_build_Eclipse_images/blob/master/PSDemoProgram_build_104.png)

* Change directory to "C:\PSDemoProgram-master\Release-windows".

![](https://github.com/leesy24/PSDemoProgram_build_Eclipse_images/blob/master/PSDemoProgram_build_105.png)

* Execute "PSDemoProgram.exe".

![](https://github.com/leesy24/PSDemoProgram_build_Eclipse_images/blob/master/PSDemoProgram_build_106.png)

## End of document.