# 방법론 (Methodology)

## 목차
- [개요](#개요)
- [Fusion Prompt 설계](#fusion-prompt-설계)
- [Context Engineering](#context-engineering)
- [Chain-of-Thought 통합](#chain-of-thought-통합)
- [전체 파이프라인](#전체-파이프라인)

---

## 개요

본 연구는 Dense Video Captioning (DVC)을 위한 **Fusing Prompt (FP)** 방법론을 제안합니다. FP는 여러 개의 중간 설명(intermediate descriptions)을 하나의 일관된 프롬프트로 명시적으로 통합하여, 단일 추론 과정 내에서 맥락 인식 추론과 제어된 캡션 생성을 가능하게 합니다.

### 핵심 통찰

> **"단순한 캡션 융합은 비일관적인 결과를 생성한다"**

초기 실험에서 naive한 방식의 캡션 융합은 낮은 CIDEr 점수(27.9)를 기록했습니다. 이는 단순히 클립 캡션들을 나열하는 것만으로는 충분하지 않다는 것을 보여줍니다.

---

## Fusion Prompt 설계

### 정의

**Fusing Prompt (FP)** 는 여러 중간 설명을 단일 coherent prompt로 명시적으로 통합하는 구조화된 프롬프팅 방법입니다.
```
입력: 원본 세그먼트 캡션 + 클립 캡션 리스트
      ↓
   [Fusion Prompt]
      ↓
출력: 개선된 세그먼트 캡션
```

### 설계 원칙

#### 1. 명시적 통합 (Explicit Integration)
- 단순 나열이 아닌 **구조화된 융합**
- 원본 캡션의 핵심 의미 보존
- 클립 캡션의 시각적 디테일 선택적 추가

#### 2. 단일 추론 패스 (Single Inference Pass)
- 여러 단계 없이 **한 번의 추론**으로 완성
- 효율성과 일관성 보장
- VLM의 통합 추론 능력 활용

#### 3. 맥락 인식 생성 (Context-Aware Generation)
- 원본 캡션의 **스타일** 유지
- 원본 캡션의 **추상화 수준** 유지
- Ground Truth 기반 **목표 스타일** 학습

### 핵심 구성 요소
```markdown
┌───────────────────────────────────────────┐
│           CORE FUSION STRATEGY            │
├───────────────────────────────────────────┤
│ 1. Role-based: [Expert Summarizer]        │
│ 2. Constraints: [Preserve Meaning/Style]  │
│ 3. Learning: [Few-shot / Success Cases]   │
│ 4. Logic: [Chain-of-Thought]              │
└───────────────────────────────────────────┘
```

### 프롬프트 진화 과정

#### Prompt Version 1 (Initial)
```
CIDEr: 27.9 | METEOR: 8.6
```
- 기본적인 instruction만 제공
- few-shot examples 부족
- 명확한 제약 조건 없음
- **문제점**: 비일관적 출력, 스타일 변형

#### Refined Fusion Prompt (Final)
```
CIDEr: 43.9 (+57%) | METEOR: 9.6 (+11.6%)
```
- Context Engineering 적용
- 구조화된 CoT 추가
- GT 기반 스타일 가이드
- Few-shot examples 강화

### 실제 동작 예시

#### Example 1: 변경 불필요 (No Enhancement)
```markdown
**입력**
- Clip Captions: "Stir vegetables, add oregano...", "Mix chocolate syrup..."
- Original: "Add thyme and a bay leaf to the pot."

**판단**
- 클립 캡션과 원본 캡션의 재료가 다름 (oregano vs thyme)
- 관련 없는 정보는 추가하지 않음

**출력**
"Add thyme and a bay leaf to the pot." (변경 없음)
```

#### Example 2: 디테일 추가 (Detail Enhancement)
```markdown
**입력**
- Clip Captions: "Cook macaroni...", "Add butter, worcestershire sauce..."
- Original: "Stir the contents of the pot."

**판단**
- "contents" → 구체적 재료로 대체 가능
- 클립에서 macaroni, butter, sauces 확인

**출력**
"Stir macaroni, butter and sauces in the pot."
```

---

## Context Engineering

### 정의

**Context Engineering**은 전통적인 prompt engineering을 확장하여, 외부 지식과 내부 추론 프로세스를 프롬프트에 체계적으로 통합하는 구조화된 접근법입니다.

### 전통적 Prompt Engineering vs Context Engineering

| 측면 | 전통적 Prompt Engineering | Context Engineering |
|------|---------------------------|---------------------|
| **초점** | 효과적인 instruction 작성 | 맥락 정보의 체계적 통합 |
| **범위** | 단일 instruction | Instruction + Context + Reasoning |
| **목표** | 원하는 출력 유도 | 복잡한 정보 합성 및 추론 |
| **적용** | 단순 task | 복잡한 multi-stage task |

### 핵심 구성 요소

#### 1. Ground Truth (GT) 통합

**목적**: 목표 스타일과 사실 내용에 대한 앵커 제공
```markdown
YouCook2 Gold Label 활용:
- 언어적 스타일 학습
- 추상화 수준 이해
- 핵심 사실 내용 파악
```

**구체적 활용**:
- 원본 세그먼트 캡션을 "참조 스타일"로 제공
- GT 형식에 맞춰 출력 생성
- 사실성 검증의 기준점

#### 2. 구조화된 Chain-of-Thought (CoT)

**목적**: 단계별 추론을 통한 복잡한 정보 합성
```markdown
추론 흐름:
1. 핵심 요소 식별 (key nouns/actions)
2. 시각적 디테일 교차 참조
3. 관련성 판단
4. 선택적 삽입 수행
5. 최종 캡션 생성
```

**효과**:
- 체계적인 정보 통합
- 의미론적 비일관성 감소
- 시간적 정렬 개선

#### 3. Fidelity & Style Constraints

**목적**: Hallucination 방지 및 스타일 일관성 유지
```markdown
제약 조건:
✓ 원본 의미 충실성 유지
✓ 언어적 스타일 보존
✓ 추상화 수준 일치
✗ 관련 없는 정보 추가 금지
✗ 사실과 다른 내용 생성 금지
```

### Context Engineering의 장점

| 문제점 | 단순 Prompt | Context Engineering |
|--------|-------------|---------------------|
| **비일관성** | 발생 빈번 | 구조화된 추론으로 완화 |
| **Hallucination** | 높은 위험 | Fidelity constraints로 감소 |
| **스타일 변형** | 예측 불가 | GT 기반 앵커링 |
| **정보 누락** | 빈번함 | CoT로 체계적 검토 |

### 실제 적용 사례

#### Case Study: YouCook2 Dataset

**문제 상황**:
```
Pre-fusion: "Add red chili powder red chili powder and salt to the pan."
             (중복 발생, 누락된 action)
```

**Context Engineering 적용**:
```markdown
1. GT 스타일 학습: 간결하고 명확한 표현
2. CoT 추론:
   - 핵심 요소: red chili powder, salt
   - 추가 시각 정보: grating an onion
   - 중복 제거 필요
3. Fidelity 검증: 모든 요소가 클립에 존재
```

**결과**:
```
Post-fusion: "Add red chili powder and salt to the pan while grating an onion."
             (중복 제거, 디테일 추가, 스타일 개선)
```

---

## Chain-of-Thought 통합

### CoT Prompting이란?

Chain-of-Thought (CoT) prompting은 모델이 **단계별 추론 과정**을 거쳐 복잡한 문제를 해결하도록 유도하는 기법입니다.

### DVC에서의 CoT 적용

#### 단계별 추론 흐름
```markdown
┌─────────────────────────────────────────┐
│  Step 1: 핵심 요소 식별                  │
├─────────────────────────────────────────┤
│  Input:  원본 세그먼트 캡션              │
│  Output: 핵심 명사/동사 리스트           │
│                                          │
│  예시:                                    │
│  "Add cloves to a pot"                  │
│  → [cloves, pot, add]                   │
└─────────────────────────────────────────┘
           ↓
┌─────────────────────────────────────────┐
│  Step 2: 클립 캡션 수집                  │
├─────────────────────────────────────────┤
│  Input:  클립 레벨 캡션들                │
│  Output: 시각적 디테일 후보 집합          │
│                                         │
│  예시:                                  │
│  ["Add water", "Add ginger", ...]       │
└─────────────────────────────────────────┘
           ↓
┌─────────────────────────────────────────┐
│  Step 3: 매칭 디테일 확인                │
├─────────────────────────────────────────┤
│  Decision: 클립 캡션이 핵심 요소에 대한   │
│            구체적 디테일을 포함하는가?    │
│                                         │
│  예시:                                   │
│  "Add water" → "pot"에 관련 (Yes)        │
│  "Cut onion" → 관련 없음 (No)            │
└─────────────────────────────────────────┘
           ↓
┌─────────────────────────────────────────┐
│  Step 4a: (Yes) 디테일 삽입              │
├─────────────────────────────────────────┤
│  Output: 원본 + 삽입된 디테일             │
│                                         │
│  예시:                                   │
│  "Add cloves to a pot"                  │
│  → "Add cloves to a pot with water      │
│     and ginger"                         │
└─────────────────────────────────────────┘
           ↓
┌─────────────────────────────────────────┐
│  Step 4b: (No) 원본 유지                 │
├─────────────────────────────────────────┤
│  Output: 원본 캡션 (변경 없음)            │
└─────────────────────────────────────────┘
           ↓
┌─────────────────────────────────────────┐
│  Step 5: 최종 캡션 생성                  │
├─────────────────────────────────────────┤
│  Output: 평가용 단일 coherent 캡션       │
└─────────────────────────────────────────┘
```

### CoT 적용의 효과

#### 정량적 개선

| Metric | Without CoT | With CoT | Improvement |
|--------|-------------|----------|-------------|
| CIDEr | 27.9 | 43.9 | **+57.3%** |
| METEOR | 8.6 | 9.6 | **+11.6%** |
| ROUGE-L | 9.7 | 11.6 | **+19.6%** |
| BLEU-4 | 1.3 | 3.4 | **+161.5%** |

#### 정성적 개선

**Without CoT (Poor Prompt)**:
```
"The video demonstrates how to prepare calamari ... dusting 
chicken with flour in separate clips."
```
❌ 문제점:
- 부정확한 객체 (chicken vs calamari)
- 장황한 표현
- GT 스타일과 불일치

**With CoT (Final Prompt)**:
```
"Coat calamari in flour, salt, and pepper."
```
✅ 개선점:
- 정확한 객체 식별
- 간결한 표현
- GT 스타일 일치

### CoT 프롬프트 설계

#### 핵심 지시문
```
"Think step by step:"

1. Identify any specific objects or actions repeatedly 
   mentioned in the clip captions.

2. Determine if those details can make the original 
   caption more concrete or vivid.

3. If yes, incorporate the most important ones into 
   the original sentence while preserving its tone. 
   If not, return the original as-is.
```

#### Few-shot Examples의 역할

CoT는 **few-shot examples**와 결합될 때 더욱 효과적입니다:
```markdown
Example 1: Enhancement 사례
- 입력: 일반적 표현
- 추론: 디테일 추가 가능
- 출력: 구체화된 표현

Example 2: No-change 사례  
- 입력: 이미 충분히 구체적
- 추론: 개선 불필요
- 출력: 원본 유지

Example 3: Irrelevant 사례
- 입력: 관련 없는 클립 정보
- 추론: 무시 필요
- 출력: 원본 유지
```

---

## 전체 파이프라인

### 아키텍처 개요
```markdown
┌──────────────────────────────────────────────────┐
│                Input Video                       │
└────────────────┬─────────────────────────────────┘
                 │
                 ▼
┌──────────────────────────────────────────────────┐
│  Stage 1: Event Segmentation                     │
│  ─────────────────────────────────────────────   │
│  • HiCM2 / HowtoCaption / 기존 DVC 모델 사용      │
│  • 타임스탬프 기반 이벤트 경계 검출                │
│  • Output: Event segments [(t_start, t_end), ...]│
└────────────────┬─────────────────────────────────┘
                 │
                 ▼
┌──────────────────────────────────────────────────┐
│  Stage 2: Temporal Trimming (선택적)              │
│  ─────────────────────────────────────────────   │
│  Method 선택:                                     │
│    ├─ Fixed Interval (균등 분할)                 │
│    ├─ Aggregate Grouping (전역 의미 일관성)      │
│    ├─ Local Grouping (지역 유사도)               │
│    └─ Scene Detection (시각적 전환)              │
│  • Output: Sub-clips [clip_1, clip_2, ...]      │
└────────────────┬─────────────────────────────────┘
                 │
                 ▼
┌──────────────────────────────────────────────────┐
│  Stage 3: Clip-level Captioning                  │
│  ─────────────────────────────────────────────   │
│  • Model: InternVL3-7B                           │
│  • 각 클립에 대해 4가지 프롬프트 사용:            │
│    ├─ Describe: 핵심 행동 설명                   │
│    ├─ Object: 가시적 객체 나열                   │
│    ├─ Action: 주요 동작 식별                     │
│    └─ Summary: 간략한 요약                       │
│  • Output: Clip captions [c_1, c_2, ...]        │
└────────────────┬─────────────────────────────────┘
                 │
                 ▼
┌──────────────────────────────────────────────────┐
│  Stage 4: Fusing Prompt-based Caption Fusion     │
│  ─────────────────────────────────────────────   │
│  ┌────────────────────────────────────────────┐ │
│  │   Fusion Prompt 구성                       │ │
│  │                                            │ │
│  │  • GT 기반 스타일 학습                      │ │
│  │  • CoT 추론 활성화                         │ │
│  │  • Few-shot examples 제공                  │ │
│  │  • Fidelity constraints 적용               │ │
│  └────────────────────────────────────────────┘ │
│                                                  │
│  Input:                                          │
│    - Original segment caption (베이스라인)       │
│    - Clip captions (디테일 소스)                 │
│                                                  │
│  Process:                                        │
│    1. 핵심 요소 식별                             │
│    2. 디테일 매칭                                │
│    3. 선택적 삽입                                │
│    4. 스타일 검증                                │
│                                                  │
│  Output: Enhanced segment caption                │
└────────────────┬─────────────────────────────────┘
                 │
                 ▼
┌──────────────────────────────────────────────────┐
│            Final DVC Output                      │
│                                                  │
│  [(t_start, t_end, enhanced_caption), ...]       │
└──────────────────────────────────────────────────┘
```

### 단계별 상세 설명

#### Stage 1: Event Segmentation

**입력**: 원본 비디오 (untrimmed)

**처리**:
- 기존 DVC 모델 활용 (HiCM2, HowtoCaption 등)
- 또는 벤치마크 데이터셋의 GT 경계 사용

**출력**:
```python
events = [
    (start_time=0.0, end_time=15.3),
    (start_time=15.3, end_time=32.7),
    ...
]
```

#### Stage 2: Temporal Trimming

**입력**: 각 이벤트 세그먼트

**방법 선택 가이드**:

| Method | 장점 | 단점 | 사용 시나리오 |
|--------|------|------|---------------|
| **Fixed Interval** | 간단, 빠름 | 의미 경계 무시 | 빠른 프로토타이핑 |
| **Scene Detection** | 시각적 전환 포착 | 과도한 분할 가능 | 장면 변화 많은 영상 |
| **Local Grouping** | 미세 변화 감지 | 중간 계산 비용 | 연속적 행동 영상 |
| **Aggregate Grouping** | 의미적 일관성 | 높은 계산 비용 | **최고 성능** (권장) |

**출력**:
```python
sub_clips = [
    (start=0.0, end=5.1),
    (start=5.1, end=10.8),
    (start=10.8, end=15.3)
]
```

#### Stage 3: Clip-level Captioning

**입력**: 각 sub-clip

**처리**:
```markdown
각 클립에서 16개 프레임 균등 샘플링
↓
InternVL3-7B에 4가지 프롬프트 적용
↓
4개의 관점별 캡션 생성
```

**프롬프트 템플릿**:

1. **Describe**:
```
   "Concise sentence focusing on core action"
   → "Person pours water into pot"
```

2. **Object**:
```
   "List visible objects"
   → "pot, water, spoon, stove"
```

3. **Action**:
```
   "Identify the main action"
   → "pouring"
```

4. **Summary**:
```
   "Brief overall summary"
   → "Preparation of cooking ingredients"
```

**출력**:
```python
clip_captions = {
    'describe': "Person pours water into pot",
    'object': "pot, water, spoon, stove",
    'action': "pouring",
    'summary': "Preparation of cooking ingredients"
}
```

#### Stage 4: Caption Fusion

**핵심 메커니즘**: Fusing Prompt (FP)

**입력**:
- Original segment caption (from Stage 1)
- Clip captions (from Stage 3)
- YouCook2 GT (style reference)

**Fusion Prompt 구조**:
```
You are an expert in summarizing fine-grained video clip 
descriptions into concise and coherent segment captions.

[Role-based Instruction]

You are given:
- A list of short captions (clip-level)
- The original caption (style reference)

[Constraint-based Generation]

Your task:
- Keep the tone and abstraction level
- Enrich with specific objects/actions from clips
- If no meaningful enhancement possible, return original

[CoT Prompting]

Think step by step:
1. Identify key objects/actions in original
2. Check if clip captions add concrete details
3. If yes, incorporate while preserving tone
4. If no, return original as-is

[Few-shot Examples]

Example 1: [Enhancement case]
Example 2: [No-change case]
Example 3: [Irrelevant detail case]

[Input]

Original Segment Caption: <input_seg>
Clip Captions: <input_clips>

Generate rewritten caption (1 sentence, 20-25 words):
```

**추론 과정 (CoT)**:
```markdown
Step 1: 핵심 요소 식별
Original: "Add cloves to a pot"
→ [cloves, pot, add]

Step 2: 클립 캡션 검토
Clip 1: "Add cloves"
Clip 2: "Pour water into pot"
Clip 3: "Add ginger to pot"

Step 3: 매칭 확인
- "pot" + "water" → 구체화 가능 ✓
- "pot" + "ginger" → 추가 정보 ✓

Step 4: 선택적 삽입
"Add cloves to a pot"
→ "Add cloves to a pot with water and ginger"

Step 5: 스타일 검증
✓ 간결성 유지
✓ 명령형 어조 유지
✓ GT 스타일 일치
```

**출력**:
```
"Add cloves to a pot with water and ginger."
```

### 성능 비교

| Pipeline Stage | CIDEr | METEOR | 설명 |
|----------------|-------|--------|------|
| **Baseline** (Stage 1만) | 71.84 | 12.80 | HiCM2 원본 출력 |
| **+ Trimming** (Stage 1-2) | 72.3 | 12.9 | +0.6% (미미한 개선) |
| **+ Naive Fusion** (Stage 1-3) | 27.9 | 8.6 | -61% (성능 하락!) |
| **+ FP (Context Engineering)** | **73.12** | **13.27** | **+1.8%** (안정적 개선) |
| **FP (최적화)** | **43.91** | **9.62** | 152 videos만으로 경쟁력 확보 |

### 실행 환경
```markdown
**Hardware**
- GPU: RTX 5090
- Framework: PyTorch 2.7.1
- CUDA: 12.8

**Model**
- VLM: InternVL3-7B
- 용도: Clip captioning + Fusion

**Dataset**
- YouCook2 validation set
- 152 videos (computational constraints)
- Random seed: 42 (reproducibility)

**Evaluation**
- Metrics: CIDEr, METEOR, BLEU-4, ROUGE-L
- CIDEr가 primary metric (fine-grained 표현 민감도)
```

---

## 핵심 인사이트

### 1. Prompt > Trimming
```markdown
Trimming 개선: +0.6% CIDEr
Prompt 개선: +57% CIDEr

→ Prompt engineering이 더 큰 영향력
```

### 2. Naive Fusion은 해롭다
```markdown
No Fusion: 71.84 CIDEr
Naive Fusion: 27.9 CIDEr (-61%)

→ 구조화된 융합 전략 필수
```

### 3. Context Engineering의 힘
```markdown
Simple Prompt: 27.9 CIDEr
+ GT Context: 35.2 CIDEr (+26%)
+ CoT: 39.5 CIDEr (+12%)
+ Few-shot: 43.9 CIDEr (+11%)

→ 각 요소가 누적적으로 기여
```

### 4. 단일 추론의 효율성
```markdown
Multi-stage refinement: 여러 번 호출
Fusing Prompt: 단일 호출

→ 효율성 + 일관성 동시 확보
```

---

## 향후 확장 가능성

### 1. 다른 Video Understanding Tasks
- Video Question Answering
- Video Summarization
- Action Recognition with descriptions

### 2. 자동화된 Prompt Generation
- 데이터셋별 자동 스타일 학습
- Few-shot examples 자동 선택
- Task-specific prompt 자동 생성

### 3. Segmentation과의 Joint Optimization
- End-to-end 학습
- Prompt-aware segmentation
- Feedback loop 구축

---

## 재현성 안내

### 코드 구조
```bash
fusing-prompt/
├── prompt_templates/
│   ├── clip_captioning.py    # Stage 3 prompts
│   ├── fusion_prompt.py      # Stage 4 FP
│   └── few_shot_examples.py  # Examples
├── trimming/
│   ├── fixed_interval.py
│   ├── aggregate_grouping.py
│   ├── local_grouping.py
│   └── scene_detection.py
└── evaluation/
    ├── metrics.py            # CIDEr, METEOR, etc.
    └── benchmark.py          # YouCook2 eval
```
## 라이선스 및 인용

본 방법론을 사용하실 경우 다음과 같이 인용해주세요:
```bibtex
@misc{park2026fusing,
  title={Fusing Prompt: Simplifying the DVC Pipeline 
         for Coherent Descriptions},
  author={Park, Nayoung},
  year={2026},
  doi={[10.5281/zenodo.18373401]},
  note={First released January 26, 2026}
}
```

---

<div align="center">

**💡 Questions?**

Issue를 열거나 [hcc9876@gmail.com](mailto:hcc9876@gmail.com)로 연락주세요.

</div>