#  1. 임베디드 시스템
## 1.1.  임베디드 시스템이란?
임베디드(Embedded)는 '내장된', '포함된'이라는 의미를 가진 단어로, 제품이나 장치 내부에서 특정한 기능을 수행하도록 시스템이 내장되어 있다는 의미입니다.

임베디드 시스템(Embedded System)은 특정한  단일 목적이나 기능을 수행하기 위해 하드웨어와 소프트웨어가 결합되어 장치 내부에 탑재되는 **제어용 컴퓨터 시스템**입니다.

일반적인 범용컴퓨터가 문서 작성, 웹 서핑, 게임 등 사용자의 필요에 따라서 다양한 작업을 수행하는 것과 다르게, **특정한 목적에 최적화**되어 정해진 기능을 수행하는 것을 특징으로 합니다.

## 1.2 임베디드 시스템의 동작 구조
``` 
외부 환경   →   입력 (Input)   →    처리 (Process)   →    출력 (Output)   →    외부동작
               센서 / 버튼           CPU / MCU           LED / 모터
                                    프로그램             디스플레이 
```
<img width="850" height="446" alt="스크린샷 2026-09-10 오후 10 00 11" src="https://github.com/user-attachments/assets/0d20d056-2b51-4ade-90f4-a10a6d465ab8" />

## 1.3 임베디드 시스템의 특징
- 특정 목적에 최적화
- 하드웨어와 소프트웨어의 결합
- 실시간 제어가 필요한 경우가 많음
- 제한된 자원 내에서 동작
- 안정성과 신뢰성이 중요

## 1.4 임베디드 시스템의 응용분야 및 요구조건의 차이
<img width="765" height="396" alt="스크린샷 2026-09-11 오후 1 16 10" src="https://github.com/user-attachments/assets/c6fe20cc-32d1-474e-8dbd-c8c49185c1e1" />

## 1.5 임베디드 시스템의 기능 외의 품질도 중요합니다.

실시간성: 정해진 마감 시간 안에 반응해야 합니다.

신뢰성·안전성: 장시간 반복 동작하고 위험을 최소화해야 합니다.

저전력·저비용·소형화: 제한된 제품 조건을 만족해야 합니다.

보안: 장치와 데이터, 원격 제어 경로를 보호해야 합니다.

***

# 2. AI와 임베디드 시스템
## 2.1 AI는 규칙을 넘어서 복잡한 판단을 가능하게 합니다.
<img width="767" height="393" alt="스크린샷 2026-09-11 오후 1 19 21" src="https://github.com/user-attachments/assets/bee2a768-1019-4ecc-9ae7-df387c896288" />

## 2.2 엣지 AI (Edge AI)
엣지 AI는 AI 연산을 중앙 서버나 클라우드가 아닌 데이터를 생성하는 장치 또는 그 주변(Edge)에서 직접 수행하는 기술​입니다.

## 2.3 엣지AI와 일반AI 동작 비교
```
 엣지 AI     센서 / 카메라   →    엣지 디바이스   →       AI 연산       →   즉시 제어

일반적인 AI   센서 / 카메라   →      네트워크     →    클라우드 / 서버    →    AI 연산    →   결과 전달
```
## 2.4 엣지AI의 장점 
**장치 가까이에서 즉시 판단합니다**

네트워크가 없어도 동작하고 응답 지연을 줄일 수 있습니다.

영상·음성·센서 원본을 로컬 처리해 개인정보 전송을 줄입니다.

대신 제한된 연산·메모리·전력에 맞게 모델을 최적화해야 합니다.

***

# 3. 범용컴퓨터와 전용컴퓨터
## 3.1 범용컴퓨터
범용 컴퓨터는 **특정한 하나의 목적에 한정되지 않고 다양한 작업을 수행할 수 있도록 설계된 컴퓨터**입니다.

대표적인 예로 **개인용 컴퓨터(PC), 노트북, 스마트폰** 등이 있습니다.

## 3.2 전용컴퓨터
전용 컴퓨터는 **특정한 목적이나 기능을 수행하도록 설계된 컴퓨터**입니다.

범용 컴퓨터와 다르게  **제품이나 시스템에 필요한 기능을 중심으로 하드웨어와 소프트웨어가 구성**되며 

특정 작업에 최적화할 수 있기 떄문에 필요한 기능만 구현하여 **비용, 전력 소비, 크기 등을 줄일 수 있다는 장점**이 있습니다.

대표적인 예로 **세탁기의 제어 장치, 자동차의 엔진 제어장치** 등이 있습니다.
## 3.3 범용 컴퓨터와 전용 컴퓨터의 차이점
<img width="876" height="433" alt="스크린샷 2026-09-10 오후 10 00 28" src="https://github.com/user-attachments/assets/4431c4ed-4ed7-4f4e-8f78-75610a3df74c" />

***

# 4. Arduino MCU와 Raspberry Pi SBC
## 4.1 Arduino — MCU
Arduino는 일반적으로 MCU(Microcontroller Unit, 마이크로컨트롤러)​를 기반으로 하는 개발 보드입니다.

MCU는 CPU, 메모리, 입출력 기능 등을 하나의 칩에 통합한 제어용 반도체로, 특정 하드웨어를 직접 제어하는 데 적합합니다.

Arduino는 별도의 운영체제 없이 작성한 프로그램을 MCU에서 직접 실행하는 방식이 일반적이며, 센서의 값을 읽거나 LED, 모터 등의 장치를 제어하는 작업에 적합합니다.

## 4.2 Raspberry Pi — SBC
Raspberry Pi는 SBC(Single-Board Computer, 단일 보드 컴퓨터)​입니다.

하나의 기판에 프로세서, 메모리, 입출력 인터페이스, 네트워크 등의 컴퓨터 구성 요소가 포함되어 있으며, Linux와 같은 운영체제를 설치하여 사용할 수 있습니다.

따라서 Raspberry Pi는 일반적인 컴퓨터와 유사하게 파일을 관리하고, 네트워크에 연결하며, Python 등의 다양한 프로그램을 실행할 수 있습니다. 동시에 GPIO, I²C, SPI, UART 등의 인터페이스를 이용하여 센서 및 액추에이터와 연결할 수도 있습니다.

## 4.3 Arduino MCU와 Raspberry Pi SBC의 목적의 차이점
<img width="762" height="400" alt="스크린샷 2026-09-11 오후 1 06 23" src="https://github.com/user-attachments/assets/cfd8c66f-7454-47a9-a5da-4ef64e1d7ad4" />

***

# 5. Raspberry Pi : 
## 5.1 라즈베리 파이란?
Linux·Python·파일·네트워크를 갖춘 작은 범용 컴퓨터입니다.

GPIO, I²C, SPI, UART 등을 통해 센서 및 액추에이터와 연결하고 제어할 수 있습니다.

개발 중에는 PC처럼 사용하고 완성 후 특정 기능에 전용할 수 있습니다.

## 5.2 라즈베리파이의 특징

**작은 기판**에 컴퓨터를 구성하는 주요 기능이 집약되어 있습니다.

일반적인 마이크로컨트롤러와 달리 **운영체제**를 설치하여 사용할 수 있습니다.

**GPIO** 핀을 이용하여 LED, 버튼, 센서, 모터 등의 외부 전자 부품과 연결할 수 있습니다.

USB, HDMI, Ethernet, Wi-Fi, Bluetooth 등의 인터페이스를 통해 다양한 **주변 장치를 연결**할 수 있습니다.

프로그래밍 학습부터 IoT, 로봇, 홈 서버, 미디어 시스템 등 **다양한 프로젝트에 활용**할 수 있습니다.

## 5.3 Raspberry Pi의 하드웨어 
### Raspberry Pi의 주요 부품과 포트 구성
<img width="760" height="400" alt="스크린샷 2026-09-11 오후 1 30 06" src="https://github.com/user-attachments/assets/457a0055-fcbf-4b2d-933e-07608036fd6f" />

## 5.4 Raspberry Pi의 연결방식에 따른 역할
<img width="764" height="408" alt="스크린샷 2026-09-11 오후 1 30 13" src="https://github.com/user-attachments/assets/b9fdc93f-fb10-419e-97a1-5d8d6609c10a" />

## 5.5 SoC와 microSD
Raspberry Pi는 작은 보드 위에 컴퓨터를 구성하는 주요 요소들이 집약되어 있습니다. 

그중 SoC, RAM, microSD​는 시스템의 연산과 프로그램 실행, 데이터 저장을 담당하는 핵심 구성 요소입니다.

* SoC는 CPU·GPU·메모리 제어기 등 주요 기능을 하나의 칩에 통합하여 데이터의 연산과 처리를 담당합니다.

* RAM은 실행 중인 프로그램과 처리에 필요한 데이터를 임시로 보관합니다.

* microSD에는 운영체제(OS), 프로그램, 로그, 측정 데이터 등의 파일이 저장됩니다.

* microSD에 데이터를 기록하는 중 전원을 강제로 끄면 파일 시스템이 손상되거나 데이터가 유실될 수 있습니다. 따라서 Raspberry Pi를 종료할 때는 운영체제의 정상적인 종료 절차를 거치는 것이 중요합니다.
```
SoC → 연산 및 처리 

RAM → 실행 중인 프로그램과 데이터 

microSD → 운영체제 및 데이터 저장
```
<img width="776" height="399" alt="스크린샷 2026-09-11 오후 1 49 55" src="https://github.com/user-attachments/assets/22b58934-d47a-4a12-b17c-3de3fc5b303c" />

***

# 6. Raspberry Pi 운영체제
## 6.1 Raspberry Pi의 목적에 맞는 운영체제
Raspberry Pi는 다양한 운영체제를 설치하여 사용할 수 있으며, **사용 목적과 필요한 기능에 따라 적절한 운영체제를 선택**할 수 있습니다.
<img width="769" height="391" alt="스크린샷 2026-09-11 오후 1 42 40" src="https://github.com/user-attachments/assets/e1fb6315-f03d-4adf-ad5a-86ae98a2f3af" />

## 6.1 Desktop·Lite
* **Desktop**은 그래픽 사용자 인터페이스(GUI)를 제공하므로 모니터와 키보드·마우스를 연결하여 사용하는 환경에 적합합니다. 
특히 초기 학습이나 Raspberry Pi를 PC처럼 사용하는 경우 편리합니다.

* **Lite**는 그래픽 환경을 제외하고 명령행(Command Line Interface)을 중심으로 동작합니다. 
상대적으로 적은 시스템 자원을 사용하므로 원격 접속을 사용하는 서버나 IoT 시스템 등에 적합합니다.

## 6.3 32-bit·64-bit
* **32-bit와 64-bit**: Raspberry Pi 운영체제는 프로세서의 아키텍처에 따라 32-bit와 64-bit 버전을 선택할 수 있습니다.

* 일반적으로는 64-bit 운영체제를 권장하지만, 기존 프로그램이나 라이브러리와의 호환성등의 특별한 이유로 32-bit 운영체제를 검토할 수 있습니다.

## 6.4 Raspberry Pi Imager를 이용한 운영체제 설치 및 초기 설정
- 팀별 호스트 이름 설정
- 사용자 이름 및 개별 비밀번호 설정
- Wi-Fi SSID 및 국가(KR) 설정
- 시간대(Asia/Seoul) 설정
- SSH 활성화 및 원격 접속 설정
- 운영체제를 기록할 microSD 카드 확인
- 이미지 기록 완료 전 microSD 카드 제거 금지

## 6.5 Raspberry Pi의 부팅 단계
### 6.5.1 Raspberry Pi의 부팅
전원이 공급된 후 하드웨어를 초기화하고, 저장장치에서 운영체제를 불러와 실행하는 과정입니다.
<img width="770" height="347" alt="스크린샷 2026-09-11 오후 1 51 18" src="https://github.com/user-attachments/assets/f206ebcc-0018-4a90-ad52-eac8041fa63a" />
### 6.5.2 첫 부팅 시 상태 확인
<img width="797" height="406" alt="스크린샷 2026-09-11 오후 2 40 21" src="https://github.com/user-attachments/assets/a1872321-879f-41dd-b4c0-93db24578198" />

***

# 7. Raspberry Pi와 외부 장치
## 7.1 GPIO
**GPIO(General Purpose Input/Output)**는 Raspberry Pi에서 외부 전자 장치와 신호를 주고받기 위한 범용 입출력 핀입니다.

GPIO는 크게 **입력(Input)**과 **출력(Output)**으로 사용할 수 있습니다.

* **입력(Input)**: 버튼이나 센서 등 외부 장치의 신호를 Raspberry Pi가 읽습니다.

* **출력(Output)**: Raspberry Pi가 LED, 릴레이, 모터 등의 장치를 제어하기 위한 신호를 출력합니다.
```
버튼 ──→ GPIO 입력 ──→ Raspberry Pi ──→ GPIO 출력 ──→ LED
          신호 읽기        판단/처리          제어
```
## 7.2 GPIO의 전압 및 안전 규칙
* GPIO 신호 전압은 3.3V이며 5V를 직접 입력하지 않습니다.

* LED에는 220~330Ω 정도의 전류 제한 저항을 사용합니다.

* 모터·릴레이처럼 큰 전류가 필요한 장치는 드라이버를 사용합니다.

* 배선을 바꾸기 전 전원을 끄고 핀 번호와 공유 GND를 확인합니다.

* 보드는 가장자리를 잡고 GPIO 핀과 커넥터에 힘을 가하지 않습니다.

* microSD 기록 중 전원을 제거하지 않고 종료 후 전원을 분리합니다.

<img width="802" height="410" alt="스크린샷 2026-09-11 오후 2 34 47" src="https://github.com/user-attachments/assets/3f47198b-5a2a-4dbc-a335-d20080bfd4c4" />

## 7.3 I²C, SPI, UART
GPIO가 단순한 디지털 입력·출력뿐만 아니라, 다른 장치와 **데이터를 주고받는 통신 인터페이스**로 사용될 수도 있습니다.
| 통신 방식 | 특징 | 주요 활용 |
|:---:|---|---|
| **I²C** | 적은 수의 선으로 여러 장치를 연결할 수 있음 | 센서, 디스플레이 |
| **SPI** | 높은 속도의 동기식 통신 | 디스플레이, ADC, 센서 |
| **UART** | 직렬 통신 방식으로, 비교적 단순함 | GPS, 시리얼 장치, MCU 통신 |

## 7.4 센서와 액추에이터
**센서(Sensor)**는 주변 환경의 물리적 정보를 측정하여 전기적인 신호나 데이터로 변환하는 장치입니다.

예를 들어 온도, 습도, 조도, 거리, 움직임 등을 측정할 수 있습니다.

**액추에이터(Actuator)**는 Raspberry Pi의 제어 신호를 받아 실제 물리적인 동작을 수행하는 장치입니다.

예를 들어  LED, 모터, 릴레이 등이 있습니다.

***

# 8. 실습
##  8.1 기본 시스템 정보 확인
```
# 장치 이름과 IP 주소
hostname
hostname -I

# 운영체제와 커널
cat /etc/os-release
uname -a

# CPU, 메모리, 저장공간
lscpu
free -h
df -h

# 날짜와 시간
timedatectl status

# Python
python3 --version
```
### 확인 포인트
* IP 주소가 표시되면 네트워크연결을 확인할 수 있습니다.

* 메모리와 저장공간은프로젝트 기준선이 됩니다.

* 운영체제·커널·Python 버전을실습 기록에 남깁니다.

## 8.2 Python 프로그램 (실행환경 확인)
```
# hello.py
from datetime import datetime
import platform
import socket

print("Hello, Raspberry Pi!")
print("Host:", socket.gethostname())
print("Python:", platform.python_version())
print("Time:", datetime.now())

# 실행
python3 hello.py

# 예상 결과
# Hello, Raspberry Pi!
# Host: raspberrypi
# Python: 3.x.x
# Time: 2026-...
```
### 확인 포인트
* 파일 저장 위치와 실행위치가 같은지 확인합니다.
* 호스트 이름·Python버전·시간이 올바른지봅니다.
* 오류 메시지는 지우지 말고원인 확인에 사용합니다.

### 실행결과
<img width="458" height="86" alt="스크린샷 2026-09-11 오후 3 07 19" src="https://github.com/user-attachments/assets/8212ac90-b61d-475b-9e41-176d2df68d12" />

## 8.3 수업전 준비 (업데이트 및 종료)
```
# 패키지 목록 갱신과 업그레이드
sudo apt update
sudo apt upgrade

# Raspberry Pi 설정
sudo raspi-config

# 재부팅
sudo reboot

# 안전한 종료
sudo shutdown -h now
# 또는
sudo poweroff

# 활동 LED가 멈춘 뒤 전원 분리
```
### 확인 포인트
* 업데이트 중에는 전원과네트워크를 유지합니다.
* I2C·SPI·SSH 등 필요한인터페이스만 활성화합니다.
* 전원 케이블을 뽑기 전에반드시 종료 명령을실행합니다.

## 8.3 1주차 실습 성공 기준
* Raspberry Pi가 정상 부팅되고 사용자 계정으로 로그인됩니다.
* 네트워크·시간·메모리·저장공간·OS 버전을 확인했습니다.
* Python 프로그램이 실행되고 결과가 정상 출력됩니다.
* shutdown 명령 후 안전하게 전원을 분리했습니다.
