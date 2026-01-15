# Day 7 – IMU & Audio Signal Analysis

## 1. In Today’s Class

오늘 수업에서는 **Embedded ML에서 센서 데이터를 어떻게 수집하고 분석하는지**를 실습 중심으로 다루었다.  
IMU 센서와 마이크를 사용하여 데이터를 직접 수집하고,  
**전처리 → 특징 추출 → ML 활용**으로 이어지는 전체 흐름을 경험했다.
<img width="624" height="445" alt="image" src="https://github.com/user-attachments/assets/2d8be345-f38d-4579-99ba-05440898ef3c" />


---

## 2. IMU (Inertial Measurement Unit)

- RPI ZW2 환경에서 IMU 센서 데이터 분석
- 가속도계와 자이로스코프 데이터의 의미와 활용 방식 이해
- IMU 데이터가 시간에 따라 변화하는 **시계열 데이터**임을 확인
- 향후 동작 인식 및 패턴 분류용 ML 입력 데이터로 활용 가능함을 학습

---

## 3. Microphone & Audio Signal Analysis

### Audio Signal Overview

- 마이크로 수집되는 소리는 연속적인 아날로그 신호
- 디지털 처리 시 다음 요소가 중요함
  - 샘플링 레이트 (Sample Rate)
  - 비트 깊이 (16-bit PCM)
  - 모노 채널 (Mono)

---

## 4. Practice 1 – Audio Recording with M5Core2 (Arduino)

### Goal
- M5Core2 내장 마이크를 사용해 소리를 녹음
- WAV 파일 형태로 SD 카드에 저장
- 이후 Python에서 바로 분석 가능한 데이터 생성

### Implementation Summary

- `M5Unified` 라이브러리 사용
- Sample Rate: **16,000 Hz**
- Format: **16-bit PCM, Mono**
- WAV Header를 직접 작성하여 표준 WAV 파일 생성

### Recording Flow

1. 시리얼에서 `'s'` 입력 시 녹음 시작
2. 마이크 데이터 실시간 수집
3. SD 카드에 WAV 파일로 저장
4. 녹음 종료 시 헤더 정보 업데이트

➡️ 녹음된 파일을 그대로 PC에서 분석 가능

---

## 5. Practice 2 – Python Audio Analysis

녹음된 `rec_4648.wav` 파일을 사용하여  
다음 분석을 수행했다.

- Filtering (Low / High / Band-pass)
- FFT
- Spectrogram
- MFCC Feature Extraction

---

## 6. Filtering Results

### Low-pass Filter

- 저주파 성분만 유지
- 고주파 노이즈 제거
- 전체적인 음성 흐름은 남지만 세부 정보는 감소

<img width="428" height="274" alt="image" src="https://github.com/user-attachments/assets/7679217d-27b8-4a33-86c7-fc2e94819caa" />
<img width="428" height="274" alt="image" src="https://github.com/user-attachments/assets/c5034332-502e-456b-8f13-11ff8ae52937" />

---

### High-pass Filter

- 고주파 성분만 강조
- 배경 소음 및 저주파 제거
- 박수, 스냅 같은 순간적인 이벤트가 두드러짐

<img width="426" height="273" alt="image" src="https://github.com/user-attachments/assets/0388f1ef-0fd7-4d6b-b2d2-02d7781071e5" />
<img width="412" height="272" alt="image" src="https://github.com/user-attachments/assets/b01310bd-5b33-4622-addd-2ea3c4c3992f" />

---

### Band-pass Filter (800–3000 Hz)

- 사람 음성과 박수에 해당하는 주파수 대역만 통과
- 불필요한 저·고주파 제거

➡️ 음성 인식 및 이벤트 감지에 가장 적합한 결과 확인

<img width="424" height="275" alt="image" src="https://github.com/user-attachments/assets/902c98b9-63d8-4df3-bc5c-36f182fd1d1a" />
<img width="411" height="271" alt="image" src="https://github.com/user-attachments/assets/1eab6d7d-c2be-41db-bdc4-e5a228b370c0" />

---

## 7. FFT Analysis

- 시간 영역 신호를 주파수 영역으로 변환
- 필터 종류에 따라 에너지 분포가 어떻게 달라지는지 확인
- Band-pass 필터 적용 시 의미 있는 주파수 성분만 남음

---

## 8. Spectrogram Analysis

- 시간과 주파수를 동시에 확인 가능한 STFT 기반 시각화
- 소리가 발생한 구간과 주파수 대역을 직관적으로 파악 가능

<img width="206" height="58" alt="image" src="https://github.com/user-attachments/assets/a4f39b87-0cd2-4fb5-843c-352b3aa0d5d0" />
<img width="497" height="284" alt="image" src="https://github.com/user-attachments/assets/67be1403-f4ae-424a-8070-22fd073251d8" />

---

## 9. MFCC Analysis

### MFCC Overview

- 인간의 청각 특성을 반영한 음성 특징 벡터
- 음성 인식 및 키워드 스팟팅에서 널리 사용됨

### Result

- 13개의 MFCC 계수 추출
- 시간에 따라 패턴이 변화하는 모습 확인
- 파형이나 스펙트로그램보다 **ML 입력 특징으로 더 적합**함을 체감

<img width="206" height="56" alt="image" src="https://github.com/user-attachments/assets/c790a436-d924-476e-bc22-ce957dee432f" />
<img width="496" height="334" alt="image" src="https://github.com/user-attachments/assets/3caaa893-0b2b-476d-af8d-52908207761c" />

---

## 10. Summary

이번 실습을 통해  
센서 데이터를 직접 수집하고, 전처리 및 특징 추출을 거쳐  
**Embedded ML에 활용 가능한 형태로 만드는 전체 과정을 이해했다.**

특히 Band-pass Filtering과 MFCC 분석이  
소리 기반 ML 시스템에서 핵심적인 역할을 한다는 점을 명확히 확인할 수 있었다.
