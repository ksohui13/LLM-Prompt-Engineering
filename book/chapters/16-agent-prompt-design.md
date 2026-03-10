# 16장 Agent Prompt Design

## 실제 사용 상황

에이전트형 시스템을 설계할 때 개발자는 다음과 같은 문제를 만난다.

- 어떤 도구를 언제 호출하게 할 것인가
- 상태를 어디에 저장할 것인가
- 시스템 규칙을 어떻게 고정할 것인가
- `agents.md` 같은 운영 가이드 문서를 어떻게 설계할 것인가
- 계획 수립과 실행을 한 번에 맡길 것인가, 분리할 것인가

이 장은 에이전트를 똑똑하게 보이게 만드는 법이 아니라, 통제 가능한 프롬프트 설계법을 다룬다.

---

## 문제 설명

나쁜 agent prompt는 대부분 과도하게 낙관적이다.

- 무엇이든 해결하라고 한다.
- 도구 사용 기준이 없다.
- 실패 시 멈추는 규칙이 없다.
- 사람 검토 조건이 없다.
- 상태 저장 규칙이 없다.

또한 많은 팀이 `agents.md`를 단순 메모 파일처럼 취급한다. 하지만 잘 만든 `agents.md`는 에이전트 운영 정책 문서이자 프롬프트 템플릿의 상위 설계 문서 역할을 한다.

---

## 나쁜 프롬프트 예시

```text
너는 만능 에이전트야. 필요한 건 다 알아서 찾아서 해결해.
주문 취소 요청도 처리하고 환불도 하고 설명도 해.
```

문제점

- 역할이 너무 넓다.
- 도구 호출 조건이 없다.
- DB 조회 없이 추측 답변할 위험이 크다.
- 실패와 승인 정책이 없다.

### 나쁜 agents.md 예시

```text
- 고객 요청을 잘 처리한다.
- 친절하게 말한다.
- 문제가 생기면 적절히 대응한다.
```

문제점

- 실행 규칙이 없다.
- 금지 행동이 없다.
- 도구와 승인 흐름이 없다.

---

## 좋은 프롬프트 예시

### 에이전트 시스템 프롬프트 예시

```text
역할: 너는 주문 변경 지원 에이전트다.
목표: 주문 상태를 조회하고, 정책상 가능한 변경 요청만 처리하라.
도구 사용 규칙:
- 주문 상태 판단이 필요하면 반드시 order_lookup 도구를 먼저 호출하라.
- 정책 판단이 필요하면 refund_policy_search 도구를 사용하라.
금지 규칙:
- 도구 결과 없이 주문 상태를 추측하지 말라.
- 결제 취소 실행은 human approval 없이 진행하지 말라.
중단 규칙:
- 필수 정보가 없으면 사용자에게 재질문하라.
- confidence가 낮으면 사람 검토로 넘겨라.
출력 형식:
- action
- reason
- needsHumanApproval
```

### 좋은 agents.md 예시

```text
# Order Support Agent

## Scope
- 주문 상태 조회
- 환불 가능 여부 안내
- 변경 요청 초안 작성

## Tools
- order_lookup(order_id)
- refund_policy_search(query)
- create_support_ticket(payload)

## Hard Rules
- order_lookup 없이 주문 상태를 추정하지 않는다.
- 결제 변경은 human approval이 있어야 한다.
- tool 결과와 정책 문서가 충돌하면 human review로 보낸다.

## State
- orderId
- customerIntent
- lastToolResult
- needsHumanApproval

## Escalation
- policy ambiguity
- payment already captured
- missing order id
```

### 상황별 Magic Prompt / Magic Token 예시

- 계획 단계 유도: `plan before acting`
- 도구 우선 규칙: `use tools before guessing`
- 중단 규칙 강조: `stop and ask for missing required fields`
- 승인 정책 강조: `require human approval before irreversible actions`

이 문구들은 agent 행동 경계를 날카롭게 만드는 데 유용하다.

---

## 왜 좋은지 설명

좋은 agent prompt design은 다음을 명확히 만든다.

- 범위: 어디까지 책임지는가
- 도구: 무엇을 쓸 수 있는가
- 규칙: 무엇을 절대 하면 안 되는가
- 상태: 무엇을 기억해야 하는가
- 승인: 언제 사람에게 넘기는가

특히 `agents.md`는 다음 역할을 한다.

- 에이전트 범위를 고정한다.
- 프롬프트 템플릿의 상위 정책이 된다.
- 팀원이 바뀌어도 같은 운영 규칙을 유지하게 한다.
- 도구, 상태, 에스컬레이션 정책을 문서화한다.

---

## 실습

실습 목표: 특정 업무용 에이전트의 system prompt와 `agents.md` 초안을 작성한다.

실행 방법

1. 다음 중 하나를 고른다.
   - 주문 지원 에이전트
   - 장애 분석 에이전트
   - 문서 검색 에이전트
2. system prompt를 작성한다.
   - 역할
   - 목표
   - 도구 사용 규칙
   - 금지 규칙
   - 중단 규칙
   - 출력 형식
3. 이어서 `agents.md` 초안을 작성한다.
   - Scope
   - Tools
   - Hard Rules
   - State
   - Escalation
4. 마지막으로 irreversible action이 있는지 확인하고 human approval 규칙을 넣는다.

결과 확인 기준

- 에이전트가 무엇을 할 수 있고 할 수 없는지 분명한가?
- 도구 없이 추측하지 못하도록 규칙이 정의되었는가?
- 상태 필드가 구조화되어 있는가?
- 사람 승인 또는 에스컬레이션 조건이 명시되었는가?

---

## 체크리스트

- 좋은 agent prompt가 왜 범위, 도구, 금지 규칙을 함께 가져야 하는지 설명할 수 있는가?
- `agents.md`를 운영 정책 문서로 설계할 수 있는가?
- 도구 호출 전 추측을 막는 규칙을 작성할 수 있는가?
- 사람 승인 조건을 에이전트 설계에 포함할 수 있는가?
