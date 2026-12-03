# 실험 노트북

## 폴더 구조

```text
notebooks/
├── analysis/                                               # 실험 통합 비교와 가구 검증 변동 분석
│   ├── compare_20_experiments.ipynb                        # 학습 결과 20건을 읽어 조건별로 비교
│   └── furniture_cause_analysis.ipynb                      # 기본·BatchNorm 제거·학습률 감소 조건 비교
├── fashion-mnist/                                          # 의류 10종 분류 실험 4개
│   ├── keras/                                              # Keras Adam·SGD 비교
│   │   ├── 01_FashionMNIST_Keras_Adam.ipynb                # 의류 분류 · Keras + Adam
│   │   └── 02_FashionMNIST_Keras_SGD.ipynb                 # 의류 분류 · Keras + SGD
│   └── pytorch/                                            # PyTorch Adam·SGD 비교
│       ├── 03_FashionMNIST_PyTorch_Adam.ipynb              # 의류 분류 · PyTorch + Adam
│       └── 04_FashionMNIST_PyTorch_SGD.ipynb               # 의류 분류 · PyTorch + SGD
├── furniture/                                              # 가구 5종 분류 실험 16개
│   ├── keras/                                              # Keras Adam·SGD와 모델 구성 4단계 비교
│   │   ├── 05_Furniture_Keras_Adam_Baseline.ipynb          # 가구 분류 · Keras + Adam · 기본 모델
│   │   ├── 06_Furniture_Keras_Adam_Dropout.ipynb           # 가구 분류 · Keras + Adam · Dropout 비율 변경
│   │   ├── 07_Furniture_Keras_Adam_SpatialDropout.ipynb    # 가구 분류 · Keras + Adam · SpatialDropout 추가
│   │   ├── 08_Furniture_Keras_Adam_FC64.ipynb              # 가구 분류 · Keras + Adam · 완전연결층을 64개 유닛으로 축소
│   │   ├── 09_Furniture_Keras_SGD_Baseline.ipynb           # 가구 분류 · Keras + SGD · 기본 모델
│   │   ├── 10_Furniture_Keras_SGD_Dropout.ipynb            # 가구 분류 · Keras + SGD · Dropout 비율 변경
│   │   ├── 11_Furniture_Keras_SGD_SpatialDropout.ipynb     # 가구 분류 · Keras + SGD · SpatialDropout 추가
│   │   └── 12_Furniture_Keras_SGD_FC64.ipynb               # 가구 분류 · Keras + SGD · 완전연결층을 64개 유닛으로 축소
│   └── pytorch/                                            # PyTorch Adam·SGD와 모델 구성 4단계 비교
│       ├── 13_Furniture_PyTorch_Adam_Baseline.ipynb        # 가구 분류 · PyTorch + Adam · 기본 모델
│       ├── 14_Furniture_PyTorch_Adam_Dropout.ipynb         # 가구 분류 · PyTorch + Adam · Dropout 비율 변경
│       ├── 15_Furniture_PyTorch_Adam_SpatialDropout.ipynb  # 가구 분류 · PyTorch + Adam · SpatialDropout 추가
│       ├── 16_Furniture_PyTorch_Adam_FC64.ipynb            # 가구 분류 · PyTorch + Adam · 완전연결층을 64개 유닛으로 축소
│       ├── 17_Furniture_PyTorch_SGD_Baseline.ipynb         # 가구 분류 · PyTorch + SGD · 기본 모델
│       ├── 18_Furniture_PyTorch_SGD_Dropout.ipynb          # 가구 분류 · PyTorch + SGD · Dropout 비율 변경
│       ├── 19_Furniture_PyTorch_SGD_SpatialDropout.ipynb   # 가구 분류 · PyTorch + SGD · SpatialDropout 추가
│       └── 20_Furniture_PyTorch_SGD_FC64.ipynb             # 가구 분류 · PyTorch + SGD · 완전연결층을 64개 유닛으로 축소
└── README.md                                               # 현재 폴더의 구성 안내
```
