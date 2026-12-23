<div align="center">

<h1>Seoul Store Closure</h1>

<p>
  <strong>서울시 자치구·업종별 점포 개·폐업 EDA 및 다음 분기 폐업 수 예측 대시보드</strong>
</p>

<p>
  2021 Q1 ~ 2026 Q2 서울시 상권 데이터 · Altair 인터랙티브 시각화 · scikit-learn 회귀 예측
</p>

<p>
  <img src="https://img.shields.io/badge/Python-3.12-3776AB?style=flat-square&logo=python&logoColor=white" alt="Python" />
  <img src="https://img.shields.io/badge/Streamlit-Live%20Demo-FF4B4B?style=flat-square&logo=streamlit&logoColor=white" alt="Streamlit" />
  <img src="https://img.shields.io/badge/scikit--learn-Regression-F7931E?style=flat-square&logo=scikit-learn&logoColor=white" alt="scikit-learn" />
  <img src="https://img.shields.io/badge/Data-2021%20Q1%20~%202026%20Q2-0EA5E9?style=flat-square" alt="Data Range" />
</p>

<p>
  <a href="https://seoul-store.streamlit.app/"><strong>라이브 데모 바로가기</strong></a> ·
  <a href="#preview">실행 화면</a> ·
  <a href="#features">주요 기능</a> ·
  <a href="#pipeline">파이프라인</a> ·
  <a href="#quick-start">로컬 실행</a>
</p>

</div>

---

<a id="preview"></a>

## 실행 화면

<div align="center">
  <img src="./docs/dashboard_preview.png" alt="서울시 개업·폐업 현황 및 예측 대시보드 실행 화면" width="100%" />
</div>

---

<a id="features"></a>

## 주요 기능

| 탭 / 기능 | 설명 |
| :--- | :--- |
| **개업·폐업 현황** | 사이드바에서 **자치구 · 업종 · 기준 분기**를 선택해 전체·개업·폐업 점포 수 지표를 확인하고, Altair 기반 자치구/업종별 상위 랭킹 차트를 탐색합니다. |
| **다음 분기 예측** | 선택 분기의 실제 폐업 점포 수와 학습된 모델(`closure_count_model.joblib`)의 **다음 분기 예상 폐업 점포 수**를 비교합니다. 과거 분기 조회 시 실제값 대비 예측 오차를 바로 확인할 수 있습니다. |
| **모델 성능** | 모델 평가 지표 요약과 **후보 모델별 성능 비교** 시각화를 제공합니다. |

---

<a id="pipeline"></a>

## 데이터 및 예측 파이프라인

```mermaid
flowchart LR
    A["서울시 상권 데이터<br/>data/seoul_store_district.csv<br/>(2021 Q1 ~ 2026 Q2)"] --> B["전처리 · EDA · 모델 비교<br/>closure_analysis.ipynb"]
    B --> C["학습된 회귀 모델<br/>model/closure_count_model.joblib"]
    C --> D["Streamlit 대시보드<br/>closure_app.py"]
    D --> E["현황 시각화 (Altair)"]
    D --> F["다음 분기 폐업 수 예측"]
    D --> G["모델 성능 비교"]
```

---

<a id="quick-start"></a>

## 로컬 실행

```bash
git clone https://github.com/chldnjfghks-spec/seoul-store-closure.git
cd seoul-store-closure
pip install -r requirements.txt
streamlit run closure_app.py
```

<details>
<summary><b>프로젝트 구조</b></summary>

```text
seoul-store-closure/
├── data/
│   └── seoul_store_district.csv     # 서울시 자치구·업종별 점포 개·폐업 데이터 (2021 Q1 ~ 2026 Q2)
├── docs/
│   └── dashboard_preview.png        # 대시보드 실행 화면
├── model/
│   └── closure_count_model.joblib   # 학습된 다음 분기 폐업 수 예측 모델
├── closure_analysis.ipynb           # 데이터 전처리 · EDA · 모델 비교 실험 노트북
├── closure_app.py                   # Streamlit 대시보드 메인 앱
└── requirements.txt                 # Python 의존성
```

</details>

---

## 기술 스택

| 계층 | 기술 |
| :--- | :--- |
| **Web / UI** | Python · Streamlit · Altair |
| **Data / ML** | pandas · NumPy · scikit-learn · joblib |
| **Analysis** | Jupyter Notebook (`closure_analysis.ipynb`) |

---

<div align="center">
  <sub>Deployed on Streamlit Community Cloud · <a href="https://seoul-store.streamlit.app/">seoul-store.streamlit.app</a></sub>
</div>
