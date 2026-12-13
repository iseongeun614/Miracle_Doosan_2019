# Miracle Doosan 2019
머신러닝을 활용한 2019년 KBO 정규시즌 우승 분석

## 1. 프로젝트 소개
역대 KBO 정규시즌 경기 기록을 바탕으로 정규시즌 우승 여부를 예측하는 머신러닝 모델을 학습하고, 2019년 두산 베어스의 시점별 우승 가능성을 분석하는 프로젝트이다.

## 2. 데이터 구성
GitHub에 공개된 KBO 경기 기록을 가공하여 자체 데이터셋을 구성하였다.

- Train: 2015~2018년, 2020년 전체 구단 기록 (7,460행)
- Test: 2019년 전체 구단 기록 (1,510행)
- Target: 정규시즌 우승(1), 우승 실패(0)
- 학습 데이터에만 인위적인 결측치와 이상치를 추가하였다.

원본 데이터 출처: https://github.com/comographer/kbo-crawler

## 3. 파일 구성

| 파일명 | 설명 |
|---|---|
| Miracle_Doosan.ipynb | 프로젝트 전체 코드 |
| train.csv | 학습 데이터 |
| test_x.csv | 예측 데이터 |
| test_y.csv | 실제 정답 데이터 |
| sample_submission.csv | 예측 결과 저장 양식 |


## 4. 실행 방법 (Google Colab 기준)

1) 본 GitHub 저장소의 Code → Download ZIP을 클릭하여 전체 파일을 다운로드한 후 압축을 해제한다.
2) Google Colab(https://colab.research.google.com/) 에 접속한다.
3) 파일 → 노트 업로드를 선택하여 Miracle_Doosan.ipynb 파일을 불러온다.
4) 런타임에 연결한다.
5) 왼쪽 파일 탭에서 최상위 폴더(/)에 다음 CSV 파일 4개를 업로드한다.
    train.csv, test_x.csv, test_y.csv, sample_submission.csv
6) CSV 파일 경로가 각각 /train.csv, /test_x.csv, /test_y.csv, /sample_submission.csv인지 확인한다.
7) 첫 번째 코드 셀에서 CatBoost 라이브러리를 설치한다. 설치 코드는 Notebook에 포함되어 있다.
8) 상단 메뉴에서 런타임 → 모두 실행을 선택한다.
9) 모델의 학습 결과와 2019년 두산의 날짜별 우승 확률 추정치를 확인한다.

## 5. 주요 적용 기법
- IQR을 이용한 이상치 처리
- 중앙값을 이용한 결측치 처리
- LabelEncoder를 이용한 범주형 데이터 변환
- 역대 우승팀의 평균 성적을 활용한 파생변수 생성
- RandomForest 및 CatBoost 기반 Soft Voting 앙상블

## 6. 분석 결과

| 분석 항목 | 결과 |
|---|---:|
| 평균 우승 승수 | 88.8승 |
| 평균 우승 승률 | 62.34% |
| Train Accuracy | 100% |
| Test Accuracy | 83.44% |
| 2019년 8월 15일 우승 확률 추정치 | 2.60% |
| 2019년 10월 1일 우승 확률 추정치 | 90.48% |

## 7. 한계점
본 프로젝트는 2020년 기록을 포함한 소급 분석이며, 산출된 우승 확률은 머신러닝 모델의 추정치이다. 제한된 학습 시즌과 과적합 가능성이 존재한다.
