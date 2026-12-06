# Kikagaku × Doda Campus Data Science Workshop (2026.04 – 2026.05)

Kikagaku × Doda Campus 共同開催データサイエンスワークショップ（Google Colab / Kaggle 実習）のノートブック・CSV データセット・ポートフォリオ分析レポートをまとめたリポジトリです。
Curated Jupyter notebooks, CSV datasets, and portfolio analysis reports from the Kikagaku × Doda Campus Data Science Workshop (Google Colab / Kaggle).

🛠️ **Tech Stack:**
![Python](https://img.shields.io/badge/Python-3776AB?style=flat&logo=python&logoColor=white)
![Jupyter Notebook](https://img.shields.io/badge/Jupyter_Notebook-F37626?style=flat&logo=jupyter&logoColor=white)
![Google Colab](https://img.shields.io/badge/Google_Colab-F9AB00?style=flat&logo=googlecolab&logoColor=white)
![Kaggle](https://img.shields.io/badge/Kaggle-20BEFF?style=flat&logo=kaggle&logoColor=white)
![NumPy](https://img.shields.io/badge/NumPy-013243?style=flat&logo=numpy&logoColor=white)
![pandas](https://img.shields.io/badge/pandas-150458?style=flat&logo=pandas&logoColor=white)
![Matplotlib](https://img.shields.io/badge/Matplotlib-11557C?style=flat)
![Seaborn](https://img.shields.io/badge/Seaborn-4C72B0?style=flat)
![SciPy](https://img.shields.io/badge/SciPy-8CAAE6?style=flat&logo=scipy&logoColor=white)
![statsmodels](https://img.shields.io/badge/statsmodels-3F51B5?style=flat)
![scikit-learn](https://img.shields.io/badge/scikit--learn-F7931E?style=flat&logo=scikitlearn&logoColor=white)

<details open>
<summary><strong>🇯🇵 日本語 (Default)</strong></summary>

## 概要

2026年4月〜5月に開催された **Kikagaku × Doda Campus 共同データサイエンスワークショップ**（Google Colab / Kaggle 実習）の学習記録と分析成果物をまとめたリポジトリです。
4つのカリキュラム段階に分かれた **14本の Jupyter Notebook**、実習・課題用の **9つの CSV データセット**、ポートフォリオ分析サマリー、および最終発表の進行表を収録しています。

---

## 主な分析ケーススタディ

詳細な分析プロセスやビジネス提言は [`docs/portfolio_summary.md`](docs/portfolio_summary.md)（韓国語）にまとめています。

- **Case Study 1: ホテル Web レビュー 10,000件に基づく顧客満足度改善施策の提案**
  - 対象ノートブック・データ: `notebooks/04_final_assignment/ds_section_test_hotel_reviews.ipynb` / `data/hotel_reviews.csv`（10,000行 × 14列）
  - 手法と結果: EDA、OLS 重回帰分析、K-Means クラスタリング（3クラスタ）、主成分分析（PCA 3軸）を組み合わせ、4段階の改善優先順位ロードマップを提案（最優先改善項目：`Wifi設備`、`滞在時の快適さ`）。
- **Case Study 2: マーケティングキャンペーン転換率（Conversion）要因分析**
  - 対象ノートブック・データ: `notebooks/04_final_assignment/dx_final_assign.ipynb`, `dx_final_assign_cramers_v.ipynb` / `data/exercise.csv`（64,000行 × 9列）
  - 手法と結果: 分割表分析・カイ二乗検定・Cramér's V（`is_referral` で `0.074`）、Spearman/Pearson 相関分析、OLS 重回帰分析（One-Hot Encoding 追加により `R² = 0.023 → 0.034`）、K-Means（`k = 3`）、PCA（上位4主成分で累積寄与率約 `97.0%`）を実施。

---

## ディレクトリ構成

```text
kikagaku-dodacampus-ds-workshop/
├── README.md
├── notebooks/
│   ├── 01_python_basics/          # Python 基礎および単回帰分析（1本）
│   ├── 02_data_analysis/          # 探索的・確証的データ分析および実践（3本）
│   ├── 03_multivariate_analysis/  # 重回帰分析、PCA、クラスタリング（7本）
│   └── 04_final_assignment/       # DS 章末テストおよび DX 最終課題（3本）
├── data/                          # 実習・課題用 CSV データセット（9ファイル）
└── docs/                          # ポートフォリオサマリーおよび最終発表進行表
```

---

## カリキュラム別ノートブック一覧

### 1. Python 基礎（`notebooks/01_python_basics/`）

| ファイル名 | 主な内容 | 使用データ |
| --- | --- | --- |
| `Pythonの基礎２(単回帰分析).ipynb` | データの中心化、単回帰分析の傾き計算式の実装および可視化 | `sample.csv` |

### 2. データ分析（`notebooks/02_data_analysis/`）

| ファイル名 | 主な内容 | 使用データ |
| --- | --- | --- |
| `探索的データ分析.ipynb` | 探索的データ分析（EDA）：要約統計量・可視化・変数間の関連性分析 | `hotel_reviews.csv` |
| `確証的データ分析.ipynb` | 確証的データ分析（仮説検定）：対応あり／なし t 検定（`ttest_rel`, `ttest_ind`）、Mann-Whitney U 検定（`mannwhitneyu`）、カイ二乗独立性検定（`chi2_contingency`） | `sample_01.csv`–`sample_04.csv` |
| `データ分析の実践.ipynb` | ホテルレビューデータの実践分析（性別・Wifi設備と満足度の関係検証） | `hotel_reviews.csv` |

### 3. 多変量解析（`notebooks/03_multivariate_analysis/`）

| ファイル名 | 主な内容 | 使用データ |
| --- | --- | --- |
| `多変量解析基礎1.ipynb` | 多変量解析の基礎 Ⅰ：単回帰分析および重回帰分析（`statsmodels` OLS, `StandardScaler`） | `auto-mpg.csv` |
| `多変量解析　実践1.ipynb` | 多変量解析の実践 Ⅰ：カテゴリ変数エンコーディング（`pd.get_dummies`）、相関分析、重回帰分析（`statsmodels` OLS） | `hotel_reviews.csv` |
| `多変量解析の基礎 Ⅱ.ipynb` | 多変量解析の基礎 Ⅱ：主成分分析（PCA） | `academic_ability.csv` |
| `多変量解析の実践 Ⅱ - 主成分分析.ipynb` | 多変量解析の実践 Ⅱ：PCA および 3D 可視化（`Axes3D`） | `hotel_reviews.csv` |
| `多変量解析の基礎 Ⅲ - クラスタリング.ipynb` | 多変量解析の基礎 Ⅲ：K-Means クラスタリング + PCA 可視化 | `academic_ability.csv` |
| `多変量解析の実践 Ⅲ - クラスタリング.ipynb` | 多変量解析の実践 Ⅲ：ホテルレビュー顧客セグメンテーション（K-Means） | `hotel_reviews.csv` |
| `多変量解析の実践 Ⅳ - PCA・クラスタリング総合.ipynb` | 多変量解析の実践 Ⅳ：前処理、PCA + K-Means 3D 総合演習 | `hotel_reviews.csv` |

### 4. 章末テスト・最終課題（`notebooks/04_final_assignment/`）

| ファイル名 | 主な内容 | 使用データ |
| --- | --- | --- |
| `ds_section_test_hotel_reviews.ipynb` | DS セクション章末テスト：ホテル Web レビュー総合分析レポート（EDA、OLS 重回帰、K-Means、PCA） | `hotel_reviews.csv` |
| `dx_final_assign.ipynb` | DX 最終課題：分割表分析、相関分析、OLS 重回帰分析（One-Hot Encoding 含む）、K-Means クラスタリング、PCA | `exercise.csv` |
| `dx_final_assign_cramers_v.ipynb` | Kaggle 補助分析ノートブック：Cramér's V およびクロス集計（分割表）分析 | `exercise.csv` |

---

## データセット一覧（`data/`）

| ファイル名 | 行数 | カラム一覧 |
| --- | ---: | --- |
| `sample.csv` | 100 | `x`, `y` |
| `sample_01.csv` | 10 | `No`, `販促前`, `販促後` |
| `sample_02.csv` | 10 | `No`, `新宿エリア`, `渋谷エリア` |
| `sample_03.csv` | 10 | `クラスA`, `クラスB` |
| `sample_04.csv` | 50 | `性別`, `サンドイッチ` |
| `academic_ability.csv` | 40 | `現代文`, `古文`, `数学`, `化学`, `生物`, `物理`, `歴史`, `世界史`, `政治経済`, `英語` |
| `auto-mpg.csv` | 392 | `MPG`, `Cylinders`, `Displacement`, `Horsepower`, `Weight`, `Acceleration`, `Year`, `Origin` |
| `hotel_reviews.csv` | 10,000 | `性別`, `年齢`, `個人/グループ`, `旅行の目的`, `Wifi設備`, `送迎の便利さ`, `オンライン予約のしやすさ`, `ホテルの立地`, `食事の満足度`, `滞在時の快適さ`, `チェックイン・アウトの接客`, `その他のサービス`, `清潔さ`, `満足度` |
| `exercise.csv` | 64,000 | `recency`, `history`, `used_discount`, `used_bogo`, `zip_code`, `is_referral`, `channel`, `offer`, `conversion` |

---

## ドキュメント（`docs/`）

- [`portfolio_summary.md`](docs/portfolio_summary.md): ポートフォリオ用分析サマリーレポート（Case Study 1・Case Study 2 の結果およびワークショップ全体の技術スタックをまとめた韓国語ドキュメント）
- `最終発表_ブレイクアウトルーム内進行表.pdf`: 最終発表ブレイクアウトルーム内進行表

---

## ローカル実行時の注意点

- ノートブック内の CSV 読み込みパスは、実行当時の Google Colab（`/content/...` または相対ファイル名）や Kaggle（`/kaggle/input/datasets/gimandol/kikagaku/exercise.csv`）の環境に合わせて記述されています。ローカル環境で再実行する場合は、`pd.read_csv(...)` のパスを `../../data/<ファイル名>.csv` に変更してください。
- ノートブックで使用している主なライブラリ：`numpy`, `pandas`, `matplotlib`, `seaborn`, `japanize_matplotlib`（PyPI パッケージ名：`japanize-matplotlib`）, `scipy`, `statsmodels`, `scikit-learn`

</details>

---

<details>
<summary><strong>🇺🇸 English</strong></summary>

## Overview

This repository organizes the notebooks, datasets, and deliverables from the **Kikagaku × Doda Campus Data Science Workshop** (April–May 2026), originally practiced in Google Colab and Kaggle.
It contains **14 Jupyter notebooks** structured across 4 curriculum stages, **9 CSV datasets**, a portfolio analysis summary report, and the final presentation schedule.

---

## Key Portfolio Case Studies

Detailed analytical findings and business recommendations are documented in [`docs/portfolio_summary.md`](docs/portfolio_summary.md) (written in Korean).

- **Case Study 1: Customer Satisfaction Improvement Roadmap from 10,000 Hotel Web Reviews**
  - Notebook & Dataset: `notebooks/04_final_assignment/ds_section_test_hotel_reviews.ipynb` / `data/hotel_reviews.csv` (10,000 rows × 14 columns)
  - Methods & Outcomes: Combined EDA, OLS multiple regression, K-Means clustering (3 clusters), and PCA (3 components) to propose a 4-tier improvement priority roadmap (top priorities: Wi-Fi facilities and stay comfort).
- **Case Study 2: Marketing Campaign Conversion Driver Analysis**
  - Notebooks & Dataset: `notebooks/04_final_assignment/dx_final_assign.ipynb`, `dx_final_assign_cramers_v.ipynb` / `data/exercise.csv` (64,000 rows × 9 columns)
  - Methods & Outcomes: Conducted contingency table analysis, chi-square tests, Cramér's V (`0.074` for `is_referral`), Spearman/Pearson correlation analysis, OLS multiple regression (`R² = 0.023 → 0.034` after adding One-Hot Encoding), K-Means (`k = 3`), and PCA (top 4 components explaining ~97.0% of variance).

---

## Directory Structure

```text
kikagaku-dodacampus-ds-workshop/
├── README.md
├── notebooks/
│   ├── 01_python_basics/          # Python basics & simple linear regression (1 notebook)
│   ├── 02_data_analysis/          # EDA, confirmatory hypothesis testing & practice (3 notebooks)
│   ├── 03_multivariate_analysis/  # Multiple regression, PCA & clustering (7 notebooks)
│   └── 04_final_assignment/       # DS section test & DX final assignment (3 notebooks)
├── data/                          # Workshop & assignment CSV datasets (9 files)
└── docs/                          # Portfolio summary & final presentation schedule
```

---

## Curriculum Notebook Catalog

### 1. Python Basics (`notebooks/01_python_basics/`)

| Filename | Key Topics | Dataset |
| --- | --- | --- |
| `Pythonの基礎２(単回帰分析).ipynb` | Data centering, manual simple linear regression slope implementation & plotting | `sample.csv` |

### 2. Data Analysis (`notebooks/02_data_analysis/`)

| Filename | Key Topics | Dataset |
| --- | --- | --- |
| `探索的データ分析.ipynb` | Exploratory Data Analysis (EDA): summary statistics, visualizations, inter-variable relationships | `hotel_reviews.csv` |
| `確証的データ分析.ipynb` | Confirmatory Data Analysis (hypothesis testing): paired & independent t-tests (`ttest_rel`, `ttest_ind`), Mann-Whitney U test (`mannwhitneyu`), chi-square test of independence (`chi2_contingency`) | `sample_01.csv`–`sample_04.csv` |
| `データ分析の実践.ipynb` | Applied hotel review analysis (examining relationships between gender, Wi-Fi facilities, and satisfaction) | `hotel_reviews.csv` |

### 3. Multivariate Analysis (`notebooks/03_multivariate_analysis/`)

| Filename | Key Topics | Dataset |
| --- | --- | --- |
| `多変量解析基礎1.ipynb` | Multivariate Analysis Basics I: simple & multiple linear regression (`statsmodels` OLS, `StandardScaler`) | `auto-mpg.csv` |
| `多変量解析　実践1.ipynb` | Multivariate Analysis Practice I: categorical encoding (`pd.get_dummies`), correlation analysis, multiple linear regression (`statsmodels` OLS) | `hotel_reviews.csv` |
| `多変量解析の基礎 Ⅱ.ipynb` | Multivariate Analysis Basics II: Principal Component Analysis (PCA) | `academic_ability.csv` |
| `多変量解析の実践 Ⅱ - 主成分分析.ipynb` | Multivariate Analysis Practice II: PCA & 3D visualization (`Axes3D`) | `hotel_reviews.csv` |
| `多変量解析の基礎 Ⅲ - クラスタリング.ipynb` | Multivariate Analysis Basics III: K-Means clustering + PCA visualization | `academic_ability.csv` |
| `多変量解析の実践 Ⅲ - クラスタリング.ipynb` | Multivariate Analysis Practice III: K-Means customer segmentation on hotel reviews | `hotel_reviews.csv` |
| `多変量解析の実践 Ⅳ - PCA・クラスタリング総合.ipynb` | Multivariate Analysis Practice IV: preprocessing, PCA + K-Means 3D combined exercise | `hotel_reviews.csv` |

### 4. Section Test & Final Assignment (`notebooks/04_final_assignment/`)

| Filename | Key Topics | Dataset |
| --- | --- | --- |
| `ds_section_test_hotel_reviews.ipynb` | DS section end-of-chapter test: comprehensive hotel web review analysis report (EDA, OLS regression, K-Means, PCA) | `hotel_reviews.csv` |
| `dx_final_assign.ipynb` | DX final assignment: contingency tables, correlation analysis, OLS multiple regression (with One-Hot Encoding), K-Means clustering, PCA | `exercise.csv` |
| `dx_final_assign_cramers_v.ipynb` | Kaggle supplementary notebook: Cramér's V & cross-tabulation analysis | `exercise.csv` |

---

## Datasets (`data/`)

| Filename | Rows | Columns |
| --- | ---: | --- |
| `sample.csv` | 100 | `x`, `y` |
| `sample_01.csv` | 10 | `No`, `販促前`, `販促後` |
| `sample_02.csv` | 10 | `No`, `新宿エリア`, `渋谷エリア` |
| `sample_03.csv` | 10 | `クラスA`, `クラスB` |
| `sample_04.csv` | 50 | `性別`, `サンドイッチ` |
| `academic_ability.csv` | 40 | `現代文`, `古文`, `数学`, `化学`, `生物`, `物理`, `歴史`, `世界史`, `政治経済`, `英語` |
| `auto-mpg.csv` | 392 | `MPG`, `Cylinders`, `Displacement`, `Horsepower`, `Weight`, `Acceleration`, `Year`, `Origin` |
| `hotel_reviews.csv` | 10,000 | `性別`, `年齢`, `個人/グループ`, `旅行の目的`, `Wifi設備`, `送迎の便利さ`, `オンライン予約のしやすさ`, `ホテルの立地`, `食事の満足度`, `滞在時の快適さ`, `チェックイン・アウトの接客`, `その他のサービス`, `清潔さ`, `満足度` |
| `exercise.csv` | 64,000 | `recency`, `history`, `used_discount`, `used_bogo`, `zip_code`, `is_referral`, `channel`, `offer`, `conversion` |

---

## Documents (`docs/`)

- [`portfolio_summary.md`](docs/portfolio_summary.md): Portfolio analysis summary report covering Case Study 1, Case Study 2, and the workshop skill stack (written in Korean).
- `最終発表_ブレイクアウトルーム内進行表.pdf`: Final presentation breakout room schedule.

---

## Local Execution & Notes

- CSV paths in the notebooks reflect their original Google Colab (`/content/...` or relative filename) or Kaggle (`/kaggle/input/datasets/gimandol/kikagaku/exercise.csv`) environments. When running locally, update `pd.read_csv(...)` to `../../data/<filename>.csv`.
- Python libraries used across the notebooks: `numpy`, `pandas`, `matplotlib`, `seaborn`, `japanize_matplotlib` (PyPI: `japanize-matplotlib`), `scipy`, `statsmodels`, `scikit-learn`.

</details>

---

<details>
<summary><strong>🇰🇷 한국어</strong></summary>

## 개요

2026년 4월~5월에 진행된 **Kikagaku × Doda Campus 공동 데이터 사이언스 워크샵**(Google Colab / Kaggle 실습)의 학습 노트북과 분석 결과물을 정리한 저장소입니다.
4개 커리큘럼 단계로 구성된 **14개의 Jupyter Notebook**, 실습 및 과제용 **9개의 CSV 데이터셋**, 포트폴리오 요약 리포트, 최종 발표 진행표를 포함하고 있습니다.

---

## 주요 포트폴리오 분석 케이스

상세 분석 과정과 비즈니스 제안은 [`docs/portfolio_summary.md`](docs/portfolio_summary.md)에서 확인할 수 있습니다.

- **Case Study 1: 호텔 Web 리뷰 10,000건 기반 고객 만족도 개선 시책 제안**
  - 관련 노트북 및 데이터: `notebooks/04_final_assignment/ds_section_test_hotel_reviews.ipynb` / `data/hotel_reviews.csv` (10,000행 × 14열)
  - 기법 및 결과: EDA, OLS 중회귀 분석, K-Means 클러스터링(3개 군집), 주성분 분석(PCA 3축)을 수행하여 4단계 개선 우선순위 로드맵을 도출했습니다(최우선 개선 항목: `Wifi設備`, `滞在時の快適さ`).
- **Case Study 2: 마케팅 캠페인 전환율(Conversion) 요인 분석**
  - 관련 노트북 및 데이터: `notebooks/04_final_assignment/dx_final_assign.ipynb`, `dx_final_assign_cramers_v.ipynb` / `data/exercise.csv` (64,000행 × 9열)
  - 기법 및 결과: 분할표 분석·카이제곱 검정·Cramér's V(`is_referral` 기준 `0.074`), Spearman/Pearson 상관분석, OLS 중회귀 분석(One-Hot Encoding 적용 후 `R² = 0.023 → 0.034`), K-Means(`k = 3`), PCA(상위 4개 주성분 누적 기여율 약 `97.0%`)를 수행했습니다.

---

## 폴더 구조

```text
kikagaku-dodacampus-ds-workshop/
├── README.md
├── notebooks/
│   ├── 01_python_basics/          # Python 기초 및 단회귀 분석 (1개)
│   ├── 02_data_analysis/          # 탐색적·확증적 데이터 분석 및 실전 (3개)
│   ├── 03_multivariate_analysis/  # 다변량 분석: 중회귀, PCA, 클러스터링 (7개)
│   └── 04_final_assignment/       # DS 섹션 장말 테스트 및 DX 최종 과제 (3개)
├── data/                          # 실습 및 과제용 CSV 데이터셋 (9개)
└── docs/                          # 포트폴리오 요약 리포트 및 최종 발표 진행표
```

---

## 커리큘럼별 노트북 목록

### 1. Python 기초 (`notebooks/01_python_basics/`)

| 파일명 | 주요 내용 | 사용 데이터 |
| --- | --- | --- |
| `Pythonの基礎２(単回帰分析).ipynb` | 데이터 중심화, 단순선형회귀 기울기 수식 직접 구현 및 시각화 | `sample.csv` |

### 2. 데이터 분석 (`notebooks/02_data_analysis/`)

| 파일명 | 주요 내용 | 사용 데이터 |
| --- | --- | --- |
| `探索的データ分析.ipynb` | 탐색적 데이터 분석(EDA): 변수별 요약 통계·시각화·변수 간 관련성 분석 | `hotel_reviews.csv` |
| `確証的データ分析.ipynb` | 확증적 데이터 분석(가설검정): 대응·독립표본 t-검정(`ttest_rel`, `ttest_ind`), Mann-Whitney U 검정(`mannwhitneyu`), 카이제곱 독립성 검정(`chi2_contingency`) | `sample_01.csv`–`sample_04.csv` |
| `データ分析の実践.ipynb` | 호텔 리뷰 데이터 실전 분석 (성별·Wifi 설비와 만족도 관계 검증) | `hotel_reviews.csv` |

### 3. 다변량 분석 (`notebooks/03_multivariate_analysis/`)

| 파일명 | 주요 내용 | 사용 데이터 |
| --- | --- | --- |
| `多変量解析基礎1.ipynb` | 다변량 분석 기초 Ⅰ: 단회귀 분석 및 중회귀 분석 (`statsmodels` OLS, `StandardScaler`) | `auto-mpg.csv` |
| `多変量解析　実践1.ipynb` | 다변량 분석 실전 Ⅰ: 범주형 인코딩(`pd.get_dummies`), 상관분석, 중회귀 분석 (`statsmodels` OLS) | `hotel_reviews.csv` |
| `多変量解析の基礎 Ⅱ.ipynb` | 다변량 분석 기초 Ⅱ: 주성분 분석(PCA) | `academic_ability.csv` |
| `多変量解析の実践 Ⅱ - 主成分分析.ipynb` | 다변량 분석 실전 Ⅱ: PCA 및 3D 시각화 (`Axes3D`) | `hotel_reviews.csv` |
| `多変量解析の基礎 Ⅲ - クラスタリング.ipynb` | 다변량 분석 기초 Ⅲ: K-Means 클러스터링 + PCA 시각화 | `academic_ability.csv` |
| `多変量解析の実践 Ⅲ - クラスタリング.ipynb` | 다변량 분석 실전 Ⅲ: 호텔 리뷰 고객군 K-Means 클러스터링 | `hotel_reviews.csv` |
| `多変量解析の実践 Ⅳ - PCA・クラスタリング総合.ipynb` | 다변량 분석 실전 Ⅳ: 데이터 전처리, PCA + K-Means 3D 종합 실습 | `hotel_reviews.csv` |

### 4. 종합 테스트 및 최종 과제 (`notebooks/04_final_assignment/`)

| 파일명 | 주요 내용 | 사용 데이터 |
| --- | --- | --- |
| `ds_section_test_hotel_reviews.ipynb` | DS 섹션 장말 테스트: 호텔 Web 리뷰 종합 분석 리포트 (EDA, OLS 회귀, K-Means, PCA) | `hotel_reviews.csv` |
| `dx_final_assign.ipynb` | DX 최종 과제: 분할표 분석, 상관분석, OLS 중회귀 분석(One-Hot Encoding 포함), K-Means 클러스터링, PCA | `exercise.csv` |
| `dx_final_assign_cramers_v.ipynb` | Kaggle 보조 분석 노트북: Cramér's V 및 분할표(교차표) 분석 | `exercise.csv` |

---

## 데이터셋 목록 (`data/`)

| 파일명 | 행 수 | 전체 컬럼 |
| --- | ---: | --- |
| `sample.csv` | 100 | `x`, `y` |
| `sample_01.csv` | 10 | `No`, `販促前`, `販促後` |
| `sample_02.csv` | 10 | `No`, `新宿エリア`, `渋谷エリア` |
| `sample_03.csv` | 10 | `クラスA`, `クラスB` |
| `sample_04.csv` | 50 | `性別`, `サンドイッチ` |
| `academic_ability.csv` | 40 | `現代文`, `古文`, `数学`, `化学`, `生物`, `物理`, `歴史`, `世界史`, `政治経済`, `英語` |
| `auto-mpg.csv` | 392 | `MPG`, `Cylinders`, `Displacement`, `Horsepower`, `Weight`, `Acceleration`, `Year`, `Origin` |
| `hotel_reviews.csv` | 10,000 | `性別`, `年齢`, `個人/グループ`, `旅行の目的`, `Wifi設備`, `送迎の便利さ`, `オンライン予約のしやすさ`, `ホテルの立地`, `食事の満足度`, `滞在時の快適さ`, `チェックイン・アウトの接客`, `その他のサービス`, `清潔さ`, `満足度` |
| `exercise.csv` | 64,000 | `recency`, `history`, `used_discount`, `used_bogo`, `zip_code`, `is_referral`, `channel`, `offer`, `conversion` |

---

## 문서 (`docs/`)

- [`portfolio_summary.md`](docs/portfolio_summary.md): 포트폴리오용 분석 요약 리포트 (Case Study 1·Case Study 2 분석 결과 및 워크샵 전체 기술 스택 정리, 한국어 작성)
- `最終発表_ブレイクアウトルーム内進行表.pdf`: 최종 발표 브레이크아웃 룸 진행표

---

## 로컬 실행 및 참고 사항

- 노트북 내부의 CSV 경로는 작성 당시의 Google Colab(`/content/...` 또는 상대 파일명) 및 Kaggle(`/kaggle/input/datasets/gimandol/kikagaku/exercise.csv`) 환경을 기준으로 되어 있습니다. 로컬 환경에서 다시 실행할 때는 `pd.read_csv(...)` 경로를 `../../data/<파일명>.csv`로 수정해 주세요.
- 주요 사용 라이브러리: `numpy`, `pandas`, `matplotlib`, `seaborn`, `japanize_matplotlib` (PyPI 패키지명: `japanize-matplotlib`), `scipy`, `statsmodels`, `scikit-learn`

</details>
