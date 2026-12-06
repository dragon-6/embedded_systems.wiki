# 1. 센서와 데이터 측정의 이해
<img width="1254" height="278" alt="스크린샷 2026-10-23 오후 9 46 20" src="https://github.com/user-attachments/assets/2728c95c-61f9-46ae-8f49-1a96873ed0bf" />

* **센서의 역할:** 온도나 습도 같은 물리 환경의 연속적인 변화를 감지해 프로그램이 처리할 수 있는 데이터로 변환합니다.  
 
* **아날로그 vs 디지털 신호:** 아날로그 센서는 연속적인 전압을 출력하여 숫자로 변환해 줄 ADC가 필요합니다. 반면, DHT22 같은 디지털 센서는 내부에서 디지털 데이터로 변환한 후 정해진 통신 규칙에 따라 패킷 단위로 직접 전송합니다.

***

# 2. 센서 배선 및 안전 점검
<img width="1178" height="199" alt="스크린샷 2026-10-23 오후 9 48 58" src="https://github.com/user-attachments/assets/791229da-374e-45a2-b86a-0da5a0cf075a" />

<img width="800"  alt="IMG_3805" src="https://github.com/user-attachments/assets/ba10aea5-1938-4b9f-9969-022c69e78825" />

* **3핀 연결:** 센서의 VCC(전원), DATA(측정 데이터 신호), GND(기준 전위)를 정확히 구분하여 연결해야 통신이 안정적입니다.   

* **안전 주의:** 허용 전압을 반드시 준수해야 하며, DATA 핀에 5V를 연결하는 것은 엄격히 금지됩니다.   

***

# 3. Python 실습: 온·습도 데이터 측정 전체 코드
## 3.1 단일 측정
<img width="400" alt="스크린샷 2026-11-07 오후 7 10 23" src="https://github.com/user-attachments/assets/a6d541d4-c805-41dd-af6a-0d41a1d94f84" />

* 센서에서 온도와 습도를 한 번 읽고, 값과 단위를 함께 출력하는 기초 코드입니다.
```
import board                               # Raspberry Pi의 핀 이름 제공
import adafruit_dht                        #DHT 센서 드라이버
sensor = adafruit_dht.DHT22(               #사용할 센서 모델 지정
    board.D17, use_pulseio=False           # BCM 17번, 비트뱅 방식
)
temperature = sensor.temperature           #온도(섭씨) 읽기
humidity = sensor.humidity #상대습도(%RH) 읽기
print(f"온도: {temperature:.1f} °C")        #소수 첫째 자리로 표시
print(f"습도: {humidity:.1f} %RH")          #값과 단위를 함께 출력
sensor.exit()                              #정상 실행 경로의 센서 자원 정리
```
## 3.2 반복 측정
<img width="400" alt="스크린샷 2026-11-07 오후 9 23 38" src="https://github.com/user-attachments/assets/fd26cbcb-b77f-4fe7-9049-266f1f7224d0" />

* 2초 간격으로 10회 반복 측정하여 실제 측정값의 변화를 관찰합니다.
```
import time                                     #측정 사이 대기
from datetime import datetime                   #측정 시각 기록

#sensor 초기화 후 실행하며, exit()는 반복 종료 뒤에 배치
for count in range(1, 11):                      #1부터 10까지 총 10회
    temperature = sensor.temperature            #온도 읽기
    humidity = sensor.humidity                  #습도 읽기
    now = datetime.now().strftime("%H:%M:%S")   # 시:분:초
    print(f"{count:02d} {now} | "               #순번을 01~10으로 표시
          f"{temperature:.1f} °C | "            #소수 첫째 자리 온도
          f"{humidity:.1f} %RH")                #습도와 단위
    time.sleep(2.0)                             #처리 후 2초 기다리고 다음 측정
```

***

# 4. 데이터 검증 및 예외 처리
* **오류의 구분:** 통신 오류나 시간 초과로 값을 받지 못하는'측정 실패(None)'현상과, 숫자는 수신했으나 범위를 벗어나는 '비정상 값'을 명확히 구분하여 처리해야 합니다. 

<img width="560" height="255" alt="스크린샷 2026-10-23 오후 9 54 58" src="https://github.com/user-attachments/assets/298ccd48-e9f4-438f-8c56-88d1fa311d2d" />

## 4.2 데이터 검증 및 예외 처리 적용 코드
<img width="400" alt="스크린샷 2026-11-07 오후 9 25 49" src="https://github.com/user-attachments/assets/049447a9-35a5-41ce-86b6-aa95fb14e193" />

* 측정 실패와 비정상적인 값을 사전에 걸러내고, 유효성 검사를 통과한 신뢰할 수 있는 데이터만 집계하는 구조입니다.   
```
success = failure = 0                           #누적 집계 시 반복문 밖에서 초기화
try:                                            #한 번 측정하고 유효성 검사
    t = sensor.temperature                      #온도(℃)
    h = sensor.humidity                         #상대습도(%RH)
    
    if t is None or h is None:                  #값이 없는지 먼저 검사
        raise ValueError("값 없음")               #검증 실패로 분류
        
    if not (-40 <= t <= 80 and 0 <= h <= 100):  #범위 검사
        raise ValueError("범위 초과")
        
    success += 1                                #모든 검사를 통과한 경우만 성공 집계
    print(f"정상 | {t:.1f} °C | {h:.1f} %RH")    #정상 값 출력

except RuntimeError as error:                   #센서 읽기 오류 처리
    failure += 1 #실패 횟수 증가
    print(f"재시도 | {error}")                    #메시지 출력만 수행

except ValueError as error:                     # None 또는 범위 검사 실패
    failure += 1
    print(f"제외 | {error}")                     #정상 값으로 사용하지 않음
```

***

# 5. I²C 통신 원리와 구조
<img width="588" height="298" alt="스크린샷 2026-10-24 오후 9 35 30" src="https://github.com/user-attachments/assets/af9e4b0a-fde9-4c5e-9407-69cf7a15c3a8" />

## 5.1 공유 버스 체계
* 장치마다 개별 GPIO 핀을 사용하는 방식은 한계가 있으므로, 여러 장치가 SDA(데이터선)와 SCL(클록선) 두 개의 신호선만을 공유하는 통신 버스를 사용합니다. 
  
## 5.2 주소 기반 식별
* 같은 선에 여러 장치가 연결되어도 0x3C, 0x48 등 고유한 7비트 주소를 통해 통신할 장치를 정확히 구분합니다.   

***

## 6. 하드웨어 배선 및 탐색
<img width="1076" height="262" alt="스크린샷 2026-10-24 오후 9 38 13" src="https://github.com/user-attachments/assets/0c9813b7-b78b-4001-917f-80ee0fce6ee9" />

## 6.1 OLED 배선
* VCC(3.3V, 핀 1), GND(핀 6), SDA(GPIO2, 핀 3), SCL(GPIO3, 핀 5)의 총 4가닥으로 구성합니다.   

## 6.2 주소 탐색
* 라즈베리파이 설정(raspi-config)에서 I²C를 활성화한 뒤, 터미널 명령어 i2cdetect -y 1을 실행해 실제 응답하는 주소(예: 0x3C)를 확인합니다. 

***

# 7. 프레임 버퍼 화면 제어
<img width="513" height="273" alt="스크린샷 2026-10-24 오후 9 40 17" src="https://github.com/user-attachments/assets/b40e36d0-a566-405c-abec-d840b05ba809" />

## 7.1 그리기 3단계
* 화면 갱신은 메모리 버퍼를 0(검정)으로 비우는 fill(0), 문자를 버퍼에 그리는 text(), 최종 버퍼를 디스플레이로 전송하는 show() 순으로 진행됩니다. 
  
## 7.2 잔상(고스트) 방지
* 화면을 그리기 전 fill(0)을 생략하면, 이전 화면의 픽셀이 그대로 남아 겹쳐 보이게 됩니다.

***

# 8. 실습
## 8.1 초기화 코드
```
import board #보드의 SCL SDA 핀 이름
import busio #I²C 버스 인터페이스
import adafruit_ssd1306 # OLED 드라이버
i2c = busio.I2C(board.SCL, board.SDA) #클록·데이터 핀 연결
display = adafruit_ssd1306.SSD1306_I2C( # OLED 객체 생성
    128, 64, i2c, addr=0x3C #가로·세로 픽셀 수, 버스, 주소
)
display.fill(0) #메모리의 모든 픽셀을 0으로 지움
display.show() #버퍼 내용을 실제 OLED로 전송
```

## 8.2 문자 출력 코드
```
#먼저 I²C와 display를 초기화하고 글꼴 파일을 준비
display.fill(0) #이전 화면의 픽셀을 버퍼에서 지움
display.text("Embedded System", 0, 0, 1) #첫줄: 좌상단
display.text("I2C OLED", 0, 16, 1) # 둘째 줄: y=16
display.text("Hello!", 0, 32, 1) #셋째 줄: y=32
display.show() #세 줄을 그린 버퍼를 한 번에 전송
```

## 8.3 데이터 화면 배치
```
temperature = 25.4 #화면 배치를 시험할 가상 온도
humidity = 61.2 #화면 배치를 시험할 가상 습도
display.fill(0) #이전 화면 지우기
display.text("Temperature", 0, 0, 1) #온도 항목명
display.text(f"{temperature:.1f} C", 0, 16, 1) #온도와 단위
display.text("Humidity", 0, 34, 1) #습도 항목명
display.text(f"{humidity:.1f} %RH", 0, 50, 1) #습도와 단위
display.show() #완성한 화면 전송
```

## 8.4 센서 통합 초기화
<img width="400" alt="IMG_3808" src="https://github.com/user-attachments/assets/4fec5221-0c6f-461e-873f-c6b3abaf5716" />
<img width="400" alt="IMG_3809" src="https://github.com/user-attachments/assets/ca9ac3e0-a945-44a0-9050-40db2aac3f5a" />

```
import time #반복 측정 사이 대기
import board #GPIO-I²C 핀 이름
import busio #I²C 버스 객체
import adafruit_dht #5주차 DHT 드라이버 필요
import adafruit_ssd1306 # OLED 드라이버
sensor = adafruit_dht.DHT22( # DHT22 입력 객체
    board.D17, use_pulseio=False # DATA는 BCM GPIO17
)
i2c = busio.I2C(board.SCL, board.SDA) #OLED용 I²C 버스
display = adafruit_ssd1306.SSD1306_I2C( # OLED 출력 객체
    128, 64, i2c, addr=0x3C #실제 해상도·주소와 일치
)
#다음 장의 반복 코드를 같은 파일에서 이 아래에 연결
```

## 8.5 반복 측정 및 오류 표시
<img width="400" alt="IMG_3813" src="https://github.com/user-attachments/assets/d65fe4f1-386c-44b7-bec6-3589bfac9135" />
<img width="400" alt="IMG_3814" src="https://github.com/user-attachments/assets/a0b55819-eb08-4537-b229-51716f542696" />

```
try: #바깥 try: 반복 종료 시 finally로 이동
    while True: #측정·검증·표시 반복
        try: #안쪽 try: 한 회차의 오류 처리
            t = sensor.temperature #온도 읽기
            h = sensor.humidity #습도 읽기
            if t is None or h is None: #값 없음 검사
                raise ValueError("No value")
            if not (-40 <= t <= 80 and 0 <= h <= 100): #범위 검사
                raise ValueError("Out of range")
            display.fill(0) #정상 화면 준비
            display.text(f"T: {t:.1f} C", 0, 8, 1) #온도 표시
            display.text(f"H: {h:.1f} %RH", 0, 32, 1) #습도 표시
        except (RuntimeError, ValueError) as error: #두 예외 처리
            display.fill(0) #이전 정상 값을 지움
            display.text("Sensor Error", 0, 8, 1) #오류 안내
            display.text(str(error)[:20], 0, 32, 1) #앞 20자
        display.show() #정상·오류 중 준비한 화면 전송
        time.sleep(2.0) #2초 대기 뒤 다음 회차
finally: #Ctrl+C 등으로 반복 종료 시 실행
    display.fill(0); display.show(); sensor.exit() #화면 지우기·센서 정리
```
# 9. 오류 해결 절차
<img width="529" height="237" alt="스크린샷 2026-10-24 오후 9 48 54" src="https://github.com/user-attachments/assets/583a2ebf-9698-431e-b81b-38b1aed431e3" />

## 9.1 디버깅 순서
* 화면이 켜지지 않을 때는 하드웨어(전원 및 신호선 배선 상태), 운영체제(I²C 활성화 및 탐색 주소), 코드(해상도 및 주소 설정 일치) 순으로 전체 경로를 좁혀가며 검증합니다.  


