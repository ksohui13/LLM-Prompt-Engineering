# 17장 Production Prompt Engineering

## 실제 사용 상황

프로덕션 환경에서 프롬프트는 단순 문장 파일이 아니라 운영 대상이 된다.

대표 상황

- prompt template 버전 관리
- 사용자 입력 검증
- 실험군/대조군 운영
- 모델 교체 시 프롬프트 어댑터 관리
- 장애 대응용 Magic Prompt 또는 fallback prompt 운용

이 장은 프롬프트를 코드처럼 운영하는 방법을 정리한다.

---

## 문제 설명

개발팀은 종종 프롬프트를 애플리케이션 코드 안의 긴 문자열로 넣어 둔다. 이 방식은 초반에는 빠르지만 곧 다음 문제가 생긴다.

- 어떤 프롬프트 버전이 배포되었는지 모른다.
- 실험 결과와 연결되지 않는다.
- 모델을 바꾸면 수정 범위가 커진다.
- 사용자 입력과 시스템 규칙이 섞인다.
- Magic Prompt를 임시로 붙였다가 영구 부채가 된다.

실무에서는 prompt template 패턴과 운영 규칙이 필요하다.

---

## 나쁜 프롬프트 예시

```text
prompt = "너는 최고의 도우미야. 아래 사용자 질문에 잘 답해줘. JSON으로도 하고 친절하게도 해주고 필요하면 검색도 해. 사용자 질문: " + user_input
```

문제점

- 템플릿 구조가 없다.
- 사용자 입력 경계가 없다.
- 모델별 어댑터가 없다.
- 실험 버전 식별자가 없다.
- 검색이나 도구 사용 규칙이 모호하다.

---

## 좋은 프롬프트 예시

### prompt template 패턴

```text
template_id: support_ticket_classifier_v3
model_family: openai_like
purpose: 문의 분류 및 긴급도 판단

[system]
너는 고객 문의 분류기다.
본문에 없는 필드는 만들지 말라.
응답은 JSON으로만 반환하라.

[policy]
category는 billing, delivery, refund, other 중 하나다.
urgency는 low, medium, high 중 하나다.

[input]
{{customer_message}}
```

### 모델 어댑터 패턴

```text
공통 템플릿
- 역할
- 정책
- 입력 변수
- 출력 스키마

OpenAI 어댑터
- system message + schema

Claude 어댑터
- sectioned prompt 또는 XML 스타일

Gemini 어댑터
- systemInstruction + responseSchema
```

### 운영용 Magic Prompt 예시

- 장애 시 보수 모드: `be conservative and prefer insufficient-data response`
- JSON 파싱 실패 대응: `return valid JSON only, no preamble`
- 검색 품질 저하 시: `answer only from retrieved evidence`

이런 문구는 운영 모드 전환에 유용하지만, 반드시 템플릿 버전과 함께 관리해야 한다.

---

## 왜 좋은지 설명

좋은 production prompt engineering은 다음 특성을 가진다.

- 템플릿 ID가 있다.
- 입력 변수와 정책이 분리된다.
- 모델 어댑터가 분리된다.
- fallback prompt가 준비되어 있다.
- 실험과 배포가 연결된다.

실무에서 자주 쓰는 prompt template 패턴은 다음과 같다.

- `Role + Policy + Input + Output`
- `System + Retrieved Evidence + User Question + Schema`
- `Diagnose + Constraints + Output Contract`
- `Tool-first + Evidence-only + Escalation rule`

---

## 실습

실습 목표: 현재 사용 중인 프롬프트를 production-ready template로 재작성한다.

실행 방법

1. 기존 프롬프트 하나를 선택한다.
2. 아래 항목으로 다시 쪼갠다.
   - template_id
   - purpose
   - system rules
   - policy rules
   - input variables
   - output format
3. 이어서 모델 어댑터를 하나 정의한다.
   - OpenAI 계열 또는 Claude 계열 또는 Gemini 계열
4. fallback prompt를 하나 추가한다.
   - JSON 파싱 실패용
   - insufficient data 응답용
5. 마지막으로 실험 기록 칸을 만든다.
   - version
   - model
   - metrics

결과 확인 기준

- 프롬프트가 템플릿과 입력 변수로 분리되었는가?
- 모델 변경 시 어댑터 계층만 바꾸면 되게 설계되었는가?
- fallback prompt가 실제 실패 모드에 대응하는가?
- 실험과 운영 배포를 연결할 수 있는 구조가 되었는가?

---

## 체크리스트

- 프롬프트를 코드처럼 버전 관리해야 하는 이유를 설명할 수 있는가?
- prompt template 패턴을 설계할 수 있는가?
- 모델 어댑터와 공통 템플릿을 분리할 수 있는가?
- Magic Prompt를 임시 요령이 아니라 운영 규칙으로 통제할 수 있는가?
