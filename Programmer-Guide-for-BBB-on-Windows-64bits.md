# 1. 개발환경 구축

## 1.1. 개발 환경
   Windows 64bits 호스트 시스템을 이용한다.
   * Windows 8.1 - 64bits
   * Windows 10 - 64bits

## 1.2 컴파일러 설치하기
   Windows 호스트에서 BBB용 프로그램 만들기 위해서는 BBB용 Cross compiler가 필요하며 Linaro(https://www.linaro.org/ )의 ARM 컴파일러를 이용한다. 또한, Makefile을 이용하기 위해서는 make 유틸리티가 필요하며 Windows에서 BBB로 프로그램을 복사하기 위해 scp 유틸리티가 필요하며 Cygwin(https://www.cygwin.com/ )의 make 및 scp 유틸리티를 이용한다.
###   1) 아래 link에서 tar.xz 파일을 다운로드 받아 저장한다. 
* <https://releases.linaro.org/components/toolchain/binaries/4.9-2017.01/arm-linux-gnueabihf/gcc-linaro-4.9.4-2017.01-i686-mingw32_arm-linux-gnueabihf.tar.xz>
###   2) 7zip(http://www.7-zip.org/ )등의 압축해제 프로그램을 이용하여 압축을 해제한다.
* gcc-linaro-4.9.4-2017.01-i686-mingw32_arm-linux-gnueabihf.tar.xz -> gcc-linaro-4.9.4-2017.01-i686-mingw32_arm-linux-gnueabihf.tar
* gcc-linaro-4.9.4-2017.01-i686-mingw32_arm-linux-gnueabihf.tar -> gcc-linaro-4.9.4-2017.01-i686-mingw32_arm-linux-gnueabihf 디렉토리
###   3) 압축해제된 gcc-linaro-4.9.4-2017.01-i686-mingw32_arm-linux-gnueabihf 디렉토리를 c:\에 이동하고 디렉토리 이름을 "Linaro-gcc"로 변경 한다.
* c:\Linaro-gcc
###   4) 아래 link에서 Cygwin install 파일을 다운로드 받아 실행한다.
* Cygwin for 64-bit versions of Windows: <https://cygwin.com/setup-x86_64.exe>
###   5) 아래의 화면의 파랑색 테두리로 되어 있는 내용 입력 및 버튼을 눌러 설치를 진행한다.
![](https://github.com/leesy24/Cygwin_setup-x86_64_images/blob/master/Cygwin_setup_1.png)
![](https://github.com/leesy24/Cygwin_setup-x86_64_images/blob/master/Cygwin_setup_2.png)
![](https://github.com/leesy24/Cygwin_setup-x86_64_images/blob/master/Cygwin_setup_3.png)
![](https://github.com/leesy24/Cygwin_setup-x86_64_images/blob/master/Cygwin_setup_4.png)
![](https://github.com/leesy24/Cygwin_setup-x86_64_images/blob/master/Cygwin_setup_5.png)
![](https://github.com/leesy24/Cygwin_setup-x86_64_images/blob/master/Cygwin_setup_6.png)
![](https://github.com/leesy24/Cygwin_setup-x86_64_images/blob/master/Cygwin_setup_6-1.png)
![](https://github.com/leesy24/Cygwin_setup-x86_64_images/blob/master/Cygwin_setup_7_make.png)
![](https://github.com/leesy24/Cygwin_setup-x86_64_images/blob/master/Cygwin_setup_7_openssh.png)
![](https://github.com/leesy24/Cygwin_setup-x86_64_images/blob/master/Cygwin_setup_7-1.png)
![](https://github.com/leesy24/Cygwin_setup-x86_64_images/blob/master/Cygwin_setup_8.png)
![](https://github.com/leesy24/Cygwin_setup-x86_64_images/blob/master/Cygwin_setup_8-2.png)
![](https://github.com/leesy24/Cygwin_setup-x86_64_images/blob/master/Cygwin_setup_9.png)

# 2. 프로그램 컴파일 및 실행
소스코드가 git으로 관리되고 있으며 이중 마지막 파일들을 다운로드 받고, 이를 위에서 설치한 컴파일러 및 make 유틸리티로 컴파일한다.
컴파일하여 생성된 실행가능한 파일을 BBB에 복사하고 BBB에서 실행할 수 있다.
## 2.1 소스코드 받기
### 1) 아래 링크의 홈페이지에 접속한다.
* <https://github.com/leesy24/PSDemoProgram>
### 2) "Clone or download"의 "Download ZIP"을 선택하여 zip 파일을 다운로드 받는다.
![](https://github.com/leesy24/PSDemoProgram_build_Windows_images/blob/master/PSDemoProgram_build_1.png)
### 3) 다운로드 받은 zip 파일을 적당한 폴더로 이동하고 압축해제한다.
![](https://github.com/leesy24/PSDemoProgram_build_Windows_images/blob/master/PSDemoProgram_build_2.png)
![](https://github.com/leesy24/PSDemoProgram_build_Windows_images/blob/master/PSDemoProgram_build_3.png)
## 2.2 컴파일
### 1) cmd.exe를 실행하여 받은 소스코드 위치에 있는 폴더중 Release-bbb로 이동한다.
![](https://github.com/leesy24/PSDemoProgram_build_Windows_images/blob/master/PSDemoProgram_build_4.png)
### 2) setenv.bat를 실행한다.
![](https://github.com/leesy24/PSDemoProgram_build_Windows_images/blob/master/PSDemoProgram_build_5.png)
### 3) make를 실행한다.
![](https://github.com/leesy24/PSDemoProgram_build_Windows_images/blob/master/PSDemoProgram_build_6.png)
### 4) make 완료 후 PSDemoProgram이 생성되었는지 확인한다.
![](https://github.com/leesy24/PSDemoProgram_build_Windows_images/blob/master/PSDemoProgram_build_7.png)
## 2.3 실행하기
### 1) 생성된 PSDemoProgram을 BBB에 