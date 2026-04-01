# Fine-tuning을 위한 데이터 수집
## 목표 : 데이터 수집을 통해 YOLO에는 없는 포도송이 탐지를 위한 데이터 탐색
1. [WGISD dataset](https://github.com/thsant/wgisd)
    - 먼저 테스트 해볼 예정이고, img 사이즈가 5184 × 3456으로 크다.
    - 포도송이도 크게 나와서 효과가 좋을지는 모르겠지만 일단 오픈 데이터셋으로 제공해줘서 학습을 진행해보면서 다양한 비교를 해볼 예정이다.

    ### Dataset 예시 사진
    ||||
    | :---: | :---: | :---: |
    | <img src="https://github.com/user-attachments/assets/080e5ae3-e877-4922-b847-93207e286aa6"  width="500" height="400"/> | <img src="https://github.com/user-attachments/assets/8f438ff6-ed32-4046-a6be-363aca2b259b"  width="500" height="400"/> |<img src="https://github.com/user-attachments/assets/d252d76b-042c-4281-a754-3c4770996492"  width="500" height="400"/>|
    | <img src="https://github.com/user-attachments/assets/878b65dc-eaad-4cbf-a8e6-dc3945d655ff"  width="500" height="400"/> | <img src="https://github.com/user-attachments/assets/9da8bc00-142b-4ccf-8be6-80c7b3f1370b"  width="500" height="400"/> |<img src="https://github.com/user-attachments/assets/882f5d5c-74c5-44ef-9e0b-719305641612"  width="500" height="400"/>|
    | <img src="https://github.com/user-attachments/assets/b4222f6c-9199-49ec-a324-920182f09391"  width="500" height="400"/> | <img src="https://github.com/user-attachments/assets/b3f4a3d8-7d8f-470a-8b76-16a2e152556c"  width="500" height="400"/> |<img src="https://github.com/user-attachments/assets/208912d7-906b-46c3-b214-24b002073471"  width="500" height="400"/>|
    | <img src="https://github.com/user-attachments/assets/537e0e54-8210-4446-a2c8-9da209fee441"  width="500" height="400"/> | <img src="https://github.com/user-attachments/assets/5c3bdc04-2898-4236-9192-e3396173c234"  width="500" height="400"/> |<img src="https://github.com/user-attachments/assets/25a8374d-c8bd-415c-a756-21138a3827c3"  width="500" height="400"/>|
