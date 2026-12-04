---
title: "Day 22 — 카메라 내비게이션·오브젝트 피킹·설비 상세 패널"
date: 2026-12-04
weight: 22
---

> **Phase 4: Unity로 트윈 띄우기** | 예상 학습 시간: 35분

---

## 🎯 학습 목표

- 공장 트윈에 맞는 **궤도(orbit) 카메라**를 관성·경계 제한·프레이밍과 함께 구현할 수 있다
- CAD에서 넘어온 메시에 대해 **선택 가능한 콜라이더 전략**을 세우고, 레이캐스트 피킹을 UI 클릭과 충돌 없이 처리할 수 있다
- 설비 상세 패널을 **정적 메타데이터 / 실시간 값 / 이력** 세 구역으로 나누고 비동기 로딩과 선택 전환을 안전하게 다룰 수 있다

---

## 1. 트윈의 카메라는 게임 카메라가 아니다

Unity 60일 시리즈에서 만든 카메라는 대부분 플레이어를 따라다니는 3인칭 카메라나 FPS 카메라였습니다. 트윈에서 그 방식을 그대로 쓰면 바로 문제가 생깁니다. **운영자는 공장 안을 걸어 다니고 싶은 게 아니라, 설비를 들여다보고 싶기 때문입니다.**

FPS 카메라는 "내가 어디 있는가"가 중심이고, 트윈 카메라는 **"무엇을 보고 있는가"**가 중심입니다. 그래서 트윈의 기본 조작계는 거의 예외 없이 **궤도 카메라(orbit camera)**입니다. 공간에 **피벗(pivot)** 하나를 두고, 카메라는 그 주위를 도는 구면 위의 한 점이 됩니다.

| 조작 | 의미 | 바뀌는 값 |
|---|---|---|
| 좌드래그 | 피벗 주위 회전 | yaw / pitch |
| 휠 | 피벗까지 거리 조절 | distance |
| 우드래그(또는 휠 클릭) | 피벗 자체를 평행 이동 | pivot 위치 |
| 더블클릭 | 그 설비를 피벗으로 삼고 프레이밍 | pivot + distance |

이 네 가지가 CAD·BIM·3D 뷰어의 사실상 표준입니다. **운영자는 이미 이 조작에 익숙합니다.** 현장 담당자는 Navisworks나 SolidWorks 뷰어를 써 본 사람이고, 설계자는 Revit을 씁니다. 여기서 독창적인 조작계를 발명하면 그 트윈은 "쓰기 불편한 프로그램"이 됩니다.

여기에 세 가지를 더 얹으면 현장에서 실제로 쓸 만해집니다.

- **뷰 프리셋**: 전체 조감, 라인별 뷰, 평면도(Top) — 숫자키나 버튼으로 즉시 복귀. 길을 잃은 사용자에게 돌아올 자리를 준다.
- **설비 포커스**: 리스트에서 설비를 고르면 카메라가 그쪽으로 **부드럽게 이동**. 순간이동시키면 사용자는 방향 감각을 잃습니다.
- **1인칭 전환**: 현장 시점 확인이 필요한 경우에 한해 보조 모드로. 기본 모드로 두지는 마세요.

> 💡 **실무 팁**: 조작계 설계가 끝났으면 **현장 담당자에게 마우스를 넘겨 보세요.** 아무 설명 없이 30초 안에 원하는 설비를 화면 가운데 놓을 수 있으면 통과입니다. 설명을 해야 쓸 수 있는 조작계는 데모 때만 동작합니다.

---

## 2. 궤도 카메라 구현 — 관성과 경계가 품질을 가른다

궤도 카메라의 수학 자체는 단순합니다. 구면 좌표를 데카르트 좌표로 바꿔 피벗에서 뒤로 물리면 끝입니다.

```csharp
using UnityEngine;

public class OrbitCamera : MonoBehaviour
{
    [SerializeField] Vector3 pivot;
    [SerializeField] float distance = 30f;
    [SerializeField] float minDistance = 1.5f, maxDistance = 400f;
    [SerializeField] float minPitch = -5f, maxPitch = 85f;
    [SerializeField] Bounds siteBounds;      // 공장 영역. 피벗이 벗어나지 못하게

    float _yaw, _pitch = 35f;
    // 목표값과 현재값을 분리해 두면 관성/스무딩을 끼워 넣기 쉽다
    float _targetYaw, _targetPitch, _targetDistance;
    Vector3 _targetPivot;

    void LateUpdate()
    {
        _yaw      = Mathf.LerpAngle(_yaw, _targetYaw, 1f - Mathf.Exp(-12f * Time.deltaTime));
        _pitch    = Mathf.LerpAngle(_pitch, _targetPitch, 1f - Mathf.Exp(-12f * Time.deltaTime));
        distance  = Mathf.Lerp(distance, _targetDistance, 1f - Mathf.Exp(-12f * Time.deltaTime));
        pivot     = Vector3.Lerp(pivot, _targetPivot, 1f - Mathf.Exp(-12f * Time.deltaTime));

        var rot = Quaternion.Euler(_pitch, _yaw, 0f);
        transform.SetPositionAndRotation(pivot + rot * Vector3.back * distance, rot);
    }

    public void Rotate(Vector2 delta)
    {
        _targetYaw   += delta.x * 0.25f;
        _targetPitch  = Mathf.Clamp(_targetPitch - delta.y * 0.25f, minPitch, maxPitch);
    }

    public void Zoom(float scroll)
    {
        // 거리에 비례해 줌 — 멀리서는 성큼, 가까이서는 섬세하게
        _targetDistance = Mathf.Clamp(_targetDistance * Mathf.Exp(-scroll * 0.12f),
                                      minDistance, maxDistance);
    }

    public void Pan(Vector2 delta)
    {
        // 패닝 속도도 거리에 비례해야 화면상 이동량이 일정해진다
        float k = distance * 0.0015f;
        var move = transform.right * -delta.x * k + transform.up * -delta.y * k;
        _targetPivot = ClampToSite(_targetPivot + move);
    }

    Vector3 ClampToSite(Vector3 p) => siteBounds.ClosestPoint(p);
}
```

코드 자체보다 **네 개의 디테일**이 체감 품질을 결정합니다.

**거리에 비례한 줌과 패닝.** 선형 줌(`distance -= scroll * 5f`)을 쓰면 멀리서는 답답하고 가까이서는 설비를 뚫고 들어갑니다. 곱셈형 줌은 어느 축척에서나 "한 번 굴리면 화면이 비슷한 비율로 바뀌는" 일관된 감각을 줍니다. 패닝도 마찬가지로 거리에 비례해야 합니다.

**지수 스무딩.** `Lerp(a, b, 1 - exp(-k * dt))` 형태는 프레임레이트와 무관하게 같은 속도로 수렴합니다. 흔히 쓰는 `Lerp(a, b, 0.1f)`는 **프레임이 빠를수록 빨리 수렴**해서, 120Hz 모니터와 60Hz 모니터에서 조작감이 달라집니다.

**경계 제한.** 피벗을 공장 바운딩 박스 안에 가두고, pitch 하한을 0도 근처로 막습니다. 이게 없으면 사용자는 반드시 바닥 밑으로 내려가 아무것도 없는 검은 공간에서 길을 잃습니다. 트윈 데모에서 가장 흔한 사고입니다.

**프레이밍.** 설비를 선택했을 때 "적당한 거리"는 그 설비의 크기에서 나옵니다. 수직 FOV와 바운즈 반경으로 계산하면 펌프든 탱크든 화면을 비슷하게 채웁니다.

```csharp
public void Focus(Renderer target, float margin = 1.6f)
{
    var b = target.bounds;
    float radius = b.extents.magnitude;
    float fovRad = Camera.main.fieldOfView * Mathf.Deg2Rad * 0.5f;

    _targetPivot    = ClampToSite(b.center);
    _targetDistance = Mathf.Clamp(radius / Mathf.Sin(fovRad) * margin,
                                  minDistance, maxDistance);
}
```

가로가 긴 설비를 세로 FOV 기준으로만 계산하면 화면 밖으로 삐져나갑니다. 엄밀하게 하려면 카메라의 종횡비까지 고려해야 하지만, 실무에서는 `margin`을 1.5~2.0 사이에서 눈으로 맞추는 쪽이 빠릅니다.

마우스 입력은 [Input System](https://docs.unity3d.com/Packages/com.unity.inputsystem@1.7/manual/index.html)으로 받되, 터치 패널(현장 키오스크)을 염두에 둔다면 **핀치 줌과 두 손가락 패닝**을 처음부터 같은 액션에 매핑해 두세요. 나중에 끼워 넣으면 조작계 전체를 다시 손봐야 합니다.

---

## 3. 피킹 — 레이캐스트는 쉽고, 콜라이더가 어렵다

클릭한 설비를 알아내는 기본은 카메라에서 레이를 쏘는 것입니다. [`Camera.ScreenPointToRay`](https://docs.unity3d.com/ScriptReference/Camera.ScreenPointToRay.html)와 [`Physics.Raycast`](https://docs.unity3d.com/ScriptReference/Physics.Raycast.html) 조합이면 몇 줄입니다.

```csharp
var ray = _cam.ScreenPointToRay(Mouse.current.position.ReadValue());
if (Physics.Raycast(ray, out var hit, 1000f, _pickableMask, QueryTriggerInteraction.Ignore))
{
    var asset = hit.collider.GetComponentInParent<TwinAsset>();
    if (asset != null) _selection.Select(asset);
}
```

진짜 문제는 **Day 13에서 변환해 들여온 CAD 메시에 콜라이더가 없다**는 점입니다. 그리고 그냥 다 붙이면 안 됩니다.

[Mesh Collider](https://docs.unity3d.com/Manual/class-MeshCollider.html)를 수십만 폴리곤 메시에 그대로 붙이면 물리 엔진이 메시마다 BVH를 굽느라 **씬 로딩이 길어지고 메모리가 수백 MB씩 올라갑니다.** 배관 하나하나까지 콜라이더가 붙은 공장 씬은 로딩에서 이미 실패합니다.

실무에서 쓰는 전략은 **선택 단위와 충돌 형상을 분리하는 것**입니다.

| 대상 | 콜라이더 | 이유 |
|---|---|---|
| 선택 가능한 설비(펌프, 탱크, 로봇) | **Box/Capsule 프록시** 1개 | 가볍고, 클릭 판정이 관대해 오히려 쓰기 편함 |
| 정밀 선택이 필요한 소수 | Convex Mesh Collider | 형상이 특이해 박스가 터무니없을 때만 |
| 바닥·벽 | Box / 단순 Mesh | 피벗 배치와 거리 계산용 |
| 배관·케이블트레이·장식 | **없음** | 선택 대상이 아니면 붙이지 않는다 |

프록시는 임포트 후 스크립트로 한 번에 생성할 수 있습니다. Day 16에서 정한 명명 규칙으로 "설비 루트"를 찾을 수 있다면 자동화가 간단해집니다.

```csharp
// 에디터 일괄 처리: 설비 루트마다 자식 렌더러 바운즈를 합쳐 BoxCollider 하나로
foreach (var asset in root.GetComponentsInChildren<TwinAsset>())
{
    var rs = asset.GetComponentsInChildren<Renderer>();
    if (rs.Length == 0) continue;

    var b = rs[0].bounds;
    for (int i = 1; i < rs.Length; i++) b.Encapsulate(rs[i].bounds);

    var box = asset.gameObject.AddComponent<BoxCollider>();
    box.center = asset.transform.InverseTransformPoint(b.center);
    box.size   = b.size;                       // 회전된 설비는 과대평가될 수 있음
    asset.gameObject.layer = LayerMask.NameToLayer("Pickable");
}
```

월드 공간 `Renderer.bounds`는 축에 정렬된 박스라 **회전된 설비에서는 실제보다 커집니다.** 비스듬히 놓인 컨베이어가 많은 씬이라면 로컬 메시 바운즈를 합치는 쪽으로 바꾸거나, 그 설비만 수동으로 조정하세요.

레이어 마스크로 `Pickable` 레이어만 때리게 하면 바닥·배관을 자동으로 무시할 수 있고, 레이캐스트 비용도 줄어듭니다. 클릭 한 번은 매 프레임 작업이 아니라 비용 자체는 작지만, **마우스를 움직일 때마다 호버 하이라이트를 계산한다면** 이야기가 달라집니다. 호버 레이캐스트는 마우스 위치가 실제로 바뀐 프레임에만 돌리고, 여러 히트가 필요하면 할당이 없는 [`Physics.RaycastNonAlloc`](https://docs.unity3d.com/ScriptReference/Physics.RaycastNonAlloc.html)을 쓰세요.

### UI 위 클릭을 반드시 걸러낸다

Day 21에서 만든 대시보드 패널 위를 클릭했는데 **패널 뒤에 있는 설비가 선택되는** 버그는 거의 모든 트윈 프로젝트가 한 번씩 겪습니다. 레이캐스트 전에 포인터가 UI 위에 있는지 확인하세요.

```csharp
// uGUI 레이어
if (EventSystem.current != null && EventSystem.current.IsPointerOverGameObject()) return;

// UI Toolkit 레이어: 패널 위 요소를 직접 조회
var panel = _uiDocument.rootVisualElement.panel;
var ve = panel.Pick(RuntimePanelUtils.ScreenToPanel(panel, screenPos));
if (ve != null) return;
```

uGUI와 UI Toolkit을 섞어 쓰고 있다면 **둘 다 검사해야 합니다.** 한쪽만 막아 두면 나머지 레이어에서 같은 버그가 다시 나타납니다. 터치 입력에서는 `IsPointerOverGameObject()`에 포인터 ID를 넘겨야 정확하다는 점도 기억해 두세요.

그리고 **드래그와 클릭을 구분**해야 합니다. 카메라를 회전시키려고 드래그한 뒤 마우스를 뗐을 뿐인데 설비가 선택되면 조작이 어긋납니다. 버튼을 누른 지점과 뗀 지점의 화면 거리가 임계값(보통 4~6px) 이하일 때만 선택으로 처리하세요.

---

## 4. 선택 상태는 한 곳에서만 관리한다

선택은 카메라, 하이라이트, 상세 패널, 경보 리스트, 라벨 점수 함수가 전부 참조하는 상태입니다. 각자 알아서 들고 있게 두면 "리스트에서 고른 설비와 화면에서 빛나는 설비가 다른" 상황이 반드시 생깁니다. **선택 서비스 하나를 두고 이벤트로 전파**하는 구조가 훨씬 안전합니다.

```csharp
public class SelectionService
{
    public TwinAsset Current { get; private set; }
    public TwinAsset Hovered { get; private set; }

    public event System.Action<TwinAsset, TwinAsset> SelectionChanged; // (이전, 현재)

    public void Select(TwinAsset asset)
    {
        if (Current == asset) return;          // 같은 대상 재선택은 무시
        var prev = Current;
        Current = asset;
        SelectionChanged?.Invoke(prev, asset);
    }

    public void Clear() => Select(null);
}
```

빈 공간 클릭은 **선택 해제**로 처리합니다. ESC 키도 같이 묶어 두면 사용자가 빠져나올 길이 항상 있습니다.

하이라이트 표현은 세 가지가 흔합니다.

- **아웃라인**: 가장 명확합니다. URP라면 Renderer Feature로, 혹은 외곽선 셰이더로 구현합니다. 설비가 다른 물체에 가려져도 보이게 할지는 선택인데, 트윈에서는 **보이게 하는 쪽**이 유용합니다.
- **머티리얼 속성 변경**: `MaterialPropertyBlock`으로 emission을 올립니다. 가볍지만 Day 20에서 이미 색으로 상태를 표현하고 있다면 **경보 색과 선택 색이 섞여** 읽기 어려워집니다.
- **나머지를 흐리게**: 선택한 설비 외의 것을 반투명·탈채도 처리. 복잡한 씬에서 가장 강력하지만 비용이 큽니다.

> 💡 **실무 팁**: 선택 하이라이트와 경보 색은 **반드시 다른 채널**을 쓰세요. 경보를 색으로 표현했다면 선택은 아웃라인으로, 선택을 색으로 썼다면 경보는 아이콘·깜빡임으로. 같은 채널에 두 의미를 담으면 "빨간 게 선택된 건가 고장 난 건가"를 매번 되묻게 됩니다.

---

## 5. 설비 상세 패널 — 세 구역으로 나눈다

설비를 선택했을 때 열리는 패널이 트윈에서 **실제 업무가 일어나는 화면**입니다. 여기에 무엇을 담을지는 데이터의 성격으로 나누면 깔끔합니다.

| 구역 | 내용 | 출처 | 갱신 주기 |
|---|---|---|---|
| **① 식별·정적** | 설비 태그, 모델명, 제조사, 설치일, 정격, 위치 | Day 17의 DTDL/AAS 메타데이터 | 거의 없음 |
| **② 실시간** | 현재 온도·압력·진동, 운전 상태, 마지막 수신 시각 | MQTT 구독 (Day 19) | 1~10Hz |
| **③ 이력·문맥** | 최근 24시간 추세, 경보 이력, 정비 이력, 도면 링크 | 시계열 DB / CMMS 조회 (Day 10) | 열 때 1회 |

세 구역을 나누는 이유는 **로딩 특성이 완전히 다르기 때문**입니다. ①은 메모리에 이미 있고, ②는 이미 흐르고 있으며, ③은 네트워크 왕복이 필요합니다. 이걸 뭉뚱그려 "패널 데이터를 다 받아온 다음 연다"로 만들면 클릭하고 나서 패널이 뜰 때까지 수백 밀리초가 빕니다.

**①②는 즉시 그리고, ③은 자리를 잡아 둔 채 나중에 채웁니다.**

```csharp
async void OnSelectionChanged(TwinAsset prev, TwinAsset cur)
{
    _historyCts?.Cancel();                 // 이전 설비의 조회는 즉시 취소
    if (cur == null) { _panel.Hide(); return; }

    _panel.Show();
    _panel.BindStatic(cur.Metadata);       // ① 즉시
    _panel.BindLive(cur.LiveChannel);      // ② 구독 전환
    _panel.ShowHistorySkeleton();          // ③ 로딩 자리 표시

    _historyCts = new CancellationTokenSource();
    var token = _historyCts.Token;
    try
    {
        var series = await _timeseries.QueryAsync(cur.Tag, TimeSpan.FromHours(24), token);
        if (!token.IsCancellationRequested && _selection.Current == cur)
            _panel.BindHistory(series);    // 그 사이 선택이 바뀌지 않았을 때만 반영
    }
    catch (OperationCanceledException) { /* 정상 경로 */ }
}
```

`_selection.Current == cur` 검사가 핵심입니다. 사용자가 설비를 빠르게 연달아 클릭하면 **먼저 던진 조회가 나중에 돌아와 엉뚱한 설비의 그래프를 덮어씁니다.** 취소 토큰만으로는 이미 날아간 응답을 막지 못하니, 반영 직전에 한 번 더 확인하세요. 트윈에서 이 버그는 치명적입니다 — **화면에 다른 설비의 데이터가 그 설비의 것처럼 표시**되기 때문입니다.

실시간 구독 전환(`BindLive`)에서도 **이전 설비의 구독을 반드시 해제**하세요. 패널을 열고 닫기를 반복하는 사이 구독이 쌓이면, 몇 분 뒤 같은 콜백이 수십 번씩 불리면서 프레임이 무너집니다.

### 패널이 화면을 가리지 않게

상세 패널은 보통 화면 오른쪽에 400~480px 폭으로 붙입니다. 이때 **선택한 설비가 패널 밑에 깔리는** 일이 자주 생깁니다. 포커스 시 피벗을 화면 중앙이 아니라 **패널을 뺀 영역의 중앙**에 오도록 살짝 밀어 주면 해결됩니다. 카메라의 `rect`를 줄이는 방법도 있지만 렌더 해상도가 함께 줄어드니, 피벗을 옆으로 오프셋하는 쪽이 단순합니다.

---

## 6. 자주 밟는 지뢰

**더블클릭 포커스와 단일클릭 선택의 충돌.** 더블클릭을 기다리느라 단일클릭 반응을 지연시키면 화면이 둔하게 느껴집니다. 선택은 즉시 처리하고, 두 번째 클릭이 들어오면 그때 포커스를 추가로 실행하세요.

**선택한 설비가 화면 밖에 있을 때.** 리스트나 경보에서 설비를 선택했는데 카메라가 반대편을 보고 있으면 아무 일도 안 일어난 것처럼 보입니다. 선택 시 뷰포트 밖이면 자동으로 포커스를 실행하거나, 최소한 화면 가장자리에 방향 지시 화살표를 띄우세요.

**카메라 이동 중의 입력.** 포커스 애니메이션이 재생되는 동안 사용자가 드래그하면, 보간 목표와 사용자 입력이 싸우면서 카메라가 떨립니다. **사용자 입력이 들어오면 진행 중인 애니메이션을 즉시 포기**하는 쪽이 정답입니다. 사용자 조작이 항상 우선입니다.

**Near/Far 클립 평면.** 공장 전체를 담으려고 far를 5000으로 올리고 near를 0.01로 내리면 **Z-fighting**이 생겨 겹친 판재가 깜빡입니다. near는 0.1 이상으로 유지하고, 필요하면 far를 줄이거나 카메라 거리에 따라 동적으로 조절하세요. 깊이 버퍼 정밀도는 far/near **비율**이 결정합니다.

**설비가 수천 개일 때의 선택.** 레이캐스트 자체는 공간 분할 덕에 개수에 둔감하지만, 콜라이더를 전부 로드해 두는 비용은 그대로 듭니다. 수천 개 규모라면 Day 18에서 다룬 씬 분할·스트리밍과 묶어, **현재 구역의 콜라이더만 활성화**하는 구조를 먼저 잡으세요.

---

## 📝 핵심 요약

1. 트윈의 기본 조작계는 **궤도 카메라**다. 좌드래그 회전 / 휠 줌 / 우드래그 패닝 / 더블클릭 포커스는 CAD·BIM 뷰어의 사실상 표준이므로 발명하지 말고 따른다.
2. 줌과 패닝 속도는 **피벗까지 거리에 비례**시키고, 스무딩은 프레임레이트 독립적인 지수 형태로, 피벗은 사이트 바운즈 안에 가둔다. 포커스 거리는 바운즈 반경과 FOV로 계산한다.
3. 피킹의 난점은 레이캐스트가 아니라 **콜라이더 전략**이다. 선택 단위마다 Box 프록시 하나를 자동 생성하고, 배관·장식에는 콜라이더를 붙이지 않으며, `Pickable` 레이어 마스크로 범위를 좁힌다.
4. 레이캐스트 전에 **UI 위 포인터를 반드시 걸러내고**(uGUI·UI Toolkit 둘 다), 드래그와 클릭을 이동 거리 임계값으로 구분한다.
5. 선택 상태는 **서비스 하나에서 관리하고 이벤트로 전파**한다. 선택 하이라이트는 경보 색과 다른 시각 채널(아웃라인 등)을 쓴다.
6. 상세 패널은 **정적 / 실시간 / 이력** 세 구역으로 나눠 앞의 둘은 즉시 그리고 이력만 비동기로 채운다. 반영 직전에 `_selection.Current == cur`를 확인하지 않으면 **다른 설비의 데이터가 그 설비 것처럼 표시된다.**

---

## 🔗 참고 자료

- [Unity Manual — Camera rays (ScreenPointToRay와 피킹)](https://docs.unity3d.com/Manual/CameraRays.html)
- [Unity Scripting API — Physics.Raycast](https://docs.unity3d.com/ScriptReference/Physics.Raycast.html)
- [Unity Manual — Mesh Collider](https://docs.unity3d.com/Manual/class-MeshCollider.html)
- [Unity Manual — Input System 패키지](https://docs.unity3d.com/Packages/com.unity.inputsystem@1.7/manual/index.html)

---

*⬅️ 이전: [Day 21 — 런타임 대시보드 오버레이 만들기](../day-21/)  |  다음: [Day 23 — 경보(Alarm) 시각화와 이벤트 타임라인](../day-23/) ➡️*
