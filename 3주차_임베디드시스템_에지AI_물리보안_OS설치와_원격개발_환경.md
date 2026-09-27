# 1. 에지AI(Edge AI)와 불리보안의 진화 
## 1.1 AI처리 위치의 변화
<img width="798" height="379" alt="스크린샷 2026-09-27 오후 9 18 26" src="https://github.com/user-attachments/assets/7f4b3e6e-3715-4bd9-8412-ee31d5676fc4" />

* 과거에는 모든 대용량 영상 데이터를 네트워크를 통해 클라우드(Cloud)로 전송하여 분석했습니다.   
* 현재는 AI를 데이터가 발생하는 현장(Edge) 장치로 옮겨 실시간으로 처리한 후, 필요한 소량의 메타데이터(객체 정보, 이벤트 알림 등)만 서버로 전송하는 방식으로 진화하고 있습니다.   

## 1.2 물리보안에서 Edge AI가 필수적인 이유

* **실시간성:** 지연 없는 즉각적인 탐지와 대응으로 사고를 선제적으로 예방할 수 있습니다. 
  
* **대용량 데이터 처리:** 방대한 CCTV 영상 데이터를 현장에서 효율적으로 분석하여 대역폭 비용을 절감합니다.  
 
* **개인정보 보호:** 영상 원본이 외부 네트워크로 전송되지 않아 개인정보 유출 위험을 최소화합니다.  
 
* **네트워크 독립성:** 네트워크 장애가 발생해도 끊김 없이 독립적이고 안정적인 시스템 운영이 가능합니다.   

***

# 2. Edge AI 시스템 구조 및 하드웨어 선택
## 2.1 Edge AI 시스템 기본 구조
* Edge AI는 센서(카메라), 하드웨어 칩셋(SoC/NPU), AI 런타임, AI 모델(Detection, VLM 등), 그리고 응용 애플리케이션이 결합된 통합 시스템입니다.   

* 특히 하드웨어는 범용 연산을 하는 CPU를 넘어, 신경망 연산 가속(AI 추론)에 특화된 NPU(신경망 처리 장치) 중심으로 진화하고 있습니다. 

## 2.2 하드웨어 플랫폼 선택 가이드
<img width="800" height="319" alt="스크린샷 2026-09-27 오후 9 24 49" src="https://github.com/user-attachments/assets/d6a1e063-2021-46fe-aec7-f570daaa10e2" />

* NVIDIA Jetson(고성능), Raspberry Pi + Hailo(저전력/저비용), Orange Pi(가성비), ODROID(산업용) 등 프로젝트 목적에 맞는 플랫폼을 선택해야 합니다.   

* 도입 시에는 단순히 연산 성능(TOPS)만 볼 것이 아니라, 초기 프로토타이핑(PoC) 보드인지, 아니면 장기 공급, 동작 온도, 보안 인증 등이 보장되는 실제 양산(제품화) 가능한 하드웨어인지 구분하여 판단해야 합니다.

***

# 3. Edge AI 소프트웨어와 모델 최적화
## 3.1 AI 모델 경량화 핵심 기법
<img width="862" height="278" alt="스크린샷 2026-09-27 오후 9 26 03" src="https://github.com/user-attachments/assets/83ead855-edde-40c2-9b78-60cd0dbeba6e" />

* **양자화(Quantization):** 데이터의 정밀도(예: 32비트 부동소수점 → 8비트 정수)를 낮춰 연산량과 메모리 사용량을 줄입니다.   

* **가지치기(Pruning):** 결과에 큰 영향을 주지 않는 불필요한 가중치(Weight)와 연결을 제거합니다.   

* **지식 증류(Knowledge Distillation):** 성능이 좋은 큰 모델(Teacher)의 지식을 가벼운 작은 모델(Student)로 전이시킵니다.  
 
* **구조 최적화(Architecture Optimization):** 에지 환경에 최적화된 가벼운 신경망 구조를 설계하여 사용합니다.  

## 3.2 실제 성능(Real Performance)의 이해
<img width="829" height="262" alt="스크린샷 2026-09-27 오후 9 28 01" src="https://github.com/user-attachments/assets/03f3d69e-3c9d-4311-ac1a-794ba3f5e306" />

* 칩 제조사가 제시하는 단순 TOPS(초당 테라 연산) 수치가 실제 성능을 대변하지는 않습니다.  

* NPU 아키텍처, 메모리 대역폭, 데이터 정밀도, 컴파일러 최적화 수준이 모두 곱해져 최종적인 FPS, 지연시간, 정확도, 발열 상태가 결정되므로 실제 사용할 모델의 벤치마크 결과가 가장 중요합니다. 

***

# 4. Edge AI 적용 세대별 진화 단계
<img width="857" height="336" alt="스크린샷 2026-09-27 오후 9 29 09" src="https://github.com/user-attachments/assets/34a2a0bc-1bf6-43b2-bca1-9fbeab97032a" />

## 4.1 [1~2세대] 객체 탐지와 행동/상황 분석
* **1세대 (Detection):** YOLO 등 CNN 기반 모델을 사용하여 영상 내 객체(사람, 차량 등)의 존재와 위치를 찾아내고, 침입 등 단순 규칙(Rule) 위반 시 알람을 발생시킵니다.   

* **2세대 (Behavior Recognition):** 객체의 이동 경로를 추적(Tracking)하고, 쓰러짐(낙상)이나 싸움 등 사람의 특정한 행동 패턴과 상황을 인지하여 이상 여부를 판단합니다. 

## 4.2 [3~4세대] 멀티모달 융합 및 VLM 도입
* **3세대 (Multimodal AI):** 카메라 영상뿐만 아니라 열화상, 레이더, 음성, 환경 센서 등 다양한 데이터를 융합하여 단일 영상의 오탐 한계를 보완하고 현장 맥락을 종합적으로 판단합니다.   
* **4세대 (VLM, Vision-Language Model):** 단순한 객체 라벨링을 넘어, "이 장면에서 위험 요소가 있나요?"와 같은 자연어 질문을 통해 AI가 시각적 장면의 의미를 읽고 상황을 추론(Reasoning) 및 이해(Understanding)합니다.

## 4.3 시각 지능 에이전트 (Visual AI Agent)
* 최신 관제 시스템은 대형 언어 모델(LLM)과 VLM을 결합하여, 사용자가 자연어로 검색을 지시하면 AI가 위험 상황을 요약, 설명, 우선순위를 결정해주는 의사결정 지원 에이전트로 발전하고 있습니다. 

***

# 5. 미래 진화 방향 및 도입 가이드
## 5.1 AI와 물리 보안의 궁극적 진화 (Agentic & Physical AI)
<img width="842" height="312" alt="스크린샷 2026-09-27 오후 9 32 27" src="https://github.com/user-attachments/assets/373104a0-5eb9-434b-9740-9ceaa458e495" />

* 에지 AI는 인지(Perception) → 이해 및 추론(Reasoning & Planning) → 물리적 행동 제어(Action) 순으로 고도화되고 있습니다.   

* 단순 감시와 알림을 넘어, AI가 스스로 대응 계획을 수립하고 현장의 로봇, 출입 통제 장치, 설비와 연동하여 직접 제어하는 자율형 물리보안(Physical AI) 생태계로 나아가고 있습니다. 

## 5.2 성공적인 Edge AI 도입을 위한 6대 판단 요건
<img width="866" height="266" alt="스크린샷 2026-09-27 오후 9 33 09" src="https://github.com/user-attachments/assets/e27547ea-a4e3-4852-8bf5-0aadd814a191" />

* 무엇을 AI로 판단할 것인가? (목적 정의).   
* 얼마나 빨라야 하는가? (지연시간 요구사항).   
* 어디에서 처리할 것인가? (클라우드 vs 에지 비교).   
* 어떤 수준의 AI 모델이 필요한가? (정확도 및 유지보수 고려).   
* 어떤 하드웨어가 필요한가? (성능, 전력, 비용).   
* 실제 양산과 제품화가 가능한가? (발열 제어, 보안, OTA 업데이트 등 운영 리스크 점검). 


***

***
# 실습
# 6. 라즈베리파이 OS 설치 및 초기 설정
## 6.1 OS 이미지 쓰기
<img width="1409" height="320" alt="스크린샷 2026-09-27 오후 9 38 45" src="https://github.com/user-attachments/assets/15dbbb65-f1de-4ee9-8206-4ae624de5a97" />

* 설치 도구: Raspberry Pi Imager(v2.0.6 기준)를 사용합니다.   

* 운영체제 선택: 'Raspberry Pi OS (64-bit)'를 선택합니다. 이는 Debian Trixie 기반으로, 데스크톱 환경을 포함하고 있어 로컬 화면과 원격 개발 실습에 모두 적합합니다. 
  
* 저장소 선택: 16GB 용량의 microSD 카드를 선택하며, 이미지 쓰기를 진행하면 기존 파티션과 데이터가 모두 지워지므로 주의해야 합니다.

## 6.2 사용자 지정 설정
<img width="1431" height="329" alt="스크린샷 2026-09-27 오후 9 40 27" src="https://github.com/user-attachments/assets/8069979e-8770-4dd9-9597-8b0ccbfb2c7f" />

**계정 및 호스트:**
* 호스트 이름: 네트워크에서 기기를 찾는 이름입니다 (예: ryu-pi4).  
 
* 사용자 이름: SSH 로그인 시 사용할 실제 계정 이름입니다 (예: ryu-pi4).   

* 참고: 두 이름은 달라도 무방하나 실습 편의상 같게 설정합니다. 
  
**Wi-Fi 및 SSH 설정:**
* 접속할 무선 네트워크(노트북 핫스팟 등)의 SSID와 암호를 입력합니다. (이 암호는 Wi-Fi 접속용이며 SSH 비밀번호와 다릅니다). 
  
* 원격 제어를 위해 'SSH 사용'을 켜고, 인증 방식으로 '비밀번호 인증 사용'을 선택합니다.

***

# 7. 첫 부팅 및 SSH 원격 접속
## 7.1 접속 대상(IP 주소) 찾기
<img width="663" height="240" alt="스크린샷 2026-09-27 오후 9 42 01" src="https://github.com/user-attachments/assets/28097417-a142-4a3c-a77e-4812014800e9" />

* OS가 기록된 microSD를 라즈베리파이에 꽂고 전원과 LAN 케이블을 연결합니다.   

* 노트북 터미널(CMD/PowerShell)에서 아래 명령어들을 통해 같은 네트워크(서브넷)에 있는 라즈베리파이의 IP를 찾습니다. 
```
# 호스트 이름으로 응답하는 IP 확인
ping -4 ryu-pi4.local

# 같은 네트워크 대역의 연결된 기기 목록 확인
arp -a
```
## 7.2 첫 SSH 로그인 및 주의사항
<img width="1425" height="361" alt="스크린샷 2026-09-27 오후 9 45 39" src="https://github.com/user-attachments/assets/96c7790e-035a-47de-bfd8-a4b77fae6e8f" />

* 접속 시도: ssh 사용자이름@IP주소 (예: ssh ryu-pi4@192.168.10.22)를 입력합니다.   

* 보안 경고 통과: 처음 보는 호스트 키 경고가 나오면 yes를 입력합니다.   

* 비밀번호 입력: 계정 비밀번호를 입력할 때, 화면에는 글자나 별표(*)가 전혀 보이지 않는 것이 정상이므로 당황하지 않고 타이핑 후 엔터를 누릅니다.   

* 오류 진단: 포트가 열려있어도 로그인이 실패한다면 '계정 이름'을 잘못 입력했는지(whoami 명령어로 생성된 계정 확인) 점검해야 합니다. 

***

# 8. 유선 고정 IP 설정 및 핫스팟 연결
## 8.1 유선(eth0) 고정 IP 할당
<img width="595" height="295" alt="스크린샷 2026-09-27 오후 9 46 29" src="https://github.com/user-attachments/assets/147f2dd7-86ac-4d4c-83ae-0719a90bf596" />

## 8.2 독립 실습망 구성: 노트북 핫스팟 연결
<img width="616" height="297" alt="스크린샷 2026-09-27 오후 9 47 29" src="https://github.com/user-attachments/assets/f10fadfe-ec20-4796-b1e4-5e4c6be31a85" />

* 노트북 설정에서 '모바일 핫스팟'을 켜고, 안정성을 위해 대역은 2.4GHz로 설정합니다.   

* 기존 유선 SSH 접속 상태에서 아래 명령어를 통해 라즈베리파이를 노트북 핫스팟(Wi-Fi)에 연결합니다.
```
# 주변 Wi-Fi 목록 확인
sudo nmcli device wifi list ifname wlan0

# 노트북 핫스팟(SSID)에 연결 (비밀번호 입력 창이 뜸)
sudo nmcli --ask device wifi connect "핫스팟이름" ifname wlan0

# 새로 할당받은 무선(wlan0) IP 주소 확인
ip -4 address show wlan0
```

***

# 9. VS Code Remote-SSH 및 원격 개발 실행
## 9.1 VS Code 원격 연결 및 가상환경(.venv) 설정
<img width="1409" height="349" alt="스크린샷 2026-09-27 오후 9 52 24" src="https://github.com/user-attachments/assets/63b079c0-075f-40b6-9885-d3233f8afc65" />

* VS Code에 'Remote - SSH' 확장을 설치한 뒤, 앞서 확인한 무선 IP(ryu-pi4@무선IP)로 접속하여 /home/ryu-pi4 폴더를 엽니다.   

* VS Code 내 원격 터미널을 열고 프로젝트 전용 가상환경을 구성합니다. 가상환경은 시스템 기본 Python과 패키지를 분리하기 위해 필수적입니다. 
```
cd ~/projects/week02
python3 -m venv .venv
source .venv/bin/activate
```
## 9.2 파이썬 원격 실행 검증
<img width="1429" height="367" alt="스크린샷 2026-09-27 오후 9 54 02" src="https://github.com/user-attachments/assets/3648e710-7445-4cab-a44a-6ae344fb4f4c" />

VS Code 탐색기에서 remote_check.py를 생성하고 아래 코드를 작성 및 저장(Ctrl+S)합니다. 
```
import platform
import socket
from pathlib import Path

print("host:", socket.gethostname())
print("os:", platform.system())
print("cpu:", platform.machine())
print("file:", Path(__file__).resolve())
```
* 터미널에서 python3 remote_check.py를 실행하여, 출력된 호스트(ryu-pi4), OS(Linux), CPU(aarch64) 정보가 내 노트북이 아닌 라즈베리파이의 것인지 확인합니다.

***

# 10. Git & GitHub 연동 및 업로드
## 10.1 GitHub(gh) 로그인 및 로컬 커밋
<img width="1418" height="372" alt="스크린샷 2026-09-27 오후 9 56 47" src="https://github.com/user-attachments/assets/bda07293-2baf-4183-a034-8699659ab3fc" />

* Git(변경 이력 관리 도구)과 GitHub(온라인 저장소)는 다릅니다. 로컬 커밋은 라즈베리파이에 기록되며, 이를 푸시(Push)해야 GitHub에 전송됩니다.

* 인증 및 설정:
```
# 1. GitHub CLI 설치 및 로그인 (노트북 브라우저에 코드를 입력하여 승인)
sudo apt install gh
gh auth login

# 2. 커밋에 남길 작성자 이름표 설정 (로그인 계정과는 다름)
git config user.name "본인 이름"
git config user.email "본인 이메일"
```

* 커밋 생성: git add [파일명]으로 기록할 파일을 선택한 뒤, git commit -m "메시지"로 변경 이력을 라즈베리파이에 남깁니다.  

## 5.2 제외 규칙 및 GitHub 푸시(Push)
* 보안 주의: 용량이 큰 .venv 폴더나 비밀번호/토큰 등 민감한 정보는 반드시 .gitignore 파일에 기록하여 업로드 대상에서 제외해야 합니다.   

* 업로드:
```
# 원격 저장소 주소(origin) 연결
git remote add origin https://github.com/계정/저장소.git

# GitHub로 커밋 내역 전송 (최초 1회 -u 옵션 사용)
git push -u origin main
```

* 완료 검증: 로컬 터미널의 HEAD 커밋 ID와 노트북 브라우저로 접속한 GitHub 저장소의 커밋 ID가 일치하는지 최종 확인합니다.