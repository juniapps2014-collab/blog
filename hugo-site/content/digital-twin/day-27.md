---
title: "Day 27 — What-if 시나리오 실행과 결과 비교"
date: 2026-12-10
weight: 27
---

> **Phase 5: 시뮬레이션과 물리** | 예상 학습 시간: 35분

---

## 🎯 학습 목표

- 현장의 막연한 질문을 **베이스라인 + 델타**로 된 실행 가능한 시나리오 명세로 바꿀 수 있다
- 공통 난수(CRN)와 쌍체 비교로 **난수 노이즈와 진짜 개선 효과를 구분**할 수 있다
- 시나리오가 수십 개로 늘어날 때 LHS·민감도 분석으로 **돌릴 조합을 추려내고**, 결과를 트윈 화면에서 비교 가능한 형태로 올릴 수 있다

---

## 1. "버퍼 늘리면 좋아져요?"를 실행 가능한 질문으로 바꾸기

Day 26에서 라인 모델을 만들고 병목을 찾았습니다. 그 결과를 들고 가면 현장에서 돌아오는 질문은 항상 이런 모양입니다.

- "가공기 한 대 더 넣으면 얼마나 늘어요?"
- "가공–검사 사이 버퍼를 3에서 8로 키우면요?"
- "야간에 인원 한 명 빼도 됩니까?"
- "주문이 20% 더 들어와도 소화돼요?"

이 질문들은 그대로는 실행할 수 없습니다. 시뮬레이터에 넣으려면 **어떤 파라미터를, 어떤 값으로, 무엇과 비교해서** 바꾸는지가 명시돼야 합니다. What-if 분석의 실무적 정의는 이렇습니다.

> **시나리오 = 베이스라인 모델 + 명시적 파라미터 델타 집합 + 비교할 KPI 집합**

세 가지가 전부 필요합니다. 하나라도 빠지면 흔한 실패로 이어집니다.

| 빠진 것 | 실패 모습 |
|---|---|
| 베이스라인 | "20% 좋아졌다"는 말의 기준이 매번 달라져 회의에서 숫자 싸움이 난다 |
| 명시적 델타 | 모델 코드를 직접 고쳐 돌려버려서 나중에 재현이 안 된다 |
| KPI 집합 | 산출량만 보고 승인했는데 리드타임과 WIP이 같이 폭증한다 |

특히 세 번째가 위험합니다. 버퍼를 키우면 산출량은 거의 항상 올라갑니다. 대신 **WIP과 리드타임도 같이 올라갑니다.** 리틀의 법칙상 피할 수 없는 거래입니다. KPI를 하나만 보고 결정하면 트윈이 잘못된 의사결정을 자신 있게 뒷받침하는 도구가 됩니다.

> 💡 **실무 팁**: 시나리오 명세를 받을 때 "무엇을 바꾸나"보다 **"무엇이 나빠져도 괜찮은가"**를 먼저 물어보세요. 수용 가능한 악화 범위(예: 리드타임 +10% 이내)가 정해져야 비교 결과를 판정할 수 있습니다. 이걸 안 정하면 모든 시나리오가 "검토 필요"로 끝납니다.

---

## 2. 시나리오를 데이터로 선언하기

가장 먼저 고쳐야 할 습관은 **모델 코드를 복사해서 숫자를 바꾸는 것**입니다. 시나리오 세 개가 네 개가 되고, 2주 뒤에 "그때 버퍼 8짜리 결과 다시 보여주세요"라는 요청이 오면 어떤 파일이 그거였는지 아무도 모릅니다.

시나리오는 **모델 바깥의 데이터**여야 합니다. 베이스라인 설정과 델타를 분리하고, 실행 하네스가 둘을 합쳐 모델에 주입하는 구조로 갑니다.

```python
import copy
from dataclasses import dataclass, field

BASELINE = {
    "stations": {
        "투입": {"mean": 8.0,  "cv": 0.10, "out_cap": 5, "count": 1},
        "가공": {"mean": 14.0, "cv": 0.25, "out_cap": 3, "count": 1},
        "검사": {"mean": 11.0, "cv": 0.35, "out_cap": 5, "count": 1},
        "포장": {"mean": 9.0,  "cv": 0.15, "out_cap": 0, "count": 1},
    },
    "shift_sec": 8 * 3600,
    "demand_rate": 1.0,
}


@dataclass
class Scenario:
    name: str
    deltas: dict = field(default_factory=dict)   # "점(.) 경로" → 값
    note: str = ""

    def apply(self, base):
        cfg = copy.deepcopy(base)
        for path, value in self.deltas.items():
            node = cfg
            *parents, leaf = path.split(".")
            for key in parents:
                node = node[key]
            if leaf not in node:                  # 오타를 조용히 넘기지 않는다
                raise KeyError(f"없는 파라미터: {path}")
            node[leaf] = value
        return cfg


SCENARIOS = [
    Scenario("S0_베이스라인", {}),
    Scenario("S1_가공버퍼8",   {"stations.가공.out_cap": 8}),
    Scenario("S2_가공2대",     {"stations.가공.count": 2}, note="설비 투자 3.2억"),
    Scenario("S3_검사변동개선", {"stations.검사.cv": 0.15}, note="작업 표준화"),
    Scenario("S4_수요120%",    {"demand_rate": 1.2}, note="스트레스 테스트"),
]
```

이 구조가 주는 것은 단순히 정리정돈이 아닙니다.

- **재현성**: 시나리오 하나가 딕셔너리 한 줄이라 결과 리포트에 그대로 박아 넣을 수 있습니다. 두 달 뒤에도 같은 결과가 나옵니다.
- **오타 차단**: `apply()`에서 존재하지 않는 경로를 예외로 던집니다. 이게 없으면 `out_capacity`라고 잘못 쓴 시나리오가 **베이스라인과 똑같은 결과를 내면서 "효과 없음"으로 보고**됩니다. 실제로 자주 당하는 버그입니다.
- **조합 가능**: `S1.deltas | S3.deltas`로 복합 시나리오를 만들 수 있습니다. 뒤에서 상호작용을 볼 때 필요합니다.

> 💡 **실무 팁**: `note` 필드처럼 **비용·제약 정보를 시나리오에 같이 달아 두세요.** 시뮬레이션 결과가 "+180개/교대"로 나와도 투자비 3.2억과 나란히 놓이지 않으면 의사결정 자료가 되지 못합니다. 산출량 증가분을 단위 마진으로 환산해 회수 기간까지 같이 내면 회의가 훨씬 빨리 끝납니다.

---

## 3. 노이즈와 효과를 구분하기 — 공통 난수와 쌍체 비교

여기가 What-if 분석에서 가장 많이 틀리는 지점입니다.

Day 26에서 봤듯 DES는 난수 기반이라 같은 설정으로 돌려도 매번 다른 숫자가 나옵니다. 베이스라인 30회 평균이 1,842개, 시나리오 30회 평균이 1,869개라면 "+27개 개선"이라고 말하고 싶어지지만, **복제 간 표준편차가 60개라면 저 차이는 그냥 난수**일 가능성이 큽니다.

### 공통 난수(CRN, Common Random Numbers)

해결책의 절반은 비교 설계에 있습니다. 두 시나리오를 돌릴 때 **같은 복제 번호에는 같은 시드를 쓰는 것**입니다.

```python
import numpy as np

def run(cfg, seed):
    rng = np.random.default_rng(seed)
    return simulate_line(cfg, rng)        # {"throughput":…, "lead_time":…, "wip":…}

REPS = 30
SEEDS = [10_000 + i for i in range(REPS)]   # ← 모든 시나리오가 공유

results = {}
for sc in SCENARIOS:
    cfg = sc.apply(BASELINE)
    results[sc.name] = [run(cfg, s) for s in SEEDS]   # 복제 i는 어디서나 seed i
```

이렇게 하면 복제 `i`에서 **고장 타이밍·공정시간 변동이 두 시나리오에서 동일하게** 재생됩니다. 두 결과의 차이에서 "운이 나빴던 날이냐"는 요인이 상당 부분 상쇄되고, 설정 변경의 순수 효과만 남습니다. 난수 생성기를 전역 하나로 쓰지 말고 [`np.random.default_rng(seed)`](https://numpy.org/doc/stable/reference/random/generator.html)로 **시나리오마다 새로 만들어 넘기는 것**이 CRN의 전제 조건입니다.

CRN이 완벽하게 동작하려면 난수 소비 순서까지 같아야 하는데, 설비를 한 대 추가하는 시나리오처럼 **구조가 바뀌면 순서가 어긋납니다.** 이때는 난수 스트림을 용도별로 분리해 두면 동기화가 많이 유지됩니다.

```python
ss = np.random.SeedSequence(seed)
rng_proc, rng_fail, rng_arrival = [np.random.default_rng(s) for s in ss.spawn(3)]
```

공정시간용·고장용·투입용 스트림을 나눠 두면, 설비를 추가해 공정시간 난수를 더 뽑더라도 **고장과 투입 패턴은 그대로** 유지됩니다.

### 쌍체 비교로 판정하기

CRN을 썼으면 비교도 쌍으로 해야 합니다. 복제별 차이 `d_i = 시나리오_i − 베이스라인_i`를 구해 그 평균과 신뢰구간을 보는 방식입니다.

```python
from scipy import stats

def compare(base, cand, kpi="throughput"):
    b = np.array([r[kpi] for r in base])
    c = np.array([r[kpi] for r in cand])
    d = c - b                                     # 쌍체 차이
    n = len(d)
    se = d.std(ddof=1) / np.sqrt(n)
    half = stats.t.ppf(0.975, n - 1) * se
    t, p = stats.ttest_rel(c, b)
    return {
        "mean_diff": d.mean(),
        "ci95": (d.mean() - half, d.mean() + half),
        "p": p,
        "significant": (d.mean() - half) * (d.mean() + half) > 0,   # 0을 안 품으면 유의
    }
```

[`scipy.stats.ttest_rel`](https://docs.scipy.org/doc/scipy/reference/generated/scipy.stats.ttest_rel.html)은 쌍을 이룬 두 표본의 평균 차이를 검정합니다. CRN으로 짝을 지었으니 독립 표본 검정(`ttest_ind`)이 아니라 **이쪽을 써야** 상관을 활용해 검정력을 얻습니다. 실무에서 보고할 때는 p값보다 **신뢰구간이 훨씬 유용합니다.**

```
S1_가공버퍼8      +24개/교대  CI95 [ -9, +57]   → 0을 품음, 효과 불확실
S2_가공2대       +318개/교대  CI95 [+291, +345] → 명확한 개선
S3_검사변동개선    +96개/교대  CI95 [+71, +121]  → 개선, 투자 거의 없음
```

S1을 "효과 없음"이 아니라 **"이 복제 수로는 판정 불가"**로 읽어야 한다는 점이 중요합니다. 구간이 0을 품으면 선택지는 둘입니다 — 복제를 늘려 구간을 좁히거나, 애초에 의사결정 임계치(예: +50개 이상이어야 의미 있음)보다 작으니 더 볼 필요 없다고 결론짓거나.

> 💡 **실무 팁**: 보고서에 평균만 쓰지 마세요. "복제 30회, CRN 적용, 95% 신뢰구간 [+291, +345]"처럼 **복제 수·CRN 여부·구간**을 세트로 적는 습관을 들이면, 나중에 실적이 예측과 어긋났을 때 모델이 틀린 건지 운이 나빴던 건지 되짚을 수 있습니다.

---

## 4. 시나리오가 많아질 때 — 표본 설계와 민감도

파라미터 5개를 각각 4수준씩 보려면 완전 요인 설계로는 1,024조합이고, 조합마다 30복제면 3만 번 실행입니다. 라인 모델 한 번이 0.5초라도 4시간이 넘습니다. 전수 탐색은 금방 한계에 부딪힙니다.

### 연속 파라미터는 라틴 하이퍼큐브로

버퍼 용량, 공정시간, 수요율처럼 연속적인 축은 격자로 자르지 말고 **공간을 고르게 덮는 표본**을 뽑는 편이 훨씬 효율적입니다.

```python
from scipy.stats import qmc

bounds = {                       # (최소, 최대)
    "stations.가공.out_cap": (3, 15),
    "stations.검사.out_cap": (3, 15),
    "stations.가공.cv":      (0.10, 0.35),
    "demand_rate":           (0.9, 1.3),
}

sampler = qmc.LatinHypercube(d=len(bounds), seed=7)
raw = sampler.random(n=60)                       # 60점이면 4차원을 꽤 덮는다
lo = [b[0] for b in bounds.values()]
hi = [b[1] for b in bounds.values()]
pts = qmc.scale(raw, lo, hi)

sweep = []
for k, p in enumerate(pts):
    deltas = {}
    for (path, _), v in zip(bounds.items(), p):
        deltas[path] = int(round(v)) if "out_cap" in path else float(v)
    sweep.append(Scenario(f"LHS_{k:02d}", deltas))
```

[`scipy.stats.qmc.LatinHypercube`](https://docs.scipy.org/doc/scipy/reference/generated/scipy.stats.qmc.LatinHypercube.html)는 각 축을 n등분해 구간마다 정확히 한 점씩 들어가도록 표본을 뽑습니다. 무작위 추출처럼 한쪽에 몰리지 않고, 격자처럼 조합 수가 폭발하지도 않습니다. 60점이면 4차원 반응면의 대략적인 모양을 보기에 충분하고, 흥미로운 영역을 찾은 뒤 그 주변만 촘촘히 다시 뽑으면 됩니다.

### 어떤 파라미터가 결과를 지배하는가

Day 26의 민감도 실험이 "한 번에 하나씩(OAT)" 방식이었다면, 여기서는 여러 파라미터를 동시에 흔들어 **상호작용까지** 봅니다. [SALib](https://salib.readthedocs.io/en/latest/user_guide/basics.html)이 Sobol·Morris 같은 전역 민감도 분석을 제공합니다.

```python
from SALib.sample import sobol as sobol_sample
from SALib.analyze import sobol as sobol_analyze

problem = {
    "num_vars": 4,
    "names": list(bounds.keys()),
    "bounds": [list(b) for b in bounds.values()],
}
X = sobol_sample.sample(problem, 256)                 # 표본 자동 생성
Y = np.array([mean_throughput(x) for x in X])         # 각 점을 복제 평균으로 평가
Si = sobol_analyze.analyze(problem, Y)

for name, s1, st in zip(problem["names"], Si["S1"], Si["ST"]):
    print(f"{name:26s} 주효과 {s1:5.2f}  총효과 {st:5.2f}")
```

읽는 법이 핵심입니다. `S1`(1차 지수)은 그 파라미터를 **혼자 바꿨을 때** 설명되는 산출량 분산의 비율이고, `ST`(총효과)는 **다른 파라미터와의 상호작용까지 포함한** 비율입니다.

- `ST ≈ S1` → 독립적으로 움직이는 파라미터. 따로 튜닝해도 됩니다.
- `ST ≫ S1` → **다른 파라미터와 얽혀 있습니다.** 버퍼만 키우는 건 의미 없고 공정시간 변동을 같이 줄여야 효과가 나는, 전형적인 패턴입니다.
- `ST ≈ 0` → 이 축은 고정해도 됩니다. 탐색 차원을 줄일 근거가 됩니다.

OAT 민감도만 돌리고 "버퍼는 효과 없음"으로 결론 내렸다가, 실제로는 변동 개선과 **같이 해야** 효과가 나는 경우를 놓치는 일이 흔합니다. 시나리오를 2–3개 결합한 복합 안을 반드시 후보에 넣으세요.

---

## 5. 결과를 비교 가능한 형태로 올리기

시나리오 수십 개의 결과를 운영자가 읽을 수 있게 만드는 것도 일입니다. 세 가지 형태가 실제로 잘 쓰입니다.

**① 비교 테이블 — 항상 베이스라인 대비 증감으로**

절댓값만 늘어놓은 표는 읽히지 않습니다. 기준 대비 변화율과 신뢰구간을 같이 보여주고, 악화된 KPI를 눈에 띄게 표시합니다.

| 시나리오 | 산출량 | 리드타임 | 평균 WIP | 판정 |
|---|---|---|---|---|
| S0 베이스라인 | 1,842개 | 41.2분 | 12.4개 | 기준 |
| S1 가공버퍼8 | +1.3% [-0.5, +3.1] | **+18.6%** | **+42%** | 보류 — 구간이 0 포함, 리드타임 악화 |
| S2 가공 2대 | +17.3% [+15.8, +18.7] | −9.4% | −3% | 채택 후보 — 투자비 검토 필요 |
| S3 검사 변동개선 | +5.2% [+3.9, +6.6] | −6.1% | −8% | **즉시 추진** — 투자 거의 없음 |
| S4 수요 120% | −0.2% [-2.0, +1.6] | **+64%** | **+71%** | 경고 — 처리는 되나 리드타임 붕괴 |

S4가 이 표의 가치를 잘 보여줍니다. 산출량만 봤다면 "수요 20% 증가 소화 가능"으로 결론 났겠지만, 리드타임 +64%는 납기 약속이 깨진다는 뜻입니다. **악화 KPI를 같은 표에 강제로 올리는 것**이 포맷의 핵심입니다.

**② 토네이도 차트 — 어떤 레버가 큰가**

각 파라미터를 범위 최소·최대로 움직였을 때의 KPI 변화폭을 가로 막대로 그리고, 폭이 큰 순서대로 위에서 아래로 정렬합니다. "무엇부터 손대야 하는가"에 대한 답이 한 장에 들어갑니다. 앞 절의 `ST` 값으로 정렬해도 비슷한 그림이 나옵니다.

**③ 트윈 씬 위의 시나리오 전환**

Day 26에서 만든 "사전계산 시나리오" 경로가 여기서 쓰입니다. 배치로 돌린 결과를 시나리오별 JSON으로 저장해 두고, 트윈 UI의 드롭다운으로 즉시 갈아 끼웁니다.

```csharp
// 시나리오 전환: 색·마커·수치 바인딩 소스만 교체한다
public void ApplyScenario(string scenarioId) {
    var r = scenarioCache[scenarioId];          // 사전계산된 결과
    foreach (var st in stations) {
        st.SetUtilization(r.Stations[st.Id]);   // 가동/기아/막힘 비율로 색칠
        st.SetBufferLevel(r.Buffers[st.Id]);
    }
    bottleneckMarker.MoveTo(r.BottleneckStation);
    deltaPanel.Show(r.Delta, r.Ci95);           // 베이스라인 대비 증감
    simulationBadge.SetActive(scenarioId != "S0");   // ← 예측값 표시
}
```

마지막 줄이 중요합니다. Day 26에서 정한 규칙 — **예측값과 실측을 화면에서 반드시 구분** — 이 What-if 화면에서 특히 지켜져야 합니다. 시나리오 뷰에서는 화면 전체에 "시뮬레이션 — S2 가공 2대" 같은 배너를 띄워 두세요. 운영자가 베이스라인 뷰로 돌아온 줄 알고 시나리오 수치를 실제 현황으로 읽는 사고가 생각보다 쉽게 일어납니다.

---

## 6. 일회성 분석이 아니라 운영 자산으로

What-if 분석의 결과물은 PPT 한 장이 아니라 **다시 돌릴 수 있는 시나리오 카탈로그**여야 합니다. 트윈이 살아 있는 시스템인 이상, 3개월 뒤 라인 조건이 바뀌면 같은 시나리오의 답도 바뀌기 때문입니다.

실행 기록에 최소한 이만큼은 남기세요.

| 항목 | 이유 |
|---|---|
| 시나리오 델타(원본 딕셔너리) | 재현의 전제 |
| 베이스라인 파라미터 스냅샷 + 추정에 쓴 데이터 기간 | 3개월 뒤 "그때와 조건이 다르다"를 증명 |
| 시드 목록·복제 수·워밍업 설정 | 숫자가 안 맞을 때 가장 먼저 의심할 곳 |
| 모델 코드 커밋 해시 | 모델이 바뀌었는지 판별 |
| KPI 결과와 신뢰구간 | 실적과 사후 비교 |

그리고 **채택한 시나리오는 사후 검증을 걸어 두세요.** S3를 실제로 적용했다면, 두 달 뒤 실제 산출량이 예측 구간 [+71, +121] 안에 들어왔는지 확인합니다. 들어왔다면 모델에 대한 신뢰가 쌓이고, 벗어났다면 모델의 어느 가정이 틀렸는지 찾을 기회입니다. 이 루프를 돌리지 않는 트윈은 Day 02의 성숙도 단계에서 **예측 단계에 머무르고 처방 단계로 넘어가지 못합니다.** 처방이란 "이걸 하세요"라고 말하는 것이고, 그 말에 책임을 지려면 지난 처방이 맞았는지에 대한 기록이 있어야 합니다.

내일(Day 28)은 시간축의 반대 방향을 다룹니다. 오늘은 "앞으로 이렇게 바꾸면"을 봤다면, 다음은 과거 데이터를 되감아 **그때 실제로 무슨 일이 있었는지** 재생하는 리플레이입니다. 두 기능은 같은 UI 축을 공유하므로 묶어서 설계해 두면 좋습니다.

---

## 📝 핵심 요약

1. 시나리오는 **베이스라인 + 명시적 델타 + KPI 집합** 셋이 다 있어야 성립한다. 모델 코드를 복사해 숫자만 바꾸면 재현도 비교도 불가능해진다.
2. 시나리오는 모델 바깥의 **데이터로 선언**하고, 존재하지 않는 파라미터 경로는 예외로 막는다. 오타난 델타는 "효과 없음"으로 위장해 보고된다.
3. 비교할 때는 **공통 난수(CRN)**로 복제별 시드를 공유하고 **쌍체 비교**로 판정한다. 평균 차이가 아니라 신뢰구간이 0을 품는지로 말해야 한다.
4. 파라미터가 많으면 전수 탐색 대신 **라틴 하이퍼큐브로 표본**을 뽑고, **Sobol 총효과(ST)**로 상호작용을 확인해 탐색 차원을 줄인다.
5. 결과는 항상 **베이스라인 대비 증감 + 악화된 KPI**를 같이 보여주고, 트윈 화면에서는 시나리오 뷰임을 배너로 명시한다. 채택한 시나리오는 사후 검증까지 돌려야 처방 단계로 간다.

---

## 🔗 참고 자료

- [SciPy — `stats.qmc.LatinHypercube`](https://docs.scipy.org/doc/scipy/reference/generated/scipy.stats.qmc.LatinHypercube.html) — 시나리오 공간을 고르게 덮는 표본 설계
- [SciPy — `stats.ttest_rel`](https://docs.scipy.org/doc/scipy/reference/generated/scipy.stats.ttest_rel.html) — CRN으로 짝지은 복제 결과의 쌍체 비교
- [SALib User Guide — Basics](https://salib.readthedocs.io/en/latest/user_guide/basics.html) — Sobol·Morris 전역 민감도 분석의 표본 생성과 지수 해석

---

*⬅️ 이전: [Day 26 — 이산사건 시뮬레이션(DES)으로 생산 라인 병목 찾기](../day-26/)  |  다음: [Day 28 — 리플레이: 과거 데이터로 시간을 되감는 트윈](../day-28/) ➡️*
