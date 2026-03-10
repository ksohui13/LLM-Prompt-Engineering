# 14장 Image Generation Prompt Patterns

## 실제 사용 상황

개발자는 이미지 생성 모델을 다음처럼 실무적으로 사용할 수 있다.

- 서비스 UI용 콘셉트 시안 생성
- 블로그 썸네일 제작
- 제품 기능 설명용 일러스트 초안 생성
- 프레젠테이션용 배경 이미지 제작
- 프로토타입 화면 목업 아이디어 수집

이 장은 특히 Stable Diffusion 계열을 기준으로 이미지 생성 프롬프트 구조를 이해하게 하는 데 초점을 둔다.

---

## 문제 설명

텍스트 LLM과 이미지 생성 모델은 프롬프트 사용 방식이 다르다. 초보자는 보통 긴 자연어 설명을 한 문장으로 던지고, 원하는 결과가 안 나오면 모델 성능 문제로 생각한다. 하지만 이미지 생성에서는 다음 요소를 분리해야 한다.

- 주제(subject)
- 스타일(style)
- 구도(composition)
- 품질(quality)
- 금지 요소(negative prompt)
- 모델 또는 LoRA 특화 trigger token

여기서도 Magic Prompt / Magic Token 개념이 등장한다. Stable Diffusion 생태계에서는 특정 모델, LoRA, checkpoint가 잘 반응하는 스타일 토큰이나 artist token, 품질 토큰이 존재할 수 있다. 하지만 이것도 역시 보편적 마법 주문이 아니라 모델 의존적 힌트다.

---

## 나쁜 프롬프트 예시

### 예시 1. 너무 막연한 요청

```text
예쁜 로그인 화면 배경 이미지 만들어줘.
```

문제점

- 주제가 없다.
- 색감과 분위기가 없다.
- 해상도나 구도 요구가 없다.
- UI 배경으로 써야 하는 제약이 없다.

### 예시 2. 모든 걸 한 문장에 밀어넣기

```text
high quality amazing masterpiece best quality beautiful cinematic modern minimal startup abstract gradient soft light ux ui dashboard login background blue orange futuristic detailed realistic clean professional
```

문제점

- 키워드 나열만 있고 목적이 없다.
- 배경인지 포스터인지 모호하다.
- 부정 프롬프트가 없다.
- 어떤 요소가 중요한지 우선순위가 없다.

---

## 좋은 프롬프트 예시

### Stable Diffusion prompt 구조

Stable Diffusion 계열에서는 다음 구조로 생각하면 편하다.

```text
[주제] + [스타일] + [구도/카메라] + [색감/조명] + [품질 토큰] + [사용 목적]
```

### 예시 1. 로그인 배경 이미지

```text
abstract geometric background for a SaaS login page,
modern product design illustration,
soft blue and orange gradient,
clean negative space in the center,
subtle lighting, minimal composition,
high detail, professional UI background
```

negative prompt

```text
text, watermark, logo, human face, clutter, noisy details, distorted shapes
```

### 예시 2. 제품 기능 소개 썸네일

```text
isometric cloud infrastructure illustration,
backend services connected by lines,
clean dashboard style,
light background, teal and navy palette,
presentation-friendly composition,
sharp edges, product marketing visual
```

negative prompt

```text
blurry, messy layout, cropped objects, photorealistic face, handwritten text, low contrast
```

### 모델별 / 상황별 Magic Prompt / Magic Token 예시

- anime 계열 checkpoint: 특정 스타일 token이나 artist token이 잘 먹는 경우가 있다.
- photorealistic checkpoint: `photo`, `cinematic lighting`, `35mm`, `depth of field` 같은 camera-style token이 유효할 수 있다.
- LoRA 사용 시: 모델 문서에 적힌 trigger token을 정확히 포함해야 스타일이 살아나는 경우가 많다.
- UI background 생성 시: `negative space`, `clean composition`, `background only` 같은 토큰이 유용하다.

핵심은 모델 문서에 정의된 trigger token을 확인하고, Stable Diffusion prompt 구조 안에 목적에 맞게 넣는 것이다.

---

## 왜 좋은지 설명

좋은 이미지 프롬프트는 다음 점에서 다르다.

- 주제가 명확하다: 무엇을 그릴지 분명하다.
- 사용 목적이 있다: 배경인지, 썸네일인지, 포스터인지 구분된다.
- 스타일이 구체적이다: illustration, photorealistic, isometric 등
- negative prompt가 있다: 하지 말아야 할 요소를 막는다.
- 모델 특화 token은 문서 기반으로만 쓴다.

Stable Diffusion 실전 패턴은 보통 다음 순서로 개선된다.

1. 주제 고정
2. 스타일 지정
3. 구도와 색감 보강
4. negative prompt 추가
5. 필요한 경우 checkpoint / LoRA token 추가

---

## 실습

실습 목표: 같은 이미지 요구 사항을 나쁜 프롬프트와 구조화된 프롬프트로 비교한다.

실행 방법

1. 다음 작업 중 하나를 선택한다.
   - 로그인 배경 이미지
   - 백엔드 아키텍처 일러스트
   - 제품 기능 썸네일
2. 먼저 막연한 한 줄 프롬프트로 이미지를 생성한다.
3. 다음에는 아래 구조를 따라 다시 생성한다.
   - 주제
   - 스타일
   - 구도
   - 색감/조명
   - 사용 목적
   - negative prompt
4. 사용하는 모델 문서에 trigger token이 있다면 한 번 더 추가해 본다.
5. 세 결과를 비교한다.

결과 확인 기준

- 구조화된 프롬프트가 사용 목적에 더 잘 맞는가?
- negative prompt가 불필요한 요소를 줄였는가?
- Magic Token 또는 trigger token이 실제로 스타일 품질을 높였는가?
- 어떤 키워드가 가장 큰 변화를 만들었는지 설명할 수 있는가?

---

## 체크리스트

- Stable Diffusion prompt 구조를 설명할 수 있는가?
- subject, style, composition, negative prompt를 분리할 수 있는가?
- Magic Token이 모델 특화 trigger라는 점을 이해했는가?
- 이미지 생성 목적에 따라 프롬프트를 다르게 설계할 수 있는가?
