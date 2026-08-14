# Fusing Prompt (FP)

## 개요

본 연구는 Dense Video Captioning (DVC)을 위한 **Fusing Prompt (FP)** 방법론을 제안합니다. FP는 여러 개의 중간 설명(intermediate descriptions)을 하나의 일관된 프롬프트로 명시적으로 통합하여, 단일 추론 과정 내에서 맥락 인식 추론과 제어된 캡션 생성을 가능하게 합니다.

## 핵심 통찰

> "단순한 캡션 융합은 비일관적인 결과를 생성한다"

초기 실험(Prompt ver.1)에서 naive한 방식의 캡션 융합은 낮은 CIDEr 점수(**27.9**)를 기록했습니다. 단순히 클립 캡션들을 나열하는 것만으로는 충분하지 않다는 것을 보여줍니다.

## Fusion Prompt 설계

### 정의
Fusing Prompt(FP)는 여러 중간 설명을 단일 coherent prompt로 명시적으로 통합하는 구조화된 프롬프팅 방법입니다.

```
입력: 원본 세그먼트 캡션 + 클립 캡션 리스트
      ↓
   [Fusion Prompt]
      ↓
출력: 개선된 세그먼트 캡션
```

### 설계 원칙
1. **명시적 통합** — 단순 나열이 아닌 구조화된 융합, 원본 캡션의 핵심 의미 보존, 클립 캡션의 시각적 디테일 선택적 추가
2. **단일 추론 패스** — 여러 단계 없이 한 번의 추론으로 완성 (효율성 + 일관성)
3. **맥락 인식 생성** — 원본 캡션의 스타일·추상화 수준 유지, GT 기반 목표 스타일 학습

### 핵심 구성 요소
```
┌───────────────────────────────────────────┐
│           CORE FUSION STRATEGY            │
├───────────────────────────────────────────┤
│ 1. Role-based: Expert Summarizer          │
│ 2. Constraints: Preserve Meaning/Style    │
│ 3. Learning: Few-shot Examples            │
│ 4. Logic: Chain-of-Thought                │
└───────────────────────────────────────────┘
```

## 프롬프트 개선 결과 (Ablation, Table 3)

| Prompt Version | CIDEr | METEOR | ROUGE-L | BLEU-4 |
|---|---|---|---|---|
| Prompt ver.1 (초기) | 27.9 | 8.6 | 9.7 | 1.3 |
| Refined Fusion Prompt (최종) | 43.9 | 9.6 | 11.6 | 3.4 |

개선율: CIDEr +57.3% / METEOR +11.6% / ROUGE-L +19.6% / BLEU-4 +161.5%

**주의**: GT context 추가, CoT 추가, Few-shot 추가를 각각 분리해 측정한 단계별 ablation은 논문에 없습니다. 위 표는 "초기 프롬프트 → 최종 프롬프트" 전후 비교 하나만 검증된 결과입니다.

## 정성적 비교 (Table 1, calamari 예시)

| Case | 생성 캡션 | METEOR | CIDEr | ROUGE-L | BLEU-4 |
|---|---|---|---|---|---|
| GT (ref.) | Coat calamari in flour, salt, and pepper. | 0.096 | 0.439 | 0.116 | 0.035 |
| Poor Prompt | The video demonstrates how to prepare calamari ... dusting chicken with flour in separate clips. | 0.088 | 0.251 | 0.107 | 0.010 |
| Final Prompt | Coat calamari in flour, salt, and pepper. | 0.101 | 0.430 | 0.124 | 0.033 |

이 표의 수치는 0\~1 스케일이며, Table 3,4의 정수 스케일 CIDEr(27.9~43.9)와는 **별개의 지표 & 별개의 실험**입니다. 서로 곱하거나 이어붙여 해석하지 않습니다.

## CoT 통합

### 실제 검증된 Fusion 사례 (Table 5, 원본 그대로)

| # | Pre-fusion | Post-fusion | 비고 |
|---|---|---|---|
| 1 | Add cloves to a pot of dal with water and ginger. | Add cloves to a pot of dal with water and ginger. | 변화 없음 (No-change case) |
| 2 | Melt butter in a pan and add ginger garlic onion cilantro and cumin seeds. | Heat some butter and cumin seeds in a pan, then add ginger, garlic, onions, cilantro, and cumin seeds. | 표현 정교화 |
| 3 | Add red chili powder red chili powder and salt to the pan. | Add red chili powder and salt to the pan while grating an onion. | 디테일 추가, 중복 제거 |
| 4 | Add garam masala red chili powder and salt to the pan. | Add garam masala, red chili powder, and salt to the pan. | 중복 제거 |
| 5 | Add dal to the pan and stir. | Add onion, tomato, and salt to the pan and stir. | 재료 대체 |

### CoT 단계별 흐름 (논문 Table 2)

```
Step 1: 핵심 요소 식별 (원본 캡션 → 핵심 명사/동사)
Step 2: 클립 캡션 수집 (시각적 디테일 후보 집합)
Step 3: 매칭 디테일 확인 (Yes/No 판단)
Step 4a: (Yes) 디테일 삽입
Step 4b: (No) 원본 유지
Step 5: 최종 캡션 생성
```

## 전체 파이프라인

```
Stage 1: Event Segmentation
  • HiCM2 / HowtoCaption 등 기존 DVC 모델 사용
  • Output: Event segments

Stage 2: Temporal Trimming
  • Fixed Interval / Aggregate Grouping / Local Grouping / Scene Detection

Stage 3: Clip-level Captioning
  • InternVL3-7B, 4가지 프롬프트(Describe/Object/Action/Summary)

Stage 4: Fusing Prompt 기반 Caption Fusion
  • GT 기반 스타일 학습 + CoT 추론 + Few-shot examples + Fidelity constraints
```

## 실행 환경 (논문 4.1절 기준)

- **GPU**: RTX 5090
- **Framework**: PyTorch 2.7.1
- **CUDA**: 12.8
- **VLM**: InternVL3-7B
- **Dataset**: YouCook2 validation set, 152개 비디오 (전체 457개 중 무작위 샘플, 계산 자원 제약으로 인함)
- **Random seed**: 42
- **평가 지표**: CIDEr, METEOR, BLEU-4, ROUGE-L

## 벤치마크 결과 (Table 4)

| Model | CIDEr | METEOR | SODA |
|---|---|---|---|
| Streaming Vid2Seq (CVPR '24) | 32.9 | 7.1 | 6.0 |
| HiCM2 (Using Our Method) | 43.91 | 9.62 | 7.5 |

152개 비디오만 사용했음에도 457개 비디오를 사용한 Streaming DVC 대비 우위를 보임.

## 재현성 안내

Appendix A 기준, 전체 fusion prompt는 공개되지 않으며 대표 예시만 제공됩니다. 프롬프트 버전 1(Prompt ver.1)의 전체 텍스트는 Appendix B에 공개되어 있습니다.

## 인용

```bibtex
@misc{park2026fusing,
  title={Fusing Prompt: Simplifying the DVC Pipeline 
         for Coherent Descriptions},
  author={Park, Nayoung},
  year={2026},
  doi={10.5281/zenodo.18373401},
  note={First released January 26, 2026}
}
```

---
