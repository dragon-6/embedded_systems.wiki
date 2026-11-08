# 1. 웹 기반 IoT 서비스의 이해
<img width="800" alt="스크린샷 2026-11-08 오전 4 51 07" src="https://github.com/user-attachments/assets/dbb61a9e-6193-4e8d-85d6-a0beb920667c" />

## 1.1 IoT 서비스의 개념: 
* 센서(DHT22)에서 측정한 온·습도 상태를 웹으로 모니터링하고, LED와 같은 하드웨어 장치를 웹에서 원격으로 제어하는 시스템입니다. 

## 1.2 동작 원리: 
* 웹 브라우저가 IP 주소, 포트, 경로를 통해 HTTP 요청(상태 조회·제어 명령)을 보내면, 라즈베리파이의 웹서버가 이를 처리한 후 결과(HTML 또는 JSON)를 응답합니다.   

## 1.3 라즈베리파이의 역할: 
* 하드웨어(센서, 스위치, LED)를 물리적으로 연결할 뿐만 아니라, 데이터 처리, 상태 관리, 오류 처리, 그리고 웹서버의 역할까지 통합적으로 수행합니다. 
* 웹 브라우저는 하드웨어(GPIO)를 직접 제어할 수 없으므로 반드시 라즈베리파이 서버를 거쳐야 합니다.   

***

# 2. 구현 프레임워크와 Flask
<img width="800" alt="스크린샷 2026-11-08 오전 4 53 11" src="https://github.com/user-attachments/assets/168ece3d-0556-4556-a771-559bf8c4a191" />

## 2.1 다양한 구현 도구: 
* 웹 서비스 구현에는 Flask, FastAPI, Django, Express, Node-RED 등 다양한 도구가 있으며 학습 목표에 맞춰 선택합니다.   

## 2.2 Flask 선택 이유: 
* 기존 실습에서 작성한 Python 코드(GPIO 및 센서 제어)를 웹으로 가장 쉽게 연동하여 확장할 수 있기 때문입니다. 
* 웹 요청과 응답의 흐름을 직관적으로 이해할 수 있고, 필요한 기능부터 단계적으로 넓혀가기 좋습니다.

***

# 3. API와 데이터 통신 구조
<img width="906" height="203" alt="스크린샷 2026-11-08 오전 4 57 24" src="https://github.com/user-attachments/assets/371bddfe-d8d1-44b6-b99f-41398e913806" />

## 3.1 API (요청과 응답의 약속): 
서버와 클라이언트(브라우저)가 구조화된 데이터를 주고받는 규칙입니다.   

* GET (상태 조회): 센서값을 요청할 때 사용하며, 서버는 프로그램이 처리하기 좋은 JSON 형태로 응답합니다.   

* POST (제어 요청): LED 켜기 등 장치의 상태 변화를 요청할 때 사용합니다. 
  
## 3.2 모니터링과 제어의 분리: 
라즈베리파이 내부에서는 '주기적인 센서 측정 작업'과 '웹 브라우저의 요청 처리'를 분리하여, 항상 최신 상태를 기준으로 동작하도록 관리합니다.   

***

## 4.1 신뢰성 있는 서비스 조건: 
 개발 환경과 달리 실제 운영 환경에서는 여러 예외를 처리해야 합니다. 
<img width="800" alt="스크린샷 2026-11-08 오전 4 48 33" src="https://github.com/user-attachments/assets/a0bc3d03-2639-4eb7-8afb-0bb4ee6926f1" />

* 센서 오류 발생 시 상태 표시 
  
* 통신 실패 시 연결 상태 안내   

* 오래된 데이터인 경우 마지막 측정 시각 명시   

* 허용된 사용자만 접근할 수 있는 제어 권한 설정

## 4.2 프로젝트 확장: 
기본 웹 IoT 구조를 바탕으로, 향후 SQLite를 활용한 데이터 저장, AI 영상 인식(USB 카메라), MQTT 브로커와 ESP32를 이용한 다중 장치 연결 등으로 텀프로젝트를 고도화할 수 있습니다. 

***

5. 10주차 센서 데이터 저장: CSV, SQLite, 그리고 자동 리포트
<img width="1221" alt="스크린샷 2026-11-08 오후 4 44 06" src="https://github.com/user-attachments/assets/b8a791e9-c4f4-4704-b708-9a080d1280bb" />

## 5.1 저장의 필요성과 데이터 흐름: 
* 실시간 측정만으로는 온도 변화의 패턴이나 오류 원인을 분석할 수 없으므로, 측정값에 타임존이 적용된 시간 정보(타임스탬프)와 품질 상태(status), 장치 식별자 등을 함께 묶어(레코드) 저장해야 합니다.  

## 5.2 스키마 설계 원칙: 
* 모든 데이터 기록은 정해진 스키마 규칙을 따라야 합니다. 
* 온도는 섭씨, 습도는 %처럼 일관된 단위를 사용하며, 센서 읽기에 실패했을 때는 임의로 '0'을 넣지 않고 ERROR 상태 및 오류 메시지(error_message)로 명확히 구분하여 저장해야 데이터 무결성이 보장됩니다.   

***

# 6. 데이터 수집 및 검증 구현 코드
## 6.1: 타임존 적용 ISO 8601 타임스탬프 생성
```
from datetime import datetime #현재 날짜·시간
from zoneinfo import ZoneInfo #지역별 시간대
KST = ZoneInfo("Asia/Seoul") #한국 표준시
def now_text():
    #시간대가 포함된 ISO 8601 문자열을 반환
    return datetime.now(KST).isoformat(
        timespec="seconds" #소수 초를 생략
    )
print(now_text()) #실행 시점의 시간을 출력
```

##  6.2: 센서 측정값 존재 유무 및 유효 범위 검증
```
def validate(t, h): #값 존재 여부와 허용 범위 검사
    if t is None or h is None:
        raise ValueError("missing value") #결측
    if not (-40.0 <= t <= 80.0):
        raise ValueError("temperature range")
    if not (0.0 <= h <= 100.0):
        raise ValueError("humidity range")
    return round(t, 1), round(h, 1) #소수 1자리

try:
    t, h = validate(sensor.temperature, sensor.humidity) #센서 측정
    status, error = "OK", None #정상 상태
except (RuntimeError, ValueError) as exc:
    t, h = None, None #실패 값을 0으로 저장하지 않음
    status, error = "ERROR", str(exc) #원인 보관
```

***

# 7. CSV 기반 데이터 파일 저장
## 7.1 CSV 파일의 특징: 
* 텍스트 기반이라 읽고 쓰기가 간편하고 다른 사람과 공유하기 좋다.
* 데이터가 많아질수록 특정 기간 검색이나 동시 쓰기(여러 스레드 접근)에 취약합니다

## 7.2: CSV 파일 생성 및 최초 헤더 작성
```
from pathlib import Path #파일 경로 처리
import csv # CSV 읽기·쓰기
CSV_PATH = Path("environment.csv")
new_file = not CSV_PATH.exists() #새 파일 여부

with CSV_PATH.open(
    "a", newline="", encoding="utf-8" #끝에 추가
) as file:
    writer = csv.writer(file) #CSV 작성기
    if new_file: # 파일이 없었던 경우에만 헤더 작성
        writer.writerow([
            "timestamp", "temperature",
            "humidity", "status",
            "device_id", "error_message"
        ])
```

## 7.3: 검증된 레코드 CSV 한 줄 추가
```
def append_csv(record): #레코드 한 건을 추가
    with CSV_PATH.open(
        "a", newline="", encoding="utf-8"
    ) as file:
        writer = csv.writer(file)
        writer.writerow([ #헤더와 동일한 열 순서
            record["timestamp"],
            record["temperature"], # None은 빈칸
            record["humidity"],
            record["status"], #정상 OK/오류 ERROR
            record["device_id"],
            record["error_message"]
        ])
        file.flush() # Python 버퍼를 OS에 전달
```

## 7.4: CSV 파일 읽어와 정상 데이터만 필터링
```
import csv
with CSV_PATH.open(
    "r", newline="", encoding="utf-8" #읽기 모드
) as file:
    reader = csv.DictReader(file) #헤더를 키로 사용
    for row in reader: #레코드마다 반복
        if row["status"] != "OK":
            continue #오류 행은 건너뜀
        temperature = float(row["temperature"])
        humidity = float(row["humidity"]) #수치 변환
        print(row["timestamp"], temperature, humidity)
```

***

# 8. SQLite 관계형 데이터베이스 활용
<img width="1228" alt="스크린샷 2026-11-08 오후 4 49 27" src="https://github.com/user-attachments/assets/d40fc9db-3e7e-407d-95a8-f6382f355cf7" />

## 8.1 SQLite 특성: 
* 단일 파일 기반임에도 SQL을 지원하여 기간별 검색, 정렬, 집계(평균, 최대 등) 계산이 매우 강력하며 트랜잭션 처리를 통해 데이터의 안전한 저장을 돕습니다.  

## 8.2 스레드 안전성 고려: 
* 다중 스레드(센서 읽기, 이벤트 처리 등)가 동시에 DB 파일에 쓰기를 시도하면 락(Lock) 충돌 및 데이터 손상 위험이 높습니다. 
* 이를 방지하기 위해 여러 생산자 스레드가 획득한 데이터를 Queue 버퍼에 모으고, 오직 단 한 개의 저장 스레드만이 Queue에서 데이터를 빼내어 DB에 기록하는 패턴을 권장합니다.   

## 8.3: DB 연결 및 테이블(Schema) 정의 
```
import sqlite3 #Python 기본 SQLite 모듈
conn = sqlite3.connect("sensors.db") #DB 연결·생성

conn.execute("""
CREATE TABLE IF NOT EXISTS readings (
    id INTEGER PRIMARY KEY AUTOINCREMENT, -- 고유 번호
    timestamp TEXT NOT NULL, -- 측정 시각: 필수
    temperature REAL, -- 온도: NULL 허용
    humidity REAL, -- 습도: NULL 허용
    status TEXT NOT NULL, -- 정상·오류 상태
    device_id TEXT NOT NULL, -- 장치 식별자
    error_message TEXT -- 오류 원인
)
""")
conn.commit() #변경 사항 확정
```

## 8.4: 매개변수를 활용한 트랜잭션 기반 INSERT 처리
```
INSERT_SQL = """
INSERT INTO readings (
    timestamp, temperature, humidity,
    status, device_id, error_message
) VALUES (?, ?, ?, ?, ?, ?)
"""

def insert_record(conn, record): # 한 건 저장 함수
    try:
        with conn: #성공 시 commit, 예외 시 rollback
            conn.execute(INSERT_SQL, (
                record["timestamp"],
                record["temperature"],
                record["humidity"],
                record["status"],
                record["device_id"],
                record["error_message"]
            ))
    except sqlite3.Error as exc: # DB 오류 처리
        print("DB 저장 실패:", exc)
        raise #호출한 쪽에도 오류 전달
```

## 8.5: Queue 구조를 활용한 스레드 안전 DB 쓰기 루프
```
from queue import Queue
records = Queue(maxsize=200) #대기 레코드 최대 200개

def db_writer():
    conn = sqlite3.connect("sensors.db") # 이 스레드의 연결
    # create_table(conn) #테이블 생성을 함수로 준비 가정
    try:
        while True:
            record = records.get() #항목이 올 때까지 대기
            try:
                if record is None: #종료 신호(센티널) 수신
                    break
                insert_record(conn, record) #저장 함수 호출
            finally:
                records.task_done() #처리 완료 통지
    finally:
        conn.close() #연결 자원 해제

#저장 스레드를 먼저 시작하고, 모든 생산자 종료 후
#records.put(None) #기존 레코드 뒤에 종료 신호 추가
```
***

# 9. 데이터 조회, 통계 처리 및 자동 리포트 생성
##  9.1: 최신 기록 단 건 조회
```
row = conn.execute("""
SELECT timestamp, temperature, humidity, status
FROM readings
ORDER BY timestamp DESC -- 시각 내림차순
LIMIT 1 -- 한 건만 선택
""").fetchone() # 튜플 한 건 또는 None

if row is not None: #빈 테이블이면 출력하지 않음
    timestamp, temperature, humidity, status = row
    print(timestamp, temperature, humidity, status)
```

## 9.2: 기간 통계 집계 조회 (AVG, MIN, MAX, COUNT)
```
start_ts = "2026-07-25T00:00:00+09:00" #시작 포함
end_ts = "2026-07-26T00:00:00+09:00" #끝 제외

# 1. 기간 내 원본 데이터 리스트 가져오기
rows = conn.execute("""
SELECT timestamp, temperature, humidity
FROM readings
WHERE status = 'OK' -- 정상 데이터만 선택
AND timestamp >= ? -- 시작 시각 이상
AND timestamp < ? -- 끝 시각 미만
ORDER BY timestamp ASC-- 시간 오름차순
""", (start_ts, end_ts)).fetchall()

# 2. SQL 함수로 기간 내 통계값 직접 계산하기
stats = conn.execute("""
SELECT
    AVG(temperature), -- 평균 온도
    MIN(temperature), -- 최저 온도
    MAX(temperature), -- 최고 온도
    AVG(humidity), -- 평균 습도
    COUNT(*) -- 정상행 수
FROM readings
WHERE status = 'OK'
AND timestamp >= ?
AND timestamp < ?
""", (start_ts, end_ts)).fetchone()

avg_t, min_t, max_t, avg_h, count = stats #다섯 값
```
## 9.3: 조회 결과를 이용한 HTML 문자열 리포트 생성
```
def build_report(day, stats): # HTML 문자열 생성
    #통계 다섯 값+ 같은 기간의 오류 건수
    avg_t, min_t, max_t, avg_h, count, errors = stats
    return f"""<!doctype html>
<html lang="ko"><meta charset="utf-8">
<title>{day} 센서 리포트</title>
<h1>{day} 센서 리포트</h1>
<ul>
    <li>평균 온도: {avg_t:.1f} °C</li>
    <li>최저/최고: {min_t:.1f} / {max_t:.1f} °C</li>
    <li>평균 습도: {avg_h:.1f} %</li>
    <li>정상 {count}건·오류 {errors}건</li>
</ul></html>""" #.1f는 소수 한 자리 표시
```

## 9.4: HTML 리포트를 날짜별 파일로 기록
```
from pathlib import Path
REPORT_DIR = Path("reports") #결과 폴더
REPORT_DIR.mkdir(exist_ok=True) # 이미 있어도 허용

html = build_report(day, stats) # stats는 여섯 항목
report_path = REPORT_DIR / f"report_{day}.html"
report_path.write_text(html, encoding="utf-8") #저장
print("생성:", report_path.resolve()) #절대 경로
```

## 9.5: SQLite 조회 기간 데이터를 다시 CSV 파일로 백업/추출
```
import csv
with open("daily_export.csv", "w", #기존 파일 덮어쓰기
    newline="", encoding="utf-8"
) as file:
    writer = csv.writer(file)
    writer.writerow([ #열 이름을 먼저 기록
        "timestamp", "temperature", "humidity"
    ])
    writer.writerows(rows) #27쪽(코드 9.2) 조회 결과 전체 저장
```

***

# 오늘의 결론
좋은 데이터 저장은 값을 많이 쌓는 일이 아니라,
시간·품질·조회 방법을 함께 설계하는 일입니다.