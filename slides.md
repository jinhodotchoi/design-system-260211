---
theme: default
title: 유연한 디자인 시스템은 어떻게 가능한가?
info: |
  사례는 근거로, 핵심은 설계 원칙으로
mdc: true
drawings:
  persist: false
transition: none
fonts:
  sans: Pretendard Variable
  mono: JetBrains Mono
---

<div class="hero">
  <p class="kicker">Design Systems</p>
  <h1>어떻게 유연한 디자인 시스템을<br/>설계할 수 있을까?</h1>
  <p class="subtitle">확장 가능한 <b>시스템</b>을 설계하자</p>
</div>

<div class="meta-row">
  <span>Frontend Study</span>
  <span>26.02.11</span>
</div>

---
layout: section
---

# 1. 문제

---

## 디자인 시스템의 실패 패턴

<div class="grid-2">
  <div class="card">
    <h3>과도한 통제</h3>
    <p>예외를 못 담아 제품 속도를 떨어뜨린다.</p>
  </div>
  <div class="card">
    <h3>과도한 자유</h3>
    <p>일관성을 잃고 유지 비용이 폭증한다.</p>
  </div>
</div>

---

## 실패 코드 사례

```tsx
// 실패 패턴 A: 과도한 통제 -> 화면에서 강제 우회
// DS Button이 icon/rightSlot을 지원하지 않아 ad-hoc wrapper 생성
<div className="payment-btn-wrapper">
  <button className="legacy-btn primary">결제하기</button>
  <span className="chevron">></span>
</div>
```

```tsx
// 실패 패턴 B: 과도한 자유 -> 스타일 난립
<Button
  style={{
    borderRadius: 17,
    padding: '9px 13px',
    color: '#fefefe',
    background: '#3a66ff',
  }}
>
  결제하기
</Button>
```

---

## 우리가 풀어야 할 질문

- 어떻게 일관성과 유연성을 동시에 얻을 것인가?
- 어떻게 "우회"를 막는 대신 "우회할 이유"를 줄일 것인가?
- 어떻게 제품 변화 속도를 시스템이 따라가게 할 것인가?

---
layout: section
---

# 2. 설계 원칙

---

## 원칙 1. 시스템은 제품이다

- 디자인 시스템도 사용자(디자이너/개발자)의 수요를 가진다.
- 공급자 관점이 아니라 수요 관점으로 API를 설계한다.
- 릴리즈/피드백/개선 사이클을 제품처럼 운영한다.

```mermaid
%%{init: {'theme':'dark'}}%%
flowchart LR
  A[Product Demand<br/>디자이너/개발자 요청] --> B[DS Backlog<br/>우선순위 정렬]
  B --> C[Release<br/>API/컴포넌트 반영]
  C --> D[Adoption Metrics<br/>사용률/우회율 측정]
  D --> E[Feedback<br/>불편/누락 수집]
  E --> B
```

---

## 원칙 2. 확장 지점은 API에 명시한다

- 확장은 허용하되, 위치를 지정한다.
- 임의 props 추가 대신 slot/compound/preset으로 유도한다.
- "가능하지만 가이드되는" 형태로 설계한다.

```tsx
// 확장 위치를 열어두되 구조는 고정한다.
<Dialog>
  <Dialog.Trigger>Open</Dialog.Trigger>
  <Dialog.Content>
    <Dialog.Title>Delete item?</Dialog.Title>
    <Dialog.Footer>
      <Button tone="neutral">Cancel</Button>
      <Button tone="critical">Delete</Button>
    </Dialog.Footer>
  </Dialog.Content>
</Dialog>
```

---

## 원칙 3. 디자인 결정은 코드로 인코딩한다

- 토큰은 값 목록이 아니라 제품의 결정이다.
- Raw Token과 Semantic Token을 분리한다.
- 상태/테마/플랫폼 분기를 토큰 계층에서 흡수한다.

```ts
const raw = { blue500: '#2f7dfa', gray900: '#111111' }

export const semantic = {
  'text.primary': raw.gray900,
  'action.primary.bg': raw.blue500,
  'action.primary.bg.dark': '#5a9bff',
}
```

---

## 원칙 4. 기능과 형태를 분리한다

<div class="grid-2">
  <div class="card">
    <h3>Headless (기능)</h3>
    <p>구조, 상태, 상호작용, 접근성</p>
  </div>
  <div class="card">
    <h3>Style Layer (형태)</h3>
    <p>시각 규칙, 변형, 브랜드 정책</p>
  </div>
</div>

```tsx
const state = useSwitch({ defaultChecked: false }) // headless
const cls = switchRecipe({ checked: state.checked }) // style layer

return (
  <button {...state.buttonProps} className={cls.root}>
    <span className={cls.thumb} />
  </button>
)
```

---
layout: section
---

# 3. 실전 구조

---

## 유연한 디자인 시스템 4계층

1. Token Layer: 디자인 결정 정의
2. Primitive Layer: 스타일 최소 단위
3. Headless Layer: 상태/행동 모델
4. Preset Component Layer: 기본 사용 경로 제공

---

## 계층별 역할 분담

| 계층 | 책임 | 바뀌는 빈도 |
| --- | --- | --- |
| Token | 브랜드/테마/의도 | 중간 |
| Primitive | 레이아웃/타이포/스페이싱 조합 | 높음 |
| Headless | 상태머신/접근성/상호작용 | 낮음 |
| Preset | 팀 생산성/일관된 UX | 높음 |

---

## API 설계 가이드

- 기본 경로는 단순하게: **`Flat API`**
- 고급 요구는 조합으로: **`Compound API`**
- 강제보다 유도: default good path를 제공

```tsx
// Flat API: 대부분의 화면에서 빠르게 사용
<FlatCard
  title="월간 리포트"
  description="이번 달 요약"
  actionLabel="다운로드"
/>
```

```tsx
// Compound API: 레이아웃/행동을 직접 조합
<Card>
  <Card.Header>
    <Card.Title>월간 리포트</Card.Title>
    <Button size="sm" tone="primary">다운로드</Button>
  </Card.Header>
  <Card.Body>
    <ReportSummary />
  </Card.Body>
</Card>
```

---

## 운영 가이드 (필수)

- "추가"보다 "흡수"를 우선한다.
- 신규 variant는 사용량/반복성 기준으로 승인한다.
- 예외는 화면 코드에서 임시 패치하지 말고 DS 계층에 흡수한다.
- 린트/코드리뷰 규칙으로 사용 패턴을 유지한다.

---

## 운영 가이드 예시: 예외를 어디서 해결할까?

```tsx
// 나쁜 예: 화면 코드에서 임시 패치
<Button style={{ borderRadius: 28, background: '#1f6fff' }}>
  결제하기
</Button>
```

```tsx
// 좋은 예: DS 내부 variant로 흡수
<Button tone="primary" shape="pill">결제하기</Button>
// Button recipe 내부
// variants.shape.pill = { borderRadius: 28 }
```

---
layout: section
---

# 4. 사례

---

## 토스 사례에서 확인된 점

- 우회/단절의 원인은 확장 지점 부재
- 해결은 Flat + Compound + Primitive 통일
- 참고 글: 

<a class="ref-card" href="https://toss.tech/article/rethinking-design-system" target="_blank">
  toss.tech/article/rethinking-design-system
</a>

---

## 토스 코드 예시: Flat API

```tsx
// Flat API
<FlatCard
  title="월간 리포트"
  description="이번 달 요약"
  actionLabel="다운로드"
/>
```

---

## 토스 코드 예시: Compound API

```tsx
// Compound API
<Card>
  <Card.Header>
    <Card.Title>월간 리포트</Card.Title>
    <Button>다운로드</Button>
  </Card.Header>
  <Card.Body>
    <ReportSummary />
  </Card.Body>
</Card>
```

---

## 당근 사례에서 확인된 점

- 범위 혼동의 원인은 목표와 계층 정의 부재
- 해결은 토큰 계층화 + Headless/Style 분리
- 당근 참고 사례

<a class="video-card" href="https://www.youtube.com/watch?v=obQvttzgSzY" target="_blank">
  <img class="video-thumb" src="https://img.youtube.com/vi/obQvttzgSzY/hqdefault.jpg" alt="당근 디자인 시스템 관련 유튜브 영상 썸네일" />
</a>

<div class="footer-note">youtube.com/watch?v=obQvttzgSzY</div>

---

## 당근 코드 예시 1: 형태 정의

```ts
// 형태 정의
const checkbox = defineRecipe({
  name: "checkbox",
  slots: ["root", "control", "icon", "label"],
  base: { /* ... */ },
  variants: {
    size: {
      large: { root: { height: "32px" } },
      medium:{ root: { height: "24px" } },
    },
  },
})
```

---

## 당근 코드 예시 2: 기능 정의

```ts
// 기능 정의
export function connect(state, send, ctx) {
  return {
    rootProps: { /* ... */ },
    controlProps: { /* ... */ },
    inputProps: {
      disabled: ctx.isDisabled,
      checked: state.isSelected,
      onChange: (e) => send("TOGGLE", { event: e }),
    },
    labelProps: { /* ... */ },
  }
}
```

---

## 당근 코드 예시 3: hook 정의

```ts
// hook 정의
export function useCheckbox(props: CheckboxBehaviorProps) {
  const [state, send] = useMachine(machine)
  return connect(state, send, props)
}
```

---

## 당근 코드 예시 4: component 정의 (1/2)

```tsx
// component 정의
const Checkbox = React.forwardRef<HTMLInputElement, CheckboxProps>(
  (props, ref) => {
    const { label, size, ...otherProps } = props

    const api = useCheckbox(otherProps)          // 기능
    const classNames = checkbox({ size })        // 형태

    return (
      <div className={classNames.root} {...api.rootProps}>
        <div className={classNames.control} {...api.controlProps}>
          <input ref={ref} type="checkbox" {...api.inputProps} />
          <div className={classNames.icon} />
        </div>
```

---

## 당근 코드 예시 4: component 정의 (2/2)

```tsx
const Checkbox = React.forwardRef<HTMLInputElement, CheckboxProps>(
  (props, ref) => {
    const { label, size, ...otherProps } = props

    const api = useCheckbox(otherProps)
    const classNames = checkbox({ size })

    return (
      <div className={classNames.root} {...api.rootProps}>
        <div className={classNames.control} {...api.controlProps}>
          <input ref={ref} type="checkbox" {...api.inputProps} />
          <div className={classNames.icon} />
        </div>
        <div className={classNames.label} {...api.labelProps}>
          {label}
        </div>
      </div>
    )
  }
)
```

---
layout: section
---

# 5. 결론

---

## 유연함은 자유가 아니라 구조다

1. 수요 기반 설계
2. API 확장 지점 명시
3. 디자인 결정의 코드화
4. 기능/형태 분리

---
layout: center
class: end-slide
---

# 우리는 울타리가 아니라
# 가드레일을 만들고 있는가?
