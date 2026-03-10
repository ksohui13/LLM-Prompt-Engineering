# 프롬프트 엔지니어링에서 AI 시스템 설계까지

백엔드 개발자와 AI 입문자를 위한 실무형 교재다. 이 교재의 목표는 좋은 프롬프트 작성법을 알려주는 데서 멈추지 않고, LLM을 실제 서비스 안에 설계 가능한 시스템 구성 요소로 이해하게 만드는 것이다.

## 이 교재로 배우는 것

- LLM의 기본 원리와 한계
- 프롬프트 패턴과 structured output 설계
- OpenAI, Claude, Gemini, OSS instruct 모델의 차이
- 실험 기반 프롬프트 개선 방법
- Tool calling, RAG, Agent 구조 설계
- Prompt, RAG, Fine-tuning, Agent 의사결정

## 권장 학습 순서

### Part 1. LLM 기본 원리

1. [01장 AI 모델 지형도](./chapters/01-ai-model-landscape.md)
2. [02장 토큰과 컨텍스트](./chapters/02-tokens-and-context.md)
3. [03장 temperature / top-p / top-k](./chapters/03-sampling.md)
4. [04장 attention / hallucination](./chapters/04-attention-hallucination.md)

### Part 2. 프롬프트 패턴

5. [05장 Zero-shot / Few-shot](./chapters/05-zero-shot-few-shot.md)
6. [06장 Role prompting](./chapters/06-role-prompting.md)
7. [07장 Structured output](./chapters/07-structured-output.md)

### Part 3. 모델별 규칙

8. [08장 OpenAI vs Claude vs Gemini](./chapters/08-openai-claude-gemini.md)
9. [09장 OSS instruct 모델](./chapters/09-oss-models.md)

### Part 4. 실험

10. [10장 프롬프트 실험 랩](./chapters/10-prompt-lab.md)
11. [11장 AI 시스템 설계](./chapters/11-ai-system-design.md)

### Part 5. 의사결정

12. [12장 Prompt vs Fine-tuning vs RAG](./chapters/12-prompt-vs-finetuning.md)

## Appendix

- [Appendix 01. 용어집](./appendix/01-glossary.md)

## 읽는 방법

- 처음 읽는 독자는 1장부터 12장까지 순서대로 읽는 것을 권장한다.
- 이미 API 호출 경험이 있는 독자는 5장, 7장, 10장, 11장, 12장을 먼저 읽어도 된다.
- 팀 스터디에서는 각 장의 실습과 체크리스트를 토론 중심으로 활용하면 좋다.

## 학습 준비물

- JSON과 REST API 요청/응답 구조를 읽을 수 있는 기본 백엔드 지식
- 로그, DB 조회, 캐시, 메시지 큐 같은 운영 개념에 대한 기초 이해
- 실습 결과를 기록할 수 있는 Markdown 문서 또는 노트
- 하나 이상의 LLM API 또는 로컬 실험 환경

## 권장 실습 환경

- API 실습: `curl`, Postman, VS Code REST Client 중 하나
- 코드 실습: Python 또는 TypeScript 중 익숙한 언어 하나
- 문서 실습: Markdown 편집기와 표 작성 도구
- 선택 실습: 로컬 OSS 모델 테스트를 위한 추론 서버 또는 호스팅 환경

권장 흐름

- 1장부터 7장까지는 텍스트 프롬프트와 JSON 출력 중심으로 실습한다.
- 8장과 9장은 모델별 입력 구조를 비교하며 실험한다.
- 10장 이후에는 로그, 문서, 내부 API 예시를 붙여 시스템 설계 관점으로 확장한다.

## 예상 학습 시간

- 1장~4장: 4~6시간
- 5장~7장: 4~5시간
- 8장~9장: 3~4시간
- 10장~12장: 5~7시간
- 전체 권장 학습 시간: 약 16~22시간

팀 스터디 기준으로는 6회에서 8회 분량으로 운영하기 적당하다.

## 챕터 설계 원칙

- 각 장은 독립적인 학습 문서다.
- 중복 설명은 줄이고, 필요한 경우 앞 장 개념을 참조한다.
- 모든 장은 실무 예시, 실습, 요약, 체크리스트를 포함한다.
- 범용 개념과 모델 특화 규칙은 명확히 분리한다.

## 관련 문서

- [교재 제작 계획](./Plan.md)
- [교재 설계 문서](../docs/book/BookDesign.md)
- [교재 프롬프트 정의](../docs/book/Prompt.md)
