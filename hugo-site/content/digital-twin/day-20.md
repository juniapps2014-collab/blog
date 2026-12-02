---
title: "Day 20 — 데이터 바인딩: 센서 값을 머티리얼·애니메이션·게이지로"
date: 2026-12-02
weight: 20
---

> **Phase 4: Unity로 트윈 띄우기** | 예상 학습 시간: 40분

---

## 🎯 학습 목표

- 센서 원시값을 시각 채널에 직접 꽂지 않고, **정규화 → 매핑 → 적용** 3단 구조로 바인딩을 설계할 수 있다
- `MaterialPropertyBlock`·Animator 파라미터·uGUI 게이지 세 가지 출력 경로를 각각의 함정(머티리얼 인스턴스 폭증, 애니메이션 속도 구동, 매 프레임 문자열 생성)을 피해 구현할 수 있다
- 보간으로 화면을 부드럽게 만들면서도 stale·offline 상태를 **숨기지 않고** 드러내는 표현 규칙을 세울 수 있다

---

## 1. 바인딩은 "값을 꽂는 것"이 아니라 "의미를 옮기는 것"이다

Day 19에서 `LatestValueStore`에 (값, 시각, 신선도)가 쌓이기 시작했습니다. 이제 그걸 화면으로 옮깁니다.

가장 흔한 첫 구현은 이렇게 생겼습니다.

```csharp
// 하지 말 것
void Update()
{
    var t = store.Get("P-101A", "temperature");
    renderer.material.color = Color.Lerp(Color.blue, Color.red, t / 100f);
}
```

짧고, 돌아가고, 네 가지가 동시에 잘못됐습니다. `.material`은 프레임마다 머티리얼 인스턴스를 만들고, `/100f`라는 스케일은 코드에 박혀 있어 설비마다 다른 운전 범위를 못 담고, 값이 없을 때와 0일 때가 구분되지 않고, 온도계가 하나 늘어날 때마다 이 코드를 복사하게 됩니다.

제대로 된 바인딩은 **세 단계로 쪼개집니다.**

| 단계 | 하는 일 | 입력 → 출력 |
|---|---|---|
| **정규화** | 공학 단위를 설비별 운전 범위 기준의 0~1로 | 72.4 °C → 0.68 |
| **매핑** | 0~1을 시각 언어로 (색/각도/속도/높이) | 0.68 → 주황빛, 바늘 122° |
| **적용** | Unity 객체에 실제로 반영 | `MaterialPropertyBlock`, `Animator`, `TMP_Text` |

이렇게 나누면 얻는 게 분명합니다. 운전 범위가 바뀌어도 셰이더와 UI는 그대로고, 같은 정규화 결과를 색·게이지·애니메이션 **셋에 동시에** 먹일 수 있고, "값 없음"을 0이 아닌 **별도 상태**로 끝까지 들고 갈 수 있습니다.

그리고 정규화 범위는 **센서의 측정 범위가 아니라 설비의 운전 범위**로 잡아야 합니다. 측정 범위가 0~200°C인 센서라도 이 펌프가 실제로 도는 구간이 55~85°C라면, 0~200으로 정규화한 색은 평생 비슷한 파란색만 보여 줍니다. 아무것도 구분해 주지 않는 화면이 됩니다.

---

## 2. 바인딩 정의를 데이터로 빼기

설비 300대에 바인딩을 손으로 꽂을 수는 없습니다. 매핑 규칙은 **ScriptableObject**로 빼고, 씬의 컴포넌트는 "어떤 태그의 어떤 필드를, 어떤 규칙으로"만 가리키게 합니다.

```csharp
using UnityEngine;

[CreateAssetMenu(menuName = "Twin/Binding Profile")]
public class BindingProfile : ScriptableObject
{
    [Header("정규화 범위 (공학 단위)")]
    public float min = 55f;          // 정상 운전 하한
    public float max = 85f;          // 정상 운전 상한
    public bool clamp = true;

    [Header("경보 임계값 — 색이 바뀌는 지점")]
    public float warnAt  = 80f;
    public float alarmAt = 90f;

    [Header("색")]
    public Gradient gradient;        // 0~1 구간의 색
    public Color staleColor   = new(0.45f, 0.45f, 0.45f);
    public Color offlineColor = new(0.22f, 0.22f, 0.24f);

    [Header("표시")]
    public string unit = "°C";
    public int decimals = 1;

    public float Normalize(double v)
    {
        float t = (float)((v - min) / Mathf.Max(1e-6f, max - min));
        return clamp ? Mathf.Clamp01(t) : t;
    }
}
```

프로파일은 **센서 종류별로** 만듭니다(펌프 베어링 온도, 모터 전류, 탱크 수위…). 같은 종류라도 설비마다 운전 범위가 다르면 프로파일을 복제하기보다 컴포넌트 쪽에 override 필드를 두는 편이 관리하기 쉽습니다. Day 17에서 정의한 메타데이터 모델에 운전 범위가 이미 들어 있다면, 프로파일을 런타임에 그 값으로 덮어쓰는 것이 가장 깔끔합니다. **자산 정보의 진실은 트윈 씬이 아니라 모델 쪽에 있어야 합니다.**

그리고 바인딩들이 공유할 베이스를 하나 둡니다.

```csharp
public abstract class TwinBinding : MonoBehaviour
{
    [SerializeField] protected string tag_ = "P-101A";
    [SerializeField] protected string field = "temperature";
    [SerializeField] protected BindingProfile profile;
    [SerializeField] float refreshHz = 10f;   // 화면 갱신 주기

    protected LatestValueStore Store => TwinRuntime.Instance.Store;

    float _next;

    void Update()
    {
        if (Time.unscaledTime < _next) return;
        _next = Time.unscaledTime + 1f / Mathf.Max(1f, refreshHz);

        var f = Store.GetFreshness(tag_, field);
        if (f == Freshness.Offline) { ApplyMissing(f); return; }

        var v = Store.GetValue(tag_, field);
        Apply(profile.Normalize(v), v, f);
        if (f == Freshness.Stale) ApplyMissing(f);
    }

    protected abstract void Apply(float t, double raw, Freshness f);
    protected abstract void ApplyMissing(Freshness f);
}
```

`refreshHz`가 핵심입니다. 데이터는 초당 수천 건 들어오지만 **사람이 읽는 숫자를 60fps로 갱신할 이유는 없습니다.** 10Hz면 충분히 "실시간"으로 느껴지고, 바인딩 500개가 매 프레임 돌 때 대비 CPU가 1/6로 줄어듭니다. 게다가 숫자가 1초에 60번 바뀌면 사람은 아예 읽지 못합니다.

`Time.unscaledTime`을 쓴 이유도 있습니다. Day 27의 What-if 시나리오나 Day 28 리플레이에서 `Time.timeScale`을 건드리게 되는데, UI 갱신 주기까지 같이 느려지면 곤란합니다.

---

## 3. 머티리얼 바인딩 — `.material`을 건드리지 않는다

Unity에서 `renderer.material`에 접근하는 순간 **그 렌더러만을 위한 머티리얼 복사본이 생깁니다.** 설비 300대에 각각 접근하면 머티리얼 300개가 생기고, SRP 배칭과 GPU 인스턴싱이 전부 깨지며, 드로우콜이 그대로 300개가 됩니다. 에디터에서 `.material`을 쓰면 프로젝트 에셋 자체를 수정해 버리는 사고도 납니다.

정답은 [`MaterialPropertyBlock`](https://docs.unity3d.com/ScriptReference/MaterialPropertyBlock.html)입니다. 머티리얼을 복제하지 않고 **렌더러 단위로 프로퍼티만 덮어쓰는** 가벼운 통로입니다.

```csharp
using UnityEngine;

public class MaterialColorBinding : TwinBinding
{
    static readonly int EmissionId = Shader.PropertyToID("_EmissionColor");
    static readonly int BaseColorId = Shader.PropertyToID("_BaseColor");

    [SerializeField] Renderer[] targets;
    [SerializeField] float emissionBoost = 1.5f;

    MaterialPropertyBlock _mpb;

    void Awake() => _mpb = new MaterialPropertyBlock();

    protected override void Apply(float t, double raw, Freshness f)
    {
        var c = profile.gradient.Evaluate(t);
        SetColor(c, c * emissionBoost);
    }

    protected override void ApplyMissing(Freshness f)
    {
        var c = f == Freshness.Offline
            ? profile.offlineColor
            : profile.staleColor;
        SetColor(c, Color.black);   // 신선하지 않으면 빛나지 않는다
    }

    void SetColor(Color baseColor, Color emission)
    {
        foreach (var r in targets)
        {
            r.GetPropertyBlock(_mpb);          // 기존 값 유지
            _mpb.SetColor(BaseColorId, baseColor);
            _mpb.SetColor(EmissionId, emission);
            r.SetPropertyBlock(_mpb);
        }
    }
}
```

몇 가지 함정이 있습니다.

**`Shader.PropertyToID`를 캐시합니다.** 문자열로 프로퍼티를 지정하면 호출마다 해시를 계산합니다. `static readonly int`로 한 번만 구해 두는 게 관례입니다.

**`GetPropertyBlock`을 먼저 부릅니다.** 바로 `SetPropertyBlock`을 하면 이미 들어 있던 다른 프로퍼티(예: 인스턴싱용 데이터)를 날려 버립니다.

**프로퍼티 이름이 렌더 파이프라인마다 다릅니다.** Built-in은 `_Color`, URP/HDRP Lit은 `_BaseColor`입니다. 둘 다 지원해야 한다면 셰이더에 둘 다 쏘고 없는 쪽은 무시되게 두는 게 실무에서 흔한 처리입니다.

**Emission을 쓰려면 셰이더에서 Emission이 켜져 있어야 합니다.** 머티리얼 에셋에서 Emission 체크가 꺼져 있으면 `_EmissionColor`를 아무리 넣어도 변화가 없습니다. 경보 상태를 눈에 띄게 하는 데는 베이스 컬러보다 Emission + Bloom 쪽이 훨씬 효과적이니 처음부터 켜 두세요.

**인스턴싱을 유지하려면** 머티리얼의 Enable GPU Instancing을 켜고, 셰이더 프로퍼티를 인스턴스별 프로퍼티로 선언해야 합니다([GPU Instancing 매뉴얼](https://docs.unity3d.com/Manual/GPUInstancing.html)). 배관 수백 개처럼 같은 메시가 반복되는 씬에서는 이 차이가 큽니다.

### 색을 고르는 일은 취향 문제가 아니다

여기서 엔지니어가 가장 자주 하는 실수는 **무지개 그라디언트**입니다. 파랑→초록→노랑→빨강으로 전 구간을 칠하면 화면은 화려해지지만 정보량은 오히려 줄어듭니다.

산업 HMI 설계 표준인 ISA-101의 핵심 원칙이 여기 그대로 적용됩니다. **정상 상태는 눈에 띄지 않아야 하고, 색은 비정상을 위해 아껴 둬야 합니다.** 모든 설비가 알록달록하면 진짜 빨간 설비가 묻힙니다.

실무에서 잘 먹히는 규칙은 이 정도입니다.

- 정상 구간은 **회색~옅은 색 한 가지**로 두고, 값 차이는 숫자나 작은 막대로 보여 준다
- `warnAt` 이상에서만 주황, `alarmAt` 이상에서만 빨강을 쓴다
- **빨강/초록 조합에만 의존하지 않는다.** 남성 약 8%가 적록색약입니다. 색과 함께 아이콘·깜빡임·테두리 같은 **두 번째 채널**을 반드시 겁니다
- stale은 **채도를 빼서** 표현합니다. 회색은 "모른다"는 뜻으로 직관적이고, 어떤 색상 축과도 충돌하지 않습니다

> 💡 **실무 팁**: 연속 그라디언트(`Gradient.Evaluate`)와 구간 색(정상/경고/경보 3단) 중 고민된다면, **상태 표현은 구간 색, 분포 표현은 그라디언트**로 나누세요. "이 펌프가 위험한가"는 3단이면 충분하고, "100개 중 어디가 상대적으로 뜨거운가"는 그라디언트가 낫습니다. 하나의 화면에서 둘을 섞으면 둘 다 안 읽힙니다.

---

## 4. 애니메이션 바인딩 — 재생이 아니라 "구동"이다

게임에서는 애니메이션을 **재생**합니다. 트윈에서는 센서 값이 애니메이션을 **구동**합니다. 팬이 1480rpm으로 돌고 있다면, 화면의 팬도 그 속도로 돌아야 합니다.

### 가장 단순한 경우: 직접 회전

회전처럼 수식으로 떨어지는 동작에 Animator를 끼울 이유가 없습니다.

```csharp
public class RotationBinding : TwinBinding
{
    [SerializeField] Transform spinner;
    [SerializeField] Vector3 axis = Vector3.up;
    [SerializeField] float degreesPerRpm = 6f;   // 1rpm = 6°/s
    [SerializeField] float maxVisualDps = 540f;  // 시각적 상한

    float _dps, _vel;

    protected override void Apply(float t, double raw, Freshness f)
        => _target = Mathf.Min((float)raw * degreesPerRpm, maxVisualDps);

    protected override void ApplyMissing(Freshness f) => _target = 0f;

    float _target;

    void LateUpdate()
    {
        _dps = Mathf.SmoothDamp(_dps, _target, ref _vel, 0.5f);
        spinner.Rotate(axis, _dps * Time.deltaTime, Space.Self);
    }
}
```

`maxVisualDps`가 중요합니다. 1480rpm을 그대로 돌리면 초당 8880°, 즉 초당 24바퀴입니다. 60fps에서는 프레임당 148°씩 점프하므로 **스트로보 효과로 거꾸로 도는 것처럼 보이거나 멈춰 보입니다.** 바퀴살이 뒤로 도는 자동차 광고와 같은 현상입니다. 정확한 rpm은 숫자로 보여 주고, 회전은 "돌고 있다/빠르다"만 전달하게 상한을 거는 편이 정직합니다.

반대로 `maxVisualDps`를 거는 순간 **화면의 회전 속도는 더 이상 정량 정보가 아니게 됩니다.** 이 점을 화면 어딘가에서 숫자로 보완하지 않으면, 운영자는 "비슷하게 도니까 비슷한 rpm이겠지"라고 잘못 읽습니다.

### 상태가 있는 거동: Animator 파라미터

밸브 개폐, 로봇 암 자세처럼 포즈가 있는 동작은 Animator로 갑니다. 다만 **트리거로 재생하는 게 아니라 float 파라미터로 블렌드 트리를 구동**하는 방식이 트윈에 맞습니다.

```csharp
public class AnimatorBinding : TwinBinding
{
    static readonly int OpeningId = Animator.StringToHash("opening");

    [SerializeField] Animator animator;

    protected override void Apply(float t, double raw, Freshness f)
        => animator.SetFloat(OpeningId, t, 0.25f, Time.deltaTime);  // 댐핑 내장

    protected override void ApplyMissing(Freshness f)
        => animator.speed = 0f;   // 모르는 동안은 얼어붙게
}
```

[`Animator.SetFloat`](https://docs.unity3d.com/ScriptReference/Animator.SetFloat.html)의 `dampTime` 오버로드를 쓰면 보간 코드를 직접 짤 필요가 없습니다. 밸브 개도 0%→100% 신호가 한 틱에 튀어도 화면에서는 0.25초에 걸쳐 열립니다.

블렌드 트리에는 **닫힘(0)과 열림(1) 두 포즈만** 넣으면 중간 개도는 자동으로 보간됩니다. 개도 10단계를 애니메이션 클립 10개로 만드는 건 흔한 과잉 설계입니다.

> 💡 **실무 팁**: 애니메이션으로 움직인 부품에 콜라이더가 붙어 있다면 Rigidbody·Collider 갱신 비용이 따라붙습니다. 트윈의 장식용 회전체는 콜라이더를 떼거나, 피킹(Day 22)용 콜라이더를 **움직이지 않는 부모**에 달아 두세요. 어차피 사용자는 "도는 팬 날개"가 아니라 "그 설비"를 클릭하려는 겁니다.

---

## 5. 게이지와 숫자 — 매 프레임 문자열을 만들지 않는다

[uGUI](https://docs.unity3d.com/Packages/com.unity.ugui@2.0/manual/index.html) 기준으로 게이지는 두 조각입니다. 바늘/채움은 `Image`의 Filled 타입, 숫자는 [TextMeshPro](https://docs.unity3d.com/Packages/com.unity.textmeshpro@3.0/manual/index.html)입니다.

```csharp
using TMPro;
using UnityEngine;
using UnityEngine.UI;

public class GaugeBinding : TwinBinding
{
    [SerializeField] Image fill;           // Image Type = Filled
    [SerializeField] RectTransform needle;
    [SerializeField] TMP_Text label;
    [SerializeField] float sweepDegrees = 240f;

    string _lastText;
    float _shown, _vel;
    float _target;
    Freshness _f = Freshness.Offline;

    protected override void Apply(float t, double raw, Freshness f)
    {
        _target = t;
        _f = f;

        // 표시 문자열이 바뀔 때만 TMP를 건드린다
        var s = raw.ToString($"F{profile.decimals}") + " " + profile.unit;
        if (s != _lastText) { label.text = s; _lastText = s; }
    }

    protected override void ApplyMissing(Freshness f)
    {
        _f = f;
        if (f == Freshness.Offline) _target = 0f;

        var s = f == Freshness.Offline ? "— —" : _lastText + " (오래됨)";
        if (s != _lastText) { label.text = s; _lastText = s; }
        label.color = profile.staleColor;
    }

    void LateUpdate()
    {
        _shown = Mathf.SmoothDamp(_shown, _target, ref _vel, 0.3f);
        fill.fillAmount = _shown;
        needle.localRotation =
            Quaternion.Euler(0f, 0f, -sweepDegrees * (_shown - 0.5f));
    }
}
```

`_lastText` 비교가 사소해 보이지만 실제로는 큽니다. **`TMP_Text.text`에 대입하면 값이 같아도 메시가 다시 만들어집니다.** 게이지 200개 × 60fps면 초당 12,000번의 메시 재생성과 그만큼의 문자열 할당입니다. 바뀔 때만 쓰면 10Hz 갱신에서 실제 변하는 건 그중 일부뿐입니다.

그리고 `ToString($"F{n}")`도 할당을 만듭니다. 정말 바인딩이 수백 개라면 `TMP_Text.SetText("{0:1}", value)` 오버로드가 문자열 할당 없이 포맷합니다. 하지만 **먼저 프로파일러로 재어 보고** 문제일 때 바꾸세요. 대부분의 트윈 씬에서는 `refreshHz` 제한과 `_lastText` 비교만으로 충분합니다.

소수점 자릿수도 설계 대상입니다. 온도를 `72.418392`로 보여 주면 **센서가 그만큼 정확하다는 거짓 인상**을 줍니다. 센서 정확도가 ±0.5°C라면 소수점 한 자리면 충분하고, 그 이상은 노이즈를 보여 주는 것입니다. `BindingProfile.decimals`를 센서 사양에서 가져오세요.

---

## 6. 부드러움과 정직함의 경계

보간은 트윈 UI를 훨씬 보기 좋게 만듭니다. 5초 주기 센서가 72.4 → 78.1로 뛸 때 게이지가 순간이동하면 눈에 거슬리고, [`Mathf.SmoothDamp`](https://docs.unity3d.com/ScriptReference/Mathf.SmoothDamp.html)로 0.3초에 걸쳐 흐르면 자연스럽습니다.

그런데 **이 매끄러움이 거짓말이 되는 지점이 있습니다.**

| 상황 | 보간해도 되는가 | 이유 |
|---|---|---|
| 연속량 (온도·압력·유량) | ✅ | 물리적으로 실제로 연속이다 |
| 회전 속도, 수위 | ✅ | 중간값이 물리적으로 존재한다 |
| 운전 상태 (RUN/STOP) | ❌ | 중간 상태가 없다. 즉시 바꾼다 |
| 경보 발생 | ❌ | **0.3초 늦게 빨개지는 경보는 결함이다** |
| 카운터 (생산 수량) | ❌ | 1.7개가 생산될 수는 없다 |
| 갱신 중단(stale) | ❌ | 보간 중이면 데이터가 계속 들어오는 것처럼 보인다 |

규칙은 단순합니다. **중간값이 현실에 존재하는 양만 보간합니다.** 상태와 이벤트는 즉시 전환합니다. 그래서 위 코드에서도 경보 색은 `Apply`에서 바로 칠하고, 보간은 바늘 위치에만 걸려 있습니다.

보간 시간도 **센서 주기보다 짧아야** 합니다. 5초 주기 센서에 6초짜리 `smoothTime`을 걸면, 화면은 새 값에 도달하기 전에 또 다음 값으로 끌려가며 **실제 값에 한 번도 닿지 않습니다.** 주기의 1/3~1/5 정도가 안전합니다.

### stale을 어떻게 보여줄 것인가

Day 19에서 신선도를 계산해 뒀으니, 이제 그걸 보이게 만들 차례입니다. 실무에서 쓸 만한 3단 규칙입니다.

- **Fresh**: 정상 표현. 색·게이지·애니메이션 모두 동작
- **Stale**: 채도를 빼고, 애니메이션을 멈추고, 숫자 옆에 경과 시간을 붙인다 (`72.4 °C · 47초 전`)
- **Offline**: 숫자를 `— —`로 지우고, 설비를 어둡게 하고, 작은 연결 끊김 아이콘을 띄운다

**Offline에서 마지막 값을 그대로 남겨 두지 마세요.** 이게 트윈 UI에서 가장 자주 반복되는 사고입니다. 운영자는 화면에 숫자가 있으면 그게 현재 값이라고 읽습니다. "모른다"를 "마지막으로 알던 값"으로 대체하는 순간, 트윈은 현실을 반영하는 게 아니라 과거를 박제한 그림이 됩니다.

> 💡 **실무 팁**: 바인딩 전체의 신선도를 한 번에 확인할 수 있는 디버그 뷰를 지금 만들어 두세요. 씬의 모든 `TwinBinding`을 모아 태그·필드·마지막 수신 시각·신선도를 표로 뿌리는 에디터 윈도우면 충분합니다. "저 게이지만 안 움직인다"는 제보를 받았을 때, **바인딩 설정 오타인지 데이터가 안 오는 것인지** 30초 안에 가릅니다. 이 표는 Day 21 대시보드의 진단 패널로 거의 그대로 옮겨 갑니다.

---

## 7. 바인딩 500개를 감당하기

설비 300대에 필드 몇 개씩이면 바인딩은 금방 수백 개가 됩니다. 순서대로 점검할 것들입니다.

**`Update`를 개별 컴포넌트에 두지 않기.** Unity는 `MonoBehaviour.Update` 하나하나를 네이티브→매니지드 경계를 넘어 호출합니다. 500개면 그 오버헤드만으로도 측정 가능한 비용이 됩니다. 매니저 하나가 `List<TwinBinding>`을 돌며 `Tick()`을 부르는 구조로 바꾸면, 갱신 주기 분산(한 프레임에 1/6씩만 처리)까지 자연스럽게 넣을 수 있습니다.

**안 보이는 바인딩은 쉬게 하기.** 카메라 밖이나 멀리 있는 설비의 게이지를 갱신할 이유가 없습니다. `OnBecameVisible`/`OnBecameInvisible`이나 거리 기반 LOD로 끄세요. 다만 **경보 상태만은 예외**입니다. 화면 밖 설비가 경보에 들어간 사실은 Day 23의 알람 리스트에서 별도로 잡아야 하고, 바인딩이 꺼져 있어서 놓치면 안 됩니다.

**값이 안 바뀌면 아무것도 하지 않기.** 대부분의 설비는 대부분의 시간 동안 거의 같은 값입니다. 이전 적용값과의 차이가 임계(예: 정규화 기준 0.002) 미만이면 건너뛰면, 실제 작업량이 한 자릿수 퍼센트로 떨어지는 경우가 흔합니다. 단, 이 임계는 **표시용 반올림보다 작아야** 합니다. 그렇지 않으면 숫자가 바뀌어야 할 때 안 바뀝니다.

**Canvas를 쪼개기.** uGUI는 한 Canvas 안의 요소가 하나라도 바뀌면 그 Canvas 전체의 메시를 다시 만듭니다. 설비 게이지 200개를 한 Canvas에 몰아넣고 하나만 갱신해도 200개 분량의 리빌드가 돕니다. 자주 바뀌는 숫자와 안 바뀌는 배경·테두리는 **반드시 다른 Canvas로** 분리하세요. 이건 성능 팁이 아니라 사실상 필수 설계입니다.

측정 없이 이 중 어느 것도 먼저 하지 마세요. 프로파일러에서 바인딩 갱신이 1ms도 안 나오는데 매니저 패턴을 도입하는 건 복잡도만 늘립니다. 다만 **Canvas 분리만은 처음부터** 해 두는 게 낫습니다. 나중에 쪼개려면 UI 계층을 통째로 재구성해야 합니다.

---

## 📝 핵심 요약

1. 바인딩은 **정규화 → 매핑 → 적용** 3단으로 나눈다. 정규화 범위는 센서 측정 범위가 아니라 **설비의 실제 운전 범위**로 잡아야 화면이 차이를 보여 준다.
2. 매핑 규칙은 `ScriptableObject` 프로파일로 빼고, 운전 범위의 진실은 Day 17의 메타데이터 모델에 둔다. 갱신은 **10Hz 정도로 제한**한다 — 사람은 60fps로 바뀌는 숫자를 읽지 못한다.
3. 머티리얼은 `.material`이 아니라 **`MaterialPropertyBlock`**으로 바꾼다. `GetPropertyBlock`을 먼저 부르고, 프로퍼티 ID는 캐시하고, URP는 `_BaseColor`임을 기억한다.
4. 색은 아껴 쓴다. **정상은 눈에 띄지 않아야 하고** 색은 비정상을 위한 것이다. 빨강/초록 단독에 의존하지 말고 두 번째 채널을 같이 건다.
5. 회전은 **시각적 상한**을 걸어 스트로보를 피하고, 포즈가 있는 거동은 Animator의 **float 파라미터 + 블렌드 트리**로 구동한다. 클립을 재생하는 게 아니라 데이터가 구동한다.
6. 게이지 숫자는 **바뀔 때만** `TMP_Text.text`에 쓰고, 소수점 자릿수는 센서 정확도에 맞춘다. 과한 자릿수는 거짓 정밀도다.
7. 보간은 **중간값이 현실에 존재하는 양에만** 건다. 상태 전환·경보·카운터는 즉시 반영하고, **offline에서 마지막 값을 남겨 두지 않는다.**

---

## 🔗 참고 자료

- [Unity Scripting API — MaterialPropertyBlock](https://docs.unity3d.com/ScriptReference/MaterialPropertyBlock.html)
- [Unity Manual — GPU Instancing](https://docs.unity3d.com/Manual/GPUInstancing.html)
- [Unity Scripting API — Animator.SetFloat (dampTime 오버로드)](https://docs.unity3d.com/ScriptReference/Animator.SetFloat.html)
- [Unity Scripting API — Mathf.SmoothDamp](https://docs.unity3d.com/ScriptReference/Mathf.SmoothDamp.html)
- [ISA-101 — Human-Machine Interfaces 표준 위원회](https://www.isa.org/standards-and-publications/isa-standards/isa-standards-committees/isa101)

---

*⬅️ 이전: [Day 19 — Unity에서 MQTT 구독해 실시간 데이터 받기](../day-19/)  |  다음: [Day 21 — 런타임 대시보드 오버레이 만들기](../day-21/) ➡️*
