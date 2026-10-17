# 1. GPIO 입력 회로와 스위치 배선
## 1.1 스위치(버튼) 구조와 풀업 논리
<img width="1168" height="259" alt="스크린샷 2026-10-17 오후 3 53 56" src="https://github.com/user-attachments/assets/ef09af71-4580-47df-9491-cdbf590d6e3b" />

* **4핀 구조:** 택트 스위치는 같은 쪽 두 핀이 내부적으로 항상 연결되어 있습니다. 브레드보드 중앙의 홈(트렌치)을 가로지르도록 꽂아야 정상적인 회로 구성이 가능합니다.  
 
* **플로팅과 풀업:** 핀이 연결되지 않아 값이 무작위로 요동치는 '플로팅(Floating)'을 막기 위해 기본 상태를 고정해야 합니다. 라즈베리파이 내부의 풀업 저항을 활성화하면, 버튼을 누르지 않았을 때 HIGH(3.3V), 버튼을 누르면 GND와 연결되어 LOW(0V) 로 전압이 바뀝니다(Active-Low).   

## 1.2 안전한 스위치 배선
<img width="640" height="440" alt="IMG_3523 중간" src="https://github.com/user-attachments/assets/ba3d8629-de90-41d3-8898-dadea92b9de6" />

* 스위치의 한쪽 다리를 BCM GPIO17 (물리 핀 11)에 연결하고, 반대쪽 다리를 GND (물리 핀 6)에 연결합니다. 
  
* 절대 5V 핀에 꽂지 않도록 주의하며 배선 변경은 전원을 끈 후 진행합니다.

***

# 2. Python 실습: 스위치 입력 제어 6단계 
폴링 → 이벤트 → 디바운싱 → 버튼-LED 통합 제어
## 첫 번째 입력 대기(01_wait_for_press.py)
* 버튼이 눌릴 때까지 프로그램의 실행을 멈추고 기다리는(wait_for_press) 가장 기초적인 코드입니다
```
from gpiozero import Button     #버튼 입력 클래스
button = Button(17)             #BCM 17번, 내부 풀업 사용
print("버튼을 누르세요.")           # 사용자 안내
button.wait_for_press()         #눌림 상태가 될 때까지 대기
print("버튼이 눌렸습니다.")         #대기 종료 후 실행
button.close()                  # 사용한 GPIO 자원 반환
```
https://github.com/user-attachments/assets/aa40521a-5b8b-45d7-9c5a-141de709de81


## 폴링(Polling) 방식의 상태 모니터(02_polling.py)
* while True 루프를 통해 sleep(0.1) 초마다 버튼의 현재 상태를 지속적으로 읽어옵니다. 버튼을 누르고 있는 동안 동일한 메시지가 반복 출력됩니다.
```
from gpiozero import Button     # 버튼 입력 클래스
from time import sleep          #반복 사이의 대기 함수
button = Button(17)             #BCM 17번, 내부 풀업 사용
try:                            #실행 후에는 finally에서 자원 정리
    while True:                 # 버튼 상태를 계속 확인
        if button.is_pressed:   #누르면 True(전압은 LOW)
            print("PRESSED")    #누르는 동안 반복 출력
        else:                   #버튼을 떼고 있는 상태
            print("RELEASED")
        sleep(0.1)              #0.1초 대기 후 다시 확인
finally:                        # Ctrl+C 등으로 벗어나도 정리
    button.close()              # GPIO 자원 반환
```
https://github.com/user-attachments/assets/c765a5c9-af68-4929-acff-004c88627b3b


## 이벤트 기반 처리(03_event_pressed.py)
* 엣지(전압의 변화)가 발생한 순간에만 반응하여 즉시 등록된 콜백 함수를 실행합니다. 상태를 계속 감시할 필요가 없어 효율적입니다.  
```from gpiozero import Button         # 버튼 입력 클래스
from signal import pause            #메인 실행 흐름 대기
button = Button(17)                 #BCM 17번, 내부 풀업 사용
def pressed():                      # 누름 시작: HIGH에서 LOW로 변화
    print("PRESSED")
def released():                     #해제: LOW에서 HIGH로 변화
    print("RELEASED")
button.when_pressed = pressed       #눌림 콜백 등록
button.when_released = released     #해제 콜백 등록
try:
    pause()                         #프로그램을 유지하며 이벤트 처리
finally:                            #종료 시 자원 정리
    button.close()                  #GPIO 자원 반환
```
https://github.com/user-attachments/assets/2c14e899-7681-47af-bba1-a4de0c2f5bd8


## 입력과 출력 직접 제어(04_event_press_release.py)
* GPIO17 버튼 이벤트에 맞춰 GPIO18 LED의 제어 메서드(led.on, led.off)를 괄호 없이 직접 등록하여 한 쌍으로 묶어 제어합니다.  
```
from gpiozero import Button, LED    #입력·출력 클래스
from signal import pause            #메인 실행 흐름 대기
button = Button(17)                 #BCM 17번 버튼, 내부 풀업
led = LED(18)                       #BCM 18번 LED 출력(초기 OFF)
button.when_pressed = led.on        #누르면 켜기
button.when_released = led.off      #떼면 끄기
#led.on과 led.off는 괄호 없이 메서드 자체를 등록
try:
    pause()                         #프로그램을 유지하며 이벤트 처리
finally:                            #종료 시 LED를 끄고 자원 정리
    led.off()                       # LED 끄기
    button.close()                  #입력 GPIO 자원 반환
    led.close()                     #출력 GPIO 자원 반환
```
https://github.com/user-attachments/assets/06cac2ba-422f-482b-bc65-6e8c3b0baecd


## 상태 전환(05_button_led_control.py)
* 버튼을 한 번 누를 때마다 LED가 켜지고 꺼짐을 반복합니다. 이 실험을 통해 스위치의 바운스 현상을 관찰하고 해결할 수 있습니다. 
```
from gpiozero import Button, LED    #입력·출력 클래스
from signal import pause            #메인 실행 흐름 대기
#BCM 17번, 내부 풀업, 디바운스 시간 0.1초
button = Button(17, bounce_time=0.1)
led = LED(18)                       #BCM 18번 LED 출력(초기 OFF)
def toggle_led():                   #눌릴 때마다 호출할 함수
    led.toggle() #켜짐과 꺼짐을 서로 바꿈
    state = "ON" if led.is_lit else "OFF" #현재 상태
    print(f"LED={state}")           # 변경된 상태 출력
button.when_pressed = toggle_led    #눌림 콜백 등록
try:
    pause()                         #프로그램을 유지하며 이벤트 처리
finally:                            #종료 시 자원 정리
    led.off()                       # LED 끄기
    button.close()                  # 입력 GPIO 자원 반환
    led.close()                     # 출력 GPIO 자원 반환
```
https://github.com/user-attachments/assets/24719f6e-8ffd-45bf-9a8f-9b5c6c515b62


## 디바운싱 및 확장 입력(06_led_toggle.py)
* bounce_time을 통해 물리적 스위치의 짧은 흔들림(바운스)을 필터링하고, hold_time을 사용하여 지정한 시간(2.0초) 이상 버튼을 유지했을 때만 다른 콜백이 실행되도록 합니다.
```
from gpiozero import Button             # 버튼 입력 클래스
from signal import pause                #메인 실행 흐름 대기
button = Button(                        #내부 풀업을 사용하는 입력
    17,                                 # BCM GPIO17 사용
    bounce_time=0.1,                    #디바운스 시간 0.1초
    hold_time=2.0                       #2초 유지하면 held 이벤트
)
def pressed():                          # 누름 시작에 호출(길게 눌러도 실행)
    print("짧게 누름")                    # 이 문구는 짧은 누름 판정이 아님
def held():                             #2초 유지 후 추가 호출(기본 1회)
    print("2초 이상 누름")
button.when_pressed = pressed           #누름 시작 콜백
button.when_held = held                 #길게 유지 콜백
try:
    pause()                             #프로그램을 유지하며 이벤트 처리
finally:                                #종료 시 자원 정리
    button.close()                      #GPIO 자원 반환
```
https://github.com/user-attachments/assets/33e1b00c-78ca-4019-8619-f93ecaefd691


## 디바운싱과 카운트 누적(07_button_debounce.py)
* bounce_time을 적용하여 스위치의 기계적 튀는 현상(바운스)을 필터링하고, 버튼이 눌릴 때마다 전역 변수(global count)를 1씩 증가시키는 코드입니다.
```
from gpiozero import Button             # 버튼 입력 클래스
from signal import pause                #메인 실행 흐름 대기

button = Button(                        #입력 객체 생성
    17,                                 # BCM GPIO17 사용
    pull_up=True,                       #내부 풀업: 누르면 LOW
    bounce_time=0.1                     #디바운스 시간 0.1초
)
count = 0 #눌림 횟수의 초기값

def count_press():                      #눌림 이벤트 처리
    global count                        #함수 밖의 count를 수정
    count += 1                          #콜백이 호출될 때 1증가
    print(f"count={count}")             #누적 횟수 출력

button.when_pressed = count_press       #콜백 등록

try:
    pause()                             #프로그램을 유지하며 이벤트 처리
finally:                                #종료 시 자원 정리
    button.close()                      #GPIO 자원 반환
```

https://github.com/user-attachments/assets/7838e00e-8abd-4227-baad-6802cac1caa4


## 확장 입력
* hold_time을 사용하여 지정한 시간(2.0초) 이상 버튼을 길게 눌렀을 때 별도의 콜백 함수(held())가 실행되도록 하는 확장 제어 코드입니다.
```
from gpiozero import Button             # 버튼 입력 클래스
from signal import pause                #메인 실행 흐름 대기

button = Button(                        #내부 풀업을 사용하는 입력
    17,                                 # BCM GPIO17 사용
    bounce_time=0.1,                    #디바운스 시간 0.1초
    hold_time=2.0                       #2초 유지하면 held 이벤트
)

def pressed():                          # 누름 시작에 호출(길게 눌러도 실행)
    print("짧게 누름")                    # 이 문구는 짧은 누름 판정이 아님

def held():                             #2초 유지 후 추가 호출(기본 1회)
    print("2초 이상 누름")

button.when_pressed = pressed           #누름 시작 콜백
button.when_held = held                 #길게 유지 콜백

try:
    pause()                             #프로그램을 유지하며 이벤트 처리
finally:                                #종료 시 자원 정리
    button.close()                      #GPIO 자원 반환
```
https://github.com/user-attachments/assets/ad47956d-77d7-4930-b184-423b1707465c


***

# 3. 트러블슈팅 및 문제 해결
* 버튼 입력이 예상대로 동작하지 않는다면 다음 3가지를 집중적으로 확인하세요.   
<img width="718" height="333" alt="스크린샷 2026-10-17 오후 4 40 12" src="https://github.com/user-attachments/assets/07354c0b-c5e1-4efb-a041-961274ebb87d" />

* **무작위 HIGH/LOW 요동:** 핀 연결이 불량하여 플로팅 상태일 확률이 높습니다. 브레드보드 접점과 GND 배선을 재확인합니다.   

* **한 번 누를 때 여러 번 인식:** 바운스 현상입니다. 객체 생성 시 bounce_time=0.1 옵션을 추가하여 소프트웨어 디바운싱을 적용합니다.  
 
* **이벤트 함수 등록 오류:** button.when_pressed = my_func()처럼 괄호를 씌웠다면 함수가 이벤트 발생 전 즉시 실행되어 버립니다. 괄호 없이 my_func 이름만 전달해야 합니다. 

#오늘의 결론
##GPIO 입력은물리적 상태 변화를프로그램의 사건으로 바꿉니다.
* 회로: 내부 풀업으로 기본 상태를 고정한다
* 코드: 폴링 또는 이벤트로 변화를 감지한다
* 현실: 바운스를 디바운싱으로 안정화한다