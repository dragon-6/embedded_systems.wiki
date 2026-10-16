# 0. 기초회로 원리 
## 1. 옴의 법칙과 저항 (Ohm's Law)
* **핵심 원리:** 부품(LED 등)을 태우는 진짜 원인은 전압이 아니라 '전류 폭주'입니다. 저항은 거센 전류를 알맞게 줄여주는 수도꼭지 밸브 역할을 하여 부품을 보호합니다.

* **계산 공식:** $R = \frac{V}{I}$필요한 저항값($\Omega$) = 부품이 쓰고 남은 전압($V$) / 부품의 허용 전류($A$).
<img width="1902" height="320" alt="스크린샷 2026-10-02 오후 9 20 52" src="https://github.com/user-attachments/assets/e3755bf8-0756-431a-a676-4cbe2d0d7bf0" />

## 2. 저항의 정격 전력과 색띠 읽기
* **정격 전력:** 저항을 달아도 타버린다면, 저항이 버틸 수 있는 한계인 '정격 전력'을 초과했기 때문입니다. (일반용: 탄소 피막, 정밀용: 금속 피막, 고열용: 시멘트 저항 사용).

* **색띠 계산법:** 오차 범위를 뜻하는 금색/은색 띠를 무조건 오른쪽에 두고 읽습니다.

* [첫 번째 색상 숫자] [두 번째 색상 숫자] $\times 10^{\text{세 번째 색상 숫자}}$.
<img width="560" height="345" alt="스크린샷 2026-10-02 오후 9 15 32" src="https://github.com/user-attachments/assets/8990e6b0-effb-4b94-91ba-0bf7f0ffca8c" />

## 3. 키르히호프의 전류 법칙 (KCL)
* **핵심 원리:** 전선이 여러 갈래로 쪼개지는 갈림길(노드)에서 전자는 마법처럼 생겨나거나 사라지지 않습니다 (수도관의 원리와 동일).

* **공식: $\sum I = 0$**

* 하나의 교차점에 들어온 전류의 합은 나가는 전류의 합과 완벽히 같습니다.

## 4. 키르히호프의 전압 법칙 (KVL)
* **핵심 원리:** 등산 시 올라간 높이만큼 결국 내려와야 하는 에너지 보존 법칙과 같습니다. 배터리가 올려준 전압은 회로의 부품(저항 등)을 거치며 깎여나갑니다.

* **공식: $\sum V = 0$**

* 닫힌 회로(폐루프)를 한 바퀴 돌았을 때, 공급된 전압과 부품들이 깎아먹은 전압의 총합은 언제나 0입니다.

***

# 1. GPIO 출력과 회로의 이해
## 1.1 GPIO 출력 원리
<img width="879" height="374" alt="스크린샷 2026-10-03 오후 9 18 52" src="https://github.com/user-attachments/assets/cc8c5851-662d-4f33-ada0-354cfa5e2e8b" />

* **연쇄 작용:** Python 코드 한 줄은 GPIO의 전압을 제어하고, 이는 결국 LED의 물리적 상태(빛)를 바꿉니다.   

* **논리 및 물리 상태:**
  * LOW (논리 0): GPIO 출력 전압이 약 0V이며, 전류가 흐르지 않아 LED가 꺼집니다.   

  * HIGH (논리 1): GPIO 출력 전압이 약 3.3V로 상승하며, 회로에 전류가 흘러 LED가 켜집니다.  
 
* **주의사항:** 라즈베리파이의 GPIO는 3.3V 논리를 사용하므로, 5V를 직접 연결해서는 절대 안 됩니다.   

## 1.2 핀 번호 식별 (BCM vs 물리 핀)
<img width="1002" height="423" alt="스크린샷 2026-10-03 오후 9 20 41" src="https://github.com/user-attachments/assets/93b57d0b-a5f6-4269-892b-e157d824fa0a" />

* 코딩에 사용하는 BCM GPIO17 핀은 보드상의 물리 핀 번호로는 11번에 해당합니다. 

* 물리 핀 17번은 3.3V 전원 핀이므로 절대 혼동해서는 안 됩니다. 

***

# 2. 하드웨어 배선 및 안전 수칙
## 2.1 LED 극성과 저항의 역할
<img width="1007" height="385" alt="스크린샷 2026-10-03 오후 9 22 14" src="https://github.com/user-attachments/assets/d0531059-a3f3-4ac2-a3f1-ee3ee2f5f350" />

* LED 극성: 긴 다리(애노드, +)를 GPIO 출력 핀 방향에, 짧은 다리 및 평평한 면(캐소드, -)을 GND 방향에 연결해야 켜집니다. 

   극성을 반대로 꽂으면 불이 들어오지 않습니다.   

* 저항의 필요성: 저항 없이 연결하면 전류가 폭주하여 LED와 GPIO 핀이 손상됩니다. 

   **옴의 법칙($R = \frac{3.3V - 2.0V}{0.005A}$)**에 따라 안전한 270Ω 또는 330Ω 저항을 LED와 직렬로 연결해야 합니다. (너무 큰 저항을 달면 빛이 어두워집니다). 

## 2.2 회로 배선 순서 및 안전 원칙
<img width="1397" height="318" alt="스크린샷 2026-10-03 오후 9 25 16" src="https://github.com/user-attachments/assets/16eb68cc-92e7-468a-87fd-d388242400e4" />

* **전류 경로: **
```BCM GPIO17 (물리 핀 11) → 330Ω 저항 → LED 애노드(+) → LED 캐소드(-) → GND (물리 핀 6) 순으로 배선합니다. ```

* 안전 배선 원칙:
  1. 배선 및 수정 작업은 반드시 전원을 끈 상태에서 진행합니다.   

  2. GPIO 핀에 5V를 입력하거나 모터를 직접 연결하는 행위, 혹은 직접 단락(쇼트)시키는 행위를 엄격히 금지합니다.   

  3. 전원을 켜기 전, 캐소드가 GND로 잘 연결되었는지 등 회로를 역방향으로 다시 한번 점검합니다.   

***

# 3. Python 제어 코드 작성   
코드는 라즈베리파이의 가상환경(예: ~/embedded/week03) 내부에서 실행합니다. 
## 3.1 단일 점등 및 안전 종료 (finally)
* gpiozero 라이브러리의 LED 객체를 사용하여 제어하며, 오류가 나거나 Ctrl+C로 중단해도 리소스가 반환되도록 try ~ finally 구문을 사용합니다. 
```
from gpiozero import LED
from time import sleep

led = LED(17) # BCM GPIO17

try:
    led.on()  # HIGH (점등)
    sleep(2)
finally:
    led.off() # LOW (소등)
    led.close() # 리소스 반환
```

Uploading IMG_3509.mp4…


## 3.2 반복 점멸 및 상태 패턴 제어
### 1. for 반복문을 이용한 점멸 제어
지정된 횟수만큼 점멸을 수행하며, 터미널에 현재 진행 상태를 출력합니다.
```
from gpiozero import LED
from time import sleep

# BCM GPIO17 핀을 제어할 객체 생성
led = LED(17)

try:
    print("프로그램 시작: 5회 반복 점멸을 시작합니다.")
    
    # 5회 반복 점멸 루프
    for count in range(5):
        print(f"상태 로그: 점등 (진행 횟수: {count + 1}/5)")
        led.on()
        sleep(1.0) # 1.0초 유지
        
        print(f"상태 로그: 소등 (진행 횟수: {count + 1}/5)")
        led.off()
        sleep(1.0) # 1.0초 유지
        
    print("반복 점멸 완료.")

finally:
    # 프로그램 종료 또는 예외 발생 시 리소스 안전 해제
    print("프로그램 종료: LED 리소스를 정리하고 꺼짐 상태로 복구합니다.")
    led.close()
```

https://github.com/user-attachments/assets/6474e8a4-8c40-46e2-bbe6-07046605aa43


### 2. 시스템 상태 패턴 제어 (blink 함수 활용)
시스템의 상태(정상, 경고, 오류)를 시각적인 점멸 패턴으로 전달하고 로그를 출력합니다. 
```
from gpiozero import LED
from time import sleep

led = LED(17)

def show_ok():
    # 1.0초 켜짐, 1.0초 꺼짐의 느린 반복
    print("시스템 상태 [OK]: 정상 동작 중 (느린 점멸 패턴 적용)")
    led.blink(on_time=1.0, off_time=1.0)

def show_warning():
    # 0.2초 켜짐, 0.2초 꺼짐의 빠른 반복
    print("시스템 상태 [WARNING]: 주의 요망 (빠른 점멸 패턴 적용)")
    led.blink(on_time=0.2, off_time=0.2)

def show_error():
    # 짧게 3번 점멸 후 1.5초 휴지기를 가지는 특수 패턴
    print("시스템 상태 [ERROR]: 오류 발생 (세 번 짧은 점멸 후 대기)")
    led.off()
    for _ in range(3):
        led.on()
        sleep(0.1)
        led.off()
        sleep(0.1)
    sleep(1.5)

try:
    # 정상 상태 시뮬레이션 (5초 유지)
    show_ok()
    sleep(5)
    
    # 경고 상태 시뮬레이션 (3초 유지)
    show_warning()
    sleep(3)
    
    # 오류 상태 시뮬레이션 (오류 패턴 2회 반복)
    for _ in range(2):
        show_error()

finally:
    print("프로그램 종료: LED 리소스를 정리합니다.")
    led.close()
```

https://github.com/user-attachments/assets/f178467d-c3d0-42b8-9cf7-bd4ce8bfb1fd


## 3.3 PWM을 이용한 밝기 제어 코드
* PWM(Pulse Width Modulation)은 실제 아날로그 전압 출력이 아니며, HIGH와 LOW를 매우 빠르게 반복하여 그 '비율(듀티비)'로 평균 밝기를 조절합니다. 

* PWMLED(17) 객체를 사용하며, 밝기는 led.value 속성에 0.0 (항상 LOW)부터 1.0 (항상 HIGH) 사이의 값을 넣어 제어합니다.   

* led.pulse(fade_in_time=1, fade_out_time=1) 함수를 사용하면 서서히 밝아지고 어두워지는 호흡(숨쉬기) 효과를 낼 수 있습니다.

```
from gpiozero import PWMLED
from time import sleep

# 일반 LED가 아닌 PWM 제어를 위한 객체 생성
led = PWMLED(17)

try:
    print("프로그램 시작: PWM 밝기 단계별 제어를 시작합니다.")
    
    # 듀티비(밝기 비율)를 0.0부터 1.0까지 25% 단위로 설정
    # 0.0은 완전 소등, 1.0은 최대 밝기
    for value in [0.0, 0.25, 0.5, 0.75, 1.0]:
        led.value = value
        print(f"상태 로그: 현재 설정된 밝기(듀티비) = {value * 100}%")
        sleep(2) # 각 밝기 단계를 2초간 유지
    
    print("페이드 인/아웃(숨쉬기 효과) 제어로 전환합니다.")
    
    # 1초 동안 서서히 밝아지고, 1초 동안 서서히 어두워짐을 반복
    led.pulse(fade_in_time=1.0, fade_out_time=1.0)
    print("상태 로그: 숨쉬기 모드 동작 중...")
    
    sleep(6) # 펄스 효과를 6초 동안 감상하도록 유지

finally:
    # 프로그램 종료 시 리소스 해제
    print("프로그램 종료: PWM LED 리소스를 정리합니다.")
    led.close()
```

https://github.com/user-attachments/assets/feb5894f-02ed-44a8-993f-57ff2111eac4


***

## 4. 트러블슈팅 및 문제 해결 플로우
LED가 켜지지 않을 때는 다음 순서로 원인을 진단합니다. 배선을 수정할 때는 반드시 전원을 끈 후 작업해야 합니다.  

1. **실행 환경 확인:** 라즈베리파이에서 코드를 실행했는지, gpiozero 권한 문제가 없는지 확인합니다.  
 
2. **핀 번호 확인:** BCM GPIO17에 꽂았는지 점검합니다 (물리 핀 11번과 혼동 주의).   

3. **코드 확인:** LED(17), on(), sleep(), off()의 순서가 논리적으로 맞는지 점검합니다.   

4. **배선 확인:** 전류가 GPIO17 -> 저항 -> LED 애노드(+) -> LED 캐소드(-) -> GND로 제대로 흐르도록 배선되었는지 점검합니다.  
 
5. **부품 확인:** 멀티미터로 저항값(약 330Ω)과 연속성을 확인하고, 부품 불량이 의심되면 다른 LED나 점퍼선으로 교체해 봅니다. 

<img width="1088" height="454" alt="스크린샷 2026-10-04 오후 4 53 14" src="https://github.com/user-attachments/assets/68c51e83-701b-495d-9660-b61eb7092213" />

## 결론
GPIO 출력은 코드의 논리를 전압·전류·빛으로 바꿉니다.
```
회로: GPIO17 → 저항 → LED → GND
코드: on/off → 반복 점멸 → 상태 패턴 → PWM
```