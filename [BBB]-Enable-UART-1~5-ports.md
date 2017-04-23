# 0. 참고자료

* <http://beaglebone.cameon.net/home/serial-ports-uart>
* <http://elinux.org/Beagleboard:Cape_Expansion_Headers>

# 1. 서문

BBB에는 여섯개의 on-board serial port들이 있다. 이중 /dev/ttyO0(UART0) 만이 기본적으로 enable되어 있고 linux serial console로 연결되어 있다.

![](https://github.com/leesy24/BBB_images/blob/master/BBB_serial_UARTs.png)

Enable 되어 있지 않은 UART port들을 사용하려면 먼저 enable 해야 한다.

# 2. UART port vs Device name

UART들에 대한 pin들과 device들 연계는 다음과 같다.

      | RX    | TX    | CTS   | RTS   | Device     | Remark
UART0 | J1_4  | J1_5  |       |       | /dev/ttyO0 | BBB only
UART1 | P9_26 | P9_24 | P9_20 | P9_19 | /dev/ttyO1 |  
UART2 | P9_22 | P9_21 | P8_37 | P8_38 | /dev/ttyO2 |  
UART3 |       | P9_42 | P8_36 | P8_34 | /dev/ttyO3 | TX only
UART4 | P9_11 | P9_13 | P8_35 | P8_33 | /dev/ttyO4 |  
UART5 | P8_38 | P8_37 | P8_31 | P8_32 | /dev/ttyO5 |  


# 3. UART port enable

다음의 단계로 BBB의 UART 1~5을 enable할 수 있다.


