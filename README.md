# ⚾ KBO ABS(로봇심판) 도입에 따른 투수/타자 성향 변화 및 매칭 분석 시스템
> **Project Type:** KBO 야구 빅데이터 분석 및 인공지능 기반 성적 예측 모델링  
> **Data Sources:** KBO 공식 투구 데이터, Trackman/PTS 데이터셋 연동 (ABS 존 좌표 데이터)

---

## 📌 프로젝트 개요 (Project Background)
현재 KBO 리그의 가장 큰 패러다임 변화인 **ABS(Automatic Ball-Strike System, 자동 투구 판정 시스템)** 데이터를 접목한 야구 데이터 사이언스 프로젝트입니다.  
인간 심판의 주관적 판정에서 기계의 정밀 판정으로 전환됨에 따라 발생한 **투수와 타자의 역학관계 변화를 정량적으로 분석**하고, 선수의 고유 물리적 특성(릴리스 포인트 등)과 ABS 존과의 상성을 기반으로 향후 성적 변화를 예측하는 머신러닝 모델을 구축합니다.

## ✨ 핵심 분석 및 구현 내용 (Key Features)

### 1️⃣ 투수/타자 메커니즘 변화 데이터 분석 (Pre vs Post ABS)
* **투수 구종별 로케이션 변화 트래킹:** ABS 도입 전후 투수들의 커맨드 변화 분석 (스트라이크 존 보더라인 활용 성향, 종/횡 무브먼트 활용도 변화 분석)
* **타자 존 대처 성향 분석:** ABS 도입 이후 타자들의 삼진/볼넷(BB/K) 비율 추이, 스윙 스트라이크 존(O-Swing%, Z-Swing%)의 변화율 시각화

### 2️⃣ 릴리스 포인트 & ABS 존 궁합 분석 모델 (Matching Engine)
* **물리 데이터 추출:** 투수별 고유 데이터인 구종, 구속, 회전수(RPM), 익스텐션 및 **수직/수평 릴리스 포인트(Release Point)** 데이터 다각화
* **ABS 상성 지표 개발:** 투수의 궤적(Trajectory)이 ABS 상단/하단 판정 경계면과 만나는 유효 면적을 계산하여 'ABS 최적화 매칭 스코어' 산출

### 3️⃣ 선수 성적 반등/하락 예측 모델 (Predictive Modeling)
* ABS 존과의 궁합 지표를 Feature로 활용하여, 다음 시즌 및 전/후반기 성적이 반등하거나 하락할 선수를 선제적으로 랭킹화하는 예측 모델 구현

## 🛠️ 기술 스택 (Tech Stack)
* **Language:** Python
* **Data Engineering:** Pandas, NumPy, Scikit-learn
* **Data Visualization:** Matplotlib, Seaborn, Plotly (투구 로케이션 히트맵 및 3D 릴리스 포인트 시각화)
* **Machine Learning:** XGBoost, LightGBM (성적 변동 예측 모델 훈련)

---

## 📂 프로젝트 구조 (Directory Structure)
```text
├── data/                  # KBO 투구 데이터 및 ABS 좌표 데이터 (보안상 일부 정제 데이터만 포함)
├── notebooks/             # 전처리 및 EDA (투수/타자 성향 분석 주피터 노트북)
│   ├── 01_pitcher_location_analysis.ipynb
│   └── 02_batter_zone_change.ipynb
├── src/                   # 릴리스 포인트 매칭 및 성적 예측 모델 소스코드
│   └── abs_matching_model.py
└── README.md              # 프로젝트 소개 문서
