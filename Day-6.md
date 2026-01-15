# DAY5 – IMU 동작 인식 알고리즘 성능 비교 실험
## In today class
오늘 실습은 IMU 센서로부터 수집한 **저속 동작 데이터**를 기반으로  
서로 다른 **5가지 분류 알고리즘**을 적용하고,  
각 모델의 **분류 성능과 특성 차이**를 비교·분석했다. 
<img width="622" height="587" alt="image" src="https://github.com/user-attachments/assets/02336bd6-d06e-4bba-ba61-d98b2bb252d8" />

## 1. 평가 대상 알고리즘 
- Decision Tree (DT)
- MLP
- MLP-BP
- Random Forest (RF)
- SVM (RBF Kernel)

---

## 2. 데이터 및 평가 기준 요약
- **동작 클래스**: circle / handShaking / turnover / updown / walking (5종)
- **IMU 샘플링 주파수**: 100 Hz
- **특징 구성**:  
  1초 윈도우 기반 통계 특징 (mean, std, min, max, msq)  
  → 총 45차원 feature
- **데이터 분할**: Train / Validation / Test = 60 / 20 / 20 (stratified)
- **평가 지표**:
  - Accuracy
  - Precision / Recall / F1-score (macro)
  - Log Loss
  - Confusion Matrix
  - ROC-AUC (One-vs-Rest)

---

## 3. 모델별 결과 분석

### 3.1 Decision Tree (DT)
Decision Tree는 가장 단순한 구조의 모델로,  
Validation 기준 최적 깊이는 **max_depth = 1**로 선택되었다.

<img width="423" height="313" alt="image" src="https://github.com/user-attachments/assets/7c242232-bc04-4048-8028-bbd62219f1b9" />
<img width="417" height="312" alt="image" src="https://github.com/user-attachments/assets/956f138d-abab-401f-9427-83b0cdf1a116" />
<img width="305" height="185" alt="image" src="https://github.com/user-attachments/assets/fd998121-cea2-4fb5-bd5c-28b237dc5a30" />


**관찰 결과**
- walking 동작은 매우 명확히 구분됨
- 나머지 4개 동작(circle, handShaking, turnover, updown)은 대부분 circle로 오분류
- 결과적으로 **walking vs non-walking** 수준의 이진 분리에 가까운 동작

**정량 성능**
- Accuracy ≈ 0.41
- ROC-AUC:
  - walking: 1.00
  - 나머지 클래스: 약 0.63

**해석**
- 단일 feature 기반의 단순 규칙에 의존
- 해석 가능성은 높지만,  
  **유사한 저속 동작 간 세밀한 구분에는 한계**가 명확히 드러남
- 본 실험에서는 **baseline 모델** 역할에 적합

---

### 3.2 MLP
MLP는 다층 비선형 구조를 통해 feature 간 복잡한 관계를 학습한다.
<img width="471" height="306" alt="image" src="https://github.com/user-attachments/assets/636a20d1-3248-44b6-b752-c83aed1fbab5" />
<img width="475" height="383" alt="image" src="https://github.com/user-attachments/assets/0c73d828-244d-4298-a57a-606bdb9f237a" />
<img width="443" height="373" alt="image" src="https://github.com/user-attachments/assets/71e78b1b-e6e4-4780-8ba5-e40ba5225ee7" />


**관찰 결과**
- Training / Validation log loss가 거의 겹치며 안정적으로 감소
- 과적합 징후 없이 빠르게 수렴
- 모든 동작 클래스에서 거의 완벽한 분류 성능

**정량 성능**
- Accuracy ≈ 0.996
- 모든 클래스 ROC-AUC = 1.00

**해석**
- IMU 기반 통계 특징이 MLP의 비선형 표현력과 매우 잘 맞음
- 저속 동작 간 미세한 차이까지 효과적으로 학습
- 단, 연산량과 모델 크기가 증가하므로  
  **임베디드 적용 시 경량화 필요**

---

### 3.3 MLP-BP
MLP-BP는 Backpropagation과 Early Stopping을 적용하여  
일반화 성능을 강화한 모델이다.

<img width="421" height="311" alt="image" src="https://github.com/user-attachments/assets/30072688-ab21-4630-8bf6-5600c522547a" />
<img width="423" height="313" alt="image" src="https://github.com/user-attachments/assets/2929f194-ec76-4ec6-a21a-085e79621561" />
<img width="474" height="216" alt="image" src="https://github.com/user-attachments/assets/e887f74f-49b3-4282-8fa0-5107543e7f95" />
<img width="473" height="200" alt="image" src="https://github.com/user-attachments/assets/a55f2871-9e35-4758-872b-97407183e846" />

**관찰 결과**
- Validation log loss 기준 Early Stopping으로 최적 시점에서 학습 종료
- Train–Validation 간 손실 차이가 작아 안정적인 학습 유지
- walking 동작은 거의 완벽하게 분류됨

**정량 성능**
- Accuracy / Precision / Recall / F1-score 모두 매우 높음
- ROC-AUC:
  - 대부분 1.00
  - 일부 클래스에서만 소폭 감소 (≈ 0.94~0.98)

**해석**
- 단일 feature에 의존하지 않고  
  **분산된 특징 표현(distributed representation)**을 학습
- Decision Tree 대비 훨씬 높은 일반화 성능
- MLP와 유사한 성능을 보이며,  
  **학습 안정성과 재현성 측면에서 강점**

---

### 3.4 Random Forest (RF)
Random Forest는 여러 Decision Tree를 앙상블하여  
개별 트리의 한계를 보완하는 모델이다.
<img width="423" height="313" alt="image" src="https://github.com/user-attachments/assets/81861449-965b-4d6d-9b79-7b63740fc7d7" />
<img width="422" height="317" alt="image" src="https://github.com/user-attachments/assets/f87a7871-5059-419b-8b17-bec5b6d8693b" />
<img width="475" height="226" alt="image" src="https://github.com/user-attachments/assets/5f937842-7e41-4a39-ac07-617163947b49" />
<img width="467" height="209" alt="image" src="https://github.com/user-attachments/assets/8e138b62-36f0-49f2-af2c-0c1d66aabded" />


**관찰 결과**
- max_depth = 8, n_estimators = 200에서 최적 성능
- 전반적으로 매우 높은 분류 정확도
- 일부 유사 동작 쌍에서만 소량의 오분류 발생

**정량 성능**
- Accuracy ≈ 0.95
- 대부분 클래스 ROC-AUC ≈ 0.99 ~ 1.00

**Confusion Matrix 특징**
- circle ↔ handShaking
- turnover ↔ updown  
에서만 약간의 혼동 발생

**해석**
- 단일 DT 대비 성능이 크게 향상됨
- Feature importance를 통해 **어떤 IMU 특징이 중요한지 해석 가능**
- 정확도와 해석 가능성의 균형이 좋은 모델

---

### 3.5 SVM (RBF Kernel)
SVM은 고차원 feature space에서 최대 마진 기반 분리를 수행한다.
<img width="418" height="312" alt="image" src="https://github.com/user-attachments/assets/3bed97f8-f0eb-4c72-ad91-03ea5ee5b577" />
<img width="325" height="270" alt="image" src="https://github.com/user-attachments/assets/f276c676-66fd-4189-b5fe-791e03bd20d1" />
<img width="478" height="361" alt="image" src="https://github.com/user-attachments/assets/e2217e14-11b4-4e03-a4ff-dd878779756f" />


**관찰 결과**
- C=10, gamma=scale에서 Validation log loss 최소
- 대부분 클래스에서 매우 깔끔한 분리 성능
- 확률 기반 평가(Log Loss, ROC-AUC)에서도 안정적

**정량 성능**
- Accuracy ≈ 0.95
- F1-score ≈ 0.95
- ROC-AUC ≈ 1.00 (대부분 클래스)

**해석**
- MLP와 유사한 수준의 분류 성능
- 결정 경계가 명확하여 저속 동작 분리에 효과적
- 다만 모델 내부 해석은 상대적으로 어려움

---

## 4. 전체 모델 비교 요약

| 모델 | 성능 | 해석 가능성 | 임베디드 적합성 |
|----|----|----|----|
| Decision Tree | 낮음 | 매우 높음 | 매우 높음 |
| MLP | 매우 높음 | 낮음 | 중간 |
| MLP-BP | 매우 높음 | 중간 | 중간 |
| Random Forest | 높음 | 높음 | 중간 |
| SVM (RBF) | 높음 | 낮음 | 중간 |

---

## 5. 종합 결론
- 본 IMU 저속 동작 데이터셋에서는  
  **비선형 모델(MLP, MLP-BP, RF, SVM)**이 선형·단순 모델 대비 월등한 성능을 보였다.
- Decision Tree는 해석은 쉬우나 표현력이 부족하여  
  실제 동작 인식에는 단독 사용이 어려움
- MLP 계열과 SVM은 최고 수준의 정확도를 달성했으며,  
  Random Forest는 해석 가능성과 성능의 균형이 우수하였다.
- 실제 임베디드 적용 시에는  
  **성능–연산량–해석 가능성 간 trade-off**를 고려한 모델 선택이 필요하다.
