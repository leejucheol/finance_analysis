# 주식 시장 이상 거래 탐지 프로젝트 (가제)

## 📝 개요 (Project Overview)

이 프로젝트는 **머신러닝 기반의 이상치 탐지(Anomaly Detection) 기법**을 활용하여 주식 시장에서 발생하는 **주가 조작 의심 거래 패턴을 탐지**하는 것을 목표로 합니다. 비정상적인 거래량, 비이성적인 주가 변동 등의 데이터를 분석하여, 정상적인 시장 흐름과 다른 이상 징후를 식별하는 모델을 구축하고자 합니다. 이 프로젝트는 데이터 분석 및 머신러닝 역량을 증권 및 금융 도메인 지식과 결합하여 실무적인 문제 해결 능력을 보여주기 위해 기획되었습니다.

## 🎯 주요 목표 (Project Goals)

-   주식 시장 데이터를 수집하고 전처리하는 파이프라인 구축.
-   이상 거래를 효과적으로 탐지할 수 있는 특성(Feature)을 생성.
-   데이터 불균형 문제를 해결하고, 이상치 탐지 모델을 구축.
-   모델의 성능을 정밀도, 재현율, ROC-AUC 등 다양한 지표로 평가.
-   탐지된 이상 거래 패턴을 시각화하여 분석 결과에 대한 인사이트 도출.

## 🗓️ 프로젝트 계획 (Methodology)

1.  **데이터 수집 및 전처리:**

    -   `yfinance`를 활용하여 특정 기간 동안의 주가, 거래량 등 금융 시계열 데이터 수집.
    -   결측값, 이상치 등 데이터 품질 문제 해결.
    -   정규화 또는 표준화를 통해 데이터의 스케일 통일.

2.  **탐색적 데이터 분석 (EDA):**

    -   주요 변수들의 분포 및 상관관계를 분석.
    -   정상 거래와 비정상 거래의 패턴 차이를 시각화하여 초기 인사이트 확보.

3.  **특성 공학 (Feature Engineering):**

    -   이동평균선(Moving Average), 변동성(Volatility) 등 기술적 지표 생성.
    -   특정 기간 내 거래량 변화율, 주가 변동폭 등의 파생 변수 생성.

4.  **모델링 및 평가:**
    -   데이터 불균형 문제를 해결하기 위해 `imbalanced-learn` 라이브러리 활용.
    -   **Isolation Forest**, **Local Outlier Factor(LOF)** 등의 비지도 학습 기반 이상치 탐지 모델 학습.
    -   모델의 성능을 **ROC-AUC** 등 불균형 데이터에 적합한 지표로 평가.
    -   최적의 모델을 선정하고 최종 결과 보고서 작성.

## 🛠️ 사용 기술 (Tools & Technologies)

-   **언어:** Python
-   **라이브러리:** pandas, numpy, matplotlib, seaborn, scikit-learn, yfinance, imbalanced-learn

## 📈 예상 결과물 (Expected Outcomes)

-   프로젝트 분석 코드 (Jupyter Notebook 또는 Python 스크립트)
-   이상 거래 탐지 모델 (학습된 모델 파일)
-   모델 성능 및 주요 분석 결과를 담은 보고서 (PDF 또는 HTML)

## Installation and Execution

### 1. Install Dependencies

-   가상환경 생성하고 활성화 (필요한 모든 라이브러리를 pip를 통해 설치)

```bash
python -m venv stock_anomaly_env # stock부터 시작하는 문장단어가 가상환경 이름
stock_anomaly_env\Scripts\activate
pip install pandas numpy matplotlib seaborn scikit-learn yfinance imbalanced-learn jupyter
jupyter notebook
```

### 가상환경이란

python: 컴퓨터에 설치된 파이썬 인터프리터를 호출합니다.

-m: 모듈을 실행한다는 옵션입니다.

venv: 파이썬에 기본으로 포함된 가상 환경 생성 모듈의 이름입니다. 이 모듈을 실행하면 별도의 설치 없이 바로 가상 환경을 만들 수 있습니다.

따라서 python -m venv stock_anomaly_env라는 명령어는 '파이썬에 내장된 venv 모듈을 실행해서 stock_anomaly_env라는 이름의 가상 환경을 만들어달라'는 의미입니다. 이렇게 생성된 가상 환경은 현재 작업 중인 폴더 안에 stock_anomaly_env라는 이름의 새로운 폴더로 생성됩니다.

### 2. Environment Configuration

jupyter notebook 명령어를 입력해 주피터 노트북을 실행합니다.

웹 브라우저에서 주피터 노트북이 열리면, 오른쪽 상단에 있는 New 버튼을 클릭하고 **Python 3 (ipykernel)**을 선택합니다.

새로운 주피터 노트북 파일이 생성됩니다. 파일 이름을 stock_analysis.ipynb와 같이 알아보기 쉽게 변경해 주세요.

이 파일의 첫 번째 셀에 이전에 알려드린 데이터 수집 코드를 작성하고 실행하면 됩니다.

# 가상환경 시작

```bash
jupyter notebook
```

# 가상환경 종료

```bash
deactivate
```

<!--### 3. Run Application

```bash
# Development mode
npm run start:dev

# Production build
npm run build
npm run start:prod
```

Once the server starts, you can access it at `http://localhost:8000` in the development environment.-->
