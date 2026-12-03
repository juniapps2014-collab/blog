---
title: "Day 21 — 런타임 대시보드 오버레이 만들기"
date: 2026-12-03
weight: 21
---

> **Phase 4: Unity로 트윈 띄우기** | 예상 학습 시간: 35분

---

## 🎯 학습 목표

- 트윈 화면의 UI를 **월드 라벨 / 화면 고정 HUD / 상세 패널** 세 레이어로 나누고 각각에 맞는 렌더 방식을 고를 수 있다
- 설비 수백 대에 라벨을 달 때 생기는 겹침·가독성·성능 문제를 거리 LOD·화면 투영·풀링으로 해결할 수 있다
- uGUI와 UI Toolkit을 상황에 따라 나눠 쓰고, 상태 변화를 USS 클래스로 표현해 로직과 스타일을 분리할 수 있다

---

## 1. 대시보드는 "데이터를 다 보여주는 화면"이 아니다

Day 20까지 오면 설비는 색이 변하고 게이지는 돕니다. 여기서 대부분의 트윈 프로젝트가 같은 함정에 빠집니다. **보여줄 수 있는 걸 전부 보여주는 것.** 설비 300대에 각각 온도·압력·유량·진동 라벨을 띄우면 화면은 숫자로 뒤덮이고, 운영자는 아무것도 읽지 못합니다.

트윈 대시보드의 설계 질문은 "무엇을 보여줄까"가 아니라 **"지금 화면을 보는 사람이 답해야 할 질문이 무엇인가"**입니다. 현장 운영자의 질문은 보통 이 셋입니다.

1. **지금 문제가 있나?** → 있다면 어디인가 (화면 전체에서 한눈에)
2. **이 설비는 괜찮나?** → 하나를 지목했을 때의 상세 (요청해야 보이는 정보)
3. **흐름이 어떻게 되고 있나?** → 전체 KPI 추세 (항상 같은 자리에 고정)

이 세 질문이 그대로 **세 개의 UI 레이어**가 됩니다.

| 레이어 | 답하는 질문 | 렌더 방식 | 개수 |
|---|---|---|---|
| **월드 라벨** | 어디가 문제인가 | 3D 공간에 붙어 카메라를 따라 움직임 | 설비 수만큼 (수백) |
| **화면 고정 HUD** | 전체가 어떤가 | Screen Space, 항상 같은 자리 | 고정 (5~10개 요소) |
| **상세 패널** | 이 설비가 괜찮나 | 선택 시에만 열림 | 동시에 1~2개 |

구조가 중요한 이유는 성능과 가독성 양쪽에 걸쳐 있기 때문입니다. 월드 라벨은 **많지만 단순해야** 하고, 상세 패널은 **복잡하지만 하나뿐**입니다. 이 둘을 같은 프리팹·같은 Canvas로 만들면 둘 다 망가집니다.

> 💡 **실무 팁**: 첫 화면 기획서를 그릴 때 **아무 문제도 없는 평상시 화면**을 먼저 그려 보세요. 공장이 정상일 때 화면이 이미 복잡하다면, 진짜 경보가 터졌을 때 그 경보는 반드시 묻힙니다. 평상시 화면이 심심해 보여야 정상입니다.

---

## 2. uGUI와 UI Toolkit — 레이어마다 다르게 고른다

Unity에는 UI 시스템이 둘 있고, 둘 중 하나를 고르는 문제가 아니라 **어느 레이어에 무엇을 쓸지**의 문제입니다.

[uGUI](https://docs.unity3d.com/Packages/com.unity.ugui@2.0/manual/index.html)는 `RectTransform`을 쓰는 게임 오브젝트 기반 시스템입니다. **3D 공간에 UI를 놓을 수 있다**는 점이 결정적입니다. World Space Canvas는 씬 안의 다른 오브젝트에 가려지고, 원근을 따르고, 물리적으로 설비에 붙습니다.

[UI Toolkit](https://docs.unity3d.com/Manual/UIE-HowTo-CreateRuntimeUI.html)은 UXML(구조) + USS(스타일)로 UI를 선언하는 웹 스타일 시스템입니다. 리스트·테이블·폼처럼 **요소가 많고 구조가 복잡한 패널**에서 압도적으로 편하고, 특히 스타일을 CSS처럼 분리할 수 있어 "경보 상태면 빨갛게"를 코드가 아니라 클래스 토글로 처리할 수 있습니다. 대신 2026년 현재도 **월드 공간 배치는 uGUI만큼 자연스럽지 않습니다.**

그래서 실무에서 잘 돌아가는 조합은 이렇습니다.

| 레이어 | 선택 | 이유 |
|---|---|---|
| 월드 라벨 | **uGUI (World Space)** 또는 직접 투영한 Screen Space | 3D 좌표에 붙어야 함 |
| 화면 고정 HUD | UI Toolkit | 레이아웃이 선언적이고 해상도 대응이 쉬움 |
| 상세 패널 / 설비 리스트 | **UI Toolkit** | 리스트 가상화, USS 상태 스타일 |

하나로 통일하고 싶은 욕구는 이해되지만, 두 시스템을 섞는 비용은 생각보다 작습니다. 서로 다른 레이어라 상호작용할 일이 거의 없고, 이벤트는 어차피 Day 22에서 만들 선택(selection) 상태를 통해 오가기 때문입니다.

---

## 3. 월드 라벨 — 투영이 빌보딩보다 낫다

설비 위에 떠 있는 라벨을 만드는 방법은 둘입니다.

**(A) World Space Canvas + 빌보딩**: Canvas를 설비 위에 놓고 매 프레임 카메라를 향해 회전시킵니다. 구현이 직관적이고, **다른 오브젝트에 가려진다**는 장점이 있습니다(배관 뒤에 있는 설비의 라벨이 배관에 가려지는 건 공간감에 도움이 됩니다).

**(B) Screen Space Canvas + 좌표 투영**: UI는 화면 공간에 두고, 매 프레임 설비의 월드 좌표를 [`Camera.WorldToScreenPoint`](https://docs.unity3d.com/ScriptReference/Camera.WorldToScreenPoint.html)로 화면 좌표로 바꿔 라벨을 그 위치로 옮깁니다.

설비 수백 대 규모에서는 **(B)가 거의 항상 낫습니다.** 거리와 무관하게 글자 크기가 일정해 가독성이 보장되고, 라벨끼리의 겹침을 화면 좌표에서 직접 계산해 정리할 수 있고, Canvas 하나로 끝나기 때문입니다. (A)는 멀어지면 글자가 읽을 수 없게 작아지고, 가까우면 화면을 덮습니다.

```csharp
using UnityEngine;

public class WorldLabel : MonoBehaviour
{
    [SerializeField] Transform anchor;        // 설비의 라벨 지점
    [SerializeField] RectTransform rect;      // Screen Space Canvas 하위
    [SerializeField] float maxDistance = 60f; // 이보다 멀면 숨김

    Camera _cam;
    Canvas _canvas;

    void Awake()
    {
        _cam = Camera.main;
        _canvas = rect.GetComponentInParent<Canvas>();
    }

    public bool Place()
    {
        var toCam = anchor.position - _cam.transform.position;

        // 카메라 뒤쪽이면 화면 좌표가 뒤집혀 나온다 — 반드시 걸러낸다
        if (Vector3.Dot(_cam.transform.forward, toCam) <= 0f) return Hide();
        if (toCam.sqrMagnitude > maxDistance * maxDistance) return Hide();

        var sp = _cam.WorldToScreenPoint(anchor.position);
        rect.position = sp;          // Overlay 모드에서는 screen point == position
        rect.gameObject.SetActive(true);
        return true;
    }

    bool Hide()
    {
        rect.gameObject.SetActive(false);
        return false;
    }
}
```

`Dot` 검사가 없으면 **카메라 뒤에 있는 설비의 라벨이 화면 앞쪽에 뒤집혀 나타납니다.** `WorldToScreenPoint`는 뒤쪽 점에 대해 음수 `z`와 반전된 x/y를 돌려주는데, 이걸 그대로 `rect.position`에 넣으면 생기는 현상입니다. 트윈 프로젝트의 초기 버그 목록에 거의 반드시 등장하니 처음부터 넣어 두세요.

Canvas가 Screen Space - Camera 모드라면 `rect.position`에 바로 넣을 수 없고 `RectTransformUtility.ScreenPointToLocalPointInRectangle`로 로컬 좌표를 구해야 합니다. 라벨 레이어만큼은 [Screen Space - Overlay](https://docs.unity3d.com/Manual/class-Canvas.html)로 두면 이 변환을 건너뛸 수 있습니다.

### 가려짐을 흉내 내기

(B)의 유일한 손해는 **배관 뒤 설비의 라벨도 그대로 보인다**는 점입니다. 정말 필요하면 라벨 지점에서 카메라로 레이캐스트를 쏴 막혀 있으면 투명도를 낮춥니다.

```csharp
bool Occluded(Vector3 p)
{
    var dir = _cam.transform.position - p;
    return Physics.Raycast(p, dir.normalized, dir.magnitude - 0.1f, occluderMask);
}
```

다만 **라벨 300개 × 매 프레임 레이캐스트는 비쌉니다.** 뒤에서 다룰 갱신 분산(프레임당 일부만 처리)을 반드시 같이 적용하고, `occluderMask`는 벽·대형 구조물처럼 정말 시야를 막는 것들로만 좁히세요. 난간이나 작은 파이프까지 넣으면 라벨이 쉴 새 없이 깜빡입니다.

---

## 4. 겹침을 정리하지 않으면 라벨은 쓸모가 없다

설비가 밀집한 구역을 바라보면 라벨 20개가 같은 자리에 쌓입니다. 이걸 그냥 두면 화면은 읽을 수 없는 글자 덩어리가 됩니다. 실무에서 쓰는 해법은 세 가지이고, **대부분 셋을 같이 씁니다.**

**거리 LOD — 멀면 정보를 줄인다.** 가장 효과가 크고 가장 쉽습니다.

| 거리 | 표시 내용 |
|---|---|
| ~15m | 설비 태그 + 주요 값 + 단위 (`P-101A 72.4 °C`) |
| 15~40m | 상태 점(dot)만. 경보 상태면 색으로 |
| 40m~ | 경보 상태만 표시, 정상은 숨김 |

멀리 있는 설비의 정확한 온도는 어차피 아무도 필요로 하지 않습니다. 필요하면 다가가거나 클릭합니다.

**우선순위 컬링 — 다 보여줄 수 없으면 중요한 것만.** 화면에 동시에 띄울 라벨 수에 상한(예: 40개)을 두고, 점수가 높은 순으로 자릅니다.

```csharp
float Score(TwinLabelTarget t)
{
    float s = 0f;
    if (t.State == AlarmState.Alarm)   s += 1000f;  // 경보는 무조건 살린다
    else if (t.State == AlarmState.Warn) s += 300f;
    if (t.IsSelected) s += 2000f;                   // 선택한 건 반드시 보인다
    s += Mathf.Max(0f, 100f - t.DistanceToCamera);  // 가까울수록 가산
    return s;
}
```

**경보를 항상 최상단 점수에 두는 것**이 이 함수의 전부입니다. 거리만으로 자르면 화면 구석 멀리서 터진 경보가 조용히 사라집니다.

**겹침 밀어내기(declutter).** 남은 라벨끼리도 겹치면, 화면 좌표에서 AABB 충돌을 검사해 겹치는 쪽을 위아래로 밀고 앵커까지 가는 얇은 지시선을 긋습니다. 구현은 간단하지만 **매 프레임 재배치하면 라벨이 춤을 춥니다.** 위치를 `SmoothDamp`로 따라가게 하고, 재배치 계산 자체도 5Hz 정도로 낮추세요.

> 💡 **실무 팁**: 밀어내기까지 만들기 전에 거리 LOD + 우선순위 컬링만 먼저 넣고 실제 공장 씬에서 돌려 보세요. 상한을 30~40개로 잡으면 겹침 문제의 상당 부분이 그냥 사라집니다. 겹침 해소 알고리즘은 투자 대비 효과가 가장 늦게 오는 기능입니다.

---

## 5. HUD와 상세 패널 — UI Toolkit과 USS 상태 스타일

화면 고정 레이어에는 **전체 상태 요약**이 들어갑니다. 가동 설비 수, 현재 경보 건수, 전체 생산 실적, 데이터 수신 상태 정도면 충분합니다. 여기에 개별 설비 값을 올리기 시작하면 다시 "다 보여주는 화면"으로 돌아갑니다.

UI Toolkit의 진짜 이점은 **상태 표현을 코드에서 빼낼 수 있다**는 점입니다. [USS](https://docs.unity3d.com/Manual/UIE-USS.html)로 상태별 스타일을 정의하고, 코드는 클래스만 갈아 끼웁니다.

```css
/* TwinDashboard.uss */
.kpi-card {
    background-color: rgb(28, 30, 34);
    border-left-width: 3px;
    border-left-color: rgb(70, 74, 82);
    padding: 8px 12px;
    transition-property: border-left-color, background-color;
    transition-duration: 0.15s;
}

.kpi-card--warn  { border-left-color: rgb(230, 150, 40); }
.kpi-card--alarm {
    border-left-color: rgb(220, 60, 50);
    background-color: rgb(48, 26, 26);
}
.kpi-card--stale { opacity: 0.45; }
```

```csharp
static readonly string[] StateClasses =
    { "kpi-card--warn", "kpi-card--alarm", "kpi-card--stale" };

void ApplyState(VisualElement card, AlarmState state, bool stale)
{
    foreach (var c in StateClasses) card.RemoveFromClassList(c);

    if (state == AlarmState.Alarm)     card.AddToClassList("kpi-card--alarm");
    else if (state == AlarmState.Warn) card.AddToClassList("kpi-card--warn");
    if (stale)                         card.AddToClassList("kpi-card--stale");
}
```

색상 코드가 C# 안에 흩어져 있지 않다는 게 핵심입니다. 디자인 합의가 바뀌어도 USS 한 파일만 고치면 되고, `transition-duration`으로 전환 애니메이션까지 공짜로 따라옵니다. Day 20에서 정한 "경보는 즉시 전환" 원칙 때문에 **경보 색에는 `transition`을 걸지 않거나 0.1초 이하로** 두는 게 맞습니다.

### 경보 리스트는 가상화해서 띄운다

경보 100건을 `VisualElement` 100개로 만들면 그만큼 요소가 생깁니다. `ListView`를 쓰면 **화면에 보이는 만큼만 실제 요소를 만들고 스크롤에 따라 재활용**합니다.

```csharp
var list = root.Q<ListView>("alarm-list");
list.fixedItemHeight = 36f;
list.makeItem = () => alarmRowAsset.Instantiate();   // 재활용될 틀
list.bindItem = (el, i) => Bind(el, _alarms[i]);     // i번 데이터를 꽂기
list.itemsSource = _alarms;
```

`makeItem`은 드물게 불리고 `bindItem`은 스크롤할 때마다 불립니다. 그래서 **`bindItem` 안에서 `Q<Label>()` 같은 쿼리를 돌리면 안 됩니다.** 요소 참조는 `makeItem` 단계에서 캐시해 두고 `bindItem`에서는 값만 쓰세요. 이 한 가지가 긴 리스트 스크롤 성능의 거의 전부를 결정합니다.

그리고 경보 리스트는 **시간 역순 고정**이 기본입니다. 정렬 기준을 사용자가 바꿀 수 있게 하더라도, 새 경보가 들어왔을 때 목록이 통째로 재배열되어 운영자가 읽던 줄이 사라지는 일은 없어야 합니다.

---

## 6. 성능 — 대시보드가 프레임을 먹는 지점들

Day 20에서 Canvas 분리를 언급했는데, 대시보드에서는 그게 더 날카롭게 드러납니다. 순서대로 점검합니다.

**Canvas를 역할별로 쪼갭니다.** uGUI Canvas는 안의 요소가 **하나라도** 바뀌면 그 Canvas 전체의 메시를 다시 만듭니다. 라벨 40개가 매 프레임 움직이는 Canvas에 고정 배경 프레임까지 들어 있으면, 안 움직이는 배경까지 매 프레임 리빌드됩니다. 최소한 **"매 프레임 움직이는 것" / "가끔 바뀌는 것" / "거의 안 바뀌는 것"** 셋으로 나누세요.

**라벨은 풀링합니다.** 설비 300대 중 화면에 뜨는 건 40개뿐이므로, 라벨 오브젝트도 40~50개만 만들어 돌려 씁니다. `Instantiate`/`Destroy`를 카메라 움직임에 따라 반복하면 GC 스파이크가 그대로 프레임 끊김으로 나타납니다. 풀에서 꺼내 `SetActive(true)`하고 내용만 갈아 끼우세요.

```csharp
// 매 프레임: 점수 계산 → 상위 N개 선정 → 풀에서 배정
_visible.Clear();
foreach (var t in _targets)
{
    if (!t.InFrustum(_cam)) continue;
    _scored.Add((Score(t), t));
}
_scored.Sort((a, b) => b.Item1.CompareTo(a.Item1));

for (int i = 0; i < Mathf.Min(maxLabels, _scored.Count); i++)
    _pool.Rent().Attach(_scored[i].Item2);
_pool.ReleaseUnused();
```

**갱신을 분산합니다.** 라벨 위치는 카메라가 움직일 때만 의미가 있으므로 매 프레임 전부 돌릴 필요가 없습니다. 점수 계산과 선정은 5Hz, 위치 갱신은 보이는 것만 매 프레임 — 이 정도 분리로 충분합니다. 레이캐스트 가려짐 검사까지 켠다면 프레임당 몇 개씩 나눠 돌리세요.

**`SetActive` 토글보다 위치 이동이 쌉니다.** 라벨이 화면 경계에서 깜빡일 때 `SetActive`를 반복하면 계층 활성화 비용이 붙습니다. 풀 크기 안에서는 화면 밖 좌표로 밀어내는 편이 안정적입니다.

**프로파일러는 Frame Debugger와 같이 봅니다.** UI 비용은 CPU(리빌드)와 드로우콜 양쪽에서 나옵니다. Profiler에서 `Canvas.BuildBatch`나 `Canvas.SendWillRenderCanvases`가 눈에 띄면 리빌드 문제이고, 드로우콜만 많으면 아틀라스·머티리얼 분할 문제입니다. 원인이 다르니 처방도 다릅니다.

---

## 7. 화면이 거짓말하지 않게 하는 두 가지

마지막으로, 대시보드에만 해당하는 정직성 문제가 있습니다.

**데이터 파이프라인 자체의 상태를 화면에 둡니다.** MQTT 브로커 연결이 끊기면 모든 게이지가 멈추는데, 화면상으로는 "모든 값이 안정적"으로 보입니다. HUD 구석에 **연결 상태와 마지막 수신 시각**을 상시 표시하세요. Day 20에서 바인딩마다 stale을 표현했더라도, 전체가 동시에 죽었을 때는 전역 표시가 훨씬 빨리 읽힙니다.

```
● 연결됨 · 마지막 수신 0.4초 전 · 12,480 msg/min
◐ 재연결 중 · 마지막 수신 23초 전
○ 끊김 · 마지막 수신 4분 12초 전
```

**집계 숫자에 기준 시각을 붙입니다.** "오늘 생산 1,284개"가 어느 시점 기준인지 화면에 없으면, 데이터가 10분째 안 들어오는 중에도 그 숫자는 현재처럼 읽힙니다. KPI 카드마다 작게 `08:42 기준`을 붙이는 것만으로 이 오독이 사라집니다.

> 💡 **실무 팁**: 대시보드를 켜 둔 채 브로커를 강제로 내려 보세요. 화면만 보고 **몇 초 안에 "데이터가 안 들어온다"는 걸 알아챌 수 있는지**가 이 레이어의 합격 기준입니다. 알아챌 수 없다면 그 대시보드는 문제가 생겼을 때 가장 필요한 순간에 침묵하는 화면입니다.

---

## 📝 핵심 요약

1. 대시보드는 **월드 라벨 / 화면 고정 HUD / 상세 패널** 세 레이어로 나눈다. 각각 답하는 질문이 다르고, 개수와 복잡도가 다르므로 같은 구조로 만들면 안 된다.
2. 월드 라벨은 World Space Canvas 빌보딩보다 **화면 좌표 투영**이 낫다. 거리와 무관하게 읽히고 겹침 정리를 화면 공간에서 직접 할 수 있다. `Dot` 검사로 **카메라 뒤 설비**를 반드시 걸러낸다.
3. 라벨 겹침은 **거리 LOD → 우선순위 컬링 → 밀어내기** 순으로 해결한다. 앞의 둘만으로 대부분 해결되고, 점수 함수에서 **경보와 선택은 항상 최상단**에 둔다.
4. HUD와 리스트 패널은 **UI Toolkit**이 유리하다. 상태는 USS 클래스 토글로 표현해 색을 코드에서 빼고, 긴 리스트는 `ListView`로 가상화하되 `bindItem` 안에서 쿼리를 돌리지 않는다.
5. uGUI Canvas는 **갱신 빈도별로 분리**하고, 라벨 오브젝트는 **풀링**하며, 점수 계산 같은 무거운 작업은 5Hz 정도로 분산한다.
6. 파이프라인 연결 상태와 집계 기준 시각을 화면에 상시 둔다. **멈춘 화면이 안정적인 화면처럼 보이는 것**이 트윈 대시보드의 가장 위험한 실패 모드다.

---

## 🔗 참고 자료

- [Unity Manual — Create a runtime UI with UI Toolkit](https://docs.unity3d.com/Manual/UIE-HowTo-CreateRuntimeUI.html)
- [Unity Manual — Canvas 렌더 모드](https://docs.unity3d.com/Manual/class-Canvas.html)
- [Unity Scripting API — Camera.WorldToScreenPoint](https://docs.unity3d.com/ScriptReference/Camera.WorldToScreenPoint.html)
- [Unity Manual — USS (Unity Style Sheets)](https://docs.unity3d.com/Manual/UIE-USS.html)
- [Unity Manual — Unity UI (uGUI) 패키지](https://docs.unity3d.com/Packages/com.unity.ugui@2.0/manual/index.html)

---

*⬅️ 이전: [Day 20 — 데이터 바인딩: 센서 값을 머티리얼·애니메이션·게이지로](../day-20/)  |  다음: [Day 22 — 카메라 내비게이션·오브젝트 피킹·설비 상세 패널](../day-22/) ➡️*
