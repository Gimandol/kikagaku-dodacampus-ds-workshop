# Kikagaku × Doda Campus 데이터 사이언스 워크샵 정리 (2026.04 ~ 2026.05)

2026년 4월~5월 진행된 **Kikagaku × Doda Campus 공동 주최 워크샵**의 Google Colab / Kaggle 실습 노트북, 데이터셋, 최종 발표 자료를 정리한 저장소입니다.

---

## 폴더 구조

```text
kikagaku x dodacampus workshop/
├── README.md
├── notebooks/
│   ├── 01_python_basics/          # Python 기초 및 단회귀 분석
│   ├── 02_data_analysis/          # 탐색적·확증적 데이터 분석 및 실전
│   ├── 03_multivariate_analysis/  # 다변량 분석 (중회귀, PCA, 클러스터링)
│   └── 04_final_assignment/       # DS 섹션 종합 테스트 및 DX 최종 과제
├── data/                          # 실습 및 과제용 CSV 데이터셋 (9개)
└── docs/                          # 최종 발표 진행표 등 문서
```

---

## 커리큘럼별 노트북 목록

### 1. Python 기초 (`notebooks/01_python_basics/`)
| 파일명 | 주요 내용 | 사용 데이터 |
| --- | --- | --- |
| `Pythonの基礎２(単回帰分析).ipynb` | 데이터 중심화, 단순선형회귀 기울기 수식 구현 및 시각화 | `sample.csv` |

### 2. 데이터 분석 (`notebooks/02_data_analysis/`)
| 파일명 | 주요 내용 | 사용 데이터 |
| --- | --- | --- |
| `探索的データ分析.ipynb` | 탐색적 데이터 분석(EDA): 변수별 집계·시각화, 변수 간 관련성 분석 | `hotel_reviews.csv` |
| `確証的データ分析.ipynb` | 확증적 데이터 분석(가설검정): 평균값 검정(t-test 등), 독립성 검정(카이제곱) | `sample_01~04.csv` |
| `データ分析の実践.ipynb` | 호텔 리뷰 데이터 실전 분석 (성별·Wifi 설비와 만족도 관계 검증) | `hotel_reviews.csv` |

### 3. 다변량 분석 (`notebooks/03_multivariate_analysis/`)
| 파일명 | 주요 내용 | 사용 데이터 |
| --- | --- | --- |
| `多変量解析基礎1.ipynb` | 다변량 분석 기초 Ⅰ: 단회귀 분석 및 중회귀 분석 (`statsmodels`, `StandardScaler`) | `auto-mpg.csv` |
| `多変量解析　実践1.ipynb` | 다변량 분석 실전 Ⅰ: LabelEncoding, 상관분석, 중회귀 분석 | `hotel_reviews.csv` |
| `多変量解析の基礎 Ⅱ.ipynb` | 다변량 분석 기초 Ⅱ: 주성분 분석(PCA) | `academic_ability.csv` |
| `多変量解析の実践 Ⅱ - 主成分分析.ipynb` | 다변량 분석 실전 Ⅱ: 주성분 분석(PCA) 및 3D 시각화 | `hotel_reviews.csv` |
| `多変量解析の基礎 Ⅲ - クラスタリング.ipynb` | 다변량 분석 기초 Ⅲ: K-Means 클러스터링 + PCA 시각화 | `academic_ability.csv` |
| `多変量解析の実践 Ⅲ - クラスタリング.ipynb` | 다변량 분석 실전 Ⅲ: 호텔 리뷰 고객군 클러스터링 | `hotel_reviews.csv` |
| `多変量解析の実践 Ⅳ - PCA・クラスタリング総合.ipynb` | 데이터 전처리, PCA + K-Means 클러스터링 3D 종합 실습 | `hotel_reviews.csv` |

### 4. 종합 테스트 및 최종 과제 (`notebooks/04_final_assignment/`)
| 파일명 | 주요 내용 | 사용 데이터 |
| --- | --- | --- |
| `ds_section_test_hotel_reviews.ipynb` | DS 섹션 장말 테스트: 호텔 Web 리뷰 종합 분석 리포트 (EDA, 회귀, PCA, 클러스터링) | `hotel_reviews.csv` |
| `dx_final_assign.ipynb` | DX 최종 과제: 분할표 분석, 상관분석, 중회귀 분석, K-Means 클러스터링, 주성분 분석 | `exercise.csv` |
| `dx_final_assign_cramers_v.ipynb` | Kaggle 보조 분석 노트북: Cramér's V 및 분할표(교차표) 분석 | `exercise.csv` |

---

## 데이터셋 목록 (`data/`)

| 파일명 | 행 수 | 주요 컬럼 |
| --- | ---: | --- |
| `sample.csv` | 100 | `x`, `y` |
| `sample_01.csv` | 10 | `No`, `販促前`, `販促後` |
| `sample_02.csv` | 10 | `No`, `新宿エリア`, `渋谷エリア` |
| `sample_03.csv` | 10 | `クラスA`, `クラスB` |
| `sample_04.csv` | 50 | `性別`, `サンドイッチ` |
| `academic_ability.csv` | 40 | `現代文`, `古文`, `数学`, `化学`, `生物`, `物理`, `歴史`, `世界史`, `政治経済`, `英語` |
| `auto-mpg.csv` | 392 | `MPG`, `Cylinders`, `Displacement`, `Horsepower`, `Weight`, `Acceleration`, `Year`, `Origin` |
| `hotel_reviews.csv` | 10,000 | `性別`, `年齢`, `個人/グループ`, `旅行の目的`, `Wifi設備`, `送迎の便利さ`, `オンライン予約のしやすさ`, `ホテルの立地`, `食事の満足度`, `滞在時の快適さ` |
| `exercise.csv` | 64,000 | `recency`, `history`, `used_discount`, `used_bogo`, `zip_code`, `is_referral`, `channel`, `offer`, `conversion` |

---

## 문서 (`docs/`)

- [`portfolio_summary.md`](docs/portfolio_summary.md): 포트폴리오용 분석 요약 리포트 — **Case Study 1**(마케팅 캠페인 전환율 64,000건 요인 분석), **Case Study 2**(호텔 Web 리뷰 10,000건 만족도 개선 우선순위 제안), 워크샵 전체 실습 기술 스택 정리
- `最終発表_ブレイクアウトルーム内進行表.pdf`: 최종 발표 브레이크아웃 룸 진행표

---

## 참고 사항
- 노트북을 로컬 환경에서 다시 실행할 경우, 기존 Google Colab / Kaggle 경로 대신 `../../data/<파일명>.csv` 상대 경로로 수정하여 불러오면 됩니다.
- 주요 사용 라이브러리: `numpy`, `pandas`, `matplotlib`, `seaborn`, `japanize_matplotlib`, `scipy`, `statsmodels`, `scikit-learn`
