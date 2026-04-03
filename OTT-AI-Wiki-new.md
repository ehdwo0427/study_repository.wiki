# 🔬 OnTheTop AI 개발 기록

> 📖 [프로젝트 소개로 돌아가기](OnTheTop) | 🏠 [Wiki 홈으로](Home)

프로젝트 진행 중 모델 선정부터 성능 최적화까지의 **AI 기술 결정 과정**을 기록합니다.

---

## 📋 빠른 네비게이션

- **🕐 [개발 타임라인](#-개발-일정)**: 날짜별 실험 기록
- **🏗️ [AI 백엔드 설계](#-api-설계)** : 모델 서빙 아키텍처
- **📊 [프로젝트 마일스톤](#-프로젝트-마일스톤)** : 단계별 목표 및 성과

---

## 🕐 개발 일정

| 기간 | 주요 작업 |
|------|-------------|
| 04/14 | [DeepSeek Janus pro 7b 성능 테스트](https://github.com/ehdwo0427/study_repository/wiki/25-04-14_AI) |
| 04/15 | [API 설계](#api-설계) |
| 04/16 | [HiDeream 모델 성능 테스트](https://github.com/ehdwo0427/study_repository/wiki/AI_hideream%E2%80%90I1%E2%80%90Full-모델-성능-평가) |
| 04/17 | [Naver Shopping API 설계](https://github.com/ehdwo0427/study_repository/wiki/AI_NaverShopping_API) |
| 04/21 | [CNN 모델 성능 점검](https://github.com/ehdwo0427/study_repository/wiki/AI_CNN-모델-성능-점검) |
| 04/22 | [SDXL LoRA 테스트](https://github.com/ehdwo0427/study_repository/wiki/DALL%E2%80%90E3관련-SDXL-LoRA-테스트) |
| 04/27 | [LoRA 예비 테스트](https://github.com/ehdwo0427/study_repository/wiki/AI_Image_generated_test) |
| 04/29 | [3종 LoRA 비교 테스트](https://github.com/ehdwo0427/study_repository/wiki/AI_LoRA_3종-test) |
| 05/01 | [CNN Local 테스트](https://github.com/ehdwo0427/study_repository/wiki/AI_CNN-Local-test) |
| 05/02 | [SAM 2.1 테스트](https://github.com/ehdwo0427/study_repository/wiki/AI_SAM_test) |
| 05/03 | [img2txt-GPT-4o-SDXL](https://github.com/ehdwo0427/study_repository/wiki/img2txt---GPT-4o---SDXL-파인튜닝-버전) |
| 05/06 | [프롬프트 엔지니어링](https://github.com/ehdwo0427/study_repository/wiki/프롬프트-엔지니어링-테스트) |
| 05/11 | [트러블슈팅 & 버전업](https://github.com/ehdwo0427/study_repository/wiki/img2txt-전반적인-트러블슈팅과-버전업) |
| 05/15 | [Grounding DINO + SAM2](https://github.com/ehdwo0427/study_repository/wiki/AI_Grounded-with-SAM2) |
| 05/19 | [SDXL Inpainting + SAM2](https://github.com/ehdwo0427/study_repository/wiki/AI_SDXL_inpainting_with_GroundedSAM2) |
| 05/21 | [SDXL-SAM 호환성](https://github.com/ehdwo0427/study_repository/wiki/AI_SDXL-SAM) |
| 05/22 | [마스크 품질 최적화](https://github.com/ehdwo0427/study_repository/wiki/AI_SDXL_Mask_Test) |
| 05/23 | [Grounding DINO 성능](https://github.com/ehdwo0427/study_repository/wiki/AI_Grounding_DINO_Test) |
| 05/26 | [v2 파이프라인 테스트](https://github.com/ehdwo0427/study_repository/wiki/AI_v2_pipeline_test_for_vision) |
| 05/28 | [v2 성능 벤치마킹](https://github.com/ehdwo0427/study_repository/wiki/AI_v2_pipeline_performance_test) |
| 06/02 | [마스킹 이슈 해결](https://github.com/ehdwo0427/study_repository/wiki/AI_new_mask_test) |
| 06/05 | [테마별 이미지 생성](https://github.com/ehdwo0427/study_repository/wiki/요일별-이미지-생성(만우절-느낌%3F!)-테스트) |
| 06/22 | [LoRA 메모리 관리](https://github.com/ehdwo0427/study_repository/wiki/LoRA-load,-unload-test-메모리-관리를-위한-테스트) |

---

## 🏗️ API 설계

### AI 백엔드 아키텍처

| 단계 | 주제 | 내용 |
|------|------|------|
| 1️⃣ | [모델 API 설계](https://github.com/100-hours-a-week/16-Hot6-wiki/wiki/AI_API설계) | FastAPI 기반 추론 엔드포인트 설계 |
| 2️⃣ | [성능 최적화](https://github.com/100-hours-a-week/16-Hot6-wiki/wiki/AI_모델-성능-지표) | 응답시간, 메모리, TPS 개선 |
| 3️⃣ | [서비스 모듈화](https://github.com/100-hours-a-week/16-Hot6-wiki/wiki/AI_서비스-아키텍처-모듈화) | 마이크로서비스 아키텍처 |
| 4️⃣ | [LangChain 파이프라인](https://github.com/100-hours-a-week/16-Hot6-wiki/wiki/AI_LangChain-기반-멀티스텝-AI-구현-검토) | Blip → GPT → SDXL 연계 |
| 5️⃣ | [RAG 구현](https://github.com/100-hours-a-week/16-Hot6-wiki/wiki/AI_RAG-적용-설계) | 벡터 DB 기반 검색 |
| 6️⃣ | [최종 통합](https://github.com/100-hours-a-week/16-Hot6-wiki/wiki/AI_최종-통합-설계-및-회고) | 전체 파이프라인 통합 |

### 📊 API 명세
- [Google Sheet - RestAPI 정의](https://docs.google.com/spreadsheets/d/1MIolfJLIqsTWXZxjhpRE-FvihMt-uVgTORCnmG0CvYc/edit?usp=sharing)

---

## 📊 프로젝트 마일스톤

| 단계 | 기간 | 목표 |
|------|------|------|
| **M1** | 4/28 ~ 5/16 | ✅ **E2E 파이프라인 완성**<br>• VGG16 Desk Classifier<br>• Blip → GPT 4o → SDXL 연계<br>• SDXL LoRA 커스텀 학습<br>• 성능: 5분 → 30초 단축<br>• FastAPI 비동기 처리 |
| **M2** | 5/19 ~ 6/9 | ✅ **프로덕션 배포**<br>• Docker 컨테이너화<br>• SAM2 Inpainting 도입<br>• 응답시간 & TPS 벤치마크<br>• 프롬프트 고도화<br>• 상품 추천 최적화 |
| **M3** | 6/9 ~ 7/7 | ✅ **개인화 강화**<br>• 요일별 테마 생성<br>• 물품 위치 감지<br>• 프롬프트 커스터마이징<br>• Classifier 고도화 |
| **M4** | 7/7 ~ 7/18 | ✅ **안정성 강화**<br>• 부하 테스트<br>• 동시성 처리 검증<br>• 메모리 최적화<br>• 에러 핸들링 |
| **M5** | 최종 | ✅ **성과 정리**<br>• 모델 정확도<br>• 응답속도 & TPS<br>• 비용 분석<br>• 기술 선택 근거 |

---

## 🎯 핵심 기술 결정

### 모델 선택 배경

**Blip** → 정확한 이미지 설명으로 프롬프트의 기초 제공
**Grounding DINO** → 개방형 어휘(open-vocabulary) 객체 인식
**SAM2** → 픽셀 단위 정밀 세그멘테이션
**SDXL Inpainting** → 배경 보존하며 자연스러운 합성

### 성능 최적화

- **모델 로드**: 5분 → 30초 (모델 프리로딩)
- **메모리 관리**: LoRA 동적 로드/언로드
- **응답 구조**: 비동기 처리 + 요청 큐
- **GPU 모니터링**: 실시간 메모리 & 이용률 추적

---

**더 자세한 내용은 각 링크의 Wiki 페이지를 참고하세요!**
