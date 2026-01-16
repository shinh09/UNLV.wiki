# Day 8 : MQTT 기반 온/습도 데이터 파이프라인 (M5Core2 & Raspberry Pi)

---

## 1. In Today’s Class

오늘 수업에서는 **MQTT 프로토콜을 활용한 IoT 데이터 파이프라인**을 직접 구축하였다.  
M5Stack Core2에 연결된 **AHT20 온·습도 센서**에서 측정한 데이터를 Wi-Fi를 통해 **Raspberry Pi Zero W2에서 동작하는 Mosquitto MQTT Broker**로 전송하고, Python MQTT Subscriber가 이를 수신하여 **CSV 파일로 저장하고 평균값을 계산**하는 과정을 실습하였다.  
<img width="626" height="770" alt="image" src="https://github.com/user-attachments/assets/f2ea73a9-05fc-48dc-bd22-31f5a50daee4" />


---

## 2. 시스템 구성 및 구조

M5Core2는 AHT20 센서로부터 온도와 습도 값을 I2C로 읽은 후, JSON 형식의 메시지를 MQTT Topic(`lab/temphum`)으로 발행(Publish)한다. Raspberry Pi는 MQTT Broker 역할을 수행하며, 동시에 Python 기반 Subscriber가 해당 Topic을 구독(Subscribe)하여 데이터를 수신한다. 수신된 데이터는 시간 정보와 함께 CSV 파일로 저장되고, 이후 평균값 계산 및 시각화에 활용된다.

---

## 3. TASK 1 – AHT20 + M5Core2 → Raspberry Pi

TASK 1에서는 **단일 M5Core2 장치**에서 전송되는 온·습도 데이터를 Raspberry Pi에서 수신하는 환경을 구축하였다.  
Mosquitto 설치 및 포트(1883) 설정을 통해 외부 장치 접속을 허용하였고, `mosquitto_pub`과 `mosquitto_sub` 명령어를 통해 Broker가 정상 동작함을 확인하였다.

M5Core2는 Wi-Fi 및 MQTT 연결 후 다음과 같은 JSON 데이터를 주기적으로 전송하였다.
<img width="287" height="403" alt="image" src="https://github.com/user-attachments/assets/faadfb7f-bdca-447a-b773-a0b927ad7292" />


이를 통해 **센서 데이터의 실시간 수집 및 저장**이 성공적으로 이루어졌음을 확인하였다.

---

## 4. TASK 2 – 단일 장치 데이터 평균 계산

TASK 2에서는 Arduino(M5Core2) 코드는 변경하지 않고, Raspberry Pi 측 Python 프로그램을 수정하여 **누적 평균값 계산 기능**을 추가하였다.  
Subscriber는 위치(Location)별로 온도와 습도의 누적 합과 개수를 관리하며, 새로운 데이터가 수신될 때마다 평균을 갱신하였다.

CSV 파일에는 실측값과 함께 평균값이 함께 저장되었으며, 이는 시간에 따른 데이터 안정화 경향을 확인하는 데 활용되었다.

<img width="397" height="477" alt="image" src="https://github.com/user-attachments/assets/26b3e068-6b9e-4f2a-9a08-6b9eb9725648" />


---

## 5. TASK 3 – 다중 장치 및 PCT2075 센서 연동

TASK 3에서는 **PCT2075 온도 센서**를 Raspberry Pi에 직접 연결하여 또 하나의 MQTT Publisher 노드를 구성하였다.  
PCT2075는 온도만 측정 가능한 센서이므로, JSON 데이터 구조의 호환성을 유지하기 위해 습도 값은 `None(null)`로 전송하였다.

<img width="254" height="242" alt="image" src="https://github.com/user-attachments/assets/266947c7-2160-4c8d-9700-d1ad8c88c769" />

또한 수업 시간에는 **모든 팀이 교수님의 MQTT Broker에 동시에 접속**하여 각기 다른 Location 이름으로 데이터를 전송하였고, 교수님 측 컴퓨터에서 여러 장치의 데이터가 동시에 수신되는 것을 확인하였다. 이를 통해 MQTT의 **다중 Publisher 환경에서의 확장성**을 직접 검증할 수 있었다.
<img width="625" height="834" alt="image" src="https://github.com/user-attachments/assets/5589a37d-6b65-40b7-819e-e37ca6a1e9a0" />


---

## 6. 결론

본 실습을 통해 MQTT 기반 IoT 시스템의 전체 흐름을 실제로 구현하고 검증하였다.  
센서 데이터의 실시간 전송, 중앙 서버에서의 수집 및 저장, 평균값 계산과 같은 기본적인 데이터 처리 과정을 경험함으로써, MQTT가 **경량·확장형 IoT 환경에 적합한 통신 방식**임을 확인하였다. 이번 실습은 향후 다수의 센서를 활용하는 스마트 환경 모니터링 시스템으로 확장할 수 있는 기초 실습이라고 판단된다.



