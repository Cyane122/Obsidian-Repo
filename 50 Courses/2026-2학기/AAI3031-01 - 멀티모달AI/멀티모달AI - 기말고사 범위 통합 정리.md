# 멀티모달AI — 기말고사 범위 통합 정리

> 학습 범위는 교수님이 지정한 PPT/PDF 슬라이드다. 주차별 개념·비교·계산·응용을 한 번에 복습하도록 정리했다. 연습문제와 답안 예시는 실제 출제 문제나 확정된 출제 예측이 아니다. Week 11은 원문 미확보로 아직 학습노트가 완성되지 않았다.

## 1. 시험 안내

| 항목 | 내용 |
| --- | --- |
| 시험일 | 2026년 12월 17일 목요일 |
| 시작 | 목요일 수업과 동일. 과목 문서의 수업 시각은 15:00 |
| 장소 | 국제관 Management Office, 33201호 |
| 배점·시간 | 40점, 답안 작성 60분 |
| 별도 진행 | 신분 확인·안내·문제 배부 또는 화면 표시·답안 회수 |
| 방식 | Closed book, 손글씨 답안 |
| 문제 유형 | True/False, Multiple Choice, One-Word Answer, Detailed Answers |
| 준비물 | 신분증, 필기구 |
| 자료 범위 | 지정 주차의 PPT/PDF 슬라이드. 논문·특허 원문 전체가 별도 범위라는 공지는 없음 |

교수 공지의 총 배점 40점과 과목의 기말 반영 비율 40%는 서로 다른 항목이다. 이 안내 표의 40은 시험 자체의 점수다.

## 2. 상세 문서와 범위

| 주차 | 주제 | 상세 문서 | 현재 범위 |
| --- | --- | --- | --- |
| 8 | Video Summarization + WCE | [주차별 정리](https://docs.google.com/document/d/1GMd6CNfXL6KN0K8PMPS2wZ1SaJ_G_1Ah/edit) | 첨부 21장 기준 |
| 10 | Object Detection | [주차별 정리](https://docs.google.com/document/d/124lj-nbDI8-yKXACEfpo694K08LrwwOl/edit) | Vision–language alignment·grounding·SAM·평가까지, 첨부 61장 |
| 11 | Video Understanding, Movie Summarization | [원문 확인 대기 문서](https://docs.google.com/document/d/1ZMUIyD2oLOnVYwzwhnmWOtz3D5c6wkgk/edit) | 시험 범위에는 포함. 원문 미확보 |
| 12 | Audio and Speech | [주차별 정리](https://docs.google.com/document/d/1lDUgLUNAnhWqZIgJjhttY97ZOQG05SPs/edit) | LISTEN·SER·fusion, 첨부 36장 |
| 14 | HAR and MVS | [주차별 정리](https://docs.google.com/document/d/1_qWLzwR_j8CsVo77IdLGl3ltVtKQdjQo/edit) | HAR 48장 + MVS 41장 |

## 3. 범위 전체를 연결하는 질문

| 주제 | 입력 | 핵심 질문 | 출력 | 실패의 예 |
| --- | --- | --- | --- | --- |
| Video summarization | 영상 | 무엇을 남길까? | keyframes 또는 skim | 중요한 장면 누락 |
| WCE summarization | 캡슐 내시경 영상 | 진단 정보와 통신 효율을 어떻게 함께 지킬까? | 진단 관련 대표 프레임 | 중요한 의료 장면 제거 |
| Object detection | 이미지, 선택적으로 text query | 무엇이 어디에 있나? | class·box·confidence | 오탐·누락·중복·위치 오류 |
| Grounding·segmentation | 이미지와 phrase·prompt | 설명한 대상은 어디이며 어떤 픽셀인가? | phrase-linked region·mask | 다른 개체 선택·경계 오류 |
| Speech emotion recognition | 음성 sequence | 어떤 감정이며 근거가 얼마나 일관적인가? | 감정 score·history·최종 감정 | 급변 감정을 history로 덮음 |
| HAR | 영상·센서 sequence | 어떤 행동이 일어나는가? | action/activity label | 가림·전환·환경 변화 오분류 |
| MVS | 여러 시점 영상 | 중요한 사건을 중복 없이 어떻게 남길까? | 여러 view를 포괄하는 요약 | 중복 또는 고유 사건 누락 |

영화 요약의 실제 입력·구조·평가 방법은 11주차 원문으로 확인해야 하므로 이 표에 임의로 확정하지 않았다.

## 4. Week 8 핵심 복습

Video summarization은 중요한 내용을 남기고 redundant frame을 제거한다. 이유는 영상 증가로 모든 영상을 직접 볼 수 없고 관리·indexing·retrieval 효율이 필요하기 때문이다. 어려움은 영상 다양성, 사용자 선호, 평가의 주관성, 보편적 평가 방법의 부재다. [W8 p.4–11]

| 비교 | Keyframe extraction | Video skim |
| --- | --- | --- |
| 형식 | 대표 정지 프레임 | 짧은 영상 구간 |
| 강점 | browsing·navigation·검색·의료 장면 확인 | 동작·시청각 정보와 흐름 |
| 수업 응용 | 진단 관련 의료 프레임 | 스포츠 하이라이트, 영화 예고편 |
| 주의 | 동작 흐름 표현이 제한됨 | 목적과 사용자에 따라 선택 구간이 달라짐 |

WCE는 Wireless Capsule Endoscopy다. Mobile-cloud assisted 요약은 중복·비정보성 frame을 줄여 전송 비용과 대역폭 부담을 낮추는 resource-conscious, bandwidth-aware 접근이다. [W8 p.15, 18–19]

W8 p.18의 기여 목록에는 WSN, Wireless Surveillance Networks의 saliency-directed visual-data prioritization과 Secure WCE도 포함된다. 구체 알고리즘은 이 목록에서 확인되지 않는다. W8 p.13 요약 원칙과 p.17 4대 응용 범주 등의 이미지 목록은 원본으로 추가 확인해야 한다.

자기 의견의 핵심: 의료 영상은 frame 감소량만 늘리면 안 된다. 중요한 진단 장면 보존과 검토 부담을 함께 평가하겠다는 근거가 필요하다. 이는 적용 의견이다.

## 5. Week 10 핵심 복습

### 시각 과제 구분

| 과제 | 출력 |
| --- | --- |
| Classification | 이미지 수준 label |
| Localization | 주요 객체 class+box |
| Detection | 여러 객체 class+box+confidence |
| Semantic segmentation | 픽셀별 class |
| Instance segmentation | 개체별 mask |
| Panoptic segmentation | 배경 class와 객체 instance 통합 |
| Grounding | phrase와 연결된 region |

근거: W10 p.12–20.

### 탐지 방법

- Two-stage: region proposal → 분류·보정. R-CNN → Fast R-CNN의 feature 공유 → Faster R-CNN의 RPN → Mask R-CNN의 mask branch와 RoIAlign.
- One-stage: 특징에서 class와 box 직접 예측. YOLO의 single pass, SSD의 multi-scale feature, RetinaNet의 Focal Loss.
- Transformer 계열: DETR, Deformable DETR, DINO, Grounding DINO. 강의는 set prediction과 전역 관계를 설명한다.
- NMS: confidence가 가장 높은 box 유지 → 높은 IoU의 낮은 점수 box 제거 → 반복. 모든 detector에 반드시 필요한 단계는 아니다.

근거: W10 p.21–28.

### 언어와 시각의 연결

Embedding은 학습 vector이며 확률·label·box 그 자체가 아니다. Cosine similarity로 방향 유사도를 비교한다. CLIP은 image/text encoder를 contrastive하게 학습하고, zero-shot 추론에서 candidate prompt와 이미지 유사도를 비교한다. Frozen encoder는 사전학습이 없다는 뜻이 아니다. [W10 p.30–37]

Global alignment는 이미지 전체와 문장, regional alignment는 phrase와 개별 box를 연결한다. Open-vocabulary detection은 추론 때 text로 개념을 지정하지만 의미 유사도와 위치 추정이 모두 필요하다. “cup”은 category, “white cup”은 속성 추가, “cup beside laptop”은 관계 추가다. [W10 p.38–42]

Grounding detector가 text-matched box를 찾고 SAM이 box prompt를 mask로 정제한다. SAM 원형은 point·box·mask prompt, SAM 2는 video memory, SAM 3는 concept prompt, SAM 3.1은 여러 객체의 계산 공유라는 강의 설명을 구분한다. [W10 p.43–48]

### 지표

IoU는 공간 일치, confidence threshold는 예측 선택과 PR curve에 영향을 준다. Precision은 예측 양성의 정밀도, recall은 실제 양성의 포괄성, AP는 한 class의 PR curve 면적, mAP는 class별 AP 평균이다. 탐지 TP는 class·IoU·GT 대응이 맞아야 한다. [W10 p.49–56]

주요 한계: 작은 객체, 가림, domain shift, rare class, edge 자원, annotation 비용, 오탐. 높은 평균 점수가 희귀 class의 실패를 가릴 수 있다. [W10 p.57–60]

## 6. Week 11 상태

정식 범위: Video Understanding (Movie Summarization). 원문이 없으므로 모델·데이터셋·실제 수업 사례·평가법은 미확인이다. W8의 video skim과 영화 예고편 설명을 연결해 생각할 수 있지만, 11주차 내용 전체를 대신하지 못한다. 이름이 알려진 영화 dataset이나 일반적 summarization 방법을 실제 강의 내용처럼 외우지 않는다.

## 7. Week 12 핵심 복습

LISTEN은 통화 사기 분석, gender recognition, age prediction, SER, fusion·reasoning을 다룬다. MFCC는 Mel scale을 이용한 compact한 음향 특징이고 spectrogram은 시간–주파수 표현이다. SER은 speech → Fourier Transform·spectrogram → 일정 시간 구간과 stacking → 3D CNN → softmax → confidence 검토와 reasoning으로 연결된다. 감정은 Neutral, Happy, Fear, Sad, Boredom, Disgust, Angry의 7개다. [W12 p.1–14]

Confidence: max probability > T1이면 high, 그렇지 않고 > T2이면 medium, 나머지는 low. 구체 임계값은 응용에 따라 바뀐다. [W12 p.16]

판단의 세 근거는 current prediction, 이전 구간 history, emotion co-existence다. History score는 이전 N개 중 해당 감정의 빈도/N이다. 충돌하면 이전 unique emotion과 현재 후보 감정 조합을 knowledge base에서 비교하고 높은 조합의 마지막 감정을 선택한다. History는 안정화에 도움이 되지만 실제 급변 감정을 놓칠 수 있다. [W12 p.17–25 및 해설]

DST는 불확실한 evidence를 결합하는 framework이고, SER reliability-weighted fusion은 세 source score의 가중 결합 예시다. 둘을 동일 공식이라고 쓰지 않는다. 세 source가 반드시 세 센서·세 모달리티는 아니다. [W12 p.8 노트, 24]

최근 동향으로 text+audio voice phishing, AVFakeBench, X-AVDT, audio/video deepfake detection이 소개된다. 이미지 중심 slide의 상세 숫자·모델 구조는 확인 없이 추가하지 않는다. [W12 p.29–33]

## 8. Week 14 HAR 핵심 복습

HAR는 여러 프레임 또는 sensor sequence로 행동과 맥락을 해석한다. RGB·depth·skeleton·wearable sensor·fusion을 구분한다. CNN은 프레임의 공간 특징, sequence model은 시간 관계를 담당한다. 3D CNN도 시간축을 처리할 수 있다. [HAR p.3–8]

| 방법 | 핵심 |
| --- | --- |
| 1 | AlexNet feature + deep BiLSTM. 매 6번째 frame을 사용하는 설정 |
| 2 | MobileNet saliency + FlowNet2 optical flow + GAP + multi-layer LSTM |
| 3 | Lightweight CNN + tracker + deep skip-connections GRU, 계산량 감소 |
| 4 | Conflux LSTMs. view별 self-reliant sequence, pairwise dot product의 inter-reliant 관계, FC 분류 |

근거: HAR p.15–28. Tracker의 250fps 이상을 전체 HAR의 end-to-end 속도로 쓰지 않는다.

Frame jump 실험: 4→6→8에서 시간 1.725→1.12→0.90초, accuracy 92.2→91.5→85.34%. 빨라진 만큼 정보 손실이 늘 수 있으며 jump 6은 이 실험의 절충점으로 해석할 수 있다. [HAR p.17]

한계는 camera motion, occlusion, background, 사람·시점·크기 변화, 행동 전환, annotation 품질, non-stationarity, 계산량이다. 미래 방향은 경량화, transformer, multimodal, multi-view, group activity, 시간·위치 localization, intention reasoning 등이다. [HAR p.9, 33–34]

## 9. Week 14 MVS 핵심 복습

MVS는 여러 view에서 중요한 사건을 포괄하고 시점 내·시점 간 중복을 줄인다. Preprocessing → feature extraction → post-processing → summary generation을 거친다. [MVS p.4–8]

| 방법 | 핵심 |
| --- | --- |
| 1 | Target appearance 기반 shot, CNN dense feature, deep BiLSTM keyframe 선택 |
| 2 | Embedded vision, object detection, entropy·complexity 정보량, IoT 후속 정보 |
| 3 | 불확실·안개 환경, 관심 사람·차량, ORB 중복 감소, master RCD의 inter-view 관계·HAR |

근거: MVS p.16–29. Encoding/decoding은 compact representation으로 전송량을 줄이고 복원하는 역할이며 암호화와 같지 않다. RCD=Resource-Constrained Device. [MVS p.25]

Office 결과표의 M1/M2/M3 F1은 0.90/0.91/0.93이다. 하지만 요약 성능과 속도를 같이 봐야 한다. 강의는 자원 제한 장치에서 proposed methods가 실시간으로 작동하지 못한다고 명시한다. [MVS p.27, 34]

평가에서는 frame 감소량 외에 precision, recall, F1, event recall과 대표성·유용성·정보성을 본다. 후속 summary analysis가 HAR에 한정되며 사건 위치·종류 정보와 다른 분석 task로의 확장이 한계·미래 방향이다. [MVS p.17, 22, 34]

## 10. 데이터셋 비교 — 지난 퀴즈 대비

### UCF101 vs. HMDB51 [HAR p.11]

| 축 | UCF101 | HMDB51 |
| --- | --- | --- |
| 모달리티 | RGB | RGB |
| 행동 class, 강의값 | 101 | 51 |
| 영상 수, 강의값 | 13,320 | 약 7,000 |
| 공통 목적 | 행동 인식 | 행동 인식 |
| 비교 한계 | 규모만으로 난이도 판단 불가 | 동일한 모델·split·metric인지 확인 |

답안은 공통점 → 차이 → 적용상 의미 → 단정할 수 없는 점 순서로 쓴다. 수집 출처나 annotation 상세가 원문에 없으면 지어내지 않는다. UCF50의 ‘영상 50’ 등 의심되는 행을 다른 표의 확정 수치로 전파하지 않는다.

### Office vs. Road [MVS p.12–13, 17, 22, 26]

| 축 | Office | Road |
| --- | --- | --- |
| 환경 | Indoor | Outdoor |
| 강의 사례 | 여러 사무실 view, per-view·방법별 결과 | handheld sample, fog 적용, 사용자 평가 |
| 주요 검토, 해설 | 시점 간 중복·가림·사건 포괄 | 카메라 움직임·가시성·야외 변화 |
| 결론 | 실내 성능을 야외에 바로 일반화할 수 없음 | 일부 Road 예시가 모든 기상 조건을 보장하지 않음 |

공개 여부와 GT 유무는 원본의 색·굵기·기울임 표시로 구분되므로 추출 텍스트만으로 단정하지 않는다.

### 비교 답안 공통 틀

“A와 B는 ___를 평가하는 공통점이 있다. A는 ___, B는 ___라는 차이가 있다. 이 차이는 ___ 조건에서 필요한 입력·모델·평가에 영향을 준다. 따라서 나는 같은 ___ 조건에서 비교하고 ___ 실패를 따로 확인하겠다.”

나머지 주차의 본문에서 확인되지 않은 named dataset 쌍은 추가하지 않았다. 실제 표가 이미지로 있다면 원본 확인 뒤 이 틀에 채운다.

## 11. 수업 사례와 추가 사례 — 구분 연습

| 주차 | 슬라이드 사례 | 추가 제안 | 답안에서 설명할 것 |
| --- | --- | --- | --- |
| 8 | WCE, 감시, 스포츠, 영화 예고편 | 온라인 강의 복습 요약 | 보존 정보와 출력 형식 |
| 10 | cereal box·planogram, butterfly/moth query, 도로 근처 pool, 로봇의 packet, 선택적 편집 | 실험대의 열원 옆 용매 용기 검색 | 속성·관계·box/mask, 오류 검토 |
| 12 | 통화 사기, 감정 history와 Happy–Sad 충돌 | 상담 훈련의 감정 변화 후보 표시 | 단일 예측과 맥락의 관계, 불확실성 |
| 14 HAR | 낙상, 요가, 작업자, 군중, 운전자 | 재활 동작 피드백 | 공간·시간·모달리티·환경 변화 |
| 14 MVS | Office, Road, 감시, 주차장 | 캠퍼스 사건의 여러 출입구 요약 | 시점 간 중복과 고유 사건 보존 |

추가 사례는 ‘수업에서 본 것’으로 쓰지 않는다. 추가 사례 답안에는 입력 → 처리 → 출력 → 이점 → 실패 조건과 평가를 붙인다.

## 12. 계산·용어 카드

| 항목 | 외울 관계 | 연습 결과 |
| --- | --- | --- |
| Box 변환 | x₁=x−w/2, x₂=x+w/2, y도 동일 | (160,120,480,360) → center(320,240), size(320,240) |
| IoU | 교집합/(A+B−교집합) | A=B=100, 교집합60 → 약0.429 |
| Precision | TP/(TP+FP) | TP8, FP2 → 0.8 |
| Recall | TP/(TP+FN) | TP8, FN4 → 약0.667 |
| F1, 보충식 | 2PR/(P+R) | 위 P,R이면 약0.727 |
| History | 이전 N개 중 감정 빈도/N | Happy3/5 → 0.6 |
| 가중합, source 대응 명시 | F(e)=ΣrᵢSᵢ(e) | 0.2×0.8+0.5×0.6+0.3×0.4=0.58 |
| Frame 유지율 | 출력 frame/입력 frame | 126/16910≈0.745% |
| 감소율 | 1−유지율 | 위 예 약99.255% |
| 정확도 차이 | percentage point로 표현 | 91.5%→85.34%는 6.16%p 감소 |

TP/FP/FN 한 시점의 값만으로 AP·mAP를 계산할 수 없다. confidence에 따른 전체 PR 관계와 class별 결과가 필요하다.

## 13. 헷갈리기 쉬운 항목과 자료상 주의

| 혼동 | 정확히 구분할 내용 |
| --- | --- |
| Open vocabulary vs. open set | Text로 찾을 개념을 지정하는 것과 미지 class·평가 설정을 다루는 것은 다름 |
| HAR open set 표현 | 본문 p.29–30은 환경·scenario 차이, p.29 노트는 unknown rejection이라는 일반 의미. 질문 맥락에 맞게 구분 |
| Global similarity vs. detection | 이미지–text 유사도가 높아도 box가 자동으로 보장되지 않음 |
| SAM 원형 vs. SAM 3 | 원형의 visual prompt와 최신 concept prompt 설명 구분 |
| IoU vs. confidence | 위치 일치와 예측 선택 기준 |
| DST vs. 가중합 | 불확실성 evidence framework와 SER의 구체 가중 결합 예시 |
| SER p.24 수치 | 표시 결과 0.7215·0.3635와 source 이름·S값 순서가 불일치. source–score–weight 대응을 먼저 적고 계산 |
| SER p.25 최종값 | 재현에 필요한 모든 대응이 본문에 명확하지 않아 독립 계산문제로 외우지 않음 |
| MVS BL-7F F1 | p.27의 M3 P=.85,R=.88,F1=.85. 표시 P,R의 조화평균 약.865와 차이 있어 단순 동일시하지 않음 |
| MVS 사용자 평균 | p.22 평균은 약8.0/8.0/8.7 수준으로 해석. 표시 소수값의 작은 불일치를 우열로 과장하지 않음 |
| Component FPS vs. 전체 성능 | Tracker 속도를 HAR 전체 속도로 쓰지 않고 embedded 적용을 실시간 달성과 동일시하지 않음 |
| 높은 압축·감소율 vs. 좋은 요약 | 중요한 사건 보존이 별도 필요 |

## 14. 유형별 연습문제

### A. True/False

1. 영상 요약의 최선 기준은 사용자·응용과 무관하다.
2. Video skim은 동적 시청각 정보를 표현하는 데 적합하다.
3. CLIP embedding은 객체 box와 같다.
4. Open-vocabulary detection은 지역 의미 정렬과 위치 추정이 필요하다.
5. IoU threshold와 confidence threshold는 같은 것이다.
6. SER history score는 이전 구간의 빈도로 계산할 수 있다.
7. SER의 세 source는 반드시 서로 다른 세 센서다.
8. BiLSTM은 과거와 미래 문맥을 활용한다.
9. Frame jump가 커지면 항상 정확도가 높아진다.
10. MVS는 중요한 사건 포괄과 inter-view 중복 감소를 함께 고려한다.
11. Encoding은 이 강의 구조에서 반드시 보안 암호화를 뜻한다.
12. Embedded device를 사용했으므로 제안 MVS 방법은 실시간이다.

정답: 1 F, 2 T, 3 F, 4 T, 5 F, 6 T, 7 F, 8 T, 9 F, 10 T, 11 F, 12 F. 거짓 문장은 위의 개념 구분표를 이용하여 한 문장으로 고쳐 쓰는 연습을 한다.

### B. Multiple Choice

1. 학습 가능한 proposal 도입 모델: A R-CNN / B Fast R-CNN / C Faster R-CNN / D CLIP → C.
2. 중복 box 억제: A NMS / B MFCC / C Fourier Transform / D GAP → A.
3. 이전 Happy 3/5 history score: A .3 / B .4 / C .6 / D .8 → C.
4. 강의의 outdoor MVS dataset: A Office / B Lobby / C Road / D BL-7F → C.
5. View 간 correlation 계산에 해당하는 것: A pairwise dot product / B MFCC / C NMS / D OCR → A.
6. 진단 관련 정지 장면 탐색에 적합한 요약 출력: A keyframes / B 감정 label / C class 없는 확률 / D 전체 영상 무조건 유지 → A.

### C. One-Word Answer

| 설명 | 답 |
| --- | --- |
| 무선 캡슐 내시경 | WCE |
| 대표 정지 영상 | Keyframe |
| 영역 교집합/합집합 | IoU |
| 중복 탐지 억제 | NMS |
| Contrastive Language–Image Pretraining | CLIP |
| 음성 감정 인식 | SER |
| Mel-Frequency Cepstral Coefficients | MFCC |
| 인간 행동·활동 인식 | HAR |
| 다중 시점 영상 요약 | MVS |
| Resource-Constrained Device | RCD |

### D. Detailed Answers

1. Keyframe과 video skim을 비교하고 수업 응용을 하나씩 쓰라.
2. UCF101과 HMDB51 또는 Office와 Road를 같은 축으로 비교하라.
3. CLIP과 grounding detector의 역할 차이를 설명하라.
4. Text로 대상을 선택하여 pixel mask를 만드는 과정을 설명하라.
5. 감정 예측에 history·공존 지식을 결합하는 이점과 위험을 설명하라.
6. HAR에서 frame jump를 늘리는 선택에 동의하는지 수치와 함께 쓰라.
7. Conflux의 self-reliant와 inter-reliant를 비교하라.
8. MVS에서 높은 frame 감소율만으로 품질을 평가할 수 없는 이유를 쓰라.
9. 수업 밖 응용 하나를 제안하고 입력·출력·실패 조건·평가를 설명하라.
10. MVS Method 3을 실시간 대응에 쓰려면 무엇을 검증할지 쓰라.

## 15. 자기 의견을 답안으로 만드는 방식

‘좋을 것 같다’만으로 끝내지 말고 다음 네 요소를 연결한다.

1. 선택과 목적: 어떤 task·환경에서 무엇을 우선할지 밝힌다.
2. 근거: 슬라이드 개념·실험 수치·수업 사례를 하나 연결한다.
3. 한계: 누락·오탐·지연·환경 변화 등 반례를 든다.
4. 검증: 그 한계를 어떤 지표·조건·검토 절차로 확인할지 제안한다.

예시: “의료 WCE에서는 전송량 감소만을 최우선하지 않겠다. 강의의 요약은 중복 프레임을 줄이는 장점이 있지만 진단에 중요한 드문 장면이 사라질 수 있다. 따라서 진단 관련 장면 보존을 먼저 검증하고, 그 조건을 만족하는 범위에서 전송량과 검토 시간을 줄이겠다.”

예시: “매장에서는 open-vocabulary detection이 새 상품을 text로 지정할 수 있어 유용하다. 다만 작은 상품·가림·유사 포장 때문에 누락과 오탐이 발생할 수 있으므로 전체 평균 점수와 함께 상품별 recall을 확인하겠다. Planogram 비교와 OCR도 각각의 오류를 검토해야 한다.”

## 16. 복습 순서

첫째, task의 입력·출력을 구분하고 용어를 설명한다. 둘째, 두 데이터셋·두 방법을 같은 축으로 비교한다. 셋째, box·IoU·precision/recall·history·frame 비율을 손으로 계산한다. 넷째, 주차마다 수업 사례 하나와 추가 사례 하나를 말한다. 마지막으로 자기 의견 문제를 근거·한계·검증까지 손글씨로 연습한다.

11주차 원문 확보 전에는 전체 범위 학습을 마쳤다고 판단하면 안 된다. 또한 이미지 중심 슬라이드의 도표·dataset 표는 상세 노트의 확인 범위와 구분하여 원본으로 복습한다.

## 출처와 상세 위치

- 교수 공지: 사용자가 제공한 기말고사 안내.
- W8: 「Week08_Video Summarization and WCE(2).pptx」 p.4–19.
- W10: 「Vision-Language Alignment and Open Vocabulary Object Detection_Final(1).pptx」 p.3–60.
- W12: 「Week12_Audio and Speech (Call Analysis_LISTEN)(1).pptx」 p.1–33.
- HAR: 「Week_14_A_Human_Action_&_Activity_Recoginition(1).pptx」 p.3–40.
- MVS: 「Week_14_B_Multi-view_Video_Summarization(1).pptx」 p.3–34.

모든 p.는 파일의 슬라이드 순서다. 수업 슬라이드에 링크된 논문·특허·저장소 전체를 시험 범위로 추가하지 않았다.
