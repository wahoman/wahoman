# 여형구

AI 엔지니어 · 컴퓨터 비전, LLM

스타트업에서 2년 3개월간 항공 수하물 X-ray 보안검색 AI를 맡아 왔습니다. 데이터 구축과 모델 학습부터 LLM 서비스 백엔드까지 다룹니다.

## 실무에서 한 일

- 라벨 정제: mAP 0.50 → 0.86<br>모델은 그대로 두고, 라벨 50만 장을 임베딩 클러스터링과 직접 만든 검수 도구로 정제했습니다.
- 오토라벨링: 10만 장을 혼자 처리, 외주 환산 약 3,000만 원<br>소량만 손으로 라벨링해 YOLO11-seg를 학습하고, 자동 라벨링과 검수, 재학습을 반복했습니다.
- 합성 데이터 가속: 약 2주 → 반나절<br>X-ray 합성 이미지 100만 장의 색 입히기를 GPU(CuPy)와 병렬 처리로 옮겼습니다.

## 서비스

지금 바로 열어 볼 수 있습니다.

<p>
<a href="https://my-travel-tau-five.vercel.app"><img src="images/travel.jpg" width="49%" alt="여행지 랜덤 룰렛 화면"></a>
<a href="https://minecraft-skin-maker.vercel.app"><img src="images/skin.jpg" width="49%" alt="마인크래프트 스킨 작업대 화면"></a>
</p>

### [여행지 랜덤 룰렛](https://my-travel-tau-five.vercel.app)

국내 여행지를 무작위로 뽑아 주는 웹 서비스

- 전국 시/군/구에서 뽑고 읍/면/동까지 좁혀 줍니다.
- 가까운 장소를 좌표로 추려 동선을 짜고, AI가 그 후보 안에서 하루 코스를 고릅니다.
- 기술: React, Vercel, OpenAI API, TourAPI, 카카오맵

### [마인크래프트 스킨 작업대](https://minecraft-skin-maker.vercel.app)

사진이나 캐릭터 이름으로 마인크래프트 스킨을 만드는 웹 서비스

- AI가 머리 모양, 안경, 옷 무늬 같은 특징을 정리하면 코드가 64×64 스킨으로 그립니다.
- 결과를 3D로 돌려 보고, 고칠 점을 글로 적어 다시 고칠 수 있습니다.
- 기술: JavaScript, OpenAI API, MediaPipe, Supabase, Vercel

## 비공개 프로젝트

코드가 비공개라 링크 없이 소개합니다.

### xray-agent-platform

장비 매뉴얼 질문에 원문 근거와 함께 답하는 에이전트

- 답 옆의 쪽 번호를 누르면 매뉴얼 원문이 열리고, 매뉴얼에 없는 내용은 없다고 답하게 했습니다.
- X-ray 이미지 판독도 같은 에이전트가 처리합니다.
- 기술: FastAPI, LangGraph, Qdrant, PostgreSQL, React, Helm

### ml-experiment-launcher

YOLO 데이터셋 구성, 학습, 실험 비교를 한곳에서 하는 도구

- 원본을 복사하지 않고 링크로 실험용 데이터셋을 만듭니다.
- 학습은 화면과 별개로 돌아서, 브라우저를 닫아도 계속됩니다.
- 기술: React, FastAPI, MLflow, ONNX

### object-cluster-refine

한 클래스에 섞인 물체를 생김새로 나누는 도구

- 비슷한 물체끼리 자동으로 묶고, 브라우저에서 합치거나 나눕니다.
- 다듬은 결과를 바로 학습할 수 있는 YOLO 데이터셋으로 내보냅니다.
- 기술: DINOv2, UMAP, HDBSCAN

### Auto-Labeling

적은 손작업으로 YOLO-seg 학습용 라벨을 만드는 도구

- 소량으로 학습한 모델이 나머지를 자동으로 라벨링합니다.
- 틀렸을 것 같은 라벨부터 키보드로 검수합니다.
- 기술: YOLO-seg, PySide6

### Lora

X-ray 가위 이미지를 생성해 본 실험

- 그림과 캡션 점검, 학습, 원본과의 비교 보고서까지 명령 하나로 돌립니다.
- 기술: Stable Diffusion 1.5, LoRA

## 기술

| 분야 | 쓰는 것 |
|---|---|
| 비전 | Python, PyTorch, YOLO, OpenCV, CuPy |
| LLM | LangGraph, Qdrant, OpenAI API |
| 백엔드와 운영 | FastAPI, PostgreSQL, Docker, Kubernetes(Helm), GitHub Actions, MLflow |
