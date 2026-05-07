# 포도밭 야생동물 침입 탐지 — Raspberry Pi 4 엣지 배포

작성일: 2026-05-06 (진행 중)

## 문서 역할

포도밭 침입 야생동물(노루·멧돼지·오소리·너구리·조류) 탐지 모델을 **학습 → 변환 → 라즈베리파이 4에서 실시간 운용**까지 가져가는 과정의 기록. 결과 숫자보다 **"왜 이 길로 갔고, 어디서 안 됐고, 어떻게 우회했는가"** 에 무게.

> 회사 프로젝트(deepvisions)지만 개인 학습 관점에서 정리. 코드/데이터는 [vineyard-wildlife-guard 레포](https://github.com/deepvisions-tech/vineyard-wildlife-guard) 참조.

## 한 줄 요약

YOLO11n으로 5종 multi-class fine-tune → 라즈베리파이 4 + ncnn FP16 + imgsz=320으로 **8.81 FPS 실시간 검출 성공**. ONNX INT8 양자화는 onnxruntime ARM 한계로 **640에서 완전 실패(detection 0건)** → ncnn FP16이 현재 시점 베스트 deployment 조합으로 확정.

## 한눈에 보기

| 항목 | 값 |
|---|---|
| 타깃 디바이스 | Raspberry Pi 4 Model B, Cortex-A72 4코어 @ 1.8GHz, 4GB RAM, CPU-only |
| 학습 모델 | YOLO11n (Ultralytics 8.4.32, COCO pretrained 시작) |
| 학습 데이터 | 한국도로공사 EX 생태통로 모니터링 5종 × 5,000장 ≈ **24,844장** (조류 156장 누락) |
| Split | 70/20/10 train/val/test, seed=42 (종별 독립 split → 합집합) |
| 배포 백엔드 | **ncnn FP16** (Tencent의 ARM-최적화 추론 런타임) |
| **데모 권장 조합** | yolo11n_multiclass_320 → ncnn FP16 + imgsz=320 |
| 달성 성능 | RPi 4에서 **mAP50-95 0.684, FPS 8.81 (live camera)** |

## 어디서 들어와서 어디로 이어지나

| 순서 | 단계 | 핵심 결정 |
|---|---|---|
| 1 | 데이터 수집·통합 | EX 포털 5개 datasetId → 통합 split 자동화 스크립트 |
| 2 | 학습 (320 + 640) | imgsz 두 개 병렬 학습 (RPi 호환성 vs 정확도) |
| 3 | RPi에서 ncnn FP16 변환 + 평가 | torch CPU 대비 3.6× 속도, 정확도 손실 \~0% |
| 4 | INT8 양자화 시도 | v1·v2 모두 망가짐 — 진단 후 보류 결정 |
| 5 | Cross-imgsz (640t→320i) | 거의 동일 → 별 이득 없음 |
| 6 | Multi-scale 학습 시도 | torch+ultralytics 호환성 버그로 보류 |
| 7 | **카메라 실시간 MVP** | picamera2 → 추론 → 박스 영상 + 텍스트 로그 |
| 8 | 다음: 카메라 통합·1시간 안정성·실증 | 데모 D-day 준비 |

---

## 시스템 의사결정 — "왜 이 길?"

### 왜 라즈베리파이 4인가

대안 후보:
- Jetson Orin Nano (NVIDIA TensorRT, 빠름) — 가격 4~6배, 다른 SW 스택, 데모 일정 무리
- RPi 5 (A76, 2~3배 빠름) — 다음 분기 업그레이드 카드로 보류
- Orange Pi 5 (RK3588 + NPU) — 강력하지만 RKNN 학습 곡선

선택 이유: **이미 보유 중**, 데모까지 시간 짧음, 5 FPS 목표가 4코어 A72로 닿을 수 있음을 1단계에서 검증함. 향후 더 무거워지면 그때 업그레이드.

### 왜 YOLO11n인가

대안: YOLO11s/m (정확도 ↑), MegaDetector(생태 특화), Grounding DINO(zero-shot).

선택 이유: 5 FPS 제약 + 단일 종 → 다종 → 데모로 가는 fast-iteration 사이클에 가장 가벼움. 더 큰 모델은 정확도 한계 도달 후 bench replace 카드.

### 왜 ncnn FP16 (← onnx FP32 / TFLite / TensorRT 아님)

| 후보 | RPi 4에서 가능? | 실측 성능 (yolo11n imgsz 320) |
|---|---|---|
| torch CPU `.pt` | 가능 | 3.09 FPS, mAP 0.691 |
| onnxruntime CPU FP32 | 가능 | 8.98 FPS, mAP 0.684 |
| **ncnn FP16** | 가능 | **10.03 FPS, mAP 0.684** |
| onnxruntime INT8 | 가능 | 18.54 FPS, **mAP 0.473 (망가짐)** |
| TensorRT | ❌ NVIDIA-only | — |
| TFLite INT8 | ❌ tflite-runtime이 RPi Python 3.13 미지원 | — |

ncnn은 ARM NEON 직접 튜닝 + Vulkan 옵션, Tencent 모바일 비전팀에서 지속 유지보수. 우리 케이스에 정확히 맞음.

### 왜 imgsz=320 (← 640 아님)

| imgsz | RPi 4 FPS | mAP50-95 |
|---|---|---|
| 320 | 10.03 | 0.684 |
| 640 | 2.34 | 0.772 |

640 정확도가 +9%p 좋지만 FPS 절반 이하 → 실시간 도메인에서 320이 정답. **포도밭 침입 탐지에서 진짜 잡으려는 건 5\~30m 가까이 다가오는 중·대형 포유류** — 화면의 5~30%를 차지하는 객체라 320으로 충분히 잡힘. 작은 새가 멀리 있는 건 알림 보낼 필요도 없음.

대신 같은 가중치로 imgsz=640 평가도 보존해서 **"오프라인 정밀 분석"** 모드로 옵션화.

---

## 양자화 트러블슈팅 — "왜 INT8이 망가졌나"

이 프로젝트의 가장 흥미로운 학습.

### 시도 1 — onnxruntime quantize_static, naive

```
quantize_static(input.onnx, int8.onnx, calib_reader,
                quant_format=QDQ, weight_type=QInt8, activation_type=QInt8,
                calibrate_method=MinMax)
```
**결과**:
- 320: mAP50-95 0.684 → **0.473 (-31%p)**
- 640: mAP50-95 0.772 → **0.000 (완전 실패, detection 0건)**

### 진단 — 4가지 원인 후보

1. **Calibration 전처리 ≠ 추론 전처리**
   - calibration: PIL → resize(320, 320) → /255 (squash)
   - 추론(ultralytics): letterbox padding → /255 (aspect ratio 보존)
   - → activation 분포 mismatch → quantization scale 잘못 잡힘

2. **YOLO detection head 양자화 민감도**
   - 마지막 sigmoid·exp·anchor decode가 INT8로 잘 안 표현됨
   - 작은 confidence 값이 INT8 quantization 후 0으로 뭉개짐

3. **Activation per-tensor**
   - onnxruntime은 weights per_channel은 지원, activations는 per_tensor만
   - YOLO의 multi-scale feature pyramid는 layer별 분포 편차 커서 per-tensor로 묶으면 손실 큼

4. **MinMax calibration의 outlier 민감성**
   - 한 개의 큰 activation이 전체 quantization range를 망침

### 시도 2 — v2 레시피로 셋 다 동시 수정

```python
quantize_static(...,
    nodes_to_exclude=[last 6 conv nodes],   # detection head 제외
    calibrate_method=Percentile,            # outlier robust
    # calibration reader도 letterbox 적용
)
```

**결과**:
- 320: 0.473 → **0.545 (+7%p, 부분 개선)**
- 640: 여전히 **0.000 (완전 실패)**

### 결론 — onnxruntime ARM의 큰 feature map INT8 처리 한계

640 imgsz의 더 큰 activation map에서 INT8 quantization이 안정적으로 표현되지 않는 onnxruntime ARM EP의 구조적 한계로 추정. 우리 환경(RPi 4 + Python 3.13 + onnxruntime 1.24)에서는 **현 시점 onnxruntime INT8을 deployment에 사용 불가**.

**대안 트랙(보류 중)**:
- ncnn INT8: `ncnn2table` + `ncnn2int8` 시스템 바이너리 컴파일 필요 (1~2일 셋업, 실증 직전엔 무리)
- TFLite INT8: tflite-runtime이 RPi Python 3.13에 없음
- 양자화 인지 학습(QAT): 재학습 필요, 일정 압박

**현재 결정**: ncnn FP16이 5 FPS 목표를 +96% 헤드룸으로 통과 → INT8 안 가도 됨. 정확도 손실 0% > 속도 +85% trade-off는 받아들이지 않음.

---

## RPi 4 운용 트러블슈팅 — 실제로 부딪힌 것들

| 문제 | 원인 | 대응 |
|---|---|---|
| **재부팅 2회** (vali·양자화 도중) | CPU 풀로드 + 쿨링 부재 → 82°C → thermal shutdown | 외부 선풍기 임시 적용으로 38°C 유지, 액티브 쿨러 발주 |
| `/tmp` 스크립트 날아감 | tmpfs 재부팅 시 휘발 | 영구 디스크에 로그 + 스크립트 idempotent화 (resume) |
| SSH 끊김 시 작업 중단 | nohup 미사용 | `nohup` + 기록 영구화로 SSH 의존 제거 |
| 라우터 외부 포트 forwarding 안 됨 | KT 회선 + 이중 NAT 가능성 | Tailscale 권장으로 정리 (포트포워딩 X) |
| 카메라 실내 false positive | bird 클래스가 선풍기를 새로 인식 | conf 임계값 0.5→0.7 + 클래스별 임계값 + 시간 일관성 필터 카드로 정리 |

---

## 카메라 실시간 MVP

### 산출물

`scripts/realtime_camera_detection.py` — picamera2 → ncnn 추론 → annotated MP4 + 텍스트 로그 + JSON 통계

검출 시 콘솔 실시간 출력:
```
[DETECT f12 t= 1.05s] roe_deer   conf=0.823 bbox=[145,80,512,440]
```

TSV 로그 (`*.detections.log`):
```
# frame  t_sec  class  conf  x1  y1  x2  y2
12       1.05   roe_deer  0.823  145  80   512  440
```

### 라이브 측정

| 환경 | FPS | 추론 mean ms | 검출 |
|---|---|---|---|
| 서버실 천장 (단색) | 8.81 | 100.8 | 0건 (예상) |
| 서버실 + 선풍기 시야 | 7.73 | 115.3 | 111건 (96% 프레임, **bird FP**) |

**의의**: 학습 시점 mAP보다 현장 deploy 환경에서의 **false positive 패턴**이 드러남. 데이터셋이 야외 IR 카메라트랩 위주라 실내 인공물에 일반화 약함을 측정으로 확인.

---

## 회고 — 내가 배운 것

### 1. 양자화는 "한 줄 변환"이 아니다

처음엔 `int8=True` 한 줄이면 끝일 거라 가정. 실제로:
- ultralytics는 `format='ncnn'` + `int8=True` 미지원
- onnxruntime quantize_static은 calibration 전처리·head exclusion·calibration method를 다 챙겨야 작동
- 그마저도 큰 imgsz에선 ARM EP 한계로 망가짐

**교훈**: 추론 백엔드별 양자화 도구 성숙도가 천차만별. 프로덕션 양자화는 framework 레벨이 아니라 **runtime 레벨에서 정해짐**.

### 2. 학습 인프라보다 "엣지 운용 인프라"가 진짜 어렵다

Dev에서 GPU 두 개로 학습은 4시간이면 끝. 그런데 RPi에 옮기는 순간:
- 발열·재부팅·SD 카드 휘발성 → 작업 자체가 깨질 수 있음
- SSH 세션 의존 → 끊기면 학습/평가 중단
- 외부 접속 (집에서 작업) → 라우터·ISP 정책

**교훈**: 엣지 ML은 모델 정확도 90%가 아니라 **"모델이 1시간 동안 안 죽고 잘 도는가"** 에서 승부 남.

### 3. dev에서 변환하고 엣지엔 산출물만 보내는 게 정답

INT8 calibration을 RPi에서 하다가 OOM 의심으로 재부팅됨. **dev(64GB RAM, i9 18코어)에서 변환하고 portable한 ONNX/ncnn 파일만 RPi로 SCP하니** 안정적이고 10배 빠름.

**교훈**: 엣지 디바이스의 역할은 **추론 실행**, 변환·양자화·캘리브레이션은 dev에서. ONNX·ncnn은 portable이라 어디서 만들든 결과 동일.

### 4. "왜 이 결정을 했는가"의 흔적이 가장 가치 있는 자산

이 프로젝트에서 토글식 노션 페이지 + 마크다운 진행 기록을 매 단계 남김. 며칠 후 다시 보면 "그때 왜 이렇게 했지?" 답이 바로 나옴. **기록 = 미래의 나에게 보내는 디버그 메시지**.

---

## 포트폴리오 관점 — 어디가 가치 있는가

이 프로젝트가 보여줄 수 있는 것:

### Hard skills

- **엣지 ML 배포 전체 사이클** — 학습 → 변환 → 양자화 → 디바이스 운용 → 카메라 통합 (드문 풀스택 경험)
- **모델 양자화 실전** — INT8이 망가질 때 진단·우회 (FP16 대안 선택의 근거)
- **ncnn / onnxruntime / pnnx 같은 ARM 추론 런타임 다룬 경험**
- **YOLO multi-class fine-tune + 종별 mAP 분석**
- **PiCamera2 실시간 캡처 + OpenCV annotation pipeline**

### Soft skills (의사결정 사고)

- **트레이드오프 명시화** — 정확도 vs 속도 vs 발열 vs 비용 → 정량적 비교표 + 최종 결정 근거
- **실패에서 패턴 추출** — INT8 망가짐을 "안 됐다"가 아니라 4가지 원인으로 진단
- **현장 운용 위험 선제 식별** — 발열·재부팅·외부 접속·false positive 등 모델 외 변수
- **단계별 의사결정 기록** — Notion 토글식 작업 일지로 시간순 추적 가능

### 면접·이력서에서 강조할 만한 한 줄

> "Raspberry Pi 4 + Cortex-A72 CPU-only 제약에서 5종 야생동물 탐지 모델을 ncnn FP16으로 변환·배포하여 단일 이미지 추론 100ms (10 FPS) 달성. INT8 양자화 시도 → 큰 activation map의 onnxruntime ARM EP 한계로 망가짐 진단 후 FP16 유지 결정으로 정확도 손실 0%."

### 정량 결과 (이력서/포트폴리오에 적기 좋은 숫자)

- 5-class 학습 데이터 24,844장 (자동 split 파이프라인)
- yolo11n multi-class test mAP50-95: 0.684 (320) / 0.787 (640)
- RPi 4 단일 이미지 추론 평균 100ms / 10 FPS
- 라이브 카메라 8.81 FPS (target 5 FPS +76% 헤드룸)
- 모델 크기 5.1 MB (ncnn FP16, .bin + .param)
- 메모리 풋프린트 \~600 MB (RPi 4 4GB에 여유)

---

## 다음 단계

- conf 임계값 튜닝 + 클래스별 임계값 옵션 추가
- 1시간 연속 안정성 테스트 (액티브 쿨러 도착 후)
- 모션 게이트 도입 (평균 부하 절반 이하)
- 카메라 통합 + 알림 시스템 (Slack/webhook)
- 데모 D-day 환경에서 실제 동물 사진(또는 실 환경) 검증
- (분기 후속) RPi 5 / Hailo-8L NPU / Jetson Orin Nano 비교 실험
- (분기 후속) ncnn INT8 시스템 바이너리 컴파일 트랙

---

## 관련 자료

- 코드 레포: [github.com/deepvisions-tech/vineyard-wildlife-guard](https://github.com/deepvisions-tech/vineyard-wildlife-guard) (브랜치: `feat/roe-deer-training`)
- Notion 작업 일지: 사내 모델 개발 페이지 (회사 워크스페이스)
- 데이터 출처: [한국도로공사 EX 포털](https://data.ex.co.kr/) datasetId 868·870·872·867·873
- 사용 라이브러리: ultralytics 8.4.32 / 8.4.36, onnxruntime 1.24.4, ncnn 1.0.20260114, picamera2

---

## 다른 프로젝트와의 차이

이전 [드론 포도송이 탐지](Drone-Detection-Progression-2026-04) 프로젝트가 **데이터 적은 환경에서 정확도 짜내기** 였다면, 이 프로젝트는 **충분한 데이터 + 엣지 디바이스 제약** 트랙. 두 프로젝트가 합쳐지면 "필드 ML 시스템 풀스택" 경험이 됨.
