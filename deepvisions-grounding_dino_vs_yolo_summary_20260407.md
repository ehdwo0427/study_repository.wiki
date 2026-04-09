# Grounding DINO vs YOLO Top3 비교 요약

작성일: 2026-04-07

## 문서 역할

- 이 문서는 이전 YOLO baseline Top3와 Grounding DINO를 같은 test set에서 직접 비교한 문서다.
- 문서 흐름상 [YOLO Model Comparison Summary](deepvisions-YOLO-Model-Comparison-Summary), [YOLO Baseline Top3 비교 요약](deepvisions-yolo_baseline_top3_summary_20260406) 다음에 읽는 문서다.

## 한눈에 보기

- 최고 AP50: `Grounding DINO base`
- 최고 recall: `Grounding DINO base`
- 최고 precision: `YOLO baseline`
- 현재 SAHI 설정: 비권장
- 실무적으로 더 자연스러운 다음 단계: YOLO를 우리 데이터로 재학습해 recall 개선 확인

## 목적

이 문서는 이전에 완료한 포도송이 검출 실험을 기준으로 다음 내용을 한 번에 정리하기 위한 비교 보고서다.

- 기존 YOLO 실험에서 성능이 좋았던 상위 3개 모델 확인
- 같은 test set에서 Grounding DINO `tiny`, `base`와 직접 비교
- SAHI 적용이 실제로 도움이 되었는지 확인
- 이후 모델 선택과 추가 학습 방향 정리

## 왜 이 실험을 했는가

이번 비교를 정리한 가장 큰 이유는 단순히 "어떤 모델 점수가 더 높았는가"를 확인하기 위해서만은 아니다.

실제로 드론 환경에서 포도송이를 탐지하려면, 한두 개의 수치보다 "어떤 방식이 우리 문제에 더 맞는가"를 판단하는 과정이 더 중요하다고 느꼈다. 특히 모델 이름이나 최신 구조만 보고 선택하기보다, 같은 데이터 기준에서 직접 비교해보면서 각 모델의 성격을 이해하는 과정이 꼭 필요하다고 생각했다.

이번 실험에서 확인하고 싶었던 질문은 크게 세 가지였다.

- 현재 YOLO baseline은 우리 문제에서 어느 정도까지 작동하는가
- Grounding DINO처럼 다른 계열의 모델이 실제로 더 나은 선택지가 될 수 있는가
- 작은 객체가 많은 드론 이미지에서 SAHI 같은 보조 전략이 실제 도움이 되는가

결국 이 문서는 "정답 모델을 바로 고르기 위한 문서"라기보다, 앞으로 어떤 방향으로 실험을 이어가야 할지 판단 근거를 쌓기 위한 정리라고 보는 편이 맞다.

주의:

- 이 문서는 현재 진행 중인 `grape_test_3.v1i.yolov8` 재학습 결과를 포함하지 않는다.
- 여기서 사용하는 비교 대상은 이미 완료된 이전 실험 결과만이다.

## 사용 데이터

- 학습 데이터: `WGISD` 기반 k-fold 학습 결과
- test 데이터: 회사 자체 드론 촬영 데이터
- test 라벨: 회사 자체 드론 데이터 기준 포도송이 단일 클래스 평가용 라벨
- test 이미지 수: `61`
- GT 박스 수: `412`

## 비교 대상

### YOLO baseline Top3

1. `yolov8m_img1792_fold1`
2. `yolov8m_img1280_fold4`
3. `yolov8s_img1536_fold4`

### 추가 비교 대상

- `Grounding DINO tiny`
- `Grounding DINO base`
- `YOLO + SAHI`

### 원본 산출물

- 비교표:
  `/mnt/nas3/Datasets_modified/grape_disease_detection_data/grape_bunch_detection_dataset/thsant-wgisd-ab223e5/runs/grounding_dino_test_eval/_summary/comparison_with_yolo_and_sahi.csv`
- 시각화 그래프:
  `/mnt/nas3/Datasets_modified/grape_disease_detection_data/grape_bunch_detection_dataset/thsant-wgisd-ab223e5/runs/grounding_dino_test_eval/_summary/comparison_metrics_bars.png`
- IoU 그래프:
  `/mnt/nas3/Datasets_modified/grape_disease_detection_data/grape_bunch_detection_dataset/thsant-wgisd-ab223e5/runs/grounding_dino_test_eval/_summary/comparison_box_iou.png`

## 핵심 수치

| Family | Model | Precision | Recall | F1 | AP50 | AP50-95 | Pred Boxes |
|---|---|---:|---:|---:|---:|---:|---:|
| YOLO baseline | yolov8m_img1792_fold1 | 0.3065 | 0.1845 | - | 0.2309 | 0.1074 | - |
| YOLO baseline | yolov8m_img1280_fold4 | 0.4749 | 0.1998 | - | 0.2358 | 0.0941 | - |
| YOLO baseline | yolov8s_img1536_fold4 | 0.5042 | 0.1529 | - | 0.2028 | 0.0907 | - |
| Grounding DINO | grounding-dino-tiny | 0.4020 | 0.3835 | 0.3925 | 0.2280 | - | 393 |
| Grounding DINO | grounding-dino-base | 0.4052 | 0.4199 | 0.4124 | 0.2652 | - | 427 |

추가 참고:

- Grounding DINO base
  - TP: `173`
  - FP: `254`
  - FN: `239`
  - mean matched IoU: `0.7449`
- Grounding DINO tiny
  - TP: `158`
  - FP: `235`
  - FN: `254`
  - mean matched IoU: `0.7509`

## 결과 해석

### 1. AP50 기준 최고 성능

완료된 비교 기준에서 `Grounding DINO base`가 가장 높은 `AP50 = 0.2652`를 기록했다.

YOLO baseline 중 가장 높았던 모델은 `yolov8m_img1280_fold4`이며, `AP50 = 0.2358`이었다.

즉 AP50은 `0.2358 -> 0.2652`로 상승했고, 약 `12.46%` 개선됐다.

### 2. Recall 차이

YOLO baseline Top3는 precision은 비교적 높았지만 recall이 낮았다.

- 최고 recall YOLO baseline: `0.1998`
- Grounding DINO base recall: `0.4199`

즉 recall은 `0.1998 -> 0.4199`로 상승했고, 약 `110.12%` 차이가 났다.

이는 "잘 잡는 박스는 YOLO도 꽤 정확하지만, 놓치는 포도송이가 많다"는 의미로 해석할 수 있다.

### 3. Precision 차이

precision은 오히려 YOLO baseline이 더 높았다.

- 최고 precision YOLO baseline: `0.5042`
- Grounding DINO base precision: `0.4052`

즉 precision은 `0.5042 -> 0.4052`로 낮아졌고, 약 `19.65%` 차이가 났다.

또 AP50 기준 최고 YOLO baseline인 `yolov8m_img1280_fold4`와 비교해도:

- `0.4749 -> 0.4052`로 낮아졌고, 약 `14.68%` 차이가 났다.

즉 Grounding DINO는 더 많이 찾는 대신 false positive도 더 많이 발생시키는 경향을 보였다.

## SAHI 결과

이번 비교에서는 SAHI가 유의미한 개선을 만들지 못했다.

예시:

- `yolov8m_img1792_fold1`
  - baseline AP50: `0.2309`
  - SAHI AP50: `0.0448`
- `yolov8m_img1280_fold4`
  - baseline AP50: `0.2358`
  - SAHI AP50: `0.0876`
- `yolov8s_img1536_fold4`
  - baseline AP50: `0.2028`
  - SAHI AP50: `0.0510`

해석:

- slice 기반 추론이 현재 설정에서는 recall과 precision의 균형을 개선하지 못했다.
- 특히 AP50이 크게 하락해, 현재 데이터와 threshold 설정에서는 baseline 추론이 더 적합했다.

## 실험 중 확인한 문제와 대응

### 1. test 라벨 클래스가 혼재되어 있었음

문제:

- test 라벨에 `1`, `4`, `6`이 모두 포도 관련 클래스로 존재했고, 그대로는 단일 클래스 detection 평가와 맞지 않았다.

대응:

- `1`, `4`, `6`을 모두 `0`으로 통합
- 나머지 클래스는 제거
- 평가용 GT는 포도송이 단일 클래스 기준으로 별도 정리해 사용

효과:

- evaluation target이 모델 학습 클래스 정의와 일치하게 됐다.
- Grounding DINO와 YOLO 비교 기준을 통일할 수 있게 됐다.

### 2. bbox 누락과 육안 검토 필요

문제:

- 일부 이미지에서 GT 박스 누락 가능성이 확인됐다.

대응:

- GT bbox를 시각화한 검수 결과를 따로 정리
- 예측 bbox와 GT bbox를 함께 비교할 수 있도록 구성해 육안 검토가 가능하게 함

효과:

- 정량 지표만으로 해석하기 어려운 오류를 이미지 단위로 확인할 수 있게 됐다.

### 3. 모델 선택 기준이 혼란스러울 수 있었음

문제:

- precision이 높은 모델과 recall이 높은 모델이 달라 단일 지표만으로는 선택이 어려웠다.

대응:

- detection 표준 지표인 `AP50`, `AP50-95`, `precision`, `recall`을 분리해 해석
- YOLO Top3와 Grounding DINO를 같은 test set에서 비교

효과:

- "정확하지만 덜 찾는 모델"과 "더 많이 찾지만 오탐도 늘어나는 모델"의 차이를 명확하게 설명할 수 있게 됐다.

## 현재 기준에서의 해석

이전 결과만 놓고 보면 다음 전략이 가장 자연스럽다.

1. YOLO baseline은 `precision`이 강하다.
2. Grounding DINO base는 `recall`과 `AP50`이 강하다.
3. SAHI는 현재 설정에서는 제외하는 편이 낫다.

다음 단계는 보통 아래 두 방향 중 하나로 정리할 수 있다.

- 방향 A: YOLO를 우리 데이터로 더 학습시켜 recall을 끌어올린다.
- 방향 B: Grounding DINO base를 기준점으로 두고 threshold 튜닝이나 후처리로 precision을 보완한다.

실무적으로는 방향 A가 더 자연스럽다.

- 현재 YOLO는 우리 도메인에 맞춘 fine-tuning 여지가 크다.
- Grounding DINO는 zero-shot 또는 generalist 성격이 강해 recall은 좋지만 precision 관리가 더 필요하다.

## 지금 시점에서의 판단

현재 결과를 보고 내린 판단은 "당장 한 모델을 정답처럼 고르기보다, 왜 이런 차이가 났는지를 더 좁혀서 보는 것이 우선"이라는 쪽에 가깝다.

이번 비교만 보면 Grounding DINO base는 분명히 많이 찾는 쪽에 강점이 있었고, YOLO baseline은 덜 찾더라도 더 보수적으로 예측하는 성향이 있었다. 그래서 지금 바로 결론을 내리기보다는, 우리 서비스 관점에서 더 중요한 것이 무엇인지 먼저 분명히 해야 한다고 느꼈다.

예를 들어,

- 포도송이를 최대한 놓치지 않는 것이 더 중요하다면 recall 중심 해석이 필요하고
- 잘못 잡는 박스를 줄이는 것이 더 중요하다면 precision 중심 해석이 필요하다

현재는 포도송이 누락이 이후 수확량 추정에도 영향을 줄 수 있기 때문에, 개인적으로는 precision만 보기보다 recall과 실제 누락 패턴을 더 중요하게 봐야 한다고 생각하고 있다.

## 결론

현재까지 완료된 이전 실험만 놓고 보면:

- 최고 AP50: `Grounding DINO base`
- 최고 precision: `YOLO baseline`
- 최고 recall: `Grounding DINO base`
- SAHI: 현재 설정에서는 비권장

핵심 요약:

`Grounding DINO base`는 최고 YOLO baseline 대비 AP50이 `0.2358 -> 0.2652`로 올라 약 `12.46%` 개선됐고, recall은 `0.1998 -> 0.4199`로 올라 약 `110.12%` 차이가 났다. 반면 precision은 `0.5042 -> 0.4052`로 낮아졌다.

즉 현재 단계의 해석은 다음과 같다.

- 더 많이 찾는 모델이 필요하면 `Grounding DINO base`
- 더 보수적이고 정밀한 박스가 필요하면 현재 YOLO baseline
- 최종적으로는 YOLO를 우리 데이터로 추가 학습해 recall을 얼마나 끌어올릴 수 있는지가 핵심 과제

신입 개발자의 시점에서 이번 실험의 결론을 정리하면 다음과 같다.

- 지금은 "최고 점수 모델 1개를 뽑는 단계"라기보다, 모델별 강점과 약점을 분리해서 이해하는 단계라고 보는 것이 맞다.
- 다음 단계에서는 YOLO를 우리 데이터로 재학습시키면서, Grounding DINO와 비교했을 때 recall 격차가 얼마나 줄어드는지를 가장 중요하게 볼 예정이다.
- 동시에 precision이 유지되는지, 오탐이 어떤 유형으로 발생하는지도 함께 봐야 실제 서비스 적용 판단이 가능할 것 같다.

즉 추후에는 단순히 AP50 수치만 보는 것이 아니라, 아래 항목을 중점적으로 확인해야 할 것으로 보인다.

- 실제 누락되는 포도송이 패턴이 줄어드는지
- 오탐이 특정 배경이나 형태에서 반복되는지
- 재학습 후에도 모델 선택이 split이나 데이터 구성에 크게 흔들리지 않는지
- 정량 지표와 실제 시각적 결과가 같은 방향을 가리키는지

## 후속 실험: YOLO 재학습

이전 비교 실험은 "WGISD에서 학습한 모델이 우리 데이터에 얼마나 일반화되는가"를 확인하는 단계였다.
후속 단계에서는 우리 데이터 자체를 사용한 재학습이 필요하다.

현재 후속 실험의 목적은 다음과 같다.

- 우리 데이터 분포에 맞춘 YOLO fine-tuning
- Grounding DINO와 비교했을 때 recall을 얼마나 따라잡을 수 있는지 확인
- 기존 YOLO 대비 precision을 유지하면서 AP50을 더 끌어올릴 수 있는지 확인

### 새 재학습 데이터셋에서 이전과 달라진 점

새 재학습에는 `grape_test_3.v1i.yolov8` 데이터셋을 사용하고 있다.

구성:

- train: `7341`
- valid: `565`
- test: `125`

이전 실험과 비교했을 때 달라진 점은 다음과 같다.

- 이전에는 `WGISD` 기반 데이터로 학습하고, 별도의 우리 test 이미지로만 일반화 성능을 확인했다.
- 지금은 우리 데이터셋 자체에 `train/valid/test`가 이미 나뉘어 있다.
- 추가로 `train + valid`를 합쳐 `5-fold` 학습도 할 수 있도록 구성해 두었다.

즉 이전 실험은 "외부 데이터 학습 -> 우리 데이터 test" 구조였고, 후속 실험은 "우리 데이터 자체 학습 -> 우리 데이터 test" 구조라는 점이 가장 큰 차이다.

### train / val / test 구성 차이

후속 실험에서 train / val / test는 다음처럼 사용한다.

- plain training
  - train: `train`
  - val: `valid`
  - test: `test`
- k-fold training
  - `train + valid`를 다시 `5-fold`로 분할
  - test는 별도로 고정

이 구조를 쓰는 이유는 두 가지다.

1. plain training으로 빠르게 기준 성능을 본다.
2. k-fold로 split 운에 따라 성능이 흔들리는지 확인한다.

즉 `plain`은 빠른 기준선이고, `k-fold`는 더 신뢰도 높은 모델 선택용이다.

### 실험 중 새로 만난 문제

#### 1. `@eaDir` 폴더가 데이터셋 스캔에 섞임

문제:

- NAS 환경의 부가 메타데이터 디렉터리가 데이터셋 스캔 과정에 함께 포함됐다.
- Ultralytics가 이를 실제 이미지처럼 스캔하면서 `pi_heif` 관련 경고와 불필요한 corrupt 로그가 많이 발생했다.

대응:

- 평가용 데이터셋 정의를 이미지 목록 기반으로 다시 구성했다.
- 실제 학습 및 평가 대상 이미지만 명시적으로 읽도록 정리했다.

효과:

- `@eaDir`가 스캔 대상에서 빠졌다.
- 데이터 로딩 경고가 줄었고, 평가 입력도 더 명확해졌다.

#### 2. GPU 인덱스와 실제 물리 GPU가 혼동됨

문제:

- 실행 시 `DEVICE=1`로 지정해도 `CUDA_VISIBLE_DEVICES`와 호스트의 물리 GPU 인덱스 해석이 다르게 보이는 상황이 있었다.

대응:

- launcher 스크립트에서 GPU index를 직접 UUID로 바꿔 `CUDA_VISIBLE_DEVICES`에 넣는 방식으로 수정했다.

효과:

- 이후에는 어떤 물리 GPU를 대상으로 하는지 더 명확하게 제어할 수 있게 됐다.

### 온라인 증강과 오프라인 증강의 차이

실험 중 정리한 핵심은 다음과 같다.

#### 오프라인 증강

- 사용자가 미리 flip, horizontal, noise 1% 등을 적용해 새로운 이미지 파일을 만들어 데이터셋에 포함시키는 방식
- 디스크상 데이터 개수가 실제로 늘어난다

장점:

- 어떤 증강이 들어갔는지 명확하다
- 재현성이 좋다

주의점:

- 이미 증강된 샘플이 충분히 많다면, 학습 시점에 같은 성격의 증강을 다시 적용할 경우 중복 효과가 생길 수 있다.

#### 온라인 증강

- 학습 중 각 epoch 또는 iteration에서 원본 이미지를 실시간으로 변형해 모델에 입력하는 방식
- 디스크상 데이터 수는 늘어나지 않는다
- 대신 모델은 매번 조금씩 다른 샘플을 본 것처럼 학습한다

장점:

- 적은 데이터에서 일반화 성능 개선에 도움이 될 수 있다
- 별도 파일을 대량으로 만들지 않아도 된다

주의점:

- 이미 오프라인 증강을 많이 해둔 상태라면 같은 종류의 온라인 증강은 중복될 수 있다.

### 이번 재학습에서 증강을 줄인 이유

사용자가 이미 다음 오프라인 증강을 수행한 상태였다.

- horizontal flip
- noise 1%

이 상태에서 학습 코드 안에서 다시 강한 augmentation을 걸면, 특히 아래 항목들이 중복될 가능성이 컸다.

- `fliplr`
- `mosaic`
- 큰 `scale`
- 큰 `translate`
- 강한 HSV 변화

그래서 후속 재학습에서는 온라인 증강을 보수적으로 줄였다.

현재 기본값:

- `fliplr = 0.0`
- `flipud = 0.0`
- `mosaic = 0.0`
- `mixup = 0.0`
- `copy_paste = 0.0`
- `translate = 0.03`
- `scale = 0.10`
- `hsv_h = 0.01`
- `hsv_s = 0.20`
- `hsv_v = 0.10`

즉 이번 재학습은 증강을 아예 끈 것이 아니라, 이미 만들어 둔 데이터와 겹치지 않도록 온라인 증강을 최소화한 버전이라고 보는 편이 맞다.

### 왜 dropout 대신 augmentation을 먼저 조절했는가

이 부분은 다음과 같이 정리할 수 있다.

- YOLO detection에서는 일반 분류 모델처럼 dropout을 핵심 규제로 많이 쓰지 않는다.
- 대신 보통은 data augmentation, weight decay, early stopping, 모델 크기 조절이 더 중요한 수단이다.

그래서 이번 후속 실험에서도 dropout을 추가하기보다:

1. 데이터 구성을 먼저 바로잡고
2. 오프라인과 온라인 증강의 중복을 줄이고
3. 같은 모델에서 학습 안정성과 일반화 성능을 비교하는

순서로 접근하는 것이 더 타당했다.

## 후속 실험에서 볼 핵심 포인트

현재 재학습 실험이 끝나면 다음 순서로 해석하는 것이 좋다.

1. plain training 성능 확인
   - 우리 데이터 자체 학습만으로 AP50, AP50-95가 어디까지 올라가는지 확인
2. k-fold 평균 성능 확인
   - split 편향 없이 안정적으로 좋은지 확인
3. Grounding DINO와 재비교
   - 이전에는 Grounding DINO base가 AP50과 recall에서 우세했다.
   - 재학습 후 YOLO가 그 간격을 얼마나 줄였는지 확인
4. bbox output 육안 검토
   - 수치뿐 아니라 실제 포도송이 누락과 오탐 패턴이 줄었는지 확인

## 최종 정리

이번 후속 재학습은 단순히 "모델을 다시 돌린다"는 의미가 아니다.

- 데이터 구성이 이전과 달라졌고
- test 기준이 더 명확해졌고
- 오프라인 증강과 온라인 증강의 역할을 분리했고
- 중복 증강 가능성을 줄인 상태로 다시 실험하고 있다

즉 이번 재학습은 이전의 "WGISD 기반 baseline 비교" 다음 단계로서, "우리 데이터 분포에 맞춘 YOLO 최적화"를 시작한 실험이라고 정리할 수 있다.

## 이번 실험을 하면서 느낀 점

이번 작업을 하면서 가장 크게 느낀 점은, 모델 성능 비교는 숫자만 보는 일이라기보다 "비교 기준을 얼마나 공정하게 맞췄는가"가 더 중요하다는 점이었다.

처음에는 단순히 결과표만 비교하면 될 것 같았지만, 실제로는 라벨 클래스 정리, GT 누락 확인, 평가 방식 통일, 증강 중복 여부 같은 전처리와 해석 과정이 훨씬 중요했다. 같은 모델이라도 어떤 기준으로 평가하느냐에 따라 전혀 다른 결론이 나올 수 있다는 점을 이번에 더 분명히 느꼈다.

또 하나 느낀 점은, 신입 개발자 입장에서는 성능이 좋은 모델을 바로 찾으려 하기보다 "왜 이 모델이 이런 결과를 냈는지"를 설명할 수 있어야 다음 실험도 더 잘 설계할 수 있다는 것이다. 그래서 이번 문서는 단순 결과 요약이라기보다, 앞으로 어떤 실험을 더 해야 하는지 스스로 정리해보는 과정에 더 가까웠다.

앞으로는 모델 하나를 교체하는 것보다도,

- 데이터 품질을 어떻게 관리할지
- 평가 기준을 어떻게 더 명확히 할지
- 누락과 오탐을 어떤 기준으로 해석할지

이 세 가지를 더 중심에 두고 실험을 이어가야 할 것 같다.
