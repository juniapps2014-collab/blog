---
title: "Day 23 — 경보(Alarm) 시각화와 이벤트 타임라인"
date: 2026-12-06
weight: 23
---

> **Phase 4: Unity로 트윈 띄우기** | 예상 학습 시간: 35분

---

## 🎯 학습 목표

- 경보를 "임계값을 넘은 순간"이 아니라 **상태 머신(발생·확인·해제)**으로 모델링하고, 데드밴드와 지연으로 채터링을 막을 수 있다
- 우선순위에 따라 3D 씬·설비 리스트·화면 가장자리 세 곳에서 **일관된 시각 채널**로 경보를 표현할 수 있다
- 경보와 상태 변화를 하나의 이벤트 스트림으로 모아 **스크러빙 가능한 타임라인**으로 만들고, 경보 폭주(alarm flood)를 다룰 수 있다

---

## 1. 경보는 값이 아니라 상태다

Day 20에서 센서 값을 머티리얼과 게이지에 바인딩했고, Day 21에서 그 값을 대시보드로 올렸습니다. 여기서 흔히 저지르는 다음 수순이 이것입니다.

```csharp
// 하지 마세요
if (temperature > 80f) alarmIcon.SetActive(true);
else alarmIcon.SetActive(false);
```

이 한 줄은 현장에 붙이는 순간 무너집니다. 온도가 79.8 ↔ 80.2를 오가는 건 아주 평범한 일이고, 그때마다 아이콘이 깜빡이면서 **초당 수십 개의 경보 로그**가 쌓입니다. 이걸 **채터링(chattering)** 또는 플래핑이라고 부르고, 산업 현장에서 경보 시스템이 신뢰를 잃는 가장 흔한 원인입니다.

경보를 제대로 다루려면 관점을 바꿔야 합니다. **경보는 센서 값의 함수가 아니라, 수명 주기를 가진 객체입니다.** 발생해서, 누군가 확인하고, 조건이 사라지고, 종료됩니다. 이 네 단계는 ISA-18.2(산업 공정 경보 관리 표준)와 OPC UA Alarms & Conditions가 공통으로 쓰는 모델이며, 그 핵심은 두 개의 독립적인 축입니다.

| 축 | 값 | 누가 바꾸나 |
|---|---|---|
| **Active** (활성) | 조건이 지금 참인가 | 시스템(데이터) |
| **Acked** (확인) | 사람이 봤다고 눌렀나 | 운영자 |

두 축이 독립이라는 점이 중요합니다. 조합하면 네 가지 상태가 나옵니다.

| 상태 | Active | Acked | 화면에서의 의미 |
|---|---|---|---|
| **UNACK_ACTIVE** | O | X | 지금 문제가 있고 아무도 안 봤다 — 가장 강하게 표시 |
| **ACK_ACTIVE** | O | O | 문제는 계속되지만 담당자가 인지함 — 표시하되 깜빡임 중지 |
| **UNACK_CLEARED** | X | X | 문제가 저절로 사라졌으나 아무도 못 봤다 — **지우면 안 된다** |
| **CLEARED** | X | O | 종료. 리스트에서 내리고 이력으로 보낸다 |

세 번째 상태를 빼먹는 구현을 자주 봅니다. 조건이 해제되면 경보를 리스트에서 바로 지워 버리는 방식인데, 그러면 **야간에 3초간 떴다 사라진 과전류 경보를 아무도 모르게 됩니다.** 자가 해제된 경보일수록 원인 추적이 중요하고, 그래서 운영자가 확인 버튼을 누르기 전까지는 리스트에 남겨야 합니다.

C#으로 옮기면 이렇게 됩니다.

```csharp
public enum AlarmState { Normal, UnackActive, AckActive, UnackCleared }

public class Alarm
{
    public string Id;            // 설비태그 + 조건 (예: "PUMP-07/HighTemp")
    public string AssetId;
    public int Priority;         // 1=Critical … 4=Diagnostic
    public AlarmState State = AlarmState.Normal;

    public DateTime RaisedAt;    // 처음 Active가 된 시각
    public DateTime? ClearedAt;
    public DateTime? AckedAt;
    public string AckedBy;
    public int OccurrenceCount;  // 같은 경보가 반복된 횟수
    public double TriggerValue;  // 발생 당시의 측정값 — 사후 분석에 필수

    public bool IsVisible => State != AlarmState.Normal;
    public bool NeedsAttention => State == AlarmState.UnackActive;
}
```

`OccurrenceCount`를 두는 이유는 뒤에서 다룰 **경보 폭주** 때문입니다. 같은 경보가 10분 동안 40번 반복되면 리스트에 40줄을 쌓는 대신 한 줄에 "×40"으로 접어야 합니다.

---

## 2. 채터링을 막는 세 가지 장치 — 데드밴드·지연·필터

상태 머신을 만들어도 전이 조건이 날것이면 채터링은 그대로입니다. 평가기(evaluator)에 세 가지 장치를 넣습니다.

**① 데드밴드(히스테리시스).** 발생 임계값과 해제 임계값을 다르게 둡니다. 80도에서 발생, 77도에서 해제. 그러면 79.8 ↔ 80.2 진동은 한 번만 발생하고 끝납니다. 데드밴드 폭은 보통 측정 범위의 1~5%로 잡고, 센서 노이즈 크기보다는 반드시 커야 합니다.

**② 온딜레이(on-delay).** 조건이 **N초 연속으로** 참일 때만 발생시킵니다. 모터 기동 시 순간 전류 피크처럼 정상적인 과도 현상이 경보로 올라오는 걸 막습니다. 해제 쪽에도 오프딜레이를 따로 두면 더 안정적입니다.

**③ 샘플 필터.** 값 자체를 이동 평균이나 중앙값으로 매끄럽게 만든 뒤 평가합니다. 다만 **평균은 지연을 만듭니다.** 진동·전류처럼 빠른 신호에는 Day 11에서 다룬 엣지 전처리 단계에서 처리하는 편이 낫습니다.

```csharp
public class ThresholdRule
{
    public string AssetId, Condition;
    public string Signal;             // "temperature"
    public double RaiseAbove = 80.0;
    public double ClearBelow = 77.0;  // ① 데드밴드
    public float  OnDelaySec = 5f;    // ② 온딜레이
    public int    Priority = 2;

    float _heldFor;                   // 조건이 연속으로 참이었던 시간

    // 매 프레임이 아니라 샘플이 도착할 때 호출한다
    public void Evaluate(double value, float dt, AlarmService svc)
    {
        bool over = value > RaiseAbove;
        bool under = value < ClearBelow;

        _heldFor = over ? _heldFor + dt : 0f;

        if (over && _heldFor >= OnDelaySec)
            svc.Raise(AssetId, Condition, Priority, value);
        else if (under)
            svc.Clear(AssetId, Condition);
        // 두 임계값 사이(77~80)에서는 아무 일도 하지 않는다 — 이게 데드밴드의 핵심
    }
}
```

마지막 주석이 전부입니다. 77~80 구간에서 **아무 일도 하지 않는다**는 것이 데드밴드이고, `if/else`로 짠 코드에는 이 "무행동 구간"이 존재하지 않습니다.

> 💡 **실무 팁**: 임계값·데드밴드·지연을 코드에 하드코딩하지 마세요. 현장에 올리고 나면 **거의 매주 조정 요청이 들어옵니다.** ScriptableObject나 서버에서 받아오는 JSON 룰셋으로 빼 두면, 임계값 하나 바꾸자고 빌드를 다시 돌리지 않아도 됩니다.

---

## 3. 우선순위와 시각 채널 — 색 하나에 모든 걸 걸지 않기

경보를 화면에 올릴 때 가장 흔한 실패는 **모든 경보를 빨간색으로 칠하는 것**입니다. 빨강이 20개 떠 있으면 운영자는 어디부터 봐야 할지 모르고, 결국 아무것도 안 보게 됩니다.

우선순위는 **3~4단계면 충분**합니다. 그 이상은 운영자가 구분하지 못합니다. ISA-18.2의 권고에 가까운 배분은 다음과 같습니다.

| 우선순위 | 의미 | 대응 시간 | 전체 중 비율(권고) |
|---|---|---|---|
| 1 Critical | 안전·설비 손상 위험 | 즉시 | ~5% |
| 2 High | 생산 손실 발생 중 | 수 분 내 | ~15% |
| 3 Low | 품질 저하, 점검 필요 | 교대 내 | ~80% |
| 4 Diagnostic | 통신 끊김 등 시스템 상태 | 참고 | 별도 집계 |

여기서 핵심은 **비율**입니다. Critical이 전체 경보의 절반이라면 그건 우선순위가 없는 것과 같습니다.

시각화할 때는 색 하나에 의존하지 말고 **여러 채널을 겹칩니다.**

| 채널 | 쓰임 | 주의 |
|---|---|---|
| 색상 | 우선순위 구분 | 적록색약 고려 — 빨강/초록만으로 구분하지 않기 |
| 깜빡임 | **미확인(UnackActive)** 상태만 | 확인을 누르면 즉시 정지. 상시 깜빡임은 피로를 만든다 |
| 아이콘 모양 | 경보 종류(온도/진동/통신) | 색을 못 봐도 구분된다 |
| 크기·외곽선 | 우선순위 보조 | 거리에 따라 스케일 보정 필요 |

Day 22에서 선택 하이라이트에 아웃라인을 썼으니, 경보는 **다른 채널**을 써야 섞이지 않습니다. 선택=아웃라인, 경보=이미시브 색 + 배지, 이런 식으로 분리하세요.

3D 씬에서는 설비 위에 떠 있는 배지(billboard)가 기본인데, 두 가지를 반드시 처리해야 합니다.

```csharp
public class AlarmBadge : MonoBehaviour
{
    [SerializeField] Transform anchor;     // 설비 상단
    [SerializeField] CanvasGroup group;
    Camera _cam;

    void LateUpdate()
    {
        var cam = _cam ??= Camera.main;
        Vector3 vp = cam.WorldToViewportPoint(anchor.position);

        // ① 카메라 뒤쪽이면 숨긴다. 이 검사를 빼면 등 뒤 경보가 화면에 거울처럼 뜬다
        if (vp.z <= 0f) { group.alpha = 0f; return; }

        // ② 거리와 무관하게 읽히도록 월드 크기가 아닌 화면 크기를 고정한다
        transform.position = anchor.position;
        transform.rotation = cam.transform.rotation;
        transform.localScale = Vector3.one * (vp.z * 0.02f);

        group.alpha = 1f;
    }
}
```

`vp.z <= 0` 검사는 빼먹기 쉽고, 빼먹으면 **카메라 뒤에 있는 설비의 경보가 화면 반대편에 뒤집혀 나타납니다.** 원인을 모르면 한참 헤매는 버그입니다.

그리고 화면 밖 경보 처리. Day 22에서 선택 설비가 뷰포트 밖일 때 가장자리 화살표를 띄웠는데, 경보는 더 중요합니다. **Critical 경보가 화면 밖에 있으면 운영자는 그 경보가 존재한다는 사실조차 모릅니다.** 뷰포트 경계로 투영한 방향 지시자를 띄우고, 클릭하면 그 설비로 포커스되게 하세요.

> 💡 **실무 팁**: 경보 배지를 설비 개수만큼 미리 만들어 두지 마세요. 설비 2,000개 중 경보는 보통 한 자릿수입니다. 오브젝트 풀에 20개쯤 두고 **활성 경보에만 붙였다 떼는** 방식이 맞습니다.

---

## 4. 경보 리스트와 확인(Acknowledge) 흐름

3D 배지는 "어디에" 문제가 있는지를 알려 주고, 리스트는 "무엇이 몇 개" 있는지를 알려 줍니다. 둘 다 필요하고, **서로 연결**되어야 합니다.

리스트 정렬은 **우선순위 우선, 같은 우선순위 안에서는 최신순**이 기본입니다. 시간순으로만 정렬하면 Critical이 Low 경보들 사이에 파묻힙니다.

```csharp
_view = _alarms.Values
    .Where(a => a.IsVisible)
    .OrderBy(a => a.NeedsAttention ? 0 : 1)   // 미확인을 맨 위로
    .ThenBy(a => a.Priority)
    .ThenByDescending(a => a.RaisedAt)
    .ToList();
```

각 행에는 **발생 시각, 설비명, 조건, 발생 당시 값, 상태**가 들어가야 합니다. 특히 발생 당시 값(`TriggerValue`)이 빠진 리스트는 사후 분석에서 쓸모가 거의 없습니다. 지금 값은 이미 정상으로 돌아왔을 테니까요.

확인(Ack) 처리에서 두 가지를 조심하세요.

**누가 눌렀는지 남긴다.** `AckedBy`는 감사 추적의 기본이고, 교대 인수인계에서도 쓰입니다. 로컬 UI 상태로만 두면 다른 운영자 화면에는 반영되지 않습니다 — **Ack는 반드시 서버로 올라가는 쓰기 작업**입니다.

**전체 확인(Ack All)은 신중하게.** 편의 기능으로 넣으면 운영자는 경보창이 뜰 때마다 습관적으로 누르게 되고, 그 순간 경보 시스템은 아무 의미가 없어집니다. 넣는다면 **현재 필터에 보이는 것만** 적용하고, 확인 다이얼로그에 개수를 명시하세요.

| 흐름 | UI 동작 |
|---|---|
| 리스트 행 클릭 | 카메라가 해당 설비로 포커스 + 상세 패널 열기 |
| 3D 배지 클릭 | 리스트에서 해당 행 스크롤·하이라이트 |
| Ack 버튼 | 깜빡임 정지, 상태 전이, 서버 쓰기, 타임라인에 Ack 이벤트 추가 |
| 조건 해제 | 리스트에 남긴 채 상태만 UnackCleared로 — 지우지 않는다 |

---

## 5. 이벤트 타임라인 — 경보를 시간 축 위에 올리기

경보 리스트는 "지금"을 보여 주지만, 사고 분석에 필요한 건 **순서**입니다. "진동 경보가 먼저였나, 온도 경보가 먼저였나"에 따라 원인 설명이 완전히 달라집니다.

타임라인은 경보만 담는 게 아니라 **모든 이산 이벤트**를 하나의 스트림으로 모읍니다.

```csharp
public enum EventKind { AlarmRaised, AlarmCleared, AlarmAcked,
                        StateChange, OperatorAction, Maintenance }

public readonly struct TwinEvent
{
    public readonly DateTime At;
    public readonly EventKind Kind;
    public readonly string AssetId;
    public readonly int Priority;
    public readonly string Label;
}
```

이 하나의 구조체로 "15:02 라인 정지 → 15:02:04 PUMP-07 고온 경보 → 15:07 운영자 확인 → 15:21 정비 시작"이 한 줄에 놓입니다. 설비 상태 전이(Day 25에서 다룰 상태 머신)와 운영자 조작을 같은 축에 올려야 인과관계가 보입니다.

구현에서 중요한 점 세 가지입니다.

**① 시간 축은 비선형으로 눌러도 된다.** 8시간 교대 전체를 선형으로 그리면 대부분이 빈 공간이고, 사건은 몇 초 안에 몰려 있습니다. 활동이 없는 구간을 접고 이벤트가 밀집한 구간을 넓히는 **밀도 기반 축**이 읽기 좋습니다. 다만 축 아래에 "이 구간은 접혀 있음" 표시를 반드시 남기세요.

**② 렌더링은 화면에 보이는 구간만.** 8시간 분량의 이벤트가 수만 개라면 전부 UI 요소로 만들 수 없습니다. 보이는 시간 범위에 걸치는 것만 그리고, 가까운 이벤트는 **버킷으로 묶어 "+12"로 표시**합니다. 줌 인하면 풀리게 하면 됩니다.

**③ 스크러빙은 리플레이와 같은 시계를 쓴다.** 타임라인 핸들을 끌면 3D 씬이 그 시점의 상태로 돌아가야 합니다. Day 28에서 다룰 리플레이가 바로 이것인데, 지금 단계에서는 최소한 **씬과 타임라인이 같은 시각 소스를 참조**하도록 구조를 잡아 두세요. 나중에 리플레이를 붙일 때 전체를 뜯어고치지 않아도 됩니다.

```csharp
public class TwinClock          // 씬·대시보드·타임라인이 모두 이걸 본다
{
    public bool IsLive { get; private set; } = true;
    public DateTime Now => IsLive ? DateTime.UtcNow : _scrubbedAt;

    DateTime _scrubbedAt;
    public event Action<DateTime, bool> Changed;

    public void ScrubTo(DateTime t) { _scrubbedAt = t; IsLive = false; Changed?.Invoke(t, false); }
    public void GoLive()            { IsLive = true;  Changed?.Invoke(DateTime.UtcNow, true); }
}
```

과거 시점을 보는 동안에는 화면 전체에 **"과거 보는 중 · 15:04:22"** 같은 명확한 배너를 띄우고, 라이브 복귀 버튼을 항상 노출하세요. 운영자가 과거 화면을 현재 상태로 착각하는 것은 실제 사고로 이어질 수 있는 수준의 UI 결함입니다.

---

## 6. 경보 폭주(Alarm Flood) 다루기

설비 하나가 정지하면 연결된 설비에서 경보가 줄줄이 올라옵니다. 10분에 수백 건이 쏟아지는 상황을 **경보 폭주**라고 부르고, 이때 운영자는 사실상 아무것도 못 합니다. ISA-18.2는 운영자 한 명당 **시간당 12건 이하**를 목표로 제시하는데, 폭주 중에는 이 기준이 수십 배로 깨집니다.

트윈 UI 단계에서 할 수 있는 완화책은 세 가지입니다.

**중복 접기.** 같은 `(AssetId, Condition)` 경보가 반복되면 새 행을 만들지 말고 기존 행의 `OccurrenceCount`를 올리고 시각만 갱신합니다. 리스트에 "×40"으로 뜨면 그 자체가 **"이 경보는 설정이 잘못됐다"는 신호**입니다.

**연관 그룹핑.** 자산 계층(Day 16)을 이용해 같은 부모 아래의 경보를 접습니다. "LINE-2 (경보 14건)" 한 줄로 접고, 펼치면 상세가 보이게 합니다.

**폭주 감지 배너.** 최근 1분간 신규 경보 수가 임계치를 넘으면 리스트 상단에 "경보 폭주 감지 — 15:02에 LINE-2 정지" 배너를 띄우고, **가장 먼저 발생한 경보**를 강조합니다. 폭주에서 중요한 건 마지막 경보가 아니라 **첫 경보**입니다.

```csharp
// 최근 60초 신규 경보 수로 폭주를 판단
_recent.Enqueue(now);
while (_recent.Count > 0 && (now - _recent.Peek()).TotalSeconds > 60)
    _recent.Dequeue();

bool flood = _recent.Count >= floodThreshold;   // 공정에 따라 10~30건
```

근본 해결은 UI가 아니라 **경보 설계 개선**입니다. 임계값 재조정, 불필요한 경보 제거, 상위 설비 정지 시 하위 경보 억제(suppression) 규칙. 트윈은 이 문제를 **보이게 만드는** 역할을 합니다 — 경보별 발생 빈도 순위를 뽑아 보면, 보통 상위 10개가 전체의 절반 이상을 차지합니다. 그 10개만 손봐도 현장이 조용해집니다.

> 💡 **실무 팁**: 트윈을 올린 뒤 첫 한 달은 **경보 통계 자체를 리포트로 만드세요.** "가장 자주 뜬 경보 Top 10", "평균 확인 시간", "자가 해제 비율". 이 리포트는 트윈이 만들어 내는 가장 빠른 실질적 가치이고, 경영진에게 보여 주기도 좋습니다.

---

## 📝 핵심 요약

1. 경보는 임계값 비교의 결과가 아니라 **Active × Acked 두 축의 상태 머신**이다. 특히 **UnackCleared**(저절로 사라졌지만 아무도 못 본 경보)를 리스트에서 지우면 안 된다.
2. 채터링은 **데드밴드(발생 80 / 해제 77)와 온딜레이**로 막는다. 두 임계값 사이에서 *아무 일도 하지 않는* 구간이 핵심이며, 임계값은 코드가 아니라 설정으로 뺀다.
3. 우선순위는 3~4단계, Critical은 전체의 5% 수준으로 유지한다. 시각화는 색 하나가 아니라 **색·깜빡임·아이콘 모양**을 겹쳐 쓰고, 깜빡임은 미확인 상태에만 건다.
4. 3D 배지는 `vp.z <= 0`으로 카메라 뒤를 걸러내고 화면 크기를 고정하며, 뷰포트 밖 Critical 경보는 가장자리 지시자로 반드시 알린다.
5. 타임라인은 경보·상태 전이·운영자 조작을 **하나의 이벤트 스트림**으로 모은다. 씬과 타임라인이 `TwinClock` 하나를 공유하면 Day 28의 리플레이를 자연스럽게 얹을 수 있다.
6. 경보 폭주에는 **중복 접기 · 계층 그룹핑 · 첫 경보 강조**로 대응하고, 발생 빈도 Top 10을 뽑아 경보 설계 자체를 고치는 데 쓴다.

---

## 🔗 참고 자료

- [ISA18 — Instrumentation Signals and Alarm Systems (ISA-18.2 표준 위원회)](https://www.isa.org/standards-and-publications/isa-standards/isa-standards-committees/isa18)
- [Microsoft Learn — Azure Monitor 경보 개요 (상태 모델과 확인 흐름)](https://learn.microsoft.com/en-us/azure/azure-monitor/alerts/alerts-overview)
- [Unity Manual — Runtime UI 시작하기 (UI Toolkit)](https://docs.unity3d.com/Manual/UIE-get-started-with-runtime-ui.html)
- [Microsoft Learn — Azure Digital Twins 데이터 히스토리 (이벤트 이력 적재)](https://learn.microsoft.com/en-us/azure/digital-twins/how-to-use-data-history)

---

*⬅️ 이전: [Day 22 — 카메라 내비게이션·오브젝트 피킹·설비 상세 패널](../day-22/)  |  다음: [Day 24 — 물리 기반 모델 vs 데이터 기반 모델 — 언제 무엇을 쓰나](../day-24/) ➡️*
