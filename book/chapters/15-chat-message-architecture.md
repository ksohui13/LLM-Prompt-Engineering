# 15장 Chat Message Architecture

## 실제 사용 상황

개발자가 챗 기반 시스템을 만들 때는 단순 문자열 프롬프트보다 message 구조를 먼저 설계해야 한다.

대표 상황

- 고객 지원 챗봇
- 내부 업무 도우미
- LangChain 기반 에이전트 체인
- tool calling이 있는 운영 도우미
- 대화 이력이 긴 프로덕션 챗 서비스

---

## 문제 설명

초보자는 system prompt 한 덩어리와 user prompt 한 덩어리만 생각하기 쉽다. 하지만 실제 챗 시스템에서는 메시지 역할이 분리된다.

- System message
- Human message
- AI message
- Tool message

특히 LangChain 같은 프레임워크를 쓰면 이 분리가 더 중요해진다. 메시지 타입을 제대로 나누지 않으면 다음 문제가 생긴다.

- 시스템 규칙이 대화 중간에 희석된다.
- 도구 결과와 사용자 질문이 섞인다.
- 이전 AI 응답이 잘못된 자기강화 문맥이 된다.
- tool output을 사용자 발화처럼 잘못 취급한다.

---

## 나쁜 프롬프트 예시

```text
너는 고객 지원 봇이고 친절해야 해.
이전 대화는 이거고, DB 조회 결과는 이거고, 사용자는 이걸 물어봤고, 대답은 JSON으로 해.
주문번호 2026-9911 환불 가능해?
DB 결과: status=SHIPPED, refund_policy=manual_review
```

문제점

- 시스템 규칙, 사용자 질문, 도구 결과가 한 덩어리다.
- 어떤 내용이 신뢰 우선순위가 높은지 불명확하다.
- LangChain이나 tool calling 구조로 확장하기 어렵다.

---

## 좋은 프롬프트 예시

### 기본 message 구조

```text
System message
- 역할
- 목표
- 금지 규칙
- 출력 정책

Human message
- 현재 사용자 질문

AI message
- 이전 모델 응답 기록

Tool message
- 외부 함수나 검색 결과
```

### LangChain message 구조 예시

```python
messages = [
    SystemMessage(content="너는 주문 지원 봇이다. 정책에 없는 추정 답변을 하지 말고, 필요한 경우 사람 검토를 안내하라."),
    HumanMessage(content="주문번호 2026-9911 환불 가능해?"),
    ToolMessage(content='{"status":"SHIPPED","refund_policy":"manual_review"}', tool_call_id="order_lookup_1")
]
```

### 구조화된 응답 요청 예시

```text
System message
너는 주문 지원 봇이다.
반드시 제공된 정책과 tool 결과만 사용하라.
출력은 answer, reason, nextAction을 포함한 JSON으로만 반환하라.

Human message
주문번호 2026-9911 환불 가능해?

Tool message
{"status":"SHIPPED","refund_policy":"manual_review"}
```

### 상황별 Magic Prompt / Magic Token 예시

- system message에서 짧고 강한 정책: `use only provided tool results`
- tool 결과가 중요할 때: `tool result is source of truth`
- 긴 대화에서 흔들릴 때: `follow system rules over conversational drift`
- LangChain 체인에서 output parser가 있을 때: `return valid JSON matching schema`

이런 짧은 문구는 메시지 역할을 강화하는 데 유용하지만, 결국 중요한 것은 message separation이다.

---

## 왜 좋은지 설명

좋은 chat message architecture는 다음 장점을 가진다.

- 규칙의 우선순위가 분명하다.
- 사용자 질문과 도구 결과를 분리해 해석할 수 있다.
- 대화 이력 관리가 쉬워진다.
- LangChain, tool calling, output parser와 연결이 자연스럽다.

System/Human/AI/Tool message의 역할은 다음처럼 기억하면 좋다.

- System: 헌법
- Human: 현재 요청
- AI: 이전 응답 이력
- Tool: 외부 시스템이 반환한 사실 데이터

---

## 실습

실습 목표: 하나의 긴 문자열 프롬프트를 System/Human/AI/Tool message 구조로 분해한다.

실행 방법

1. 현재 사용 중인 챗봇 프롬프트 하나를 고른다.
2. 그 안의 문장을 다음 네 종류로 분류한다.
   - 정책
   - 사용자 질문
   - 이전 모델 답변
   - 외부 조회 결과
3. 이를 LangChain 스타일 message 배열 또는 유사 구조로 다시 작성한다.
4. 가능하면 tool 결과를 plain text와 ToolMessage 구조 두 방식으로 비교한다.

결과 확인 기준

- system 규칙이 분리되었는가?
- 사용자 질문과 tool 결과가 혼합되지 않았는가?
- 같은 질문에서도 tool 결과를 source of truth로 다루게 되었는가?
- LangChain 같은 프레임워크로 옮기기 쉬운 구조가 되었는가?

---

## 체크리스트

- System/Human/AI/Tool message 역할을 설명할 수 있는가?
- LangChain message 구조가 왜 중요한지 이해했는가?
- 긴 문자열 프롬프트를 메시지 계층으로 분해할 수 있는가?
- tool 결과를 사용자 발화와 구분해야 하는 이유를 설명할 수 있는가?
