# 실험 결과

## 폴더 구조

```text
results/
├── cause_analysis/                             # 가구 검증 정확도 변동을 살펴본 추가 실험 3개
│   ├── A1_Baseline/                            # 기본 모델의 검증 변동 기록
│   ├── A2_No_BatchNorm/                        # BatchNorm을 제거한 조건의 결과
│   └── A3_Low_LR/                              # 학습률을 낮춘 조건의 결과
├── comparison/                                 # Fashion-MNIST·Furniture 비교 실험 20개의 개별 결과
│   ├── FashionMNIST_Keras_Adam/                # 의류 분류 · Keras + Adam 결과
│   ├── FashionMNIST_Keras_SGD/                 # 의류 분류 · Keras + SGD 결과
│   ├── FashionMNIST_PyTorch_Adam/              # 의류 분류 · PyTorch + Adam 결과
│   ├── FashionMNIST_PyTorch_SGD/               # 의류 분류 · PyTorch + SGD 결과
│   ├── Furniture_Keras_Adam_Baseline/          # 가구 분류 · Keras + Adam · 기본 모델 결과
│   ├── Furniture_Keras_Adam_Dropout/           # 가구 분류 · Keras + Adam · Dropout 비율 변경 결과
│   ├── Furniture_Keras_Adam_FC64/              # 가구 분류 · Keras + Adam · 완전연결층을 64개 유닛으로 축소 결과
│   ├── Furniture_Keras_Adam_SpatialDropout/    # 가구 분류 · Keras + Adam · SpatialDropout 추가 결과
│   ├── Furniture_Keras_SGD_Baseline/           # 가구 분류 · Keras + SGD · 기본 모델 결과
│   ├── Furniture_Keras_SGD_Dropout/            # 가구 분류 · Keras + SGD · Dropout 비율 변경 결과
│   ├── Furniture_Keras_SGD_FC64/               # 가구 분류 · Keras + SGD · 완전연결층을 64개 유닛으로 축소 결과
│   ├── Furniture_Keras_SGD_SpatialDropout/     # 가구 분류 · Keras + SGD · SpatialDropout 추가 결과
│   ├── Furniture_PyTorch_Adam_Baseline/        # 가구 분류 · PyTorch + Adam · 기본 모델 결과
│   ├── Furniture_PyTorch_Adam_Dropout/         # 가구 분류 · PyTorch + Adam · Dropout 비율 변경 결과
│   ├── Furniture_PyTorch_Adam_FC64/            # 가구 분류 · PyTorch + Adam · 완전연결층을 64개 유닛으로 축소 결과
│   ├── Furniture_PyTorch_Adam_SpatialDropout/  # 가구 분류 · PyTorch + Adam · SpatialDropout 추가 결과
│   ├── Furniture_PyTorch_SGD_Baseline/         # 가구 분류 · PyTorch + SGD · 기본 모델 결과
│   ├── Furniture_PyTorch_SGD_Dropout/          # 가구 분류 · PyTorch + SGD · Dropout 비율 변경 결과
│   ├── Furniture_PyTorch_SGD_FC64/             # 가구 분류 · PyTorch + SGD · 완전연결층을 64개 유닛으로 축소 결과
│   └── Furniture_PyTorch_SGD_SpatialDropout/   # 가구 분류 · PyTorch + SGD · SpatialDropout 추가 결과
├── README.md                                   # 현재 폴더의 구성 안내
└── comparison_summary.csv                      # 20개 실험의 설정과 테스트 결과 통합 표
```

## 실험 폴더 안의 파일

비교 실험과 검증 변동 분석의 개별 결과 폴더에서 같은 이름의 CSV를 확인할 수 있습니다.

| 파일 | 내용 |
| --- | --- |
| `best_classification_report.csv` | 검증 손실 최소 체크포인트의 클래스별 평가지표 |
| `final_classification_report.csv` | 마지막 Epoch 모델의 클래스별 평가지표 |
| `history.csv` | Epoch별 학습·검증 손실과 정확도 |
| `summary.csv` | 실험 설정 및 평가 지표 요약 |
