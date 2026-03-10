# 교재 제작 계획

## 교재 개요

- 제목: 프롬프트 엔지니어링에서 AI 시스템 설계까지
- 대상 독자: 백엔드 개발자, AI 입문자, 실무 중심 학습자
- 최종 목표: 독자가 Prompt, RAG, Fine-tuning, Agent를 상황에 맞게 선택할 수 있도록 만든다.

## 구성 원칙

- 모든 챕터는 `장 목표`, `왜 중요한가`, `핵심 개념 설명`, `백엔드 개발자 관점 비유`, `실무 예시`, `실습`, `요약`, `체크리스트` 구조를 따른다.
- 설명은 한국어로 작성하되 필요한 기술 용어는 영어 병기한다.
- 예시는 API, JSON, 로그, DB, 캐시, 메시지 큐, 백엔드 아키텍처를 중심으로 구성한다.
- 범용 개념과 모델 특화 개념을 분리해 설명한다.
- 모든 장은 독립적으로 읽을 수 있어야 하지만 권장 순서는 1장부터 12장까지다.

## 파트 구성

### Part 1. LLM 기본 원리

- 01-ai-model-landscape.md
- 02-tokens-and-context.md
- 03-sampling.md
- 04-attention-hallucination.md

목표: LLM의 동작 원리를 이해하고 출력의 원인을 해석한다.

### Part 2. 프롬프트 패턴

- 05-zero-shot-few-shot.md
- 06-role-prompting.md
- 07-structured-output.md

목표: 원하는 출력 품질과 형식을 안정적으로 얻는 입력 설계 기법을 익힌다.

### Part 3. 모델별 규칙

- 08-openai-claude-gemini.md
- 09-oss-models.md

목표: 범용 LLM 원리와 모델 특화 사용법을 구분하고 이식 전략을 이해한다.

### Part 4. 실험

- 10-prompt-lab.md
- 11-ai-system-design.md

목표: 프롬프트를 실험으로 검증하고 시스템 설계로 확장한다.

### Part 5. 의사결정

- 12-prompt-vs-finetuning.md

목표: Prompt, RAG, Fine-tuning, Agent 중 적절한 접근을 고르는 의사결정 프레임을 완성한다.

## Appendix

- 01-glossary.md

목표: 핵심 용어를 일관되게 정의하고 장 간 연결을 돕는다.

## 검토 기준

- 챕터 간 중복 설명을 최소화했는가?
- `token`, `context`, `structured output`, `tool calling`, `RAG`, `hallucination` 용어를 일관되게 사용했는가?
- 모든 챕터에 실습이 있는가?
- README에서 모든 파일로 이동할 수 있는가?
