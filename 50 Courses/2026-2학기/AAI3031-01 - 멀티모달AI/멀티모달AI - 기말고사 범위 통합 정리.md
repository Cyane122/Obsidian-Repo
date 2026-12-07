# 멀티모달AI — 기말고사 범위 통합 정리

> [!info] 기말시험 공식 기준
> - **시험일시**: 2026년 12월 17일 목요일 (Thursday, 17 December, 2026), 목요일 수업 시각(15:00)
> - **장소·형식**: 국제관 Management Office (33201호) / 총 40점 / 답안 작성 60분 / **Closed-book, 손글씨(hand-written)**
> - **범위**: **지정 주차 PPT/PDF 슬라이드만** — Week 8, Week 10, Week 11, Week 12, Week 14

---

## 1. 시험 안내

| 항목 | 내용 |
| --- | --- |
| **시험일** | 2026년 12월 17일 목요일 (Thursday, 17 December, 2026) |
| **시작 시각** | 목요일 수업과 동일 (기존 과목 정보 기준 15:00) |
| **장소** | 국제관 Management Office, 33201호 |
| **배점·작성 시간** | 총 40점 (Total marks: 40) / 답안 작성 60분 |
| **별도 진행** | 신분 확인·안내·문제 배부 또는 화면 표시·답안 회수 시간은 60분과 별도 |
| **방식** | Closed-book, 손글씨 답안 (hand-written) |
| **문제 유형** | True/False, Multiple Choice Questions, One-Word Answer, Detailed Answers |
| **준비물** | 신분증 (ID card), 필기구 (pen(s)) |
| **자료 범위** | PPT/PDF slides만 — Week 8, 10, 11, 12, 14 |

> [!note] 배점과 과목 성적 비중 구분
> 시험 배점 **총 40점(Total marks: 40)** 은 이번 기말고사 시험지 자체의 만점이며, 과목 전체 성적 산출 비중(기말고사 **40%**, 중간고사 20%, 출석 10%, 과제+퀴즈 15%, 발표 15%)과 구분되는 항목이다.

---

## 2. 주차별 학습 문서와 전체 연결 구조

| 주차 | 주제 | 상세 학습 노트 | 슬라이드 범위 |
| --- | --- | --- | --- |
| **Week 8** | Video Summarization + WCE | [[6. Week 8 - Video Summarization and WCE]] | `Week08_Video Summarization and WCE.pptx` (21장) |
| **Week 10** | Object Detection | [[7. Week 10 - Object Detection]] | `Vision-Language Alignment and Open Vocabulary Object Detection_Final.pptx` (61장) |
| **Week 11** | Video Understanding (Movie Summarization) | [[8. Week 11 - Movie Summarization]] | `Week11_Video Understanding (Movie Summarization).pptx` (44장) |
| **Week 12** | Audio and Speech | [[9. Week 12 - Audio and Speech]] | `Week12_Audio and Speech (Call Analysis_LISTEN).pptx` (36장) |
| **Week 14** | HAR and MVS | [[10. Week 14 - HAR and MVS]] | Part A HAR (48장) + Part B MVS (41장) |

### 5개 주차 전체 연결 흐름

```text
[Week 8: Single-view Video Summarization & WCE]
   └─ 단일 영상의 중복 제거 → Keyframe(의료·WCE) vs Video Skim(영화·스포츠)
        │
        ▼
[Week 10: Object Detection & Vision–Language Alignment]
   └─ 영상·이미지 내부 "무엇이 어디에 있는가" → Detector + CLIP + Grounding DINO + SAM
        │
        ▼
[Week 11: Video Understanding & Movie Summarization]
   └─ 장편 영화의 서사·감정·주인공 분석 → Method 1(감정 질의) & Method 2(QuickLook) + M-LLM
        │
        ▼
[Week 12: Audio & Speech (LISTEN, SER & Multimodal Fusion)]
   └─ 음성·환경음 시퀀스 → 3D CNN + 신뢰도 분기 + 이력·공존 지식 가중 융합 + 딥페이크/보이스피싱
        │
        ▼
[Week 14: HAR & Multi-view Video Summarization (MVS)]
   └─ 다중 프레임·다중 시점 확장 → HAR(DB-LSTM/FlowNet2/DS-GRU/Conflux) + MVS(분산 RCD·inter-view)
```

| 주제 | 입력 | 핵심 질문 | 출력 | 주요 실패 원인 |
| --- | --- | --- | --- | --- |
| **Video summarization (W8)** | 단일 영상 | 무엇을 남기고 무엇을 버릴까? | Keyframes 또는 Video skims | 중요 장면 누락, 중복 과다 |
| **WCE summarization (W8)** | 캡슐 내시경 영상 | 진단 보존과 전송 효율을 어떻게 함께 지킬까? | 진단 관련 정보성 대표 프레임 | 병변 등 정보성 프레임 손실 |
| **Object detection (W10)** | 이미지(+ 선택적 text query) | 무엇이 어디에 있는가? | Class, Box, Confidence | 오탐, 누락, 중복 예측, 위치 오류 |
| **Grounding · SAM (W10)** | 이미지 + 문구·prompt | 설명한 대상은 어디이며 어떤 픽셀인가? | Phrase-linked box, Pixel mask | 다른 개체 선택, 경계·환각 오류 |
| **Movie summarization (W11)** | 장편 영화 (Shot/Scene) | 주인공·감정·심리 단서로 어떤 장면을 남길까? | 감정 질의 요약 / QuickLook 요약 | 서사·주인공 누락, 주관적 불일치 |
| **SER & LISTEN (W12)** | 음성 sequence | 어떤 감정이며 근거가 얼마나 일관적인가? | 감정 score, 이력, 최종 감정 | 급변 감정을 과거 이력이 덮음 |
| **HAR (W14-A)** | 영상·센서 sequence | 어떤 행동·활동이 일어나는가? | Action / Activity label | 가림, 행동 전환, 환경 변화 오분류 |
| **MVS (W14-B)** | 여러 시점 영상 | 중요 사건을 중복 없이 어떻게 남길까? | 다중 시점 포괄 대표 요약 | 시점 간 중복 또는 고유 사건 누락 |

---

## 3. Week 8 핵심 복습 — Video Summarization & WCE

> 상세 노트: [[6. Week 8 - Video Summarization and WCE]] (`Slide 4–20`)

1. **필요성과 4대 난제 [Slide 4–9]**:
   - 감시·의료·소셜 미디어 영상 급증(빠른 네트워크, 처리 성능 향상, 저렴한 저장장치, 공유 플랫폼)으로 acquisition·archiving·indexing·retrieval 효율화가 필수다(YouTube 분당 400시간 업로드; *"capture first, filter later"* → *"Later often means never"*).
   - **4대 난제 [Slide 9]**: (1) Diversity of video data, (2) User preferences, (3) Subjectivity in evaluation, (4) No universal evaluation method.
2. **프레임 처리 흐름 도식과 4대 요약 원칙 [Slide 11–13]**:
   $$\text{Video (연속 프레임)} \xrightarrow{\text{Eliminating Redundant Frames}} \text{Non-redundant Frames} \xrightarrow{\text{Key Frames Extraction}} \text{Key Frames}$$
   *(Slide 12 도식: 인물·구름·집 연속 프레임에서 중복을 제거한 뒤 대표 keyframe을 추출한다.)*
   - **4대 요약 원칙 [Slide 13]**:
     1. 의미적으로 중요한 프레임 선택 (semantically important frames)
     2. 중복 정보 제거 (eliminating redundancy)
     3. **연속성 (Continuity)** — **영화·스포츠** 영상에서 특히 중요
     4. **중요도 순위 (Ranking by importance)** — **의료 영상(WCE)** 에서 특히 중요
3. **Keyframe Extraction vs Video Skims [Slide 14–16]**:

| 비교 축 | Key Frame Extraction (Static Storyboard) | Video Skims (Dynamic Storyboard) |
| --- | --- | --- |
| **출력 형태** | 두드러진 정지 프레임 모음 (salient frames) | 짧은 동영상 클립 모음 (short video clips) |
| **포함 정보** | 시각 핵심 장면 | 시각 + **오디오(시청각 특징)** 및 시간 흐름 |
| **주요 특징 [Slide 15]** | 시간 제약(timing issues) 없음, 탐색·정리(browsing & navigation) 용이, 후속 분석·검색 계산 복잡도 감소 | 시각 + 오디오 포함으로 높은 표현력(expressiveness), 동적 특성(dynamic nature) 보존 |
| **대표 응용** | **의료 영상(WCE)**, 데모(해변 비행기·허리케인 Iniki) | **영화 예고편(movie previews)**, **스포츠 하이라이트** |

4. **4대 응용 분야와 3대 연구 기여 [Slide 17–19]**:
   - **4대 응용 분야 [Slide 17]**: (1) Consumer video applications(개인 비디오 녹화기), (2) Video database management(영상 검색 엔진), (3) Surveillance(무선 멀티미디어 센서 네트워크), (4) Video broadcast platforms (Slide 7: 가치·법적 영상 선별).
   - **3대 연구 기여 [Slide 18, 20]**: WSN saliency-directed visual-data prioritization (Mehmood et al., *Information Fusion* 2015), Mobile-cloud WCE summarization (Mehmood et al., *Sensors* 2014), Secure WCE. *(Slide 18–19 본문 인용 번호 `[4]`/`[5]`와 Slide 20 참고문헌 순서가 서로 바뀌어 있으므로 저자·주제로 구분한다.)*
   - **Mobile-Cloud WCE 파이프라인 [Slide 19]**:
     $$\text{장내 캡슐(WCE)} \rightarrow \text{착용형 영상 기록기(Bluetooth transceiver)} \xrightarrow{\text{Bluetooth}} \text{스마트폰 로컬 서버(중복 감소)} \rightarrow \text{클라우드(정보성/비정보성 분류)} \rightarrow \text{원격 의료진 접근}$$
     - **기여**: Resource-conscious & bandwidth-aware 설계, **중복·비정보성 프레임 제거를 통한 전송 비용(transmission cost)·대역폭 부담 절감**, 의사·전문의의 상시(at any time) 접근 지원.
     - 의료 영상에서는 단순 프레임 감소량만 늘리면 진단 근거(병변 등)가 사라질 수 있으므로, **중요 진단 장면 보존과 검토 부담 완화를 함께 검증**해야 한다.

---

## 4. Week 10 핵심 복습 — Object Detection & Vision–Language Alignment

> 상세 노트: [[7. Week 10 - Object Detection]] (`Slide 3–60`)

1. **시각 과제 7종과 Bounding Box 표현 [Slide 12–20]**:
   - **Classification** (이미지 수준 label) / **Localization** (단일 주요 객체 class+box) / **Detection** (다중 객체 class+box+confidence) / **Semantic Segmentation** (픽셀별 class) / **Instance Segmentation** (개체별 마스크) / **Panoptic Segmentation** (배경 *stuff* class + 객체 *things* instance 통합; Slide 17 Hybrid 표기 병기) / **Phrase-to-Region Grounding** (문구와 연결된 box·mask).
   - **Box 좌표 표현 [Slide 13]**: Center+Size $(x, y, w, h)$ (YOLO 정규화) vs Corner $(x_1, y_1, x_2, y_2)$ (Pascal VOC). *(Slide 13 고양이 도식 화살표는 좌상단을 가리키나, 본문 텍스트와 변환 수식은 center+size 기준을 사용한다.)*
2. **전통적·현대적 탐지 방식 [Slide 21–28]**:
   - **Sliding Window [Slide 21]**: 후보 창 분할 → 분류기 실행 → 존재·class·보정 box 예측. 한계: (1) 많은 반복 계산, (2) 다중 창 크기 필요, (3) 동일 객체 중복 예측 → **NMS** 동기.
   - **NMS [Slide 22]**: 최고 confidence box 유지 → IoU 임계값 초과 저점수 후보 제거 → 반복. *(모든 탐지기가 NMS를 필수 사용하는 것은 아니며, YOLO26처럼 optional NMS-free 경로를 제공하는 모델도 있다.)*
   - **IoU [Slide 23, 55]**: $\text{IoU}(A,B) = \frac{\text{area}(A \cap B)}{\text{area}(A)+\text{area}(B)-\text{area}(A \cap B)}$, 임계값 예: $\text{IoU} \ge 0.50$.
   - **Detector 3대 계열 [Slide 24–28]**:
     - **Two-Stage** (*"Propose regions, then classify"*): R-CNN (Selective Search ~2,000) → Fast R-CNN (CNN 1회 + RoI Pooling) → Faster R-CNN (학습 가능한 RPN) → Mask R-CNN (mask branch + RoIAlign).
     - **One-Stage** (*"Detect in one pass"*): YOLO (single pass), SSD (multi-scale feature map), RetinaNet (**Focal Loss**로 class imbalance 완화).
     - **Transformer-Based** (*"Set prediction, no anchors"*): DETR, Deformable DETR, DINO, Grounding DINO — end-to-end **global reasoning** 수행.
     - **YOLO26 (2026) [Slide 28]**: **ProgLoss**, **STAL** (Small-Target-Aware Label Assignment), **DFL-free** box regression, **MuSGD** optimizer, **optional end-to-end NMS-free** 추론 경로.
3. **CLIP, Grounding DINO, Open-Vocabulary Detection, SAM [Slide 30–48]**:
   - **Embedding & Cosine Similarity [Slide 31–32]**: Embedding은 학습된 $d$차원 벡터이며 확률·label·box 자체가 아니다. Cosine similarity `0.84`는 방향 유사도이지 `84% 확률`이 아니다.
   - **CLIP [Slide 34–37]**: Image/Text Encoder를 contrastive learning(대각선 일치 쌍 유사도 극대화)으로 학습하며, `Text↔Image` 양방향 검색을 지원한다. **Frozen encoder는 사전학습이 없다는 뜻이 아니라**, 새 과제 추론 시 사전학습 가중치를 고정한 채 classifier head 재학습 없이 후보 prompt 유사도로 zero-shot 추론한다는 뜻이다(`"a white cup"` `0.84` > `"a laptop"` `0.31` > `"a notebook"` `0.12`, Slide 36).
   - **Global vs Regional Alignment [Slide 38–42]**:
     - 질의 구체화: `"cup"`(Category) → `"white cup"`(Attribute) → `"the cup beside the laptop"`(Referring expression/relationship).
     - **전역 이미지–텍스트 유사도만으로 객체 위치(bounding box)를 직접 얻지 못한다.** Open-vocabulary detection은 의미 유사도(**Contrastive loss**)와 위치 추정(**Localization loss**)을 결합하는 **regional alignment**가 필요하다.
     - **Grounding DINO 구조 [Slide 40]**: `Text & Image Backbone → Feature Enhancer → Language-Guided Query Selection → Cross-Modality Decoder`.
     - **Slide 42 지역 점수 선택**: `"white cup"` 질의에 대해 **`R₁ cup: 0.88`**, `R₂ laptop: 0.26`, `R₃ notebook: 0.19` → 최고 점수 영역 `R₁` 유지.
   - **SAM 1–3.1 [Slide 43–48]**:
     - 파이프라인: `Text + Image → Grounding Detector →(Boxes as Prompts)→ SAM → Pixel-Level Object Masks` (편집: Grounding DINO + Stable Diffusion).
     - **SAM [Slide 45]**: 이미지당 1회 image encoder 실행 + point·box·mask prompt + lightweight mask decoder.
     - **SAM 2 [Slide 47]**: video memory attention과 memory bank로 시간축 마스크 전파.
     - **SAM 3 [Slide 48]**: **concept prompt**로 boxes·masks·tracks 생성.
     - **SAM 3.1 [Slide 48]**: 여러 추적 객체 간 계산 공유 (**shares computation across multiple tracked objects**).
4. **평가 지표와 6대 도전과제 [Slide 49–60]**:
   - **3대 오류 [Slide 49]**: Semantic error (wrong concept), Localization error (wrong extent), Matching error (duplicate).
   - **Confusion Matrix & 슬라이드 직접 수록 수식 [Slide 51–56]**:
     - **Slide 51 (비 예측)**: `TP=35, FN=5, FP=10, TN=50` → $\text{Accuracy} = \frac{35+50}{100} = 85\%$.
     - **Slide 52–54 (스팸 분류, 총 10,000건)**: `TP=600, FN=300, FP=100, TN=9000` → Accuracy = $\frac{TP+TN}{TP+TN+FP+FN} = 96\%$, Precision = $\frac{TP}{TP+FP} \approx 85.7\%$, Recall = $\frac{TP}{TP+FN} \approx 66.7\%$. *(참고식 $F_1 = \frac{2PR}{P+R}$은 다른 주차 지표 연계를 위한 보충식이며 Week 10 슬라이드 52–56 직접 수록 수식은 아니다.)*
     - **IoU threshold** (box 매칭 TP/FP 판정) vs **Confidence threshold** (PR 곡선 포함 지점·순위 결정). **AP**는 단일 class PR 곡선 아래 면적, **mAP**는 모든 class AP 평균이다.
   - **6대 도전과제 [Slide 57–60]**: (1) Small objects & occlusion, (2) Domain shift (예: Accuracy `54% → 20%`), (3) Long-tail / rare classes (높은 평균 점수가 희귀 class 실패를 가릴 수 있음), (4) Real-Time on the Edge, (5) Annotation Cost, (6) Occlusion & Hallucination (False positives).

---

## 5. Week 11 핵심 복습 — Video Understanding (Movie Summarization)

> 상세 노트: [[8. Week 11 - Movie Summarization]] (`Slide 1–40`)

1. **영화 요약의 특성과 영화 구조 5계층 [Slide 4–10]**:
   - 예고편(trailer)은 핵심 장면에 음향·텍스트를 더해 광고·마케팅·기대감 조성을 목적으로 제작되며, 시청자 선호는 성격·연령/직업/성별·장르·선호 배우에 좌우된다.
   - **4대 응용 분야 [Slide 7]**: (1) Movies Indexing & Retrieval, (2) Movies Genre Prediction, (3) Trailer/Thumbnails Generation, (4) Experts/Audience Reviews.
   - **영화 구조 5계층 [Slide 10]** (큰 단위 → 작은 단위):
     $$\text{Movie} \longrightarrow \text{Sub-story} \longrightarrow \text{Scene} \longrightarrow \text{Shot} \longrightarrow \text{Frame}$$
     *(예: *Salt* Before/After = Sub-story; Park/walking·Car/Fighting = Scene; Frontal/Side/Zoomed 카메라 각도·거리 = Shot; 개별 정지 이미지 = Frame.)*
2. **문헌 흐름, 6대 문제점, 10편 영화 벤치마크 및 관련 데이터셋 [Slide 12–17]**:
   - **6대 문제점 [Slide 14]**: (1) 비전 기반 의미·감정 분석 부족, (2) 딥러닝 모델 탐색 부족, (3) 개인화용 사용자 선호도 활용 부족, (4) 주관성으로 인한 공통 평가 지표 부재, (5) 관객 심리 효과 분석 부족, (6) 주석 데이터셋·공통 정답(GT) 부족.
   - **10편 영화 벤치마크 [Slide 16]**: M1(*You've Got Mail*) ~ M10(*Evan Almighty*), IMDb 주인공 GT + 전문가/피험자 수동 요약 GT, 얼굴 포함 scene 비율 84%–100%.
   - **관련 10대 데이터셋 [Slide 17]**: Belfast emotion (20/5), VGG Face (2.6M/2.6K), **KDEF** (4,900 samples / 7 classes; *Slide 17 표 `35명` vs Slide 22 노트 `70명`[남·여 각 35명, 5개 각도]*), Stereoscopic (33), MovSum Database (7편 30분 클립), Film script & subtitles (100), ScriptBase corpus (1,276 중 95 선정), Bilibilijj (6편 탄막 댓글), Audio based events, CMU Movie Summary Corpus (42,306편).
3. **일반 멀티모달 흐름 vs 제안 연구(Method 1, 2) 초점 [Slide 19–20]**:
   - **일반 프레임워크 [Slide 19]**: Audio·Video·Text 멀티모달 입력 → Scene/Shot 분할 → 특징·Attention 추출 → 특징 선택·융합 → 사용자 선호 반영 → **원본의 약 20–30% 요약** (M1 특징 융합 없음 `×`, M2 특징 융합 사용 `✓`).
   - **제안 연구의 초점 [Slide 20]**: Method 1과 Method 2는 오디오·텍스트 전체 대신 **비전 모달리티(vision modality) 기반 딥러닝 영화 분석**에 초점을 맞춘다.
4. **Method 1: 감정 질의 기반 개인화 영화 요약 [Slide 21–25]**:
   - **파이프라인**: Entropy 기반 Shot 분할 → Temporal Saliency 정제 → 얼굴 검출 & 7감정 분류 → 사용자 감정 질의(예: `Happy`) 기반 shot 선택·요약.
   - **이중 학습(Dual Training)**: `ResNet-50`을 **VGG Face**에서 처음부터(from scratch) 학습한 뒤 **KDEF** 7감정(`Afraid, Angry, Disgust, Happy, Neutral, Sad, Surprise`)으로 fine-tuning.
   - **KDEF 성능 [Slide 24]**: **ResNet-50 (128×128) `93.65%`** (Happy 98.03%, Afraid 82.26%) vs ResNet-50 (224×224) **`64.83%`** (MobileNet 40.65%, SqueezeNet 45.37%, AlexNet 46.81%, GoogleNet 52.63%).
5. **Method 2 — QuickLook: 주인공·심리 단서 가중 융합 [Slide 26–32]**:
   - **주인공 식별**: 얼굴 검출 후 **LightCNN** 심층 특징 + **SOM (Self-Organizing Map)** 군집화로 주인공(leading characters) shot 선별.
   - **4대 심리·시각 단서 [Slide 27]**: 미학 점수($A_S$), 기억성 점수($M_S$: Memorable ~90%, Average ~70%, Forgettable ~40%), 엔트로피 점수($E_S$), **표정 점수($F_E$, Bartsch 연구 기반)**: **Happy·Sad `0.9`**, **Angry `0.7`**, **Afraid `0.6`**, **Disgust·Surprise `0.5`**, **Neutral `0.3`**.
   - **가중 융합과 3개 가중치 조합 [Slide 28]**:
     $$F_S = \alpha A_S + \beta M_S + \gamma E_S + \delta F_E$$
     - Set 1: `(0.30, 0.20, 0.20, 0.30)` / Set 2: `(0.34, 0.12, 0.14, 0.40)` / Set 3: `(0.32, 0.16, 0.17, 0.35)`.
   - **평가 [Slide 29–31]**: 주관 평가 5문항(Enjoyability, Informativeness, Leading character coverage, Emotional richness, Overall quality ranking) + 객관 지표 2종(**Hit Rate**, **Appearance Rate**). *(Slide 31 기존 방법 비교표는 피험자 수·영화 수·평점 척도 `0–4 / 1~4 / 0~10 / 1–10`이 서로 달라 단순 수치 우열 비교가 불가하다.)*
6. **최신 동향 (2025–2026) [Slide 13, 36–38]**:
   - **LLMVS** (CVPR 2025): M-LLM이 프레임별 캡션을 생성하고, LLM이 주변 캡션 문맥으로 중요도를 평가해 전역 집계로 요약 생성.
   - **InfiniBench** (EMNLP 2025): 장편 영화·TV용 LMM 벤치마크 (**1,000시간+**, **87.7K QA**, **평균 길이 53분**, grounding 기반 MCQ·추론 포함).
   - **LVSum** (Apple Research 2026): **72개 영상·13개 영역·평균 16분**, 영상당 최대 **10개 타임스탬프 참조** 요약 벤치마크.

---

## 6. Week 12 핵심 복습 — Audio and Speech (Call Analysis & LISTEN)

> 상세 노트: [[9. Week 12 - Audio and Speech]] (`Slide 1–34`)

1. **LISTEN 5대 모듈과 7대 감정 [Slide 2–8, 13–14]**:
   - Fraud Detection (`Call recording → ASR → 텍스트 사기 탐지 → Alert`), Gender Recognition (MFCC 등 특징 저장 + 패턴 매칭), Age Prediction (`Utterance → Preprocessing → 특징 추출 → DNN 임베딩 → 연령 회귀/분류·성별 분류`), **SER** (구간별 CNN → 다수결/후속 추론), Fusion & Reasoning (`MFCC → SVM → DS fusion` / SER reliability-weighted fusion).
   - **7개 감정**: `Neutral`, `Happy`, `Fear`, `Sad`, `Boredom`, `Disgust`, `Angry`.
2. **MFCC vs Spectrogram, 그리고 2D CNN vs 3D CNN [Slide 8 노트, 13–15]**:
   - **MFCC**: Mel-Frequency Cepstral Coefficients — 사람 청각(Mel scale)을 근사한 압축 켑스트럼 계수 벡터.
   - **Spectrogram**: Speech signal에 Fourier Transform을 적용한 시간–주파수 에너지 분포.
   - **2D CNN vs 3D CNN [Slide 13–15]**: 2D CNN은 단일 프레임(단일 spectrogram)의 공간 특징을 추출하고, **3D CNN**은 깊이(시간) 축 $D$로 쌓은 $M \times N \times D$ spectrogram sequence에서 **단기 구간 내 패턴(spatial features)과 연속 구간 간 장기 변화(temporal features)** 를 동시 학습한다 (**4 Conv + 3 Pooling + 2 FC + Softmax**). *(여기서 spatial은 화자의 물리 좌표가 아니라 spectrogram 시간–주파수 평면 내 단기 패턴이다.)*
3. **신뢰도 3단계 분기 [Slide 16]**:
   - `max probability > T1` → **High Confidence** (충돌 검사, 이력·DB 축적)
   - 그렇지 않고 `max probability > T2` → **Medium Confidence** (이력·공존 점수 보강 추론)
   - 그 외(`<= T2`) → **Low Confidence** (**Discard**)
   - $T_1 > T_2$ 여야 하며(`=` 포함 여부는 엄격 부등호 `>` 기준), $T_1, T_2$는 고정 상수가 아니라 **사용자 요구사항과 응용 도메인**에 따라 조절한다.
4. **고신뢰 충돌 해결(Slide 22–23) vs 3-Source Fusion(Slide 24–25) 구분**:
   - **고신뢰 충돌 해결 [Slide 22–23]**: 현재 예측이 고신뢰(high confidence)이지만 이전 이력과 충돌할 때 적용하는 규칙(모든 confidence 분기의 일반 규칙이 아님). 이전 $N$개 구간의 고유 감정(unique emotions) 확인 → Knowledge Base에서 조합 점수 비교 → 최고 점수 조합의 마지막 감정 선택(예: Scenario 1 `(Happy, Sad) 0.1` vs `(Happy, Happy) 0.98` → `Happy`; Scenario 2 `(Happy, Neutral, Sad) 0.2` vs `(Happy, Neutral, Happy) 0.5` → `Happy`).
   - **History Score [Slide 20–21, 25]**: $\text{Emotion}_x\text{ score} = \frac{\text{이전 } N\text{개 구간 중 Emotion}_x\text{ 관측 횟수}}{N}$. Softmax 확률과 다르며, history 가중치가 과도하면 급변 감정을 늦게 반영할 수 있다.
   - **Reliability-Weighted Fusion [Slide 24–25]**:
     $$F(e) = r_1 S_1(e) + r_2 S_2(e) + r_3 S_3(e), \quad (r_1 = 0.15\text{ Original}, \; r_2 = 0.50\text{ History}, \; r_3 = 0.35\text{ Co-existence})$$
     - **Slide 24 정확한 대응**:
       - `Source 1 Original Prediction` ($0.15$): Happy `0.5`, Neutral `0.58`
       - `Source 2 Speaker's History` ($0.50$): Happy `0.6`, Neutral `0`
       - `Source 3 Emotion Co-existence` ($0.35$): Happy `0.99`, Neutral `0.79`
       - $F(\text{Happy}) = 0.15(0.5)+0.50(0.6)+0.35(0.99) = \mathbf{0.7215}$, $F(\text{Neutral}) = 0.15(0.58)+0.50(0)+0.35(0.79) = \mathbf{0.3635}$ → **`Happy`**.
     - **Slide 25 계산 검증** (이전 $N=5$: `Happy` 4회 `0.8`, `Neutral` 1회 `0.2`, `Sad` 0회 `0`; 현재 `Sad=0.34`, `Happy=0.31`; 공존 `Happy→Neutral→Sad=0.2`, `Happy→Neutral→Happy=0.7`):
       - $F(\text{Sad}) = 0.15(0.34)+0.50(0)+0.35(0.2) = 0.051+0+0.070 = \mathbf{0.121}$
       - $F(\text{Happy}) = 0.15(0.31)+0.50(0.8)+0.35(0.7) = 0.0465+0.400+0.245 = \mathbf{0.6915}$ *(슬라이드 표기: `0.691` — 소수 넷째 자리 절사 표기)* → **`Happy`**.
   - **DST vs 가중합 & 세 source 의미 [Slide 8 노트, 24]**: **가중합 $F(e)=\sum r_i S_i(e)$ 는 DST(Dempster–Shafer Theory) 결합 공식과 다르다.** 또한 SER의 **세 source가 반드시 서로 다른 세 물리 센서나 세 모달리티를 뜻하지 않으며**, 동일 음성 과제 내 서로 다른 세 판단 근거(현재 예측·화자 이력·공존 지식)다.
5. **최신 동향 및 통합 복습 [Slide 29–34]**:
   - **Slide 29 (한국어 보이스피싱 탐지)**: 화자 A·B별로 텍스트 경로(**`STT → KoBERT`**)와 음향 경로(**`MFCC → CNN-LSTM`**)를 병렬 처리한 뒤 **최대 점수(Max Score)** 로 판별.
   - **Slide 30–31 (`AVFakeBench`, CVPR 2026)**: AV-LMM용 오디오–비디오 위조 탐지 벤치마크 — **11개 실제 시나리오, 7가지 audio-video 멀티모달 위조 유형, 4단계 annotation**.
   - **Slide 32–34**: `X-AVDT` 딥페이크 탐지, ICASSP/KBS 2026 후속 연구, **Slide 34 Review** (Vision/Audio/Language Expert → Integration Hub → Unified Output).

---

## 7. Week 14 핵심 복습 — HAR (Part A) & MVS (Part B)

> 상세 노트: [[10. Week 14 - HAR and MVS]] (`A Slide 1–48`, `B Slide 1–41`)

### 7.1 Part A: Human Action & Activity Recognition (HAR)

1. **모달리티와 A Slide 8 주류 방법 분류표 [A Slide 6, 8]**:
   - 모달리티: RGB·Grayscale·Night vision, Depth, Skeleton, Wearable sensors(가속도계·자이로스코프), Fused modalities. *(A Slide 11 벤치마크 11종은 모두 RGB.)*
   - **A Slide 8 도식 분류**:
     - **Deep Learning**: `3D CNN`, `2D CNN + LSTM`, `Multiple 2D CNN`, **`2D CNN + Statistical Classifier`**, **`Dictionary Learning`**
     - **Handcrafted Features**: `Space-Time Volumes`, `Trajectory`, **`Shape-Based`**, `Motion-Based`, **`Hybrid Approach`**
2. **HAR 방법 1~4 파이프라인·성능 및 A Slide 25 번호 정정 [A Slide 15–28]**:
   - **방법 1 (AlexNet + DB-LSTM)**: 매 6번째 프레임 AlexNet 특징 + 양방향 다층 LSTM. 30fps **Frame jump 실험 [A Slide 17]**: jump `4`(1.725s, 92.2%) → **`6`(1.12s, 91.5%)** → `8`(0.90s, 85.34%). `6→8`에서 `0.22초` 단축 대가로 정확도가 `6.16%p` 급락하므로 이 실험에서는 jump 6이 절충점이다.
   - **방법 2 (MobileNet Saliency + FlowNet2 + GAP + ML-LSTM) [A Slide 18–19]**: MobileNet human saliency → FlowNet2 optical flow → GAP → 256-cell ML-LSTM. UCF-101 **`94.45%`**, 총 처리 시간 **GPU `1.068초` / CPU `5.4초`**.
   - **방법 3 (YOLO3 + MOSSE + LiteFlowNet + DS-GRU) [A Slide 20–24]**: YOLO3 사람 탐지 → MOSSE 추적(`250+ fps` tracker 자체 속도; **전체 HAR end-to-end 속도가 아님**) → LiteFlowNet(타 flow CNN 대비 30배 작고 1.36배 빠름) → DS-GRU(deep LSTM 대비 1.4배 빠름) → Softmax.
     - **단계별 시간 [A Slide 24]**: 탐지 `0.085초`, 1초 추적 `0.103초`, 특징 추출 `0.63초`, 분류 `0.205초`.
     - **정확도 [A Slide 21]**: UCF101 **`95.5%`**, HMDB51 `72.3%`, UCF50 `95.2%`, Hollywood2 `71.3%`, YouTube Actions `97.17%` (같은 표 내 참고 비교: HMDB51 Video LSTM `73.3%`, YouTube Fusion `100%`).
   - **A Slide 25 번호 오기 주석**: 도식상 `FlowNet2 + ML-LSTM` 아래 `"This PPT method 3"`이라 표기되어 있으나, 실제 구성 순서상 **`FlowNet2 + ML-LSTM` = 방법 2 (`A Slide 18`)**, **`LiteFlowNet + DGRU` = 방법 3 (`A Slide 20`)** 이다.
   - **방법 4 (Conflux LSTMs) [A Slide 26–28]**: 시점별 독립 **view self-reliant** LSTM → 시점 간 **pairwise dot product**로 **view inter-reliant** 상관관계 융합 → 3 FC + Softmax.
3. **Closed-set vs Open-set, 행동 계층, 4대 도전과제, 최신 응용 [A Slide 29–40]**:
   - **Closed-set vs Open-set [A Slide 29–30 & 노트]**: 본문은 환경 동일 vs 다른 시나리오 평가, 발표자 노트는 등록 클래스 한정 vs 미지 대상 거부(**unknown rejection**)로 설명한다.
   - **행동 계층 [A Slide 33]**: $\text{Gesture} \rightarrow \text{Action} \rightarrow \text{HOI} \rightarrow \text{HHI} \rightarrow \text{Group Activity}$.
   - **4대 도전과제 [A Slide 33]**: Actions/human variations & scales (intra-class vs inter-class), Camera & objects movements, Occlusions & uneven predictability, Insufficient annotated data (예: YouTube-8M·Sports-1M 자동 주석 한계).
   - **미래 방향 & 최신 응용 [A Slide 34, 37, 39]**: 경량 CNN, Transformer, 다중 모달·멀티뷰, **실제 데이터 활용(Real-world data utilization)**, **비지도 딥러닝 확장(Unsupervised DL)**, Intention Reasoning; **모바일 낙상 감지 [A Slide 37]** (낙상 분류 후 **30초 타임아웃 내 취소 확인** → 보호자·구급차·임상의에게 GPS/SMS 긴급 알림); **군중 이상행동 분석 [A Slide 39]** (**`VGG-19 밀도 맵 + RAFT optical flow + Swin Transformer`**).

### 7.2 Part B: Multi-view Video Summarization (MVS)

1. **파이프라인, B Slide 12 시각 범례, 방법 1~3 [B Slide 8–29]**:
   - **파이프라인 [B Slide 8]**: `Pre-processing → Features extraction → Post-processing → Summary generation`.
   - **B Slide 12 데이터셋 시각 범례**:
     - **파란색 채움(공개 링크 제공)**: **`Road`**, **`Office`**, **`BL-7F`**
     - **굵은 기울임꼴(GT 제공)**: **`Office`**, **`BL-7F`**
     - **Indoor**: `Office`, `BL-7F`, `Lobby`, `Badminton`, **`D4`, `D5`** *(본문 텍스트에는 4개만 나열되나 도식에 `D4, D5` 포함)* / **Outdoor**: `Soccer`, `Road`, `Campus`, `D1` / **Indoor+Outdoor**: `D2`, `D3`.
   - **방법 1 (CNN + Deep BiLSTM)**: Office `P 0.93, R 0.86, F1 0.90, Event recall 0.87`.
   - **방법 2 (Embedded Vision MVS)**: 객체 탐지 + HSV 8-bin entropy + PNG complexity + IoT 연계; Office-0 `16,910 → 126` 프레임(`99.255%` 감소), 감시 영상 `82초(2,460) → 3초(90)`. *(Entropy·complexity 높음이 항상 의미적 중요도를 뜻하지는 않음.)*
   - **방법 3 (Embedded MVS in Uncertain Environments)**: 관심 사람·차량 샷 분할 + 합성 안개(`120, 220`) + **ORB mutual information** 중복 제거 + **Master RCD** inter-view 상관 & HAR(`VGG-19 + Cubic SVM` UCF-50 `96.6%`, YouTube `98.7%`); Office `P 0.94, R 0.92, F1 0.93`, BL-7F `P 0.85, R 0.88, F1 0.85` *(단순 조화평균 약 0.865와 표 기재값 0.85 차이 구분)*.
2. **B Slide 25 그림 vs 노트 Autoencoder 위치 & Encoding 의미**:
   - **그림 흐름**: `Slave encoded keyframe 전송 → Master decoding → VGG-19 (1×15000) → Master autoencoder (1×1000) → Inter-view correlation → Classifier (HAR)`.
   - **발표자 노트 설명**: Slave가 전송 전 훈련된 autoencoder로 추출 특징을 압축(encoding)해 전송하고, Master가 복원(decoding) 후 최적화된 VGG-19 및 HAR 수행.
   - **Encoding ≠ Encryption**: 이 구조에서 encoding은 보안 암호화가 아니라 **대역폭·통신 오버헤드 절감을 위한 데이터 압축·표현 변환**이다.
3. **B Slide 30 Execution Time per Frame & B Slide 34 한계 [B Slide 30, 34]**:
   - **B Slide 30 세로축은 FPS가 아니라 `Execution time per frame` (값이 낮을수록 빠름; 시간 단위 미표기)**: **`M1 = 3.98`** (Intel Core i5 PC), **`M2 = 1.23`** (Raspberry Pi 3), **`M3 = 0.45`** (Raspberry Pi 3).
   - **B Slide 34 한계 3가지**: (1) 딥모델 객체 탐지·샷 선택 때문에 **자원 제한 장치(RCD)에서 실시간(real-time) 미달**, (2) **사건 위치·종류(localization/type) 미보존**, (3) **후속 분석이 HAR에 한정**(이상 탐지·맥락 분석 확장 필요).

---

## 8. 5개 주차 통합 데이터셋 비교표

> 답안 구성 흐름: **공통점 → 차이점(환경·규모·모달리티·주석·과제) → 적용상 의미(일반화 한계·평가 조건)**

| 주차 | 데이터셋 | 환경 / 도메인 | 규모 및 클래스 / 구성 | 모달리티 | 주석(GT) / 시각 범례 | 비교 시 유의점 |
| --- | --- | --- | --- | --- | --- | --- |
| **W11** | **10-Movie Benchmark** | 장편 영화 10편 (M1–M10) | 90–155분, 865–2,790 shots, 얼굴 포함 84–100% | Video (RGB) | IMDb 주인공 + 피험자·전문가 수동 요약 | 장르·주인공 수(1–2명) 다양; 공식 예고편과 비교 |
| **W11** | **KDEF** | 7개 표정 얼굴 | 4,900 samples, 7 감정 클래스 *(S17: 35명 / S22 노트: 70명)* | Images | 7감정 라벨 (5각도) | VGG Face 사전학습 후 fine-tuning용으로 사용 |
| **W11** | **InfiniBench / LVSum** | 장편 영화·TV / 다영역 영상 | InfiniBench: 1,000h+, 87.7K QA(평균 53분) / LVSum: 72영상, 13영역(평균 16분) | Multimodal (Video+Text) | Grounding MCQ·추론 / 최대 10개 타임스탬프 요약 | LMM 기반 장문맥·시간적 근거 평가 벤치마크 |
| **W12** | **AVFakeBench** | 실제 오디오–비디오 위조 | **11개 실제 시나리오, 7가지 위조 유형** | Audio + Video | **4단계 annotation** 파이프라인 | AV-LMM 위조 탐지 종합 평가용 |
| **W14-A** | **UCF101** | RGB 행동 영상 | 13,320 videos, 101 action classes | RGB | Action class label | 규모가 크다고 항상 난이도가 높은 것은 아님(split·환경 함께 비교) |
| **W14-A** | **HMDB51** | RGB 행동 영상 | 7,000 videos, 51 action classes | RGB | Action class label | UCF101과 동일 RGB 목적; 동일 모델·split 기준 비교 필수 |
| **W14-A** | **UCF50 / Kinetics / AVA / Sports-1M** | 웹 / 대규모 / 시공 위치 / 스포츠 | UCF50: 50(표 기재)·50cls / Kinetics: 500K·600 / AVA: 57.6K·80 / Sports-1M: 1.13M·487 | RGB | Action label / 시공간 위치(AVA) | Sports-1M·YouTube-8M 등은 검색 기반 자동 주석 부정확성 한계 [A S33] |
| **W14-B** | **Office** | **Indoor** (고정 4시점 `0~3`) | 다중 시점 사무실 감시 | Multi-view RGB | **파란색(공개)**, **굵은 기울임(GT 제공)** | 실내 성능이 야외 일반화를 보장하지 않음 |
| **W14-B** | **BL-7F** | **Indoor** | 실내 다중 시점 (B Slide 12) | Multi-view RGB | **파란색(공개)**, **굵은 기울임(GT 제공)** | M3: P 0.85, R 0.88, 표 기재 F1 0.85 |
| **W14-B** | **Road** | **Outdoor** (핸드헬드, 합성 안개) | 야외 도로 시퀀스 | RGB (핸드헬드) | **파란색(공개)**, GT 표기 없음(12명 주관 평가) | 합성 안개(`120, 220`) 실험이 모든 기상 조건 보장 안 함 |
| **W14-B** | **기타 MVS (B Slide 12)** | Indoor / Outdoor / 혼재 | Indoor(`Lobby, Badminton, D4, D5`), Outdoor(`Soccer, Campus, D1`), 혼재(`D2, D3`) | Multi-view RGB | 도식 범례 구분 (비공개·GT 미표기 그룹 포함) | 도식 Indoor에 `D4, D5` 포함 여부 정확히 구분 |

---

## 9. 수업 사례 vs 일반 추가 응용 사례 구분

| 주차 | 슬라이드 직접 등장 사례 (수업 사례) | 같은 원리의 추가 응용 사례 (일반 응용) | 답안에 반드시 포함할 요소 |
| --- | --- | --- | --- |
| **W8** | WCE(무선 캡슐 내시경), WSN 감시, 스포츠 하이라이트, 영화 예고편, 해변 비행기·허리케인 Iniki | 장시간 온라인 강의 복습용 keyframe 요약 | 보존 정보(진단·핵심), 출력 형식(keyframe vs skim), 누락 위험 |
| **W10** | 로봇 파지(`blue packet beside cup`), 소매 진열대(`cereal box`·planogram·OCR), 나비/나방 visual-query, 도로 근처 수영장/저장탱크, 객체 편집(`Grounding DINO + Stable Diffusion`) | 실험대 열원 옆 특정 용매 용기 검색·분리 | 속성·관계 grounding, box/mask 구분, 오탐·가림·domain shift 검토 |
| **W11** | 10편 영화(*Salt*, *Notting Hill*, *Gladiator* 등) 감정 질의 요약 & QuickLook 예고편 유사 요약 | 다큐멘터리·교육 영상의 주제별 하이라이트 챕터 생성 | 주인공/주제 식별, 심리·정보 단서 가중치, 주관성·Hit Rate 검증 |
| **W12** | 통화 사기 탐지, 성별·연령·SER, Happy–Sad 고신뢰 충돌 해결, 한국어 보이스피싱(`STT→KoBERT` + `MFCC→CNN-LSTM`), AVFakeBench | 고객 상담 훈련용 감정 변화 구간 모니터링 | 단일 구간 신뢰도와 이력·공존 지식 결합, 급변 지연 한계 |
| **W14-A** | 쇼핑몰·기차역 감시, 보행 인증, 로봇, 스포츠, 운전, 요가, 헬스케어, 모바일 낙상 감지(30초 타임아웃), 작업자 공구, 군중 분석(`VGG-19+RAFT+Swin`) | 재활 운동 자세 교정 피드백 | 시공간 특징, 전환·가림·카메라 이동 오분류, 실시간성 검증 |
| **W14-B** | Office(4시점), BL-7F, Road(합성 안개), 세종대 대양AI센터 감시(`82초→3초`) | 캠퍼스 출입구 다중 CCTV 통합 사건 요약 | 시점 간 중복 제거 + 단일 시점 고유 사건 보존, Event recall 검증 |

---

## 10. 통합 핵심 계산·수식 카드

| 주차 | 항목 | 수식 / 관계 | 검증된 계산 예시 |
| --- | --- | --- | --- |
| **W10** | **Box 변환** | $x_1=x-\frac{w}{2}, \; y_1=y-\frac{h}{2}, \; x_2=x+\frac{w}{2}, \; y_2=y+\frac{h}{2}$ | Corner `(160,120,480,360)` in `640×480` → Center+Size `(320,240,320,240)`, 정규화 `(0.5,0.5,0.5,0.5)` |
| **W10** | **IoU** | $\text{IoU}(A,B)=\dfrac{\text{area}(A\cap B)}{\text{area}(A)+\text{area}(B)-\text{area}(A\cap B)}$ | $A=B=100$, 교집합 $60 \implies \frac{60}{140} \approx \mathbf{0.429}$ ($< 0.50$) |
| **W10** | **Accuracy** (S51, S52) | $\dfrac{TP+TN}{TP+TN+FP+FN}$ | 비 예측(`35,5,10,50`) → **`85%`** / 스팸(`600,300,100,9000`) → **`96%`** |
| **W10** | **Precision / Recall** (S53, S54) | $P=\dfrac{TP}{TP+FP}, \quad R=\dfrac{TP}{TP+FN}$ | 스팸 → $P=\frac{600}{700}\approx\mathbf{85.7\%}$, $R=\frac{600}{900}\approx\mathbf{66.7\%}$ / 연습(`TP=8,FP=2,FN=4`) → $P=\mathbf{0.8}, R\approx\mathbf{0.667}$ *(참고식 $F_1=\frac{2PR}{P+R}\approx 0.727$)* |
| **W11** | **QuickLook 융합 점수** | $F_S = \alpha A_S + \beta M_S + \gamma E_S + \delta F_E$ | $A_S=0.80, M_S=0.70, E_S=0.60$, `Angry`($F_E=0.70$), Set 2 `(0.34,0.12,0.14,0.40)` → **`0.720`** |
| **W11** | **Hit Rate / Appearance Rate** | $\text{HR}=\dfrac{\text{공통 shot}}{\text{공식 예고편 전체 shot}}, \; \text{AR}=\dfrac{\text{요약 내 주인공 shot}}{\text{요약 전체 shot}}$ | 공식 50, 요약 120, 공통 35, 주인공 96 → $\text{HR}=\mathbf{70\%}$, $\text{AR}=\mathbf{80\%}$ |
| **W12** | **History Score** | $\dfrac{\text{이전 }N\text{개 중 해당 감정 횟수}}{N}$ | `Happy` 3/5 → **`0.6`**, `Sad` 4/7 → **`0.571`** |
| **W12** | **3-Source 가중합** (S24, S25) | $F(e) = 0.15 S_1(e) + 0.50 S_2(e) + 0.35 S_3(e)$ | **S24**: `Happy`=`0.7215`, `Neutral`=`0.3635` / **S25**: `Sad`=`0.121`, `Happy`=`0.6915` *(표기 `0.691`)* |
| **W14-A** | **Frame jump 트레이드오프** | 시간 절감 vs 정확도 변화 (`%p`) | `6→8`: 시간 $1.12\rightarrow 0.90\text{s}$ (`-0.22s`), 정확도 $91.5\rightarrow 85.34\%$ (**`-6.16%p`**) |
| **W14-B** | **유지율 / 감소율** | $\text{유지율}=\dfrac{\text{출력}}{\text{입력}}, \; \text{감소율}=1-\text{유지율}$ | Office-0 `126/16910` → 유지 **`0.745%`**, 감소 **`99.255%`** / 감시 `90/2460` → 유지 **`3.66%`**, 감소 **`96.34%`** |
| **W14-B** | **실행 시간 지표** (B S30) | **Execution time per frame** (작을수록 빠름; 단위 미표기, **FPS 아님**) | `M1 3.98` (Core i5 PC), `M2 1.23` (RPi 3), `M3 0.45` (RPi 3) |

> [!note] 계산 시 주의사항
> 단일 시점의 `TP, FP, FN` 값만으로는 confidence 임계값 변화에 따른 전체 PR 곡선과 class별 AP가 주어지지 않으므로 **AP·mAP를 계산할 수 없다**.

---

## 11. 헷갈리기 쉬운 핵심 개념 구분 (시험 오답 방지)

| 혼동 쌍 | 정확한 개념 구분 |
| --- | --- |
| **Frozen encoder (W10)** | 사전학습이 없다는 뜻이 **아니다**. 사전학습된 가중치를 고정하고 새 과제에서 재학습 없이 유사도로 zero-shot 추론한다는 뜻이다. |
| **Global similarity vs Detection (W10)** | 전역 이미지–텍스트 유사도만으로 객체 위치(box)를 직접 얻지 못한다. 위치 추정을 위해 regional alignment가 필요하다. |
| **Open-vocabulary (W10) vs Open-set (W14)** | Open-vocabulary는 추론 시 텍스트로 새 개념을 지정해 탐지하고, HAR Open-set은 다른 시나리오 평가 또는 미등록 클래스 거부(unknown rejection)를 다룬다. |
| **IoU vs Confidence threshold (W10)** | IoU는 예측 box와 GT의 공간 겹침(TP/FP) 판정 기준이고, confidence는 예측의 PR 곡선 포함 지점과 순위를 결정한다. |
| **KDEF 참가자 수 & W11 vs 일반 흐름** | W11 Slide 17 표는 `35명`, Slide 22 노트는 `70명(남·여 35명)`으로 기재되며, 일반 흐름은 멀티모달이지만 제안 연구(M1·M2)는 **비전 모달리티**에 초점을 맞춘다. |
| **3D CNN의 Spatial (W12)** | 화자의 3차원 물리 좌표가 아니라 spectrogram **시간–주파수 평면 내 단기 패턴**을 뜻한다. |
| **고신뢰 충돌 해결 vs 가중합 (W12)** | Slide 22–23은 고신뢰 예측이 이력과 충돌할 때 KB 점수로 안정화하는 규칙이고, Slide 24–25는 3개 source 점수를 가중합하는 융합 단계다. |
| **DST vs Reliability-weighted fusion (W12)** | 가중합 $F(e)=\sum r_i S_i(e)$는 선형 결합으로 DST 결합 공식과 다르다. 또한 SER의 **세 source는 반드시 세 물리 센서나 세 모달리티가 아니다.** |
| **A Slide 8 분류 & A Slide 25 번호 (W14-A)** | `2D CNN + Statistical Classifier`, `Dictionary Learning`은 **Deep Learning**; `Hybrid Approach`, `Shape-Based`는 **Handcrafted**. A Slide 25의 `FlowNet2+ML-LSTM`은 실제 **방법 2**, `LiteFlowNet+DGRU`는 **방법 3**이다. |
| **Tracker 250+ fps & B S30 시간 (W14)** | **MOSSE 250+ fps는 tracker 자체 속도이지 전체 HAR end-to-end 속도가 아니다.** B Slide 30(`3.98 / 1.23 / 0.45`)은 FPS가 아니라 **Execution time per frame**이며, RPi 3 구동이 곧 실시간(real-time) 달성을 뜻하지 않는다(B Slide 34 실시간 미달 명시). |
| **Encoding vs Encryption (W14-B)** | MVS Method 3의 encoding은 보안 암호화가 아니라 **대역폭·통신 오버헤드 절감용 데이터 압축·표현 변환**이다. |

---

## 12. 5개 주차 통합 연습문제 (전 유형)

### A. True / False (15문항)

1. (W8) 영상 요약에서 영화·스포츠 영상은 연속성(continuity)이, 의료 영상(WCE)은 중요도 순위(ranking by importance)가 특히 강조된다.
2. (W8) Video skim은 정지 이미지 모음이므로 오디오와 동적 흐름을 전혀 포함하지 않는다.
3. (W10) CLIP zero-shot 추론에서 "frozen encoders"는 인코더가 사전학습을 거치지 않았다는 뜻이다.
4. (W10) 전역 이미지–텍스트 유사도만으로 개별 객체의 정확한 bounding box 좌표를 직접 얻을 수 있다.
5. (W10) SAM 3.1은 여러 추적 객체 간 계산을 공유하여 효율을 높인다.
6. (W11) 영화의 구조 계층은 큰 단위에서 작은 단위 순서로 `Movie → Sub-story → Scene → Shot → Frame` 이다.
7. (W11) Method 1은 VGG Face에서 먼저 학습한 뒤 KDEF로 fine-tuning하며, ResNet-50 (128×128)이 224×224보다 높은 정확도(93.65%)를 보였다.
8. (W11) QuickLook의 표정 점수 $F_E$에서 `Happy`와 `Sad`는 `0.9`로 같으며 `Neutral`(`0.3`)보다 높다.
9. (W12) SER의 reliability-weighted fusion 가중합 공식 $F(e)=\sum r_i S_i(e)$는 Dempster–Shafer Theory(DST) 결합 공식과 동일하다.
10. (W12) SER 프레임워크의 세 source(Original Prediction, Speaker's History, Emotion Co-existence)가 반드시 세 개의 서로 다른 물리 센서나 세 모달리티를 의미하는 것은 아니다.
11. (W12) Confidence 분기에서 `max probability = T1` 인 경우 `max probability > T1` 조건을 통과하므로 High Confidence로 분류된다.
12. (W14-A) A Slide 8 도식에서 `Dictionary Learning` 과 `2D CNN + Statistical Classifier` 는 Deep Learning 범주에 속한다.
13. (W14-A) HAR Method 3의 `250+ fps` 는 전체 HAR 파이프라인의 end-to-end 처리 속도이다.
14. (W14-B) MVS Method 3에서 Slave와 Master 간 encoding/decoding은 보안 암호화(encryption)가 아니라 통신 대역폭 절감을 위한 압축·변환이다.
15. (W14-B) B Slide 30 그래프의 값(`M1 3.98, M2 1.23, M3 0.45`)은 FPS이므로 값이 클수록 빠르며, M2·M3는 Raspberry Pi 3에서 실시간 동작을 달성했다.

> **정답 및 해설**
> - **1. T** [W8 Slide 13] / **2. F** (Video skim은 시청각 특징과 동적 흐름을 포함하는 짧은 클립 모음이다) [W8 Slide 15]
> - **3. F** (사전학습 가중치를 고정하고 새 과제에서 재학습 없이 유사도로 추론한다는 뜻이다) [W10 Slide 34, 36]
> - **4. F** (Open-vocabulary detection에는 의미 유사도와 위치 추정을 결합하는 regional alignment가 필요하다) [W10 Slide 41]
> - **5. T** [W10 Slide 48] / **6. T** [W11 Slide 10] / **7. T** [W11 Slide 21–22, 24] / **8. T** [W11 Slide 27]
> - **9. F** (선형 가중합은 DST 결합 공식과 다르다) [W12 Slide 8 노트, 24] / **10. T** [W12 Slide 24]
> - **11. F** (엄격 부등호 `>` 비교이므로 `= T1` 은 Medium 분기 `> T2` 로 내려간다) [W12 Slide 16]
> - **12. T** [W14-A Slide 8] / **13. F** (`250+ fps` 는 tracker MOSSE 자체의 추적 속도이다) [W14-A Slide 20]
> - **14. T** [W14-B Slide 25 노트] / **15. F** (세로축은 FPS가 아니라 `Execution time per frame`으로 값이 작을수록 빠르며, B Slide 34는 자원 제한 장치에서 실시간 미달을 명시한다) [W14-B Slide 30, 34]

### B. Multiple Choice Questions (8문항)

1. **(W8)** 진단 관련 정지 장면을 빠르게 검토해야 하는 WCE 요약에서 선호되는 형태와 전송 비용 절감의 직접적 원리는?
   - A. Video skim / 모든 프레임 무손실 전송
   - B. Keyframe extraction / 중복·비정보성 프레임 제거
   - C. Video skim / 오디오 트랙 추가
   - D. Panoptic segmentation / 배경 삭제
2. **(W10)** Grounding DINO에서 `"white cup"` 질의에 대해 후보 영역 점수가 `R1(cup)=0.88`, `R2(laptop)=0.26`, `R3(notebook)=0.19`일 때 선택되는 영역과, 이 모델이 사용하는 두 손실 함수는?
   - A. `R2` / Focal loss + L1 loss
   - B. `R1` / Contrastive loss + Localization loss
   - C. `R3` / Cross-entropy + ProgLoss
   - D. 전체 평균 / DFL + MuSGD
3. **(W11)** QuickLook에서 주인공을 식별하기 위해 결합 사용하는 얼굴 특징 추출기와 군집화 알고리즘은?
   - A. LightCNN + SOM
   - B. AlexNet + K-means
   - C. YOLO26 + RPN
   - D. FlowNet2 + DS-GRU
4. **(W11)** M-LLM으로 프레임별 캡션을 생성한 뒤 LLM으로 주변 문맥 중요도를 평가하고 전역 집계로 요약을 생성하는 최신 연구는?
   - A. InfiniBench
   - B. LVSum
   - C. LLMVS
   - D. ScriptBase
5. **(W12)** Slide 29의 한국어 멀티모달 보이스피싱 탐지에서 화자별 텍스트·음향 경로와 최종 판별 기준의 조합으로 옳은 것은?
   - A. `STT → KoBERT` + `MFCC → CNN-LSTM` → Max Score
   - B. `ORB → Autoencoder` + `VGG-19 → Cubic SVM` → Min Score
   - C. `Fourier Transform → 2D CNN` + `Dempster–Shafer` → Majority Voting
   - D. `YOLO3 → MOSSE` + `LiteFlowNet → DS-GRU` → Softmax
6. **(W12)** AVFakeBench (CVPR 2026)의 구성으로 옳은 것은?
   - A. 11개 실제 시나리오, 7가지 audio-video 멀티모달 위조 유형, 4단계 annotation
   - B. 10편 할리우드 영화, 5단계 계층, 3개 가중치 조합
   - C. 11개 RGB 행동 데이터셋, 6프레임 간격 추출, 4대 도전과제
   - D. 7개 실내/실외 감시 시점, 8-bin histogram entropy, PNG complexity
7. **(W14-A)** A Slide 39의 군중 이상행동 분석 파이프라인을 구성하는 세 요소는?
   - A. MobileNet + RPN + RoIAlign
   - B. VGG-19 밀도 맵 + RAFT optical flow + Swin Transformer
   - C. LightCNN + SOM + Bartsch 점수
   - D. CLIP + Stable Diffusion + OCR
8. **(W14-B)** B Slide 12의 MVS 데이터셋 분류에서 Outdoor이면서 동시에 파란색 채움(공개 링크 제공)으로 표시된 데이터셋은?
   - A. Office
   - B. BL-7F
   - C. Road
   - D. D4

> **정답**: `1 B`, `2 B`, `3 A`, `4 C`, `5 A`, `6 A`, `7 B`, `8 C`

### C. One-Word Answer (10문항)

| 번호 | 문제 | 정답 |
| :---: | --- | --- |
| 1 | 무선 캡슐 내시경의 영문 약어 (W8) | **WCE** |
| 2 | 예측 box와 정답 box의 교집합/합집합 비율 지표 (W10) | **IoU** |
| 3 | 중복 탐지 box를 제거하는 후처리 알고리즘 약어 (W10) | **NMS** |
| 4 | QuickLook에서 주인공 얼굴 군집화에 사용하는 알고리즘 약어 (W11) | **SOM** |
| 5 | 생성 요약과 공식 예고편의 공통 shot 비율을 공식 예고편 전체 shot 수로 나눈 지표 (W11) | **Hit Rate** |
| 6 | 사람 청각 Mel scale 기반 단기 음향 특징 약어 (W12) | **MFCC** |
| 7 | 불확실·상충 증거 결합 이론(Evidence Theory)의 약어 (W12) | **DST** |
| 8 | Conflux LSTMs에서 시점 간 상관관계 계산에 사용하는 내적 연산 (W14-A) | **Pairwise dot product** (또는 Dot product) |
| 9 | HAR Method 3에서 250+ fps로 대상을 추적하는 트래커 이름 (W14-A) | **MOSSE** |
| 10 | MVS Method 3에서 연속 프레임 간 중복 제거에 사용하는 특징 기술자 약어 (W14-B) | **ORB** |

### D. Detailed Answers & 계산 문제 (7문항)

**Q1. (W8) Keyframe extraction과 Video skimming을 출력 형식, 보존 정보, 주요 특징, 적합 응용 관점에서 비교하라.**
> **모범 답안**: Keyframe extraction(static storyboard)은 두드러진 정지 프레임 모음을 출력하여 시간 제약(timing issues)이 없고 탐색·정리(browsing & navigation)가 쉬우며 계산 복잡도를 줄여 **의료 영상(WCE)** 의 진단 관련 프레임 추출에 선호된다. 반면 Video skims(dynamic storyboard)는 짧은 동영상 클립 모음으로 시각·오디오 특징을 모두 포함하고 영상의 동적 특성(dynamic nature)을 보존해 **영화 예고편과 스포츠 하이라이트**에 적합하다. [W8 Slide 13–15]

**Q2. (W10) CLIP과 Grounding DINO의 차이를 Global alignment와 Regional alignment 관점에서 설명하고, `Grounding → SAM` 파이프라인을 서술하라.**
> **모범 답안**: CLIP은 Image/Text Encoder를 대조 학습하여 전체 이미지와 전체 문장 간 **전역 유사도(global alignment)** 를 계산하므로 zero-shot 분류와 양방향 검색에 강하지만 객체 좌표를 직접 출력하지 못한다. 반면 Grounding DINO는 Feature Enhancer, Language-Guided Query Selection, Cross-Modality Decoder를 통해 contrastive loss와 localization loss를 결합하여 문구와 개별 후보 영역을 정렬(**regional alignment**)함으로써 의미 점수와 bounding box를 함께 예측한다. 이후 `Grounding → SAM` 파이프라인에서는 탐지된 box를 **SAM**의 prompt로 전달해 이미지 인코더(1회 실행)와 경량 마스크 디코더를 거쳐 픽셀 단위 객체 마스크로 정제한다. [W10 Slide 34–45]

**Q3. (W11·계산) QuickLook에서 한 shot의 점수가 $A_S=0.80, \; M_S=0.70, \; E_S=0.60$ 이고 표정이 `Angry`($F_E=0.70$)일 때 Set 2 `(0.34, 0.12, 0.14, 0.40)` 의 융합 점수 $F_S$를 구하고, 공식 예고편 50 shot·요약 120 shot 중 공통 35 shot·주인공 출현 96 shot일 때 Hit Rate와 Appearance Rate를 구하라.**
> **모범 답안**:
> - $F_S = 0.34(0.80) + 0.12(0.70) + 0.14(0.60) + 0.40(0.70) = 0.272 + 0.084 + 0.084 + 0.280 = \mathbf{0.720}$ [W11 Slide 27–28]
> - $\text{Hit Rate} = \frac{35}{50} = \mathbf{0.70 \; (70\%)}$, $\text{Appearance Rate} = \frac{96}{120} = \mathbf{0.80 \; (80\%)}$ [W11 Slide 30]

**Q4. (W12·계산) LISTEN Slide 24의 가중치 $(r_1=0.15\text{ Original}, r_2=0.50\text{ History}, r_3=0.35\text{ Co-existence})$ 에서 `Happy` $(0.5, 0.6, 0.99)$ 와 `Neutral` $(0.58, 0, 0.79)$ 의 융합 점수 $F(\text{Happy}), F(\text{Neutral})$ 를 구하고, 고신뢰 충돌 해결(Slide 22–23)과 3-source fusion(Slide 24–25)의 차이를 설명하라.**
> **모범 답안**:
> - $F(\text{Happy}) = 0.15(0.5) + 0.50(0.6) + 0.35(0.99) = 0.075 + 0.300 + 0.3465 = \mathbf{0.7215}$
> - $F(\text{Neutral}) = 0.15(0.58) + 0.50(0) + 0.35(0.79) = 0.087 + 0 + 0.2765 = \mathbf{0.3635}$ → 최종 감정: **`Happy`**.
> - **차이**: 고신뢰 충돌 해결(Slide 22–23)은 현재 예측이 고신뢰이지만 이전 이력과 상충할 때 KB의 조합 점수를 비교해 최고 점수 조합의 마지막 감정을 고르는 규칙이고, 3-source fusion(Slide 24–25)은 현재 예측·이력 빈도 비율·공존 점수의 세 출처에 신뢰 가중치 $r_1, r_2, r_3$ 를 곱해 합산한 뒤 최대값 감정을 선택한다. [W12 Slide 22–25]

**Q5. (W14-A) HAR에서 Frame jump를 `6 → 8` 로 늘릴 때의 수치 트레이드오프를 쓰고, Conflux LSTMs의 self-reliant와 inter-reliant 처리를 비교하라.**
> **모범 답안**: 30fps 실험에서 frame jump를 `6 → 8` 로 늘리면 평균 처리 시간은 `1.12초 → 0.90초`(`0.22초` 단축)로 빨라지지만, 정확도는 `91.5% → 85.34%`(`6.16%p` 하락)로 크게 떨어지므로 정보 손실 위험이 커진다 [A Slide 17]. Conflux LSTMs에서 **view self-reliant** 단계는 각 카메라 시점의 연속 프레임 CNN 특징을 시점별 독립 LSTM으로 학습하고, **view inter-reliant** 단계는 시점별 시퀀스 표현 간 **pairwise dot product**로 시점 간 상관관계를 융합한 뒤 FC·Softmax로 행동을 분류한다. [A Slide 26–28]

**Q6. (W14-B) MVS에서 높은 프레임 감소율만으로 요약 품질을 평가할 수 없는 이유와, Method 3의 분산 처리(ORB + Encoding/Decoding) 및 실시간성 한계(B Slide 30, 34)를 설명하라.**
> **모범 답안**: 프레임 감소율(예: Office-0 `99.255%` 감소)은 분량 축소만 측정하므로 중요한 사건이 누락되었는지 알 수 없다. 따라서 **Event recall**, Precision, Recall, F1과 대표성·유용성·정보성을 함께 평가해야 한다. Method 3에서는 Slave RCD가 관심 객체(사람·차량) 샷에서 **ORB mutual information**으로 중복 프레임을 제거하고, **압축·표현 변환 목적의 encoding/decoding**(보안 암호화 아님)을 거쳐 Master RCD에서 VGG-19와 HAR을 수행한다. 비록 B Slide 30에서 프레임당 실행 시간이 `M1 3.98 → M2 1.23 → M3 0.45`로 단축되고 Raspberry Pi 3에서 구동되었으나, B Slide 34는 딥모델 객체 탐지·샷 선택 부담 때문에 **자원 제한 장치에서 실시간(real-time) 동작에 미치지 못한다**고 명시한다. [B Slide 17, 21, 24–25, 30, 34]

**Q7. (통합·자신의 의견) 수업 외 추가 응용으로 "캠퍼스 여러 출입구 CCTV의 다중 시점 영상과 음성 경보를 결합해 낙상·충돌 사건을 요약·감지하는 시스템"을 설계할 때, 방법 선택 근거·한계·검증 지표를 서술하라.**
> **모범 답안 예시**:
> 1. **선택과 목적**: 다중 CCTV에서는 동일 사건 중복과 사각지대 누락을 막기 위해 MVS의 inter-view 상관관계 기반 요약을 우선 적용하고, 선별된 핵심 구간에 HAR(시공간 행동 인식)과 오디오 이상 탐지를 결합한다.
> 2. **근거**: W14-B의 MVS Method 3은 관심 객체 중심 분할과 ORB 기반 중복 제거로 전송량을 줄이면서 Office F1 `0.93`을 달성했고, W14-A의 낙상 파이프라인은 분류 후 타임아웃 확인 및 긴급 알림으로 연결할 수 있으며, W12의 신뢰도 분기·이력 결합은 일시적 잡음에 의한 오경보를 줄인다.
> 3. **한계**: 딥모델 객체 탐지·행동 분류 연산량 때문에 자원 제한 엣지 장치에서 실시간 지연이 발생할 수 있고(B Slide 34), 야간·우천·가림에 따른 domain shift(W10 Slide 58)와 이력 과의존으로 인한 급변 감지 지연(W12)이 나타날 수 있다.
> 4. **검증**: 목표 엣지 하드웨어에서 **프레임당 실행 시간·총 지연 시간**, 사건 누락 여부를 확인하는 **Event recall**, 희귀 이상 사건의 **Recall 및 오탐률(FP)**, 실외·야간 조건별 성능을 함께 계측해 검증한다.

---

## 13. 답안 작성 구조 (4단계 프레임)

서술형이나 자기 의견을 묻는 문제에서는 결론만 짧게 끝내지 않고 다음 4단계를 연결해 작성한다.

1. **선택과 목적**: 어떤 과제·환경에서 무엇을 우선할지 분명히 밝힌다.
2. **근거**: 슬라이드 개념·수치·수업 사례를 최소 1개 이상 구체적으로 연결한다.
3. **한계**: 누락·오탐·지연·도메인 이동·주관성 등 반례와 트레이드오프를 짚는다.
4. **검증**: 그 한계를 어떤 지표(Event recall, class별 Recall, 지연 시간, 조건별 검증)와 절차로 확인할지 제시한다.

---

## 14. 시험 직전 최종 체크리스트

- [ ] **시험 정보**: 2026-12-17(목) 15:00, 국제관 33201호, 40점, 60분(별도 절차 제외), Closed-book 손글씨, 신분증·필기구, PPT/PDF 슬라이드만
- [ ] **Week 8**: 4대 난제 / Slide 12 도식 / 4대 요약 원칙(**연속성↔영화·스포츠**, **중요도 순위↔의료**) / Keyframe(static) vs Skim(dynamic) / 4대 응용 / WCE 파이프라인·전송 비용 절감
- [ ] **Week 10**: 7대 과제·box 변환 / Sliding Window·NMS·IoU(`>=0.50`) / Detector 3계열 & **YOLO26**(`ProgLoss, STAL, DFL-free, MuSGD, optional NMS-free`) / **CLIP**(frozen 의미)·**Grounding DINO**(구조 & `0.88/0.26/0.19`)·**SAM 1–3.1** / 비(`85%`)·스팸(`96%, 85.7%, 66.7%`) / 6대 도전과제
- [ ] **Week 11**: 영화 5계층(`Movie→Sub-story→Scene→Shot→Frame`) / 10편 영화·KDEF(`35 vs 70`) / 일반 멀티모달(`20–30%`) vs 제안 연구(**vision modality**) / M1(**ResNet-50 128×128 `93.65%`** vs `64.83%`, VGG Face→KDEF) / **QuickLook**(LightCNN+SOM, $F_S$, 3개 가중치, Bartsch $F_E$, Hit/Appearance Rate) / **LLMVS·InfiniBench·LVSum**
- [ ] **Week 12**: 2D vs 3D CNN(spatial=단기 평면 패턴) / Confidence 분기(`>T1`, `>T2`, Discard) / **고신뢰 충돌 해결(S22–23)** vs **3-source fusion(S24–25)** / S24(`0.7215` vs `0.3635`) & S25(`0.121` vs `0.6915`/표기 `0.691`) / **DST ≠ 가중합**, **세 source ≠ 세 센서** / `STT→KoBERT`+`MFCC→CNN-LSTM`→Max Score / **AVFakeBench**(11·7·4) / S34 통합 도식
- [ ] **Week 14**: **A Slide 8** 분류(`2D CNN+Stat`, `Dictionary Learning` = DL / `Hybrid`, `Shape-Based` = Handcrafted) / M1–4(jump 4/6/8, M2 `94.45%` 1.068s/5.4s, M3 `250+fps` tracker·단계별 시간·**A S25 번호 오기**, Conflux dot product) / 낙상 30초·군중(`VGG-19+RAFT+Swin`) / **B Slide 12 범례**(`Road/Office/BL-7F` 공개, `Office/BL-7F` GT, Indoor `D4/D5`) / B S25 그림 vs 노트 & Encoding ≠ Encryption / **B S30 Execution time per frame (`3.98 / 1.23 / 0.45`, FPS 아님)** & B S34 실시간 미달
