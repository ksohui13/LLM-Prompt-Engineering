# Prompt.md

이 문서는 AI Agent가 생성해야 할 교재의 전체 목표와 범위를 정의한다.

---

# 교재 제목

프롬프트 엔지니어링에서 AI 시스템 설계까지

---

# 대상 독자

백엔드 개발자

특징

- LLM 경험 없음
- 프롬프트 엔지니어링 입문
- AI 시스템 설계 관심

---

# 학습 목표

독자가 다음을 이해하도록 한다.

1. LLM 기본 원리
2. 프롬프트 패턴
3. 모델별 prompting 차이
4. 실험 기반 학습 방법
5. Tool / Function calling
6. Retrieval / RAG
7. Agent 구조
8. Prompt vs Fine-tuning 의사결정

---

# 교재 구성

## Part 1

LLM 기본 원리

1장  
AI 모델 지형도

2장  
토큰과 컨텍스트

3장  
temperature / top-p / top-k

4장  
attention / hallucination

---

## Part 2

프롬프트 패턴

5장  
Zero-shot / Few-shot

6장  
Role prompting

7장  
Structured output

---

## Part 3

모델별 규칙

8장  
OpenAI vs Claude vs Gemini

9장  
OSS instruct 모델

---

## Part 4

실험

10장  
프롬프트 실험 랩

11장  
AI 시스템 설계

---

## Part 5

의사결정

12장  
Prompt vs Fine-tuning vs RAG

---

# 출력 위치

book/
README.md
chapters/
01-ai-model-landscape.md
02-tokens-and-context.md
03-sampling.md
04-attention-hallucination.md
05-zero-shot-few-shot.md
06-role-prompting.md
07-structured-output.md
08-openai-claude-gemini.md
09-oss-models.md
10-prompt-lab.md
11-ai-system-design.md
12-prompt-vs-finetuning.md

---

# 품질 기준

각 장은

- 1500~3000 단어
- 실무 예시 포함
- 실습 포함
- 요약 포함
- 체크리스트 포함

---

# 최종 목표

독자가 다음 질문에 답할 수 있게 만든다.

- 언제 프롬프트로 해결할까?
- 언제 RAG를 쓸까?
- 언제 Fine-tuning이 필요한가?
- 언제 Agent 구조가 필요한가?
