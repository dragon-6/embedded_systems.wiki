# 1. 센서와 데이터 측정의 이해
<img width="1254" height="278" alt="스크린샷 2026-10-23 오후 9 46 20" src="https://github.com/user-attachments/assets/2728c95c-61f9-46ae-8f49-1a96873ed0bf" />

* **센서의 역할:** 온도나 습도 같은 물리 환경의 연속적인 변화를 감지해 프로그램이 처리할 수 있는 데이터로 변환합니다.  
 
* **아날로그 vs 디지털 신호:** 아날로그 센서는 연속적인 전압을 출력하여 숫자로 변환해 줄 ADC가 필요합니다. 반면, DHT22 같은 디지털 센서는 내부에서 디지털 데이터로 변환한 후 정해진 통신 규칙에 따라 패킷 단위로 직접 전송합니다.

***

# 2. 센서 배선 및 안전 점검
<img width="1178" height="199" alt="스크린샷 2026-10-23 오후 9 48 58" src="https://github.com/user-attachments/assets/791229da-374e-45a2-b86a-0da5a0cf075a" />

* **3핀 연결:** 센서의 VCC(전원), DATA(측정 데이터 신호), GND(기준 전위)를 정확히 구분하여 연결해야 통신이 안정적입니다.   

* **안전 주의:** 허용 전압을 반드시 준수해야 하며, DATA 핀에 5V를 연결하는 것은 엄격히 금지됩니다.   

***

# 3. Python 실습: 온·습도 데이터 측정 전체 코드
## 3.1 단일 측정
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

