---
title: "Day 32 — 예측을 화면에 올리기: 신뢰구간과 불확실성 표현"
date: 2026-12-15
weight: 32
---

> **Phase 6: AI와 예지보전** | 예상 학습 시간: 35분

---

## 🎯 학습 목표

- 분위수 회귀·컨포멀 예측·앙상블 분산이 각각 어떤 종류의 불확실성을 잡아내는지 구분하고, 트윈에 내보낼 구간 값을 선택할 수 있다
- 팬 차트·그라데이션 밴드·이산 구간 배지 세 가지 표현 방식의 장단점을 비교하고, 운영자의 의사결정 단계에 맞는 형태를 고를 수 있다
- Unity 트윈에서 p10/p50/p90 밴드를 LineRenderer와 UI Toolkit으로 렌더링하고, 신뢰도가 낮을 때 화면을 "덜 확신하게" 만드는 규칙을 구현할 수 있다

---

## 1. 화면에 올리기 전에 — 어떤 불확실성을 보여줄 것인가

Day 31 끝에서 분위수 회귀로 p10/p50/p90을 뽑았습니다. 그런데 "구간을 그린다"로 바로 넘어가기 전에 짚어야 할 게 있습니다. **그 구간이 무엇의 불확실성인지**가 표현 방식을 결정하기 때문입니다.

예지보전 모델의 불확실성은 크게 두 갈래입니다.

| 종류 | 원인 | 데이터를 더 모으면 | 트윈에서의 의미 |
| --- | --- | --- | --- |
| 우연적(aleatoric) | 설비 자체의 변동, 부하 패턴, 센서 노이즈 | 줄지 않는다 | "이 펌프는 원래 수명 편차가 크다" |
| 인식적(epistemic) | 모델이 본 적 없는 영역 | 줄어든다 | "이 운전 조건은 학습 데이터에 없다 — 믿지 말라" |

이 구분이 실무적으로 중요한 이유는, **둘을 같은 밴드로 그리면 운영자가 잘못된 행동을 하기 때문**입니다. 우연적 불확실성이 커서 밴드가 넓은 것이라면 "이 설비는 원래 그러니 보수적으로 계획하자"가 맞는 반응입니다. 반면 인식적 불확실성이 커서 넓은 것이라면 올바른 반응은 "이 예측을 쓰지 말라"입니다. 전자는 숫자를 쓰는 것이고 후자는 안 쓰는 것인데, 화면에 똑같이 회색 밴드 하나로 그려 놓으면 구분할 방법이 없습니다.

그래서 실무에서는 두 값을 **따로 계산해서 따로 표현**합니다.

```python
import numpy as np

# (1) 우연적: 분위수 회귀가 직접 내주는 구간
#     Day 31에서 학습한 q=0.1/0.5/0.9 모델의 예측
p10, p50, p90 = bands[0.1], bands[0.5], bands[0.9]

# (2) 인식적: 학습 분포로부터의 거리 — Day 31의 HI와 같은 아이디어를 입력 공간에 적용
def novelty_score(x, train_mu, train_inv_cov):
    """현재 입력이 학습 데이터 분포에서 얼마나 떨어져 있나"""
    d = x - train_mu
    return float(np.sqrt(d @ train_inv_cov @ d))


def confidence_tier(nov, q95, q99):
    """학습 데이터의 노벨티 분포 분위수로 3단계 판정"""
    if nov <= q95:
        return "high"      # 정상 범위 — 숫자를 그대로 보여준다
    if nov <= q99:
        return "medium"    # 경계 — 구간만 보여주고 점 추정은 흐리게
    return "low"           # 외삽 — 숫자를 지우고 사유를 띄운다
```

`confidence_tier`가 반환하는 세 단계는 뒤에서 그대로 UI 상태 머신이 됩니다. 예측 값과 함께 이 등급을 트윈에 실어 보내는 것이 이번 회차의 핵심 설계입니다.

> 💡 **실무 팁**: 노벨티 임계값을 감으로 정하지 말고 **학습 데이터 자신의 노벨티 분포에서** 95/99 분위수를 뽑아 쓰세요. 그래야 "학습 때도 5%는 이 정도 거리였다"는 기준이 생깁니다. 모델을 재학습할 때마다 이 두 숫자도 같이 갱신해 `model_version`과 함께 저장합니다.

### 1.1 분위수 회귀로 충분하지 않을 때 — 컨포멀 예측

분위수 회귀의 약점은 **구간의 커버리지가 보장되지 않는다**는 것입니다. `alpha=0.9`로 학습한 모델이 실제로 90%를 덮는지는 아무도 보증해 주지 않습니다. 검증 데이터에서 재어 보면 70%만 덮는 경우가 흔합니다.

컨포멀 예측(conformal prediction)은 보정 집합(calibration set)의 잔차 분위수로 구간을 사후 조정해 **유한 표본에서도 목표 커버리지를 보장**합니다. 구현도 놀랍도록 단순합니다.

```python
def conformal_calibrate(y_cal, p10_cal, p90_cal, alpha=0.1):
    """CQR(conformalized quantile regression)의 보정 상수 q_hat"""
    # 구간 밖으로 벗어난 정도 (안에 있으면 음수)
    scores = np.maximum(p10_cal - y_cal, y_cal - p90_cal)
    n = len(scores)
    level = np.ceil((n + 1) * (1 - alpha)) / n
    return float(np.quantile(scores, min(level, 1.0), method="higher"))


q_hat = conformal_calibrate(y_cal, p10_cal, p90_cal, alpha=0.1)
lo, hi = p10 - q_hat, p90 + q_hat   # 이제 90% 커버리지가 보장된다
```

`q_hat`이 양수로 크게 나왔다면 원래 분위수 모델이 **과신하고 있었다**는 뜻입니다. 이 값 자체가 모델 품질 지표로 쓸 만합니다. 보정 집합은 반드시 학습에 쓰지 않은 개체여야 하며, Day 31의 GroupKFold 분할을 그대로 재활용하면 됩니다.

---

## 2. 불확실성을 어떻게 그릴 것인가 — 세 가지 표현

구간 값이 준비됐으면 이제 화면입니다. 디지털 트윈에서 실제로 쓸 만한 표현은 세 가지이고, 각각 쓰는 자리가 다릅니다.

### 2.1 팬 차트 (fan chart)

시간축 위에 미래로 갈수록 벌어지는 밴드를 그립니다. **"시간이 지날수록 예측이 불확실해진다"는 사실 자체를 시각적으로 전달**하는 데 이것만 한 게 없습니다. 설비 상세 패널에서 HI 추세와 임계선을 함께 보여줄 때 적합합니다.

핵심 규칙은 **밴드를 두세 겹으로 겹치는 것**입니다. 50%·80%·95% 구간을 투명도를 달리해 쌓으면, 가운데가 진하고 가장자리가 옅어지면서 "중앙값 근처일 가능성이 높다"는 확률 밀도감이 그대로 전달됩니다. 밴드를 하나만 그리면 사용자는 경계선을 **벽**으로 읽습니다 — "90% 선 바깥은 절대 안 일어난다"고 오해하는 것이죠.

### 2.2 그라데이션 밴드 (경계 없는 표현)

밴드의 가장자리를 선으로 긋지 않고 알파를 연속적으로 떨어뜨립니다. 경계가 주는 "여기까지는 확실, 여기부터 불확실"이라는 가짜 이분법을 없애는 방식입니다. 실험 연구에서 경계선 있는 구간보다 과신을 덜 유발한다고 알려져 있습니다.

단점은 **정확한 수치를 읽을 수 없다**는 것입니다. 그래서 "이 설비가 걱정되는가?"를 훑어보는 개요 화면에는 좋지만, "언제 정비를 잡아야 하는가"를 결정하는 화면에는 부적합합니다.

### 2.3 이산 구간 배지 (현장용)

현장 운영자가 보는 화면에서는 밴드를 아예 그리지 않는 쪽이 나은 경우가 많습니다. 태블릿을 들고 설비 앞에 선 사람에게 필요한 건 확률 분포가 아니라 **행동**이기 때문입니다.

```
  잔여수명   4~7주      [중앙값 5.5주]
  신뢰도     ●●○  보통
  권장       다음 정비 창에 베어링 교체 검토
```

범위를 "4~7주"처럼 **반올림한 두 숫자**로 주는 게 핵심입니다. "38.2일"이라고 쓰면 소수점 한 자리가 주는 정밀함 때문에 사람들이 그 숫자를 믿습니다. 애초에 반올림해서 내면 "대략 그 정도"라는 메시지가 숫자 자체에 담깁니다.

> 💡 **실무 팁**: 세 가지를 모두 만들지 말고 **화면의 의사결정 단계로 역산**하세요. 개요(스캔) → 그라데이션, 분석(계획) → 팬 차트, 현장(실행) → 배지. 같은 예측 결과 테이블에서 세 가지 뷰가 나오는 구조로 설계하면 백엔드는 하나면 됩니다.

### 2.4 쓰지 말아야 할 표현

- **오차 막대(error bar)** — 가장 흔하게 쓰이지만 캡 때문에 경계가 강하게 읽혀 과신을 키웁니다. 그리고 트윈처럼 3D 공간에 겹쳐 놓으면 원근 때문에 길이가 왜곡됩니다.
- **밴드 없는 단일 선** — 두말할 것 없이 최악입니다. 운영자는 모델을 시계처럼 믿게 됩니다.
- **색상만으로 신뢰도 표현** — 빨강/노랑/초록은 보통 "설비 상태"에 이미 쓰고 있습니다. 여기에 신뢰도까지 색으로 올리면 두 축이 충돌합니다. 신뢰도는 **채도·투명도·점선 여부** 같은 다른 채널에 실으세요.

---

## 3. Unity 트윈에 밴드 올리기

Day 21~23에서 만든 대시보드 오버레이 위에 예측 밴드를 올립니다. 먼저 백엔드에서 내려오는 페이로드를 정의합니다.

```json
{
  "assetId": "PUMP-07",
  "ts": "2026-12-15T09:00:00Z",
  "modelVersion": "rul-cqr-2026.11",
  "horizonDays": [7, 14, 21, 28, 35, 42, 49, 56],
  "p50": [92, 85, 78, 70, 61, 52, 41, 29],
  "p10": [84, 73, 62, 50, 37, 24, 11, 0],
  "p90": [97, 94, 90, 86, 81, 75, 68, 60],
  "confidence": "medium",
  "confidenceReason": "최근 7일 운전 조건이 학습 분포 경계 (노벨티 p97)"
}
```

`confidence`와 `confidenceReason`을 **모델이 직접 문자열로 내려주는 것**이 중요합니다. Unity 쪽에서 임계값을 다시 판정하게 만들면 모델을 재학습할 때마다 클라이언트를 같이 고쳐야 합니다.

### 3.1 팬 차트 메시 생성

3D 공간에 띄우는 월드 스페이스 차트라면 밴드는 `Mesh`로, 중앙선은 `LineRenderer`로 그리는 조합이 가장 단순합니다.

```csharp
using System.Linq;
using UnityEngine;

[RequireComponent(typeof(MeshFilter), typeof(MeshRenderer))]
public class ForecastBand : MonoBehaviour
{
    [SerializeField] private LineRenderer medianLine;
    [SerializeField] private float width = 4f;   // 시간축 길이(월드 단위)
    [SerializeField] private float height = 1.5f;

    private readonly Mesh bandMesh = new Mesh { name = "ForecastBand" };

    private void Awake() => GetComponent<MeshFilter>().mesh = bandMesh;

    /// <summary>lower/upper는 0~1로 정규화된 값. 길이가 같아야 한다.</summary>
    public void Render(float[] lower, float[] upper, float[] median)
    {
        int n = lower.Length;
        var verts = new Vector3[n * 2];
        var tris = new int[(n - 1) * 6];

        for (int i = 0; i < n; i++)
        {
            float x = width * i / (n - 1);
            verts[i * 2] = new Vector3(x, lower[i] * height, 0f);
            verts[i * 2 + 1] = new Vector3(x, upper[i] * height, 0f);
        }

        for (int i = 0, t = 0; i < n - 1; i++)
        {
            int b = i * 2;
            tris[t++] = b; tris[t++] = b + 1; tris[t++] = b + 2;
            tris[t++] = b + 1; tris[t++] = b + 3; tris[t++] = b + 2;
        }

        bandMesh.Clear();
        bandMesh.vertices = verts;
        bandMesh.triangles = tris;
        bandMesh.RecalculateBounds();

        medianLine.positionCount = n;
        medianLine.SetPositions(
            median.Select((v, i) => new Vector3(width * i / (n - 1), v * height, 0f)).ToArray());
    }
}
```

밴드 머티리얼에는 **x축(시간)을 따라 알파가 떨어지는 셰이더**를 물립니다. 미래로 갈수록 옅어지게 만들면 2.2에서 말한 "경계 없는 표현"을 메시 하나로 얻을 수 있습니다. URP Shader Graph에서 UV.x를 알파에 곱하는 노드 하나면 끝입니다.

여러 겹(50/80/95%)을 그리고 싶다면 이 컴포넌트를 세 개 쌓고 머티리얼 알파를 0.35 / 0.22 / 0.12 정도로 주면 됩니다. 렌더 큐를 Transparent로 두고 `ZWrite Off`로 설정하는 것을 잊지 마세요 — 안 그러면 겹친 밴드끼리 서로를 가립니다.

### 3.2 신뢰도에 따라 화면을 바꾸기

여기가 이번 회차에서 가장 실질적인 부분입니다. **신뢰도가 낮을 때 화면이 그대로면 아무 의미가 없습니다.**

```csharp
public enum ConfidenceTier { High, Medium, Low }

public class ForecastPanel : MonoBehaviour
{
    [SerializeField] private UnityEngine.UI.Text valueLabel;
    [SerializeField] private UnityEngine.UI.Text rangeLabel;
    [SerializeField] private CanvasGroup bandGroup;
    [SerializeField] private GameObject reasonBadge;

    public void Apply(ForecastPayload p)
    {
        var tier = ParseTier(p.confidence);

        switch (tier)
        {
            case ConfidenceTier.High:
                valueLabel.text = $"{p.P50Days():0}일";
                rangeLabel.text = $"{p.P10Days():0}~{p.P90Days():0}일";
                bandGroup.alpha = 1f;
                reasonBadge.SetActive(false);
                break;

            case ConfidenceTier.Medium:
                // 점 추정을 지우고 범위만 남긴다 — 주차 단위로 반올림
                valueLabel.text = "—";
                rangeLabel.text = $"약 {p.P10Days() / 7f:0}~{p.P90Days() / 7f:0}주";
                bandGroup.alpha = 0.55f;
                reasonBadge.SetActive(true);
                break;

            case ConfidenceTier.Low:
                valueLabel.text = "예측 보류";
                rangeLabel.text = p.confidenceReason;
                bandGroup.alpha = 0f;
                reasonBadge.SetActive(true);
                break;
        }
    }

    private static ConfidenceTier ParseTier(string s) => s switch
    {
        "high" => ConfidenceTier.High,
        "low" => ConfidenceTier.Low,
        _ => ConfidenceTier.Medium,
    };
}
```

`Medium`에서 **점 추정을 아예 지우는 것**이 설계의 핵심입니다. 숫자가 화면에 있는 한 사람은 그 숫자를 읽고 기억합니다. 옆에 "신뢰도 보통"이라고 작게 써 놓아도 소용없습니다. 보여주고 싶지 않은 정밀도라면 렌더링하지 마세요.

`Low`에서 사유 문자열을 그대로 노출하는 것도 의도적입니다. "예측 보류"만 뜨면 운영자는 시스템이 고장 난 줄 알고 신뢰를 잃습니다. "최근 운전 조건이 학습 범위 밖"이라고 쓰여 있으면 오히려 **모델이 자기 한계를 안다**는 신호가 되어 전체 시스템에 대한 신뢰가 올라갑니다.

> 💡 **실무 팁**: 경보(Day 23)와 예측을 같은 시각 언어로 그리지 마세요. 경보는 **일어난 사실**이고 예측은 **일어날 가능성**입니다. 단순하면서 잘 통하는 규칙은 경보는 실선·채워진 아이콘, 예측은 점선·외곽선 아이콘으로 통일하는 것입니다. 운영자가 설명 없이도 둘을 구분하게 됩니다.

---

## 4. 구간을 보여준 뒤에 해야 할 일 — 캘리브레이션 추적

밴드를 화면에 올렸다면 **그 밴드가 실제로 맞는지 계속 재야 할 의무**가 생깁니다. 90% 구간이라고 그려 놓고 실제 커버리지가 60%라면, 그 화면은 정보가 아니라 거짓말입니다.

운영 중 추적해야 할 최소 지표는 두 개입니다.

- **경험적 커버리지**: 최근 N건의 실제 결과 중 예측 구간 안에 들어온 비율. 목표치(0.9)에서 ±0.05를 벗어나면 재보정 신호.
- **평균 구간 폭**: 커버리지만 보면 "구간을 무한히 넓히면 100% 달성"이라는 함정에 빠집니다. 커버리지를 유지하면서 폭이 좁아야 유용한 모델입니다.

```python
def coverage_report(y_true, lo, hi, target=0.9):
    inside = (y_true >= lo) & (y_true <= hi)
    cov = float(inside.mean())
    return {
        "coverage": cov,
        "target": target,
        "mean_width": float((hi - lo).mean()),
        "needs_recalibration": abs(cov - target) > 0.05,
    }
```

이 리포트를 Day 31에서 만든 예측 결과 테이블 위에 주간 배치로 돌려 두면, Day 39에서 다룰 모델 드리프트 감시의 절반이 이미 갖춰집니다. 커버리지가 떨어지는 것은 보통 **모델이 틀려서가 아니라 설비나 운전 조건이 바뀌어서**이고, 이 신호가 드리프트의 가장 이른 징후인 경우가 많습니다.

마지막으로, 예측 결과 테이블에는 `confidence`와 `confidenceReason`도 같이 적재하세요. 몇 달 뒤 "왜 그때 화면에 숫자가 안 떴나"는 질문이 반드시 들어옵니다.

---

## 📝 핵심 요약

1. 밴드를 그리기 전에 우연적 불확실성(설비 고유 편차)과 인식적 불확실성(학습 분포 밖)을 분리한다. 전자는 "보수적으로 계획하라", 후자는 "쓰지 말라"로 행동이 정반대다.
2. 분위수 회귀는 커버리지를 보장하지 않는다. 컨포멀 보정(CQR)으로 `q_hat`을 구해 구간을 넓히면 목표 커버리지가 보장되고, `q_hat`의 크기 자체가 원래 모델의 과신 정도를 말해 준다.
3. 표현은 화면의 의사결정 단계로 역산한다 — 개요는 그라데이션, 계획은 겹쳐 쌓은 팬 차트, 현장은 반올림한 범위 배지. 오차 막대와 밴드 없는 단일 선은 과신을 키우므로 피한다.
4. 신뢰도 등급은 모델이 문자열로 내려주고 클라이언트는 판정하지 않는다. 등급이 떨어지면 점 추정 숫자를 **지우고** 범위만 남기며, 최하 등급에서는 사유를 노출해 "모델이 자기 한계를 안다"는 신호를 준다.
5. 밴드를 화면에 올린 순간부터 경험적 커버리지와 평균 구간 폭을 함께 추적할 의무가 생긴다. 커버리지 하락은 모델 드리프트의 가장 이른 징후다.

---

## 🔗 참고 자료

- [scikit-learn — Prediction Intervals for Gradient Boosting Regression](https://scikit-learn.org/stable/auto_examples/ensemble/plot_gradient_boosting_quantile.html)
- [MAPIE — 컨포멀 예측으로 예측 구간 만들기](https://mapie.readthedocs.io/en/stable/)
- [Unity Manual — Line Renderer component](https://docs.unity3d.com/Manual/class-LineRenderer.html)
- [Unity Manual — UI Toolkit](https://docs.unity3d.com/Manual/UIElements.html)

---

*⬅️ 이전: [Day 31 — 잔여수명(RUL) 예측: 모델과 평가 지표](../day-31/)  |  다음: [Day 33 — LLM을 붙인 트윈: 자연어로 설비 상태 질의하기](../day-33/) ➡️*
