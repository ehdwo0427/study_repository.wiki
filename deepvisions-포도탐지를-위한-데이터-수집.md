# Fine-tuning을 위한 데이터 수집
## 목표 : 데이터 수집을 통해 YOLO에는 없는 포도송이 탐지를 위한 데이터 탐색

## 왜 데이터 수집이 필요한가

범용 모델을 바로 적용해본 결과, 드론 이미지 환경에서는 작은 포도송이 누락이 자주 발생했습니다.
그래서 수확량 측정까지 확장하려면 포도송이 탐지에 더 맞는 데이터셋과 파인튜닝 가능성을 함께 검토할 필요가 있다고 판단했습니다.

즉, 이 문서는 단순히 데이터를 모으는 기록이 아니라 "포도송이 탐지를 더 정밀하게 만들기 위한 다음 단계"를 정리한 자료입니다.

## 왜 파인튜닝까지 보려고 했는가

- 범용 모델은 빠른 검증에는 좋지만, 포도송이처럼 도메인 특화 객체에는 한계가 있을 수 있다.
- 수확량 측정으로 확장하려면 단순 탐지 여부보다 개수와 위치 정확도가 더 중요하다.
- 따라서 포도송이 데이터셋을 기반으로 모델을 더 맞춤형으로 학습시키는 방향을 함께 검토하고 있다.

## 파인튜닝 도입 시 예상 문제점

- 라벨 품질이 낮으면 오히려 탐지 성능이 불안정해질 수 있다.
- 데이터셋 도메인과 실제 드론 촬영 환경 차이가 크면 일반화가 잘 안 될 수 있다.
- 학습 비용과 실험 반복 비용이 커져 검증 속도가 느려질 수 있다.
- 데이터가 충분하지 않으면 특정 각도나 배경에만 강한 모델이 될 위험이 있다.

## 현재 보고 있는 기준

- 실제 포도송이 탐지에 도움이 되는 데이터인가
- 이미지 해상도와 객체 크기가 드론 촬영 환경과 어느 정도 맞는가
- 추후 라벨링 기준이나 파인튜닝 실험으로 이어질 수 있는가

## 비슷한 접근과 비교

| 접근 | 왜 고려했는가 | 장점 | 한계 |
| :--- | :--- | :--- | :--- |
| 범용 detector 그대로 사용 | 가장 빠르게 시작할 수 있어서 | 즉시 테스트 가능 | 도메인 특화 객체 정밀도에 한계가 있다 |
| 공개 데이터셋 기반 파인튜닝 | 초기 학습 기준선을 만들기 위해 | 빠르게 비교 가능한 학습 실험이 가능하다 | 실제 환경과 데이터 차이가 날 수 있다 |
| 직접 데이터 수집 및 라벨링 | 실제 운영 환경에 맞추기 위해 | 현장 데이터에 최적화 가능 | 시간과 비용이 많이 든다 |

현재는 공개 데이터셋으로 먼저 기준선을 만들고, 필요하면 실제 촬영 데이터로 확장하는 순서가 현실적이라고 보고 있습니다.

1. [WGISD dataset](https://github.com/thsant/wgisd)
    - 먼저 테스트 해볼 예정이고, img 사이즈가 5184 × 3456으로 크다.
    - 포도송이도 비교적 크게 나와서 실제 드론 환경과 완전히 같지는 않을 수 있다.
    - 그럼에도 오픈 데이터셋으로 제공되기 때문에, 초기 파인튜닝 테스트와 비교 실험용 기준선으로 활용하기 좋다고 봤다.
    - 이후에는 이 데이터셋 결과를 바탕으로 실제 촬영 데이터와 차이를 비교해볼 수 있다.
    - 즉, 바로 정답 데이터셋이라고 보기보다는 첫 번째 기준선 데이터셋에 가깝다고 판단했다.

    ### Dataset 예시 사진
    ||||
    | :---: | :---: | :---: |
    | <img src="https://github.com/user-attachments/assets/080e5ae3-e877-4922-b847-93207e286aa6"  width="400" height="300"/> | <img src="https://github.com/user-attachments/assets/8f438ff6-ed32-4046-a6be-363aca2b259b"  width="400" height="300"/> |<img src="https://github.com/user-attachments/assets/d252d76b-042c-4281-a754-3c4770996492"  width="400" height="300"/>|
    | <img src="https://github.com/user-attachments/assets/878b65dc-eaad-4cbf-a8e6-dc3945d655ff"  width="400" height="300"/> | <img src="https://github.com/user-attachments/assets/9da8bc00-142b-4ccf-8be6-80c7b3f1370b"  width="400" height="300"/> |<img src="https://github.com/user-attachments/assets/882f5d5c-74c5-44ef-9e0b-719305641612"  width="400" height="300"/>|
    | <img src="https://github.com/user-attachments/assets/b4222f6c-9199-49ec-a324-920182f09391"  width="400" height="300"/> | <img src="https://github.com/user-attachments/assets/b3f4a3d8-7d8f-470a-8b76-16a2e152556c"  width="400" height="300"/> |<img src="https://github.com/user-attachments/assets/208912d7-906b-46c3-b214-24b002073471"  width="400" height="300"/>|
    | <img src="https://github.com/user-attachments/assets/537e0e54-8210-4446-a2c8-9da209fee441"  width="400" height="300"/> | <img src="https://github.com/user-attachments/assets/5c3bdc04-2898-4236-9192-e3396173c234"  width="400" height="300"/> |<img src="https://github.com/user-attachments/assets/25a8374d-c8bd-415c-a756-21138a3827c3"  width="400" height="300"/>|

## 현재 정리

- 범용 탐지만으로 부족했던 부분을 보완하기 위해 데이터셋 기반 접근을 검토하고 있다.
- 데이터 수집과 파인튜닝 준비는 병해충 탐지 자체뿐 아니라, 이후 포도송이 개수 기반 수확량 측정 정확도를 높이기 위한 기반 작업이다.
