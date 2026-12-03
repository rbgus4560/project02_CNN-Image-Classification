# 조건별 비교 실험 결과

## 폴더 구조

```text
comparison/
├── FashionMNIST_Keras_Adam/                # 의류 분류 · Keras + Adam 결과
├── FashionMNIST_Keras_SGD/                 # 의류 분류 · Keras + SGD 결과
├── FashionMNIST_PyTorch_Adam/              # 의류 분류 · PyTorch + Adam 결과
├── FashionMNIST_PyTorch_SGD/               # 의류 분류 · PyTorch + SGD 결과
├── Furniture_Keras_Adam_Baseline/          # 가구 분류 · Keras + Adam · 기본 모델 결과
├── Furniture_Keras_Adam_Dropout/           # 가구 분류 · Keras + Adam · Dropout 비율 변경 결과
├── Furniture_Keras_Adam_FC64/              # 가구 분류 · Keras + Adam · 완전연결층을 64개 유닛으로 축소 결과
├── Furniture_Keras_Adam_SpatialDropout/    # 가구 분류 · Keras + Adam · SpatialDropout 추가 결과
├── Furniture_Keras_SGD_Baseline/           # 가구 분류 · Keras + SGD · 기본 모델 결과
├── Furniture_Keras_SGD_Dropout/            # 가구 분류 · Keras + SGD · Dropout 비율 변경 결과
├── Furniture_Keras_SGD_FC64/               # 가구 분류 · Keras + SGD · 완전연결층을 64개 유닛으로 축소 결과
├── Furniture_Keras_SGD_SpatialDropout/     # 가구 분류 · Keras + SGD · SpatialDropout 추가 결과
├── Furniture_PyTorch_Adam_Baseline/        # 가구 분류 · PyTorch + Adam · 기본 모델 결과
├── Furniture_PyTorch_Adam_Dropout/         # 가구 분류 · PyTorch + Adam · Dropout 비율 변경 결과
├── Furniture_PyTorch_Adam_FC64/            # 가구 분류 · PyTorch + Adam · 완전연결층을 64개 유닛으로 축소 결과
├── Furniture_PyTorch_Adam_SpatialDropout/  # 가구 분류 · PyTorch + Adam · SpatialDropout 추가 결과
├── Furniture_PyTorch_SGD_Baseline/         # 가구 분류 · PyTorch + SGD · 기본 모델 결과
├── Furniture_PyTorch_SGD_Dropout/          # 가구 분류 · PyTorch + SGD · Dropout 비율 변경 결과
├── Furniture_PyTorch_SGD_FC64/             # 가구 분류 · PyTorch + SGD · 완전연결층을 64개 유닛으로 축소 결과
├── Furniture_PyTorch_SGD_SpatialDropout/   # 가구 분류 · PyTorch + SGD · SpatialDropout 추가 결과
└── README.md                               # 현재 폴더의 구성 안내
```
