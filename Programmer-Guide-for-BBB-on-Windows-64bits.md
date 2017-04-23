# 1. 개발환경 구축

## 1.1. 개발 환경
   Windows 64bits 호스트 시스템을 이용한다.
   * Windows 8.1 - 64bits
   * Windows 10 - 64bits

## 1.2 컴파일러 설치하기
   Windows 호스트에서 BBB용 프로그램 만들기 위해서는 BBB용 Cross compiler가 필요하며 Linaro(https://www.linaro.org/ )의 ARM 컴파일러가 필요하다. 또한, Makefile을 이용하기 위해서는 make 유틸리티가 필요하며 Cygwin(https://www.cygwin.com/ )의 make 프로그램이 필요하다.
###   1) 아래 link에서 tar.xz 파일을 다운로드 받아 저장한다. 
<https://releases.linaro.org/components/toolchain/binaries/4.9-2017.01/arm-linux-gnueabihf/gcc-linaro-4.9.4-2017.01-i686-mingw32_arm-linux-gnueabihf.tar.xz>
###   2) 7zip(http://www.7-zip.org/ )등의 압축해제 프로그램을 이용하여 압축을 해제한다.
* gcc-linaro-4.9.4-2017.01-i686-mingw32_arm-linux-gnueabihf.tar.xz -> gcc-linaro-4.9.4-2017.01-i686-mingw32_arm-linux-gnueabihf.tar
* gcc-linaro-4.9.4-2017.01-i686-mingw32_arm-linux-gnueabihf.tar -> gcc-linaro-4.9.4-2017.01-i686-mingw32_arm-linux-gnueabihf 디렉토리
###   3) 압축해제된 gcc-linaro-4.9.4-2017.01-i686-mingw32_arm-linux-gnueabihf 디렉토리를 c:\에 이동하고 디렉토리 이름을 "Linaro-gcc"로 변경 한다.
c:\Linaro-gcc
###   4) 아래 link에서 Cygwin install 파일을 다운로드 받아 실행한다.
* Cygwin for 64-bit versions of Windows: <https://cygwin.com/setup-x86_64.exe>
###   5) 아래의 화면의 파랑색 테두리로 되어 있는 버튼을 눌러 설치를 진행한다.
![](https://github.com/leesy24/Cygwin_setup-x86_64_images/blob/master/Cygwin_setup_1.png)
![](https://github.com/leesy24/Cygwin_setup-x86_64_images/blob/master/Cygwin_setup_2.png)
![](https://github.com/leesy24/Cygwin_setup-x86_64_images/blob/master/Cygwin_setup_3.png)
![](https://github.com/leesy24/Cygwin_setup-x86_64_images/blob/master/Cygwin_setup_4.png)
![](https://github.com/leesy24/Cygwin_setup-x86_64_images/blob/master/Cygwin_setup_5.png)
![](https://github.com/leesy24/Cygwin_setup-x86_64_images/blob/master/Cygwin_setup_6.png)
![](https://github.com/leesy24/Cygwin_setup-x86_64_images/blob/master/Cygwin_setup_6-1.png)
![](https://github.com/leesy24/Cygwin_setup-x86_64_images/blob/master/Cygwin_setup_7.png)
![](https://github.com/leesy24/Cygwin_setup-x86_64_images/blob/master/Cygwin_setup_7-1.png)
![](https://github.com/leesy24/Cygwin_setup-x86_64_images/blob/master/Cygwin_setup_8.png)
![](https://github.com/leesy24/Cygwin_setup-x86_64_images/blob/master/Cygwin_setup_8-2.png)
![](https://github.com/leesy24/Cygwin_setup-x86_64_images/blob/master/Cygwin_setup_9.png)

# 2. 프로그램 컴파일
## 2.1 소스코드 받기
## 2.2 컴파일
## 2.3 실행하기