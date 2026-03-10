# 교재 제작 계획

## 교재 개요

- 제목: 프롬프트 엔지니어링에서 AI 시스템 설계까지
- 대상 독자: 백엔드 개발자, AI 입문자, 실무 중심 학습자
- 최종 목표: 독자가 Prompt, RAG, Fine-tuning, Agent를 상황에 맞게 선택할 수 있도록 만들고, 실제 업무에 바로 적용할 수 있는 프롬프트 패턴을 익히게 한다.

## 구성 원칙

- Part 1~5는 원리, 시스템 설계, 의사결정 중심으로 구성한다.
- Part 6는 개발자가 바로 가져다 쓸 수 있는 실전 프롬프트 핸드북 역할을 한다.
- Part 7은 개발자가 실제 업무에서 바로 사용할 수 있는 프롬프트 패턴 레퍼런스 라이브러리 역할을 한다.
- 기본 챕터는 `장 목표`, `왜 중요한가`, `핵심 개념 설명`, `백엔드 개발자 관점 비유`, `실무 예시`, `실습`, `요약`, `체크리스트` 구조를 따른다.
- Part 6 챕터는 `실제 사용 상황`, `문제 설명`, `나쁜 프롬프트 예시`, `좋은 프롬프트 예시`, `왜 좋은지 설명`, `실습`, `체크리스트` 구조를 따른다.
- Part 7 챕터는 실전 패턴 레퍼런스 또는 디버깅 가이드 구조를 따른다.
- 설명은 한국어로 작성하되 필요한 기술 용어는 영어 병기한다.
- 예시는 API, JSON, 로그, DB, 캐시, 메시지 큐, 백엔드 아키텍처를 중심으로 구성한다.
- 범용 개념과 모델 특화 개념을 분리해 설명한다.
- 모든 장은 독립적으로 읽을 수 있어야 하지만 권장 순서는 1장부터 19장까지다.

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

### Part 6. Practical Prompt Patterns

- 13-coding-ai-prompt-patterns.md
- 14-image-generation-prompt-patterns.md
- 15-chat-message-architecture.md
- 16-agent-prompt-design.md
- 17-production-prompt-engineering.md

목표: 개발자가 실제 업무에서 재사용 가능한 프롬프트 패턴, 메시지 구조, 운영 전략을 핸드북처럼 익히게 한다.

### Part 7. Prompt Pattern Library

- 18-prompt-pattern-library.md
- 19-prompt-debugging.md

목표: 개발자가 실제 업무에서 바로 복사해 사용할 수 있는 프롬프트 패턴과 디버깅 레퍼런스를 제공한다.

## Appendix

- 01-glossary.md

목표: 핵심 용어를 일관되게 정의하고 장 간 연결을 돕는다.

## 검토 기준

- 챕터 간 중복 설명을 최소화했는가?
- `token`, `context`, `structured output`, `tool calling`, `RAG`, `hallucination` 용어를 일관되게 사용했는가?
- Part 6가 실제 프롬프트 핸드북 역할을 수행하는가?
- Part 7이 레퍼런스 라이브러리와 디버깅 가이드 역할을 수행하는가?
- 모든 챕터에 실습이 있는가?
- README에서 모든 파일로 이동할 수 있는가?
