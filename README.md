# Visual Inspection

주조 임펠러의 흑백 사진에서 **정상 OK와 불량 DEF**를 구분하는 머신비전 프로젝트입니다. 수작업 특징 기반 모델 4개와 이미지 기반 모델 2개를 비교하고 SVM의 최종 Test 및 CPU 전체 처리 속도를 확인했습니다.

**우재영 담당:** 조도 보정, Brightness 특징 추출, SVM 및 ResNet18 구현. 최종 분류 결과는 3인 팀의 통합 성과입니다.

## 바로 보기

- [개인 포트폴리오 PPT 다운로드](docs/portfolio.pptx)
- [개인 포트폴리오 웹 문서](docs/portfolio.md)
- [최종 팀 발표 HTML, 8장](casting-presentation-8slide.html) — 파일을 내려받아 브라우저에서 열기
- [모델 Train/Validation 비교](casting-train-val-one-page.html)
- [요구명세서](요구명세서.md), [설계명세서](설계명세서.md)
- [상세 요구·설계명세서 Word](주조검사기_요구설계명세서_포트폴리오.docx)
- [최종 노트북 코드](notebooks/), [평가 근거 CSV](results/final_project/)

## 최종 성과

| 항목 | 결과 | 평가 범위 |
|---|---:|---|
| SVM 정확도 | 99.36% | Test 1,093장 |
| 불량 Recall | 99.21% | 실제 불량 632장 중 627장 검출 |
| 불량 F1 | 99.44% | FN 5장, FP 2장 |
| CPU 평균 처리 시간 | 8.07ms/장 | 사용자 제공 최신 1,093장 재측정 |
| CPU 전체 처리 속도 | 123.88FPS | 원본 읽기, 전처리, 특징 추출, SVM 판정 |

최신 속도는 `svm_full_pipeline_cpu_speed_user_reported.csv`에 기록된 값입니다. 기존 실행 CSV의 200장 측정값 7.89ms/장, 126.81FPS와 구분합니다. 실제 카메라·통신·사람 재검 시간은 포함하지 않았으며 최신 CPU 환경과 원시 로그는 추가 보관 과제입니다.

## 팀 역할

| 팀원 | 담당 |
|---|---|
| 정동섭, 리더 | EDA, Sobel/HOG, Random Forest/MLP, 코드 통합 |
| 장민아 | 제품 마스크, LBP, LightGBM/CNN |
| 우재영 | 조도 보정, Brightness, SVM/ResNet18 |

## 처리 과정

파일·중복 점검과 조도 보정, 제품 마스크, 128×128 정규화를 거쳐 데이터를 분리합니다. Train 5,098장, Validation 1,093장, Test 1,093장입니다. 특징 모델은 Brightness 26, LBP 10, Sobel 5, HOG 1,764차원에서 15개 조합을 비교합니다. ResNet18과 MobileNetV3 Small은 이미지를 직접 학습합니다.

![전처리 예시](portfolio_assets/pre_1.png)

SVM과 MLP의 Validation 정확도는 99.82%, 불량 F1은 99.84%로 동률입니다. SVM은 36개, MLP는 41개 특징을 사용하며 팀은 SVM을 최종 평가했습니다. 모델별 Train CV/OOF와 선택 에포크 학습 정확도는 방식이 달라 단순 순위를 매기지 않습니다.

## 실행 환경과 데이터 준비

Python 3 환경에서 `pip install -r requirements.txt`로 주요 패키지를 설치한 뒤 JupyterLab에서 노트북을 실행합니다. 모든 라이브러리의 정확한 버전을 고정한 환경은 아니므로 실행 환경에 따른 조정이 필요할 수 있습니다.

데이터는 [Kaggle의 Real-life Industrial Dataset of Casting Product](https://www.kaggle.com/datasets/ravirajsinh45/real-life-industrial-dataset-of-casting-product)를 별도로 준비합니다. 원본 데이터, 대용량 특징 CSV, 학습 가중치는 저장소에 포함하지 않았습니다. 데이터 사용 조건은 원본 배포 페이지에서 확인하세요.

1. `notebooks/data/train/{ok_front,def_front}`와 `notebooks/data/test/{ok_front,def_front}`에 원본 배치
2. Jupyter의 작업 폴더를 `notebooks/`로 설정
3. `1_pre.ipynb`, `2_features.ipynb` 순서로 전처리·특징 생성
4. `3-*`에서 특징 모델 학습, `4-*`에서 Validation 평가, `5-*`에서 이미지 모델 학습
5. `6_model_val_comparison.ipynb`에서 비교 후 `7_SVM_test_cpu_speed.ipynb`로 최종 평가

노트북은 최종 `project_final`의 코드 사본이며 저장 출력과 실행 횟수만 제거했습니다. 일부 설명 셀에는 이전 파일명이 남아 있으므로 실제 코드의 경로를 확인하세요. 전체 학습을 이번 업로드 과정에서 다시 실행하지 않았습니다. 평가 근거는 `results/final_project/`에 따로 보관했습니다.

## 해석과 후속 과제

공개 데이터셋의 오프라인 분류 실험입니다. 실제 생산라인 배치 결과는 아닙니다. 근사 중복 그룹 분할, 조도 기준값을 최종 Train에서만 추정하는 재평가, 불량 누락 사례 분석과 재검 보조를 후속 과제로 남겼습니다.

개인 PPT는 사용자가 제공한 최종 파일을 그대로 수록했습니다. 위 PPT 링크에서 다운로드할 수 있습니다.
