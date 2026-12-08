---
title: "Day 25 — 상태 머신으로 설비 거동과 공정 표현하기"
date: 2026-12-08
weight: 25
---

> **Phase 5: 시뮬레이션과 물리** | 예상 학습 시간: 40분

---

## 🎯 학습 목표

- 연속 상태량만으로는 표현되지 않는 설비 거동을 **이산 상태와 전이 규칙**으로 모델링할 수 있다
- PackML/ISA-88의 표준 상태 모델을 참고해 **전이 테이블과 가드 조건**을 설계하고 C#으로 구현할 수 있다
- 센서 값에서 상태를 **추정(state estimation)**할 때 생기는 채터링을 히스테리시스·지속시간 조건으로 막고, 상태 이력을 OEE·DES 입력으로 넘길 수 있다

---

## 1. 연속량으로는 설비를 설명할 수 없다

Day 24에서 다룬 모델 `f(u, x, θ)`는 전부 연속량이었습니다. 수위, 온도, 유량. 그런데 현장에서 "이 설비 지금 어때요?"라고 물으면 돌아오는 답은 숫자가 아닙니다.

> "자재 대기 중입니다." / "금형 교체하고 있어요." / "알람 걸려서 멈췄는데 아직 리셋 안 했습니다."

이건 `h = 1.73 m` 같은 값이 아니라 **설비가 머물러 있는 모드**입니다. 그리고 이 모드가 바뀌는 순간은 연속적이지 않고 **불연속적으로 점프**합니다. 같은 모터 전류 12A라도 `Execute` 중의 12A와 `Suspended` 중의 12A는 전혀 다른 의미입니다 — 전자는 정상, 후자는 "멈춰 있어야 하는데 왜 전류가 흐르지?"입니다.

Phase 4까지 만든 트윈은 이 구분이 없었습니다. Day 23에서 경보를 상태 머신으로 돌렸지만, 그건 알람 하나의 생애주기(발생→확인→해소)였지 **설비 자체의 운전 상태**가 아니었습니다. 여기서 둘을 분리하는 게 중요합니다.

| 구분 | 알람 상태 머신 (Day 23) | 설비 상태 머신 (오늘) |
|---|---|---|
| 인스턴스 수 | 알람 1건당 1개, 수시로 생성·소멸 | 설비 1대당 1개, 영구 존속 |
| 상태 집합 | Active/Acked/Cleared 등 범용 | 설비 종류·공정에 따라 다름 |
| 쓰임 | 운전원 조치 추적 | 가동률·병목·시뮬레이션의 기반 |

설비 상태 머신이 트윈의 뼈대가 되는 이유는 **그 위에 올라가는 것이 많기 때문**입니다. 가동률(Day 39), 이산사건 시뮬레이션(Day 26), 리플레이(Day 28), 이상 탐지의 컨텍스트(Day 29)가 전부 "그때 설비가 어떤 상태였나"를 전제로 돌아갑니다. 상태 정의를 대충 하면 그 위의 모든 숫자가 흔들립니다.

---

## 2. 상태 집합은 발명하지 말고 빌려 온다

처음 상태 머신을 설계할 때 가장 흔한 실수가 **자기 설비만의 상태를 처음부터 만드는 것**입니다. 그러면 설비마다 상태 이름이 달라지고, 라인 전체 KPI를 집계할 때 매핑 테이블 지옥이 됩니다.

제조 쪽에는 이미 합의된 모델이 있습니다. **ISA-88**(배치 공정의 절차 모델)과 거기서 파생된 **PackML**(OMAC의 포장기계 상태 모델)입니다. PackML은 17개 상태를 정의하는데, 구조를 보면 세 묶음입니다.

**정상 상태(Acting — 전이 중, 자동으로 다음으로 빠져나감)**
`Starting`, `Completing`, `Resetting`, `Aborting`, `Clearing`, `Stopping`, `Suspending`, `Unsuspending`, `Holding`, `Unholding`

**대기 상태(Wait — 외부 명령이나 조건 없이는 머무름)**
`Idle`, `Complete`, `Stopped`, `Aborted`, `Held`, `Suspended`

**실행 상태**
`Execute`

핵심 설계 아이디어는 **"행위 상태"와 "대기 상태"를 쌍으로 두는 것**입니다. 멈추라고 하면 바로 `Stopped`가 되는 게 아니라, `Stopping`(감속·배출 중)을 거쳐 `Stopped`에 도달합니다. 이 중간 상태가 없으면 "정지 명령은 내렸는데 아직 안 멈춘" 3초를 표현할 수가 없고, 트윈 화면과 현장이 어긋납니다.

또 하나 중요한 구분은 **Held vs Suspended**입니다. 둘 다 "실행 중인데 멈춰 있다"지만 원인이 다릅니다.

- **Held**: 내 설비 안의 문제로, 운전원이 의도적으로 보류. 복귀하려면 사람이 `Unhold`를 눌러야 함
- **Suspended**: 외부 요인(앞 설비가 자재를 안 줌, 뒤가 꽉 참)으로 자동 대기. 조건이 풀리면 **스스로** 복귀

이 둘을 하나로 합치면 가동률 분석이 망가집니다. 라인 병목을 찾을 때 봐야 하는 건 Suspended 시간(=기아/블로킹)인데, Held와 섞여 있으면 "설비가 멈춘 게 자기 탓인지 남 탓인지" 구분할 수 없습니다. Day 26의 DES에서 병목을 찾을 때 바로 이 구분이 입력이 됩니다.

> 💡 **실무 팁**: 17개를 전부 쓸 필요는 없습니다. 처음엔 `Idle / Starting / Execute / Suspended / Held / Stopping / Stopped / Aborted` 8개로 시작하고, **상태 이름만은 PackML 명칭을 그대로 쓰세요.** 나중에 MES나 상용 플랫폼에 붙일 때 매핑 비용이 0이 됩니다. 커스텀 상태를 추가할 땐 PackML 상태의 하위 상태로 넣습니다(예: `Held.ToolChange`).

---

## 3. 전이 테이블과 가드 — 구현의 뼈대

상태 머신 구현에서 `switch` 문 안에 `if`를 쌓기 시작하면 금방 무너집니다. 상태가 8개면 전이 후보가 56개인데, 코드 안에 흩어져 있으면 어떤 전이가 허용되는지 아무도 못 읽습니다. **전이를 데이터로 선언하고, 엔진은 그 데이터를 해석만 하도록** 분리하는 게 유일하게 유지되는 구조입니다.

```csharp
public enum EquipState {
    Idle, Starting, Execute, Suspended, Held,
    Stopping, Stopped, Aborting, Aborted, Resetting
}

public readonly struct Transition {
    public readonly EquipState From;
    public readonly string     Trigger;     // "Start", "Hold", "StarvedOn", ...
    public readonly EquipState To;
    public readonly Func<EquipContext, bool> Guard;   // null이면 무조건 허용

    public Transition(EquipState from, string trigger, EquipState to,
                      Func<EquipContext, bool> guard = null) {
        From = from; Trigger = trigger; To = to; Guard = guard;
    }
}
```

전이 목록은 한 곳에 모읍니다. 읽을 때 그대로 상태 다이어그램이 되는 게 목표입니다.

```csharp
static readonly Transition[] Table = {
    // 기동
    new(EquipState.Idle,      "Start",      EquipState.Starting, c => c.SafetyOk && c.MaterialPresent),
    new(EquipState.Starting,  "SpeedReached", EquipState.Execute),

    // 외부 요인 대기 — 조건이 풀리면 자동 복귀
    new(EquipState.Execute,   "StarvedOn",  EquipState.Suspended),
    new(EquipState.Suspended, "StarvedOff", EquipState.Execute,  c => c.SafetyOk),

    // 내부 요인 보류 — 사람이 풀어야 함
    new(EquipState.Execute,   "Hold",       EquipState.Held),
    new(EquipState.Held,      "Unhold",     EquipState.Execute,  c => c.OperatorAck),

    // 정지 계열은 어느 상태에서든 받아야 하므로 아래 AnyState로 별도 처리
    new(EquipState.Stopping,  "Settled",    EquipState.Stopped),
    new(EquipState.Stopped,   "Reset",      EquipState.Resetting),
    new(EquipState.Resetting, "ResetDone",  EquipState.Idle),
};
```

엔진 쪽은 짧습니다. 중요한 건 **허용되지 않은 전이를 조용히 무시하지 않고 기록하는 것**입니다.

```csharp
public bool Fire(string trigger) {
    foreach (var t in Table) {
        if (t.From != Current || t.Trigger != trigger) continue;
        if (t.Guard != null && !t.Guard(ctx)) {
            Log.Warn($"[{Id}] {Current} --{trigger}--> {t.To} 가드 거부");
            return false;
        }
        OnExit(Current);
        var prev = Current;
        Current = t.To;
        EnteredAt = ctx.Now;
        OnEnter(Current);
        History.Add(new StateSpan(prev, EnteredAt, ctx.Now));   // 상태 이력 적재
        return true;
    }
    Log.Warn($"[{Id}] {Current} 상태에서 '{trigger}' 트리거는 정의되지 않음");
    return false;
}
```

### 전역 전이와 타임아웃

`Abort`(비상정지)나 `Stop`은 거의 모든 상태에서 받아야 합니다. 이걸 전이 테이블에 9줄 중복으로 쓰지 말고 **AnyState 전이**로 분리하면 테이블이 읽을 수 있는 크기로 유지됩니다.

```csharp
static readonly (string Trigger, EquipState To)[] AnyState = {
    ("Abort", EquipState.Aborting),
    ("Stop",  EquipState.Stopping),
};
```

그리고 **행위 상태(Acting)에는 전부 타임아웃을 걸어야 합니다.** `Starting`에 5분째 머물러 있다는 건 설비가 고장났거나 상태 추정 로직이 틀렸다는 뜻인데, 타임아웃이 없으면 트윈이 영원히 "기동 중"을 표시하며 아무도 이상하다고 생각하지 않습니다.

```csharp
static readonly Dictionary<EquipState, float> ActingTimeoutSec = new() {
    { EquipState.Starting,  30f },
    { EquipState.Stopping,  60f },
    { EquipState.Resetting, 15f },
};

void Tick(float now) {
    if (ActingTimeoutSec.TryGetValue(Current, out var limit)
        && now - EnteredAt > limit) {
        Fire("Abort");
        RaiseAlarm($"{Current} 상태 타임아웃 ({limit}s 초과)");   // Day 23의 알람 파이프라인으로
    }
}
```

> 💡 **실무 팁**: Unity의 `Animator` 상태 머신을 설비 로직에 쓰고 싶은 유혹이 있는데, 쓰지 마세요. Animator는 프레임 기반이고 전이가 블렌딩 시간에 묶여 있어 **같은 로그를 두 번 재생하면 결과가 달라질 수 있습니다.** 설비 상태 머신은 Day 28의 리플레이에서 결정론적으로 재현돼야 하므로, 위처럼 `MonoBehaviour`와 무관한 순수 C# 클래스로 두고 Animator는 문·로봇 암 같은 **보이는 움직임**에만 쓰는 게 맞습니다.

---

## 4. 센서에서 상태를 추정하기 — 채터링과의 싸움

PLC에서 상태 워드를 직접 보내 주는 설비라면 운이 좋은 경우입니다. 현실에서는 전류·속도·광센서만 올라오고, **상태는 우리가 추정해야 합니다.** 여기서 거의 모든 초보 트윈이 같은 함정에 빠집니다.

```csharp
// 이렇게 하면 안 됩니다
if (motorCurrent > 5.0f) Fire("SpeedReached");
else                     Fire("StarvedOn");
```

임계값 근처에서 전류가 4.9 ↔ 5.1을 오가면 상태가 초당 수십 번 뒤집힙니다. 이걸 **채터링(chattering)**이라 하고, 결과는 끔찍합니다 — 상태 이력 테이블이 1초에 수십 행씩 불어나고, 가동률 집계가 무의미해지고, Day 21 대시보드가 발작합니다.

막는 방법은 두 가지를 겹쳐 쓰는 것입니다.

**(a) 히스테리시스** — 올라가는 임계값과 내려가는 임계값을 다르게 둡니다.

**(b) 지속시간 조건(debounce)** — 조건이 일정 시간 이상 **연속으로** 유지돼야 전이를 인정합니다.

```csharp
public sealed class DebouncedCondition {
    readonly float onThreshold, offThreshold, holdSec;
    float? candidateSince;
    public bool Value { get; private set; }

    public DebouncedCondition(float on, float off, float holdSec) {
        onThreshold = on; offThreshold = off; this.holdSec = holdSec;
    }

    public bool Update(float signal, float now) {
        // 히스테리시스: 현재 값에 따라 비교 기준이 달라진다
        bool raw = Value ? signal > offThreshold : signal > onThreshold;

        if (raw == Value) { candidateSince = null; return Value; }

        candidateSince ??= now;
        if (now - candidateSince >= holdSec) {   // 지속시간 충족
            Value = raw;
            candidateSince = null;
        }
        return Value;
    }
}
```

사용할 땐 신호마다 하나씩 두고, 그 결과를 트리거로 바꿉니다.

```csharp
readonly DebouncedCondition running = new(on: 5.0f, off: 3.5f, holdSec: 2.0f);

void OnTelemetry(float current, float now) {
    bool wasRunning = running.Value;
    bool isRunning  = running.Update(current, now);
    if (isRunning != wasRunning)
        Fire(isRunning ? "SpeedReached" : "StarvedOn");
}
```

임계값 간격과 지속시간을 정하는 기준은 **물리적 최소 체류시간**입니다. 설비가 기동에 3초 걸린다면 `holdSec`은 그보다 짧아야 하고(안 그러면 상태가 늦게 따라옵니다), 센서 노이즈 주기보다는 길어야 합니다. 두 조건이 충돌하면 센서를 바꾸거나 Day 11의 엣지 전처리에서 필터를 걸어야 합니다.

### 추정 상태에는 신뢰도를 함께 붙인다

추정 상태를 PLC가 보내준 상태와 똑같이 취급하면 안 됩니다. 상태 객체에 출처를 남기고, 화면에서도 구분해야 합니다.

```csharp
public enum StateSource { Reported, Inferred, Manual }
```

`Inferred` 상태는 Day 32에서 다룰 불확실성 표현과 같은 원칙을 따릅니다 — 점선 테두리, 흐린 색, "추정" 배지 중 하나는 반드시 붙이세요. 운전원이 "트윈이 Execute라고 했는데 실제로는 멈춰 있었다"를 한 번 겪으면 그 트윈은 신뢰를 잃고 아무도 안 봅니다.

---

## 5. 설비에서 라인으로 — 계층과 공정 상태

설비 하나의 상태 머신이 돌면 다음은 **조합**입니다. 라인 전체 상태는 설비 상태들의 함수인데, 이걸 또 하나의 독립 상태 머신으로 만들면 두 모델이 어긋나 버립니다. 대신 **파생 상태(derived state)**로 계산하는 게 안전합니다.

```csharp
public LineState Derive(IReadOnlyList<Equipment> units) {
    if (units.Any(u => u.Current == EquipState.Aborted))   return LineState.Down;
    if (units.All(u => u.Current == EquipState.Execute))   return LineState.Running;
    if (units.Any(u => u.Current == EquipState.Held))      return LineState.Degraded;
    // 전부 Suspended면 라인은 돌지만 자재가 없는 것 — 설비 탓이 아님
    if (units.All(u => u.Current is EquipState.Suspended or EquipState.Idle))
        return LineState.Starved;
    return LineState.Partial;
}
```

이때 "라인이 멈춘 원인 설비"를 찾는 규칙이 중요합니다. 설비 A가 `Aborted`면 그 뒤 설비들은 전부 `Suspended`가 되는데, **집계할 때 Suspended 시간을 전부 다운타임에 넣으면 손실이 중복 계상됩니다.** 한 번의 정지가 라인 길이만큼 뻥튀기되는 거죠. 원인 설비 하나에만 다운타임을 귀속시키고 나머지는 "전파된 대기"로 따로 분류해야 숫자가 맞습니다.

### 상태 이력이 곧 KPI다

상태 머신을 제대로 만들어 두면 가동률 계산이 거의 공짜로 따라옵니다. 상태별 체류시간을 합산하기만 하면 됩니다.

| PackML 상태 | OEE 분류 |
|---|---|
| `Execute` | 가동시간 (Run Time) |
| `Held`, `Aborted`, `Stopping`(고장 기인) | 계획외 정지 — 가용률 손실 |
| `Suspended` | 기아/블로킹 — **외부 요인**, 별도 집계 |
| `Idle`, `Complete` | 계획 정지 (생산 지시 없음) |
| `Resetting`, `Starting` | 전환 손실 (Changeover) |

여기서 상태 이력 테이블 스키마는 Day 10의 시계열 DB와 다르게 설계해야 합니다. 상태는 **샘플이 아니라 구간**이므로, 매 초 현재 상태를 쓰는 대신 **전이 시점에만 한 행**을 남기고 `(from, to, entered_at, duration, reason, source)`를 기록합니다. 저장량이 수백 분의 1로 줄고, "6월에 Held가 몇 번 몇 분이었나" 같은 질문에 집계 쿼리 한 줄로 답할 수 있습니다.

```sql
SELECT state, COUNT(*) AS occurrences, SUM(duration_sec)/3600.0 AS hours
FROM equipment_state_span
WHERE equipment_id = 'FILLER-01'
  AND entered_at >= '2026-11-01' AND entered_at < '2026-12-01'
GROUP BY state
ORDER BY hours DESC;
```

### 모델 스키마에 상태를 올리기

Day 17에서 DTDL로 자산 메타데이터를 모델링했는데, 상태는 거기에 열거형 속성으로 들어갑니다. 상용 플랫폼에 올릴 때 상태를 문자열 자유 입력으로 두면 오타 하나로 집계가 깨지므로, 반드시 `Enum` 스키마로 제약을 겁니다.

```json
{
  "@type": "Property",
  "name": "packmlState",
  "schema": {
    "@type": "Enum",
    "valueSchema": "string",
    "enumValues": [
      { "name": "idle",      "enumValue": "Idle" },
      { "name": "execute",   "enumValue": "Execute" },
      { "name": "suspended", "enumValue": "Suspended" },
      { "name": "held",      "enumValue": "Held" },
      { "name": "aborted",   "enumValue": "Aborted" }
    ]
  }
}
```

> 💡 **실무 팁**: 상태 머신 정의를 코드에만 두지 말고 **설정 파일(JSON/YAML)로 빼서 버전 관리**하세요. 전이 하나 추가하려고 Unity 빌드를 다시 돌려야 하면 현장에서 못 고칩니다. 더 중요한 건 Day 28의 리플레이입니다 — 과거 로그를 재생할 때는 **그 시점의 상태 머신 정의**로 돌려야 결과가 재현되므로, 정의 파일에 버전을 붙이고 상태 이력 행마다 어느 버전으로 판정했는지 남겨 두세요.

---

## 📝 핵심 요약

1. 설비 거동에는 연속량으로 표현되지 않는 **이산 모드**가 있고, 같은 전류 12A도 `Execute` 중인지 `Suspended` 중인지에 따라 의미가 정반대다. 상태 머신은 그 컨텍스트를 제공하는 트윈의 뼈대다.
2. 상태 집합은 직접 발명하지 말고 **PackML/ISA-88에서 빌려 온다.** 특히 행위 상태(`Starting`)와 대기 상태(`Idle`)를 쌍으로 두는 구조, 그리고 내부 요인 `Held`와 외부 요인 `Suspended`의 분리가 핵심이다 — 이 둘을 합치면 병목 분석이 불가능해진다.
3. 전이는 `switch` 문이 아니라 **선언적 전이 테이블 + 가드**로 구현하고, 정의되지 않은 트리거는 조용히 무시하지 말고 로그를 남긴다. 모든 행위 상태에는 타임아웃을 걸어 "영원히 기동 중"을 막는다.
4. 센서에서 상태를 추정할 땐 단일 임계값 비교가 채터링을 일으킨다. **히스테리시스(상승/하강 임계값 분리) + 지속시간 조건**을 겹쳐 쓰고, 추정 상태는 `Inferred`로 표시해 보고된 상태와 화면에서 구분한다.
5. 라인 상태는 독립 상태 머신이 아니라 설비 상태의 **파생 함수**로 계산하고, 전파된 `Suspended`를 다운타임에 중복 계상하지 않는다. 상태 이력은 샘플이 아니라 **구간(span)**으로 저장해야 OEE 집계와 Day 26의 DES 입력으로 바로 쓸 수 있다.

---

## 🔗 참고 자료

- [Unity Manual — State Machine Basics](https://docs.unity3d.com/Manual/StateMachineBasics.html)
- [Azure Digital Twins — DTDL models (Enum 스키마 포함)](https://learn.microsoft.com/en-us/azure/digital-twins/concepts-models)
- [python-statemachine — 선언적 상태 머신 라이브러리 문서](https://python-statemachine.readthedocs.io/en/latest/)

---

*⬅️ 이전: [Day 24 — 물리 기반 모델 vs 데이터 기반 모델: 언제 무엇을 쓰나](../day-24/)  |  다음: [Day 26 — 이산사건 시뮬레이션(DES)으로 생산 라인 병목 찾기](../day-26/) ➡️*
