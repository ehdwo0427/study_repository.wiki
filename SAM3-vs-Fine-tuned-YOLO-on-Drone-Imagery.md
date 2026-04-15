# SAM3 vs Fine-tuned YOLO on Drone Imagery

작성일: 2026-04-15

## 문서 역할

- 이 문서는 이전 YOLO fine-tuning 실험과 Grounding DINO 비교 이후, **foundation segmentation 모델(SAM3)이 도메인 fine-tuned detector를 대체할 수 있는지** 정량 검증한 실험 기록이다.
- 문서 흐름상 [Grounding DINO vs YOLO Top3 비교 요약](deepvisions-grounding_dino_vs_yolo_summary_20260407) 다음에 읽는 문서다.

## 한눈에 보기

- SAM3 zero-shot은 **recall 천장이 매우 높지만(0.72)** precision과 localization이 약함
- Fine-tuned YOLO는 종합 지표(AP50, mAP50-95)에서 우세
- 두 모델의 **약점이 정확히 반대**라서 단독 대체보다 **앙상블/pseudo-label 활용**이 합리적
- SAM3는 bbox-prompt mask 라벨러로서는 매우 강력 (predicted IoU 평균 0.85)

---

## 왜 이 실험을 했는가

이전 실험들을 거치면서 YOLO fine-tuning의 recall이 정체 구간에 들어섰다. `original_only` variant가 P 0.682 / R 0.520 / mAP50 0.576으로 best였지만, recall을 더 끌어올리기 위한 다음 방향이 필요했다.

이때 SAM3 같은 foundation segmentation 모델이 주목받고 있었고, "foundation 모델이 강력하다"는 일반적인 주장이 우리의 **소수 라벨 + 특이 도메인(드론 항공 촬영)** 조건에서도 성립하는지 직접 확인하고 싶었다.

확인하고 싶었던 핵심 질문은 두 가지였다.

- SAM3가 fine-tune YOLO를 **대체**할 수 있는 수준인가
- 대체가 아니라면 **보조 도구로는 어떤 역할**을 할 수 있는가

성립한다면 fine-tuning 경로를 일부 또는 전부 폐기하고 SAM3 기반으로 전환할 수 있고, 성립하지 않으면 fine-tune YOLO 경로를 유지하면서 SAM3는 보조 도구로만 활용하면 된다.

---

## 도메인과 학습 자원

### 도메인
- 항공 드론으로 촬영한 과수원(포도) 영상에서 **포도송이(grape bunch)를 탐지/분할**
- 도메인 특성:
  - 원거리 촬영 → 객체가 작고 다수
  - 잎/줄기/그림자에 의한 occlusion 빈번
  - 조도 변화 큼

### 학습 자원
- 도메인 라벨링된 드론 이미지: train 73 / val 21 / test 31장
- 객체(GT bbox) 총 ~256개 (test split 기준)
- 보조: 다른 도메인의 공개 포도 데이터셋(WGISD 등)으로 1차 pretrain → 드론 데이터로 fine-tune

### 학습 진행 상황 (이번 실험 직전)
- Stage-1: WGISD pretrain (YOLOv8m, imgsz 1792)
- Stage-2: 드론 fine-tune 4가지 variant (original_only, original+tiled, tile1536, overlap30)
- **Best**: `original_only` — P 0.682 / R 0.520 / mAP50 0.576 / mAP50-95 0.257
- 정체 구간 진입 → 다음 고도화 방향 탐색 필요

---

## 실험 설계

이번 실험은 세 단계로 나눠서 진행했다. 처음부터 정량 비교를 하기보다, SAM3가 우리 도메인에서 어떤 수준으로 동작하는지 정성적으로 먼저 확인한 뒤 정량 평가로 넘어가는 순서를 택했다.

### 1단계: Bbox-prompt mask 품질 확인 (정성)

- **목적**: 기존 bbox 라벨을 SAM3가 얼마나 깨끗한 mask로 변환하는지 확인 (segmentation 학습 재료로서의 적합성)
- **방법**:
  1. drone train 5장 샘플
  2. 각 GT bbox를 SAM3 `InteractiveImagePredictor`의 box prompt로 전달
  3. 반환된 mask의 predicted IoU 점수 + 시각 검수
- **API**:
  ```python
  from sam3.model_builder import build_sam3_image_model
  from sam3.model.sam3_image_processor import Sam3Processor
  model = build_sam3_image_model(enable_inst_interactivity=True)
  processor = Sam3Processor(model)
  state = processor.set_image(img)
  masks, scores, _ = model.predict_inst(
      state, point_coords=None, point_labels=None,
      box=boxes_xyxy, multimask_output=False,
  )
  ```

### 2단계: Text-prompt detection 확인 (정성)

- **목적**: SAM3가 **bbox 없이도** 송이를 스스로 찾아내는지 확인
- **방법**:
  1. 동일 5장 (seed 고정)
  2. `processor.set_text_prompt(state, prompt="grape bunch")` 단독 실행
  3. 결과 박스/마스크 vs GT 비교
- **시각화**: GT / text-prompt detections / bbox-prompt mask 의 3-panel 합성

### 3단계: Text-prompt 정량 평가 (head-to-head)

- **목적**: SAM3 자체 detection을 fine-tune YOLO와 **같은 지표로 직접 비교**
- **방법**:
  1. test split 31장 전체에 SAM3 text-prompt 적용
  2. self-implemented COCO-style AP (101-point interpolation)
  3. IoU=0.5 단일 + 0.5:0.95 평균
  4. confidence threshold 5단계 sweep으로 P/R 곡선 추정

---

## 결과

### Bbox-prompt mask 품질

- 40개 GT bbox 모두 mask 생성 성공
- SAM3 predicted IoU **평균 0.85** (최저 0.71)
- 가려진 송이, 작은 송이, 과밀 cluster 모두 동작
- **결론: bbox만 주어지면 SAM3는 mask 라벨러로서 매우 강력**

### Text-prompt detection 정성 (5장)

| GT 박스 수 | SAM3 text-prompt 검출 수 | 비율 |
|---|---|---|
| 6 | 16 | 2.7× |
| 3 | 9 | 3.0× |
| 6 | 19 | 3.2× |
| 23 | 27 | 1.2× |
| 2 | 2 | 1.0× |

SAM3가 GT보다 평균 **2~3배 많이** 잡았다. 라벨 누락(annotator miss) 보완일 수도 있고, false positive 폭발일 수도 있어서 정량 평가가 필수적이었다.

### 정량 head-to-head (test split, 31장 / GT 256 boxes)

| Model | P | R | mAP50 | mAP50-95 |
|---|---|---|---|---|
| **YOLO original_only** (best FT) | **0.682** | 0.520 | **0.576** | **0.257** |
| YOLO original+tiled | 0.735 | 0.391 | 0.565 | 0.242 |
| YOLO tile-variant A | 0.641 | 0.398 | 0.508 | 0.231 |
| YOLO tile-variant B | 0.674 | 0.320 | 0.490 | 0.234 |
| **SAM3 text-prompt (zero-shot)** | 0.475 @conf0.5 | 0.629 @conf0.5 | 0.512 | 0.190 |

### SAM3 confidence sweep (IoU=0.5)

| conf | P | R | TP | FP | FN |
|---|---|---|---|---|---|
| 0.30 | 0.355 | **0.723** | 185 | 336 | 71 |
| 0.40 | 0.411 | 0.668 | 171 | 245 | 85 |
| 0.50 | 0.475 | 0.629 | 161 | 178 | 95 |
| 0.60 | 0.608 | 0.539 | 138 | 89 | 118 |
| 0.70 | **0.675** | 0.301 | 77 | 37 | 179 |

---

## 결과 해석

### 종합 지표에서는 fine-tune YOLO가 우세

AP50 기준 YOLO `original_only`가 0.576으로 SAM3 text-prompt의 0.512보다 높았다. mAP50-95에서는 YOLO 0.257 vs SAM3 0.190으로 격차가 더 벌어졌다. localization 품질에서 SAM3가 YOLO 대비 **26% 낮은** 수치를 보였는데, 이는 이전 Grounding DINO 비교에서 관찰했던 패턴과 동일하다.

### Recall 천장은 SAM3가 압도적

confidence threshold를 내리면 SAM3의 recall은 0.723까지 올라간다. YOLO의 어떤 variant도 recall 0.6대에 도달하지 못했다는 점과 비교하면 큰 차이다. threshold sweep을 하지 않고 conf=0.5 결과만 봤다면 이 차이를 놓쳤을 것이다.

### 왜 "foundation = 항상 강함"이라는 직관이 빗나갔나

1. **도메인 specificity**: SAM3는 "grape bunch"라는 텍스트에 일반적 visual concept을 매칭하지만, 항공 드론 시점의 작은 송이를 정확히 분리하는 prior가 약했다
2. **GT 정의의 미묘함**: annotator 기준(어디까지를 "1개 송이"로 볼지)이 모델 prior와 달랐다. SAM3는 cluster를 sub-bunch로 분해하거나 잎으로 가려진 부분을 별도로 잡아 FP로 채점됐다
3. **Box tightness**: foundation 모델은 일반적으로 "conservative bounding"을 학습하지 않아 mAP50-95(strict IoU)에서 손해를 봤다

### 두 모델의 약점이 정확히 반대

| | Precision | Recall | Localization |
|---|---|---|---|
| YOLO (FT) | 강함 | 약함 | 강함 |
| SAM3 (zero-shot) | 약함 | 강함 | 약함 |

이전 Grounding DINO vs YOLO 비교에서도 비슷한 패턴이 나타났었다. foundation 계열 모델은 recall은 좋지만 precision과 localization에서 약하고, fine-tuned YOLO는 그 반대인 경향이 이번에도 재확인됐다.

---

## 다음 단계

### 채택

1. **WBF 앙상블** (최우선)
   - YOLO 예측 (precision source) + SAM3 high-conf 예측 (recall source) → Weighted Box Fusion
   - 구현 비용 낮음, 빠른 검증 가능
2. **SAM3 pseudo-labeling**
   - SAM3 conf ≥ 0.6 박스를 새 라벨로 추가 → YOLO re-FT
   - YOLO recall 천장 끌어올리기 시도
3. **YOLOv8-seg fine-tune (SAM3 mask 활용)**
   - bbox-prompt mask QA에서 IoU 0.85 검증됨
   - mAP50-95(=localization) 병목 해결 목적

### 보류 / 폐기

- **SAM3 단독 사용**: zero-shot 수치가 이미 fine-tune YOLO 아래. conf 튜닝만으로는 한계
- **SAM3 fine-tune**: 3B 파라미터 모델을 73장으로 튜닝하는 건 risk 큼. 출발점이 YOLO 아래라 reward/cost 불리
- **SAHI**: 이전 시도에서 slice=640 조건 baseline 이하. 모델 자체 recall이 병목인 단계에서는 효과 약함

---

## 사용한 도구/환경

- 모델
  - SAM3 (text + box prompt 둘 다 지원하는 image predictor)
  - YOLOv8m (Ultralytics)
- 평가
  - 자체 구현 COCO-style AP (101-point interp)
  - greedy IoU matching, single-class
- 인프라
  - SAM3 bf16 autocast on CUDA, inference_mode
  - 73장 train으로는 SAM3 fine-tune은 시도하지 않음 (overfit 우려)

---

## 한계

- test split이 31장으로 작음 → 통계적 신뢰구간 좁지 않을 가능성
- text prompt를 `"grape bunch"` 단일로만 시험. `"cluster of grapes"`, `"bunch of grapes hanging on vine"` 등 prompt engineering 여지 남음
- SAM3 confidence threshold를 0.3~0.7 5단계만 sweep. 더 세밀하게(0.05 step) 보면 sweet spot 다를 수 있음
- WBF 앙상블 결과는 아직 측정 전 — 위 분석은 "expected to help" 수준이지 검증 완료가 아님

---

## 이번 실험을 하면서 느낀 점

이번 실험에서 가장 크게 느낀 점은, foundation 모델의 "강함"이라는 말이 어떤 지표에서 강한지를 분리해서 봐야 한다는 것이었다.

AP50만 비교하면 "비슷한데?"라는 결론이 나올 수 있지만, mAP50-95까지 보면 localization 품질의 차이가 뚜렷하게 드러났다. Precision과 Recall을 분리해서 보면 각 모델의 강점과 약점이 훨씬 명확해졌다. 특히 threshold sweep 없이 단일 conf=0.5 결과만 봤다면 "SAM3의 recall 천장이 YOLO보다 훨씬 높다"는 본질적인 차이를 놓쳤을 것이다.

또 하나 중요하게 느낀 것은, "많이 잡는다"와 "잘 잡는다"는 전혀 다르다는 점이다. 정성 평가에서 SAM3가 GT보다 2~3배 많은 박스를 검출했을 때, 처음에는 "SAM3가 더 잘 찾는 것 같다"는 직관이 들었다. 하지만 정량 평가를 해보니 그 중 상당수가 FP였다. 정성 평가와 정량 평가를 둘 다 거치지 않았다면 잘못된 판단으로 이어졌을 것이다.

결과적으로 두 모델의 약점이 정확히 반대라는 사실이 이번 실험의 가장 큰 수확이었다. 같은 약점을 가진 두 모델을 앙상블하면 효과가 미미하지만, 반대 약점일 때는 보완 효과가 기대된다. 이것이 다음 단계로 WBF 앙상블을 최우선으로 잡은 근거다.

---

## 다음에 이어서 볼 문서

이 문서의 이전 문맥:
- [포도 수확량 예측 프로젝트](grape_bunch_detection)
- [YOLO Baseline Top3 비교 요약](deepvisions-yolo_baseline_top3_summary_20260406)
- [Grounding DINO vs YOLO Top3 비교 요약](deepvisions-grounding_dino_vs_yolo_summary_20260407)
