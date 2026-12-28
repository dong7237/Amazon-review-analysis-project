# 아마존 리뷰 데이터 기반 건설적 비판 리뷰 탐색

([결과 보고서 PDF](아마존_리뷰_데이터를_활용한_건설적_비판_리뷰_탐색_프로젝트.pdf))

이 프로젝트는 Amazon 식품 리뷰(2점 리뷰 포함)에서 **유용성이 높은 건설적 비판 리뷰를 선별**하고, 토픽/문체 특성이 도움됨(Helpfulness ratio)에 어떤 영향을 주는지 분석합니다.

## 프로젝트 정보
- 기간: 2025.10 ~ 2025.11
- 인원: 2인 팀
- 맡은 일: 토픽 모델링(TF-IDF, NMF), 베타 회귀분석, 선별한 리뷰 검증

## 핵심 목표
- Helpfulness ratio를 설명하는 토픽·문체 요인을 Beta 회귀로 확인
- 2점 리뷰 중 가치 있는 비판 리뷰를 정량 기준으로 선별
- 리스크 표현(분노/혐오/경쟁사 유도)을 제거한 후 운영 활용 가능 사례 제공

## 폴더 구성
- `regression_analysis.ipynb`: 전처리 이후 분석(회귀, 선별, 필터링, 임베딩 비교)
- `preprocessed.ipynb`: 원본 리뷰 전처리(텍스트 정제, TF-IDF/NMF, 감성/가독성 산출)
- `processed.csv`: 전처리 완료 데이터(분석용)
- `Reviews.csv`: 원본 데이터(대용량, GitHub 미포함)
- `아마존_리뷰_데이터를_활용한_건설적_비판_리뷰_탐색_프로젝트.pdf`: 결과 보고서

## 데이터 출처
- 원본 데이터: Kaggle "Amazon Fine Food Reviews" (파일명 `Reviews.csv`)
  - https://www.kaggle.com/datasets/snap/amazon-fine-food-reviews
- `Reviews.csv`는 300MB 이상으로 GitHub에 업로드하지 않았습니다. `.gitignore`에 포함되어 있습니다.

## 실행 방법
1. 원본 데이터 다운로드 후 `Reviews.csv`를 본 폴더에 두세요.
2. 패키지 설치:
   ```bash
   pip install -r requirements.txt
   ```
3. 전처리(선택): `preprocessed.ipynb`를 실행해 `processed.csv`를 생성합니다.
4. 분석: `regression_analysis.ipynb`를 실행합니다.

## 재현성 참고
- 문장 임베딩 단계는 `sentence-transformers`와 `torch`가 필요합니다.
- 환경에 따라 `torch` 설치 방식이 달라질 수 있습니다.

## 결과물
- 분석 요약은 pdf 파일에서 확인할 수 있습니다.
