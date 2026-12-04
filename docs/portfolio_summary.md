# [포트폴리오 요약] Kikagaku × Doda Campus 데이터 사이언스 워크샵 분석 리포트

- **프로그램**: Kikagaku × Doda Campus 생성AI·데이터분석 실천 프로그램 (2026.03 ~ 2026.05)
- **주요 분석 케이스**:
  - **Case Study 1 (장말 테스트)**: 호텔 Web 리뷰 10,000건 기반 고객 만족도 개선 시책 제안 — [ds_section_test_hotel_reviews.ipynb](../notebooks/04_final_assignment/ds_section_test_hotel_reviews.ipynb)
  - **Case Study 2 (최종 과제)**: 고객 64,000명 마케팅 캠페인 전환율(Conversion) 요인 분석 — [dx_final_assign.ipynb](../notebooks/04_final_assignment/dx_final_assign.ipynb), [dx_final_assign_cramers_v.ipynb](../notebooks/04_final_assignment/dx_final_assign_cramers_v.ipynb)
- **사용 기술**: Python, `pandas`, `numpy`, `scipy`, `statsmodels`, `scikit-learn` (StandardScaler, KMeans, PCA), `matplotlib`, `seaborn`

---

## 1. [Case Study 1] 호텔 Web 리뷰 10,000건 기반 고객 만족도 개선 시책 제안

- **관련 노트북**: [ds_section_test_hotel_reviews.ipynb](../notebooks/04_final_assignment/ds_section_test_hotel_reviews.ipynb) (DS 섹션 장말 테스트 리포트)
- **분석 대상**: 호텔 Web 리뷰 데이터 (`data/hotel_reviews.csv`, 10,000건 · 14개 변수)
- **목적**: 고객 만족도에 기여하는 핵심 요인을 특정하고, 리피트 고객 증대를 위한 구체적 개선 우선순위를 매니저에게 제안

### 분석 흐름 및 주요 결과
1. **대표값(중앙값) 비교 · 상관분석 · 중회귀 분석(OLS)**: 전체 만족도와의 관계 및 항목별 영향력 파악
2. **K-Means 클러스터링 (3개 군집) + PCA 3축 시각화**:
   - **PCA 축 해석**: `PC1` 종합 평가 / `PC2` 호텔 환경 평가 / `PC3` 접객 평가 → `PC2`를 기준으로 고평가군과 편향 평가군이 뚜렷이 분리됨
   - **Cluster 0 (고평가군)**: 전 항목 4.0점 수준의 높은 만족도
   - **Cluster 1 (내부 서비스 만족·환경 불만군)**: 식사·쾌적성·청결도는 높으나 Wi-Fi·입지 평가가 낮음
   - **Cluster 2 (저평가군)**: 전반적 저득점이나 체크인·아웃 접객만 고득점
3. **4단계 개선 우선순위 로드맵 도출**:
   - **1순위 (최우선 개선)**: `Wifi 설비`, `체류 시 쾌적성` — 전 클러스터 공통으로 만족도 향상 효과가 가장 큼
   - **2순위 (차순위 개선)**: `청결도`, `식사 만족도` — 추가 세부 분석 및 개선 검토
   - **3순위 (현 수준 유지)**: `기타 서비스`, `송영 편의성`, `체크인·아웃 접객`
   - **4순위 (후순위/고려 제외)**: `호텔 입지`, `온라인 예약 편의성`

---

## 2. [Case Study 2] 고객 마케팅 캠페인 전환율(Conversion) 요인 분석

- **관련 노트북**: [dx_final_assign.ipynb](../notebooks/04_final_assignment/dx_final_assign.ipynb), [dx_final_assign_cramers_v.ipynb](../notebooks/04_final_assignment/dx_final_assign_cramers_v.ipynb) (DX 최종 과제)
- **분석 대상**: 마케팅 오퍼 및 고객 행동 데이터 (`data/exercise.csv`, 총 64,000명)

### 2-1. 프로젝트 배경 및 목적

64,000명의 고객 데이터를 기반으로 **어떤 고객 특성·유입 채널·마케팅 오퍼가 실제 구매 전환(`conversion`)에 영향을 미치는지**를 통계적 검정과 다변량 분석 기법으로 규명하고, 실행 가능한 마케팅 시사점을 도출하는 것을 목표로 했습니다.

#### 주요 변수 (9개)
| 변수명 | 설명 | 유형 |
| --- | --- | --- |
| `recency` | 직전 구매 이후 경과 개월 수 | 수치형 |
| `history` | 과거 누적 구매 금액 | 수치형 |
| `used_discount` | 과거 할인 이용 여부 (0/1) | 이진형 |
| `used_bogo` | 과거 Buy One Get One(1+1) 이용 여부 (0/1) | 이진형 |
| `is_referral` | 추천(리퍼럴) 유입 여부 (0/1) | 이진형 |
| `zip_code` | 거주 지역 (`Rural` / `Surburban` / `Urban`) | 범주형 |
| `channel` | 이용 채널 (`Multichannel` / `Web` / `Phone`) | 범주형 |
| `offer` | 제공 오퍼 (`Discount` / `Buy One Get One` / `No Offer`) | 범주형 |
| `conversion` | **목적 변수** — 구매 전환 여부 (0/1) | 이진형 |

---

### 2-2. 분석 프로세스 및 핵심 결과

#### ① 분할표 분석 및 통계적 유의성 검정 (카이제곱 · Cramér's V)
범주형 변수별 구매 전환율을 비교한 결과, 다음과 같은 뚜렷한 순서가 확인되었습니다.

| 구분 | 전환율 비교 결과 |
| --- | --- |
| **오퍼(`offer`)** | **Discount (18.3%)** > Buy One Get One (15.1%) > No Offer (10.6%) |
| **채널(`channel`)** | **Multichannel (17.2%)** > Web (15.9%) > Phone (12.7%) |
| **지역(`zip_code`)** | **Rural (18.8%)** > Surburban (14.0%) ≈ Urban (13.9%) |
| **추천 유입(`is_referral`)** | **비추천 유입 (17.3%)** > 추천 유입 (12.1%) |

- **통계적 해석 포인트**: 추천 유입(`is_referral`)과 전환율의 카이제곱 검정에서는 `χ² = 349.33 (p < 0.0001)`로 강한 통계적 유의성이 나타났으나, 효과 크기인 **Cramér's V = 0.074**로 매우 낮았습니다. 즉, 표본 크기(`N = 64,000`)가 커서 p-value가 작게 나온 것이며, 단일 변수의 직접적 설명력은 제한적임을 확인했습니다.

#### ② 상관분석 (Spearman & One-Hot Encoding 후 Pearson)
- `used_discount`와 `used_bogo` 사이에 강한 음의 상관관계(`r = -0.82`) → 고객 대부분이 할인 또는 1+1 중 한 가지 혜택만 선호하는 경향이 뚜렷함.
- `history`와 `recency` 사이에 음의 상관관계(`r = -0.23 ~ -0.25`) → 과거 구매액이 큰 고객일수록 최근 방문 주기가 짧음.
- `conversion`과 개별 변수 간 상관계수는 대부분 `|r| < 0.10` 수준으로, 단일 선형 관계만으로는 구매 결정을 충분히 설명하기 어려움.

#### ③ 중회귀 분석 (OLS) — 수치형 모델 vs 범주형 인코딩 모델
- **1차 모델 (수치형 변수 5개, 표준화 적용)**: `R² = 0.023` (F-test `p = 9.94e-314`)
  - 기본 전환율(절편) 약 `14.7%`
  - `recency` 계수 `-0.0219` (최근 방문일수록 전환율 상승), `history` 계수 `+0.0139`
- **2차 모델 (One-Hot Encoding으로 `zip_code`, `channel`, `offer` 추가)**: `R² = 0.034` (**+0.011 개선**)
  - `Urban` / `Surburban` 지역은 기준 집단(`Rural`) 대비 전환율이 약 `2.3%p` 낮음.
  - `Web` 채널은 통계적으로 유의한 양(+)의 영향을 보인 반면, `Phone` 채널은 `p = 0.064`로 유의수준 5%에서 뚜렷한 효과를 단정하기 어려움.
  - 오퍼 중에서는 `Discount`의 전환 효과가 가장 크게 나타남.

#### ④ K-Means 클러스터링 (`k = 3`)
표준화된 수치형 변수를 기반으로 고객을 3개 세그먼트로 분류했습니다.
- **Cluster 0 (26,401명)**: `used_discount ≈ 1.0`, `used_bogo ≈ 0` — **할인 선호형 일반 고객군** (평균 구매액 약 158)
- **Cluster 1 (28,984명)**: `used_bogo` 높음, `used_discount ≈ 0.09` — **1+1(BOGO) 선호형 일반 고객군** (평균 구매액 약 172)
- **Cluster 2 (8,615명)**: 과거 구매액·추천 유입(`is_referral`) 등 전반적 지표가 가장 높고 **전환율(`conversion`)도 가장 높은 핵심 우수 고객군**

#### ⑤ 주성분 분석 (PCA)
누적 기여율 기준으로 상위 4개 주성분(**누적 약 97.0%**: PC1 36.3%, PC2 27.6%, PC3 19.0%, PC4 14.1%)을 해석했습니다.
- **PC1 (할인 vs 1+1 선호 지수)**: 양(+)일수록 할인 선호, 음(-)일수록 BOGO 선호 → 전환율 차이는 미미함.
- **PC2 (고객 로열티 및 활성도)**: 누적 구매액(`history`)이 크고 최근 방문(`recency` 낮음)한 활발한 우량 고객.
- **PC3 (추천 유입 고객의 휴면도)**: 추천으로 유입되었으나 최근 방문이 뜸한 상태 → **PC3가 낮을수록(비휴면·비추천 고객) 전환율이 높은 경향** 확인.
- **PC4 (이탈 위험 우량 고객)**: 누적 구매액은 크지만 최근 방문 경과 기간이 길어져 이탈 가능성이 있는 고객군.

---

### 2-3. 비즈니스 시사점 및 향후 개선 방향

#### 비즈니스 제안
1. **프로모션 우선순위**: 무오퍼(`10.6%`) 대비 전환율이 가장 높은 **할인 오퍼(`18.3%`)**를 우선 집행하고, 기존 이용 이력(`Cluster 0` 할인형 / `Cluster 1` BOGO형)에 맞춘 개인화 오퍼 발송.
2. **채널 전략**: 전화 단일 채널(`12.7%`)보다 **웹(`15.9%`) 및 멀티채널(`17.2%`)** 중심으로 캠페인 예산 재배분.
3. **세그먼트별 리텐션**: PC4(이탈 위험 우량 고객) 및 최근 방문 경과가 긴 고객을 대상으로 선제적 리타겟팅 캠페인 실시.

#### 분석의 한계 및 향후 발전 방향
- 목적 변수(`conversion`)가 이진(0/1) 변수이므로, 선형회귀(OLS, `R² = 0.034`)의 한계를 보완하기 위해 **로지스틱 회귀(Logistic Regression)**, **LightGBM / Random Forest** 등 비선형 분류 모델로 확장하고 **ROC-AUC / Precision-Recall** 기준으로 평가할 수 있습니다.
- 또한 단순 전환율 예측을 넘어, 오퍼 유형별 증분 효과(Incremental Lift)를 측정하는 **Uplift Modeling(인과추론)**으로 발전시키면 실제 마케팅 ROI를 더욱 정교하게 최적화할 수 있습니다.

---

## 3. 워크샵 전체 습득·실습 기술 스택 (`01`~`04`)

| 영역 | 직접 구현·실습한 기법 | 대표 노트북 |
| --- | --- | --- |
| **수리·알고리즘 기초** | 데이터 중심화, 단순선형회귀 기울기 수식 직접 구현 및 시각화 | `Pythonの基礎２(単回帰分析).ipynb` |
| **탐색적·확증적 통계 검정** | 교차표(`crosstab`), 대응·독립표본 t-검정(`ttest_rel`, `ttest_ind`), 비모수 Mann-Whitney U 검정(`mannwhitneyu`), 카이제곱 독립성 검정(`chi2_contingency`), Cramér's V | `確証的データ分析.ipynb`, `データ分析の実践.ipynb` |
| **전처리·회귀 분석** | 표준화(`StandardScaler`), One-Hot Encoding(`get_dummies`), 상관 히트맵·페어플롯, 다중선형회귀(`statsmodels.OLS`) | `多変量解析基礎1.ipynb`, `多変量解析　実践1.ipynb` |
| **차원축소·군집화** | 주성분 분석(`PCA`, 주성분 부하량 해석, `Axes3D` 3D 시각화), 비지도 군집화(`KMeans`, 엘보우/클러스터 프로파일링) | `多変量解析の実践 Ⅱ~Ⅳ`, `dx_final_assign.ipynb` |
