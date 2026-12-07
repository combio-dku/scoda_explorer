## 머신러닝/딥러닝 실습 워크숍
# Machine Learning Workshop
- __교육 대상:__ &nbsp;&nbsp; Python을 이용해 데이터 분석, 기계학습, 딥러닝 기초 실습을 진행하려는 학부생, 대학원생, 연구원
- __교육 목표:__ &nbsp;&nbsp; 데이터프레임 처리, 시각화, 차원축소, 회귀, 분류, 인공신경망, CNN, RNN의 기본 원리를 실습하고 실제 데이터 분석 문제에 적용할 수 있도록 한다

## 교재

본 워크숍은 **『기계학습과 인공신경망: Wikipedia로 배우는 기초이론』**을 교재로 사용합니다. 교재의 이론 설명과 함께 아래 Jupyter Notebook을 활용하여 실습을 진행합니다.

- **저자:** 윤석현, 김동재
- **출판사:** 홍릉
- **도서 정보 및 표지 출처:** [YES24](https://www.yes24.com/Product/Goods/142770984)

<img src="../Docs/images/machine-learning-and-artificial-neural-networks.jpg" alt="기계학습과 인공신경망: Wikipedia로 배우는 기초이론 — 윤석현, 김동재 저, 홍릉" width="300" />

## 사전 준비
- __개인 준비:__ &nbsp;&nbsp; 무선랜과 웹브라우저가 설치된 Laptop (Tablet도 가능은 한데 추천하지는 않습니다), __Google 계정__
- __사용 언어:__ &nbsp;&nbsp; python3 &nbsp; (Google Colab을 사용할 예정이라 뭔가 따로 설치할 필요는 없습니다.)
- __발표 자료:__ &nbsp;&nbsp; 따로 이메일로 송부 드립니다.
- __사전 지식:__
  - __필수:__ Python coding 문법, 함수정의 및 다양한 자료 구조에 대한 기초 지식
  - __권장:__ 학부 비전공자 수준의 통계학 (기초 통계량과 통계검정 등)
  - __권장:__ 학부 비전공자 수준의 선형대수 (벡터 행렬)

## 실습 자료
1. &nbsp;&nbsp; [실습 1 주피터 노트북](https://colab.research.google.com/github/combio-dku/scoda_explorer/blob/main/Notebooks/ML_practice_01_dataframe_basic_stats_vis_dimred_clustering.ipynb): DataFrame, 기초 통계량, 시각화, 차원축소, 클러스터링
2. &nbsp;&nbsp; [실습 2 주피터 노트북](https://colab.research.google.com/github/combio-dku/scoda_explorer/blob/main/Notebooks/ML_practice_02_regression_ex.ipynb): 간단한 회귀분석 예제
3. &nbsp;&nbsp; [실습 3 주피터 노트북](https://colab.research.google.com/github/combio-dku/scoda_explorer/blob/main/Notebooks/ML_practice_03_linear_prediction.ipynb): 회귀분석 응용: 선형 예측 (시계열 데이터 예측)
4. &nbsp;&nbsp; [실습 4 주피터 노트북](https://colab.research.google.com/github/combio-dku/scoda_explorer/blob/main/Notebooks/ML_practice_04_House_prices_prediction_v03.ipynb): 회귀분석 응용: 주택 가격 예측 (범주형 데이터의 맵핑 실습)
5. &nbsp;&nbsp; [실습 5A 주피터 노트북](https://colab.research.google.com/github/combio-dku/scoda_explorer/blob/main/Notebooks/ML_practice_05a_classification_ex_plus_ROC.ipynb): 2진 분류 모형과 ROC/AUC 성능 평가 (혈액 바이오 마커를 이용한 암진단)
6. &nbsp;&nbsp; [실습 5B 주피터 노트북](https://colab.research.google.com/github/combio-dku/scoda_explorer/blob/main/Notebooks/ML_practice_05b_classification_ex_plus_ROC.ipynb): 다중클래스 분류 (필기체 숫자 이미지)
7. &nbsp;&nbsp; [실습 6 주피터 노트북](https://colab.research.google.com/github/combio-dku/scoda_explorer/blob/main/Notebooks/ML_practice_06_classification_ex_plus_ROC_heart_failure.ipynb): 2진 분류 모형과 ROC/AUC 성능 평가 (심부전 데이터)
8. &nbsp;&nbsp; [실습 7 주피터 노트북](https://colab.research.google.com/github/combio-dku/scoda_explorer/blob/main/Notebooks/ML_practice_07_Neural_Net_ex.ipynb): 인공신경망 기초 실습 (필기체 숫자 이미지)
9. &nbsp;&nbsp; [실습 8 주피터 노트북](https://colab.research.google.com/github/combio-dku/scoda_explorer/blob/main/Notebooks/ML_practice_08_CNN.ipynb): CNN 기초 실습 (필기체 숫자 이미지)
10. &nbsp;&nbsp; [실습 9 주피터 노트북](https://colab.research.google.com/github/combio-dku/scoda_explorer/blob/main/Notebooks/ML_practice_09_RNN_seq_pred.ipynb): RNN 기반 sequence prediction (시계열 데이터 예측)
11. &nbsp;&nbsp; [실습 10 주피터 노트북](https://colab.research.google.com/github/combio-dku/scoda_explorer/blob/main/Notebooks/ML_practice_10_RNN_hihello.ipynb): RNN Sentence prediction (다음 문자열 예측)
12. &nbsp;&nbsp; [실습 11c 주피터 노트북](https://colab.research.google.com/github/combio-dku/scoda_explorer/blob/main/Notebooks/ML_practice_11c_Transformer_wikitext2_masked_language_modeling.ipynb): Transformer 응용: WikiText-2 기반 Masked Language Modeling (서브워드 토큰화, 가려진 토큰 복원)
13. &nbsp;&nbsp; [실습 11a 주피터 노트북](https://colab.research.google.com/github/combio-dku/scoda_explorer/blob/main/Notebooks/ML_practice_11a_Transformer_sentence_classification.ipynb): Transformer 응용: 네이버 영화 댓글의 긍정·부정 분류
14. &nbsp;&nbsp; [실습 11b 주피터 노트북](https://colab.research.google.com/github/combio-dku/scoda_explorer/blob/main/Notebooks/ML_practice_11b_Transformer_cifar10_masked_image_reconstruction.ipynb): Transformer 응용: CIFAR-10 기반 Masked Image Reconstruction

- &nbsp;&nbsp; [실습 A1 주피터 노트북](https://colab.research.google.com/github/combio-dku/scoda_explorer/blob/main/Notebooks/ML_practice_02_regression_G2F_gridsearch.ipynb): Genome-to-Field 회귀분석 예제

## 사용할 데이터 셋
1. &nbsp;&nbsp; 각 실습 노트북에서 제공하거나 Colab 실행 중 다운로드하는 예제 데이터 셋을 사용합니다.
2. &nbsp;&nbsp; 주택 가격, 분류/ROC, 심부전, 이미지, sequence prediction 등 기계학습과 딥러닝 기본 실습에 적합한 공개 예제 데이터를 사용합니다.
