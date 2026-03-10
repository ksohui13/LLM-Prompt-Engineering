# 8장 OpenAI vs Claude vs Gemini

## 장 목표

이 장을 읽고 나면 다음을 이해할 수 있다.

- OpenAI, Claude, Gemini의 prompting 인터페이스 차이를 설명할 수 있다.
- system instruction, structured output, tool 사용 방식을 모델별로 비교할 수 있다.
- 같은 요구 사항을 모델별 규칙에 맞게 이식하는 방법을 이해할 수 있다.

---

## 왜 중요한가

LLM 입문자가 흔히 하는 오해 중 하나는 "좋은 프롬프트는 어디서나 똑같이 통한다"는 생각이다. 범용 원리 차원에서는 어느 정도 맞다. 명확한 목표, 좋은 예시, 적절한 출력 형식, 근거 제한은 대체로 모든 모델에 유효하다. 하지만 실제 API를 연결해 보면 상용 모델마다 잘 동작하는 인터페이스와 강조점이 다르다.

어떤 플랫폼은 system instruction과 structured output 기능이 강하고, 어떤 플랫폼은 긴 문맥과 문서 처리 경험이 좋으며, 어떤 플랫폼은 도구 사용 흐름이 다르게 설계되어 있다. 따라서 특정 모델에서 성공한 프롬프트를 다른 모델에 복사해 붙여 넣으면 품질이 흔들릴 수 있다.

이 장의 목표는 어느 모델이 절대적으로 낫다고 결론내리는 것이 아니다. 대신 범용 원리와 모델 특화 규칙을 분리해, 이식 가능한 프롬프트 설계 감각을 만드는 것이다.

---

## 핵심 개념 설명

### 1. 공통 원리는 비슷하지만 인터페이스는 다르다

세 플랫폼 모두 다음 원리를 공유한다.

- 명확한 역할과 목표 정의
- 필요한 경우 예시 제공
- 구조화 출력 요구
- 외부 도구 또는 함수 연결
- 안전성 및 정책 제약 반영

하지만 구현 층에서는 차이가 있다.

- 메시지 구조와 system instruction 위치
- structured output 지원 형태
- tool/function calling API 모양
- 문서 업로드, 파일 처리, 멀티모달 입력 방식
- 권장 프롬프트 스타일

### 2. OpenAI: 메시지와 스키마 중심 설계가 강한 편

OpenAI 계열 API는 system message, tool/function 호출, structured output을 비교적 명시적인 인터페이스로 제공하는 흐름이 강하다. 백엔드 개발자에게는 스키마 중심 사고와 잘 맞는 편이다. 특히 JSON schema에 가까운 방식으로 응답 형식을 제어하거나, 도구 호출 인자를 명확히 다루는 패턴이 익숙하다.

적합한 장면

- 명시적 schema 기반 출력
- 툴 호출 인자 설계
- 코드와 백엔드 워크플로 연계

주의점

- 모델 기능이 같아 보여도 버전별 지원 범위가 다를 수 있다.
- structured output을 쓰더라도 의미 검증은 애플리케이션이 해야 한다.

### 3. Claude: 구조가 분명한 장문 프롬프트에 강한 편

Claude 계열은 긴 문맥을 다루는 경험이 좋고, 문서 중심 작업에서 안정적인 결과를 얻는 사례가 많다. 또한 XML 태그나 섹션 구분처럼 구조를 명확히 나눠 지시하는 스타일이 자주 권장된다. 이는 복합 지시를 계층적으로 정리할 때 유용하다.

적합한 장면

- 긴 문서 요약 및 비교
- 규칙과 근거를 섹션 단위로 분리한 프롬프트
- 하나의 user 입력 안에 문맥, 지시, 예시를 계층적으로 정리하는 작업

주의점

- XML 스타일 자체가 목적은 아니다. 핵심은 구조적 구분이다.
- 모델 특화 프롬프트를 다른 플랫폼에 그대로 이식하면 과도한 장식이 될 수 있다.

### 4. Gemini: system instruction과 구조화 출력의 통합 경험이 좋은 편

Gemini 계열은 system instruction과 멀티모달 입력, 구조화 출력, 도구 연결을 하나의 플랫폼 경험 안에서 다루기 쉽게 제공하는 경우가 많다. 텍스트뿐 아니라 이미지, 파일, 표를 함께 다루는 시나리오에서 장점이 있다.

적합한 장면

- 문서, 이미지, 표를 함께 다루는 작업
- system instruction을 일관되게 유지해야 하는 애플리케이션
- 구조화 출력과 function calling을 함께 실험하는 작업

주의점

- 멀티모달이 가능하다고 해서 항상 필요한 것은 아니다.
- 텍스트 작업에서도 structured output과 검증 로직은 여전히 중요하다.

### 5. 입력 구조 비교

다음 표는 같은 작업을 호출할 때 어떤 입력 구조를 주로 쓰는지 비교한 것이다.

| 항목 | OpenAI 계열 | Claude 계열 | Gemini 계열 |
| --- | --- | --- | --- |
| 시스템 지시 위치 | `system` message 또는 상위 instruction 필드 | `system` 필드 또는 구조화된 user content | `systemInstruction` 또는 config 계층 |
| 대화 입력 | `messages` 또는 `input` 배열 | `messages` 배열 | `contents` 배열 |
| 구조화 출력 | schema 또는 response format 계층 | 프롬프트 규칙 + 애플리케이션 검증 중심 | `responseMimeType`, `responseSchema` 계층 |
| 도구 연결 | tool/function schema 명시 | tool use 스키마 명시 | function calling schema 명시 |
| 자주 쓰는 프롬프트 스타일 | 역할과 제약을 짧고 명확하게 분리 | XML 또는 섹션 분리 | system instruction + schema 조합 |

핵심은 세 플랫폼 모두 비슷한 원리를 공유하지만, 시스템 지시 위치와 출력 형식 지정 위치가 다르다는 점이다.

### 6. 동일 작업 예시: 고객 문의 분류

동일한 작업을 가정하자.

- 입력: 고객 문의 본문
- 출력: `category`, `urgency`, `orderId`를 가진 JSON
- 제약: 없는 정보는 만들지 않는다.

공통 요구 사항은 다음과 같다.

```text
역할: 고객 문의 분석기
목표: 문의 유형 분류와 주문 번호 추출
제약: 본문에 없는 필드는 추측하지 않는다.
출력 형식: category, urgency, orderId를 포함한 JSON
```

### 7. 실제 프롬프트 메시지 구조 예시

아래 예시는 학습용 구조 예시다. 실제 SDK 코드와 필드 이름은 버전에 따라 조금 달라질 수 있지만, 메시지 계층을 이해하는 데 초점을 둔다.

#### OpenAI 계열 예시

```json
{
  "model": "gpt-4.1",
  "input": [
    {
      "role": "system",
      "content": [
        {
          "type": "input_text",
          "text": "너는 고객 문의 분석기다. 본문에 없는 필드는 만들지 말고 JSON으로만 응답하라."
        }
      ]
    },
    {
      "role": "user",
      "content": [
        {
          "type": "input_text",
          "text": "주문번호 2026-7788 건인데 상품이 파손되어 왔습니다. 이번 주 안에 처리 부탁드립니다."
        }
      ]
    }
  ],
  "text": {
    "format": {
      "type": "json_schema",
      "name": "ticket_classifier",
      "schema": {
        "type": "object",
        "properties": {
          "category": {"type": "string", "enum": ["billing", "delivery", "refund", "other"]},
          "urgency": {"type": "string", "enum": ["low", "medium", "high"]},
          "orderId": {"type": ["string", "null"]}
        },
        "required": ["category", "urgency", "orderId"],
        "additionalProperties": false
      }
    }
  }
}
```

특징

- 시스템 지시와 사용자 입력이 분리된다.
- 출력 형식 제약이 메시지 밖 schema 계층에 놓인다.
- 백엔드 코드에서 validator를 붙이기 쉽다.

#### Claude 계열 예시

```json
{
  "model": "claude-sonnet-4-5",
  "system": "너는 고객 문의 분석기다. 본문에 없는 필드는 추정하지 말고 JSON으로만 응답하라.",
  "messages": [
    {
      "role": "user",
      "content": "<task>고객 문의를 분류하고 주문 번호를 추출하라.</task><schema>{\"category\":\"billing|delivery|refund|other\",\"urgency\":\"low|medium|high\",\"orderId\":\"string|null\"}</schema><input>주문번호 2026-7788 건인데 상품이 파손되어 왔습니다. 이번 주 안에 처리 부탁드립니다.</input>"
    }
  ]
}
```

특징

- `system`과 `messages`는 분리되지만, 실제 작업 문맥은 user content 내부에서 섹션화하는 경우가 많다.
- XML 스타일을 쓰면 task, schema, input을 구분해 읽기 쉽다.
- 구조화 출력은 프롬프트와 애플리케이션 검증을 함께 사용하는 편이 안정적이다.

#### Gemini 계열 예시

```json
{
  "model": "gemini-2.5-pro",
  "systemInstruction": {
    "parts": [
      {
        "text": "너는 고객 문의 분석기다. 본문에 없는 필드는 만들지 말고 JSON schema에 맞춰 응답하라."
      }
    ]
  },
  "contents": [
    {
      "role": "user",
      "parts": [
        {
          "text": "주문번호 2026-7788 건인데 상품이 파손되어 왔습니다. 이번 주 안에 처리 부탁드립니다."
        }
      ]
    }
  ],
  "generationConfig": {
    "responseMimeType": "application/json",
    "responseSchema": {
      "type": "OBJECT",
      "properties": {
        "category": {"type": "STRING", "enum": ["billing", "delivery", "refund", "other"]},
        "urgency": {"type": "STRING", "enum": ["low", "medium", "high"]},
        "orderId": {"type": "STRING", "nullable": true}
      },
      "required": ["category", "urgency", "orderId"]
    }
  }
}
```

특징

- system instruction이 상단 설정 계층에 놓인다.
- `contents`와 `generationConfig`가 분리되어 읽힌다.
- 응답 MIME 타입과 schema를 함께 지정하는 흐름이 직관적이다.

### 8. 이식 전략: 모델 공통층과 모델 어댑터층을 나눈다

실무에서는 프롬프트를 다음 두 층으로 분리하면 좋다.

- 공통층: 역할, 목표, 제약, 출력 필드, 예시
- 어댑터층: 모델별 메시지 포맷, schema 방식, tool 연결 코드

이렇게 나누면 모델을 바꿔도 핵심 업무 규칙은 유지되고, 플랫폼 의존 코드는 얇아진다.

---

## 백엔드 개발자 관점 비유

세 모델은 서로 다른 데이터베이스 드라이버와 비슷하다. SQL 자체의 공통 개념은 있지만, 연결 방식, 타입 매핑, 성능 특성, 확장 기능은 다르다. 애플리케이션 로직과 벤더 의존 코드를 분리하지 않으면 나중에 교체 비용이 급격히 커진다.

- 공통 프롬프트 원리는 도메인 로직이다.
- 모델별 메시지 포맷은 드라이버 어댑터다.
- 구조화 출력 스키마는 DTO 계약이다.
- tool calling 인터페이스는 외부 시스템 SDK 계약과 비슷하다.

---

## 실무 예시

동일한 고객 문의 분류 작업을 세 모델에 이식한다고 하자. 공통 요구 사항은 다음과 같다.

- 주문 번호 추출
- 문의 유형 분류
- urgency 판단
- JSON 반환

입력 본문은 다음과 같다.

```text
주문번호 2026-7788 건인데 상품이 파손되어 왔습니다. 이번 주 안에 처리 부탁드립니다.
```

예상 공통 출력은 다음과 같다.

```json
{
  "category": "refund",
  "urgency": "high",
  "orderId": "2026-7788"
}
```

이 예시에서 중요한 점은 응답 의미가 아니라 입력 구조와 제약 배치 위치다.

- OpenAI 계열은 schema를 별도 계층에 두기 쉽다.
- Claude 계열은 입력 텍스트 안의 구조화가 특히 중요하다.
- Gemini 계열은 system instruction과 response schema를 설정 계층에서 함께 다루기 쉽다.

---

## 실습

실습 목표: 하나의 작업을 모델 중립 프롬프트와 모델 특화 프롬프트로 분리하고, 실제 입력 구조 차이를 확인한다.

실행 방법

1. 구조화 출력이 필요한 작업 하나를 선택한다.
2. 먼저 모델 공통층 프롬프트를 작성한다.
   - 역할
   - 목표
   - 제약
   - 출력 스키마
3. 다음으로 OpenAI, Claude, Gemini용 입력 구조를 각각 작성한다.
   - 시스템 지시 위치
   - 사용자 입력 위치
   - 출력 형식 지정 방식
4. 가능하면 두 플랫폼 이상에서 같은 입력을 실행한다.
5. 결과를 표로 비교한다.
   - 형식 준수율
   - 필드 누락 여부
   - 프롬프트 가독성
   - 후속 코드 연결 난이도

결과 확인 기준

- 세 플랫폼 모두 같은 의미의 입력 요구 사항을 유지했는가?
- 시스템 지시, 사용자 입력, schema 위치 차이를 설명할 수 있는가?
- 결과 JSON이 같은 스키마로 파싱되는가?
- 어떤 플랫폼에서 애플리케이션 코드 어댑터가 더 많이 필요했는지 말할 수 있는가?

심화 과제

- 같은 작업을 두 플랫폼에서 실행해 형식 준수율과 도구 호출 안정성을 비교해 본다.

---

## 요약

- 좋은 프롬프트의 범용 원리는 모델 전반에 통하지만, 인터페이스와 권장 스타일은 모델별로 다르다.
- OpenAI, Claude, Gemini는 system instruction, structured output, tool 사용 방식에서 차이를 보인다.
- 실무에서는 공통 프롬프트 층과 모델 어댑터 층을 분리하는 것이 좋다.
- 벤더 특화 기능을 쓰더라도 핵심 업무 규칙은 플랫폼 독립적으로 유지해야 한다.

---

## 체크리스트

- 범용 프롬프트 원리와 모델 특화 규칙을 구분할 수 있는가?
- OpenAI, Claude, Gemini의 차이를 입력 구조 관점에서 설명할 수 있는가?
- 같은 작업을 세 플랫폼 메시지 구조로 번역할 수 있는가?
- 공통층과 어댑터층으로 프롬프트를 분리해야 하는 이유를 이해했는가?
