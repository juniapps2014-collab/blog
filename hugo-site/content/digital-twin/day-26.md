---
title: "Day 26 — 이산사건 시뮬레이션(DES)으로 생산 라인 병목 찾기"
date: 2026-12-09
weight: 26
---

> **Phase 5: 시뮬레이션과 물리** | 예상 학습 시간: 40분

---

## 🎯 학습 목표

- 이산사건 시뮬레이션의 3요소(**이벤트 캘린더·엔티티·자원**)로 생산 라인을 모델링할 수 있다
- Day 25에서 쌓은 **상태 이력에서 공정시간·고장 분포를 추정**해 시뮬레이션 파라미터로 넣을 수 있다
- 가동률만 보고 병목을 오판하지 않고, **기아(starving)·막힘(blocking)·대기열 추이**로 진짜 제약 공정을 찾아낼 수 있다

---

## 1. 왜 라인은 물리 엔진으로 풀 수 없는가

Day 24에서 물리 기반 모델과 데이터 기반 모델을 나눴습니다. 그런데 "이 라인의 시간당 생산량은 얼마인가"라는 질문은 둘 중 어느 쪽으로도 잘 풀리지 않습니다. 미분방정식을 세울 연속량이 없고, 과거 데이터를 회귀해봐야 **설비 배치를 바꾼 뒤의 생산량**은 예측하지 못하기 때문입니다.

라인의 거동은 전부 **점(point)에서 일어나는 사건**입니다.

- `t=12.4s` 1번 가공기가 작업을 끝냈다
- `t=12.4s` 완성품을 컨베이어에 올리려 했는데 버퍼가 꽉 찼다 → 막힘 시작
- `t=15.1s` 2번 검사기가 자재를 집어갔다 → 버퍼 한 칸 비었다 → 1번 막힘 해제

사건과 사건 사이의 시간에는 **상태가 전혀 변하지 않습니다.** 0.01초 단위로 돌릴 이유가 없습니다. 그래서 시간을 일정 간격으로 전진시키는 대신 **"다음 사건이 일어나는 시각으로 점프"**하는 방식을 씁니다. 이것이 이산사건 시뮬레이션(Discrete-Event Simulation, DES)이고, 시뮬레이션 시계를 사건 시각으로 끌고 가는 구조라서 8시간 교대 근무를 수백 밀리초에 돌릴 수 있습니다.

| | 연속 시뮬레이션 (Day 24) | 이산사건 시뮬레이션 (오늘) |
|---|---|---|
| 시간 전진 | 고정 Δt (예: 10ms) | 다음 이벤트 시각으로 점프 |
| 상태 | 실수 벡터 (수위, 온도) | 이산 (버퍼 재고 수, 설비 상태) |
| 답하는 질문 | "지금 압력이 얼마인가" | "하루에 몇 개 나오는가, 어디서 막히는가" |
| 핵심 수학 | 미분방정식 | 확률분포와 대기행렬 |

Unity의 물리 엔진은 전자이고, 오늘 만들 것은 후자입니다. 둘은 경쟁 관계가 아니라 **한 트윈 안에서 층을 나눠 공존**합니다. 설비 한 대 안쪽의 거동은 물리로, 설비 사이의 흐름은 DES로 봅니다.

---

## 2. DES의 3요소 — 캘린더, 엔티티, 자원

어떤 DES 엔진을 쓰든 내부 구조는 같습니다.

**① 이벤트 캘린더(Future Event List)**
`(시각, 콜백)` 쌍을 시각 순으로 정렬해 담은 우선순위 큐입니다. 루프는 단순합니다.

```
while 캘린더가 비어있지 않고 clock < 종료시각:
    (t, event) = 캘린더에서 가장 이른 것 꺼내기
    clock = t                 # ← 시간이 여기서 점프한다
    event 실행                # ← 실행 중 새 이벤트가 캘린더에 추가됨
```

시간이 뒤로 가지 않는다는 보장은 "항상 가장 이른 이벤트부터 꺼낸다"에서 나옵니다. 동일 시각 이벤트의 처리 순서는 엔진마다 다르니(삽입 순서 / 우선순위 필드), 결과가 미묘하게 달라질 수 있다는 점은 기억해 두세요.

**② 엔티티(Entity)**
라인을 흘러다니는 것입니다. 자재, 로트, 팔레트, AGV, 작업 지시. 엔티티는 상태(속성)를 갖고 **자원을 요청하며 이동**합니다.

**③ 자원(Resource)과 대기열(Queue)**
설비, 작업자, 버퍼, 공구처럼 **개수가 한정되어 경쟁이 발생하는 것**입니다. 자원이 없으면 엔티티는 대기열에서 기다립니다. 병목은 결국 "어떤 자원 앞에 줄이 길어지는가"의 문제입니다.

> 💡 **실무 팁**: 처음 모델을 만들 때 설비를 엔티티로, 자재를 자원으로 잡아버리는 실수가 흔합니다. 기준은 **"흐르는 것이 엔티티, 머무르며 점유당하는 것이 자원"**입니다. 자재가 설비를 점유하지, 설비가 자재를 점유하지 않습니다.

---

## 3. SimPy로 4공정 라인 모델링하기

Python의 [SimPy](https://simpy.readthedocs.io/en/latest/)는 제너레이터 기반 DES 프레임워크로, 캘린더를 직접 구현하지 않고 `yield`로 시간 경과와 자원 요청을 표현합니다. 투입 → 가공 → 검사 → 포장 4공정에 공정 간 버퍼를 둔 라인을 만들어 봅니다.

```python
import simpy
import numpy as np

rng = np.random.default_rng(42)

# (이름, 평균 공정시간[s], 변동계수, MTBF[s], MTTR[s], 뒤쪽 버퍼 용량)
STATIONS = [
    ("투입",  8.0, 0.10, 20000, 300, 5),
    ("가공", 14.0, 0.25,  6000, 600, 3),
    ("검사", 11.0, 0.35, 30000, 180, 5),
    ("포장",  9.0, 0.15, 15000, 240, 0),   # 0 = 라인 끝
]
SIM_TIME = 8 * 3600   # 8시간 교대


class Station:
    def __init__(self, env, name, mean, cv, mtbf, mttr, out_cap):
        self.env, self.name = env, name
        self.mean, self.cv = mean, cv
        self.mtbf, self.mttr = mtbf, mttr
        # 뒤쪽 버퍼: 용량이 있는 Store. 꽉 차면 put이 블로킹된다 = 막힘
        self.out = simpy.Store(env, capacity=out_cap) if out_cap else None
        self.src = None            # 앞 공정의 out 버퍼 (연결 시 주입)
        self.busy = self.starved = self.blocked = self.down = 0.0
        self.produced = 0
        self.broken = False

    def proc_time(self):
        # 로그정규: 공정시간은 음수가 될 수 없고 오른쪽 꼬리가 길다
        sigma = np.sqrt(np.log(1 + self.cv ** 2))
        mu = np.log(self.mean) - sigma ** 2 / 2
        return rng.lognormal(mu, sigma)

    def run(self):
        while True:
            # ── 자재 확보 (앞 공정이 비면 기아)
            if self.src is not None:
                t0 = self.env.now
                item = yield self.src.get()
                self.starved += self.env.now - t0
            else:
                item = {"id": self.produced}

            # ── 가공 (고장 나면 남은 시간만큼 이어서 수행)
            remaining = self.proc_time()
            while remaining > 1e-9:
                start = self.env.now
                try:
                    yield self.env.timeout(remaining)
                    self.busy += self.env.now - start
                    remaining = 0
                except simpy.Interrupt:
                    self.busy += self.env.now - start
                    remaining -= self.env.now - start
                    t0 = self.env.now
                    yield self.env.timeout(rng.exponential(self.mttr))
                    self.down += self.env.now - t0

            # ── 배출 (뒤쪽 버퍼가 꽉 차면 막힘)
            self.produced += 1
            if self.out is not None:
                t0 = self.env.now
                yield self.out.put(item)
                self.blocked += self.env.now - t0

    def failures(self, proc):
        while True:
            yield self.env.timeout(rng.exponential(self.mtbf))
            proc.interrupt()


def build(env):
    sts = [Station(env, *cfg) for cfg in STATIONS]
    for prev, cur in zip(sts, sts[1:]):
        cur.src = prev.out
    for s in sts:
        p = env.process(s.run())
        env.process(s.failures(p))
    return sts


env = simpy.Environment()
stations = build(env)
env.run(until=SIM_TIME)

print(f"{'공정':<6}{'생산':>6}{'가동%':>8}{'기아%':>8}{'막힘%':>8}{'고장%':>8}")
for s in stations:
    f = 100 / SIM_TIME
    print(f"{s.name:<6}{s.produced:>6}{s.busy*f:>8.1f}"
          f"{s.starved*f:>8.1f}{s.blocked*f:>8.1f}{s.down*f:>8.1f}")
```

모델의 핵심은 코드 길이가 아니라 **세 종류의 비가동 시간을 따로 센다**는 점입니다. `starved`(앞에서 자재가 안 옴), `blocked`(뒤가 꽉 참), `down`(내 고장). 이걸 구분하지 않고 "비가동 30%"로 뭉뚱그리면 다음 절의 진단이 불가능해집니다.

`simpy.Store(capacity=n)`의 `put`이 용량 초과 시 블로킹된다는 성질을 그대로 막힘 모델링에 쓰고 있는데, 이것이 SimPy 자원 모델의 가장 유용한 지점입니다. 자원의 종류와 선택 기준은 [Resources 가이드](https://simpy.readthedocs.io/en/latest/topical_guides/resources.html)에 정리돼 있습니다.

> 💡 **실무 팁**: 공정시간을 평균값 상수로 넣으면 대기열이 거의 생기지 않아 생산량이 과대평가됩니다. **변동이 병목을 만듭니다.** 분포를 모르겠으면 최소한 CV 0.2~0.3의 로그정규를 넣고 시작하세요. 상수(CV=0)로 돌린 DES는 엑셀 계산과 다를 바가 없습니다.

---

## 4. 파라미터는 트윈의 상태 이력에서 뽑는다

여기가 "그냥 시뮬레이션"과 "디지털 트윈의 시뮬레이션"이 갈리는 지점입니다. 위 코드의 `mean`, `cv`, `mtbf`, `mttr`를 컨설턴트의 감이나 설비 카탈로그 스펙으로 채우면 그 모델은 현실과 무관해집니다. 우리에겐 Day 25에서 만든 **설비 상태 머신의 전이 이력**이 있습니다.

상태 이력은 `(설비, 상태, 진입시각, 이탈시각)` 레코드의 나열이므로, 여기서 분포를 바로 추정할 수 있습니다.

| 시뮬레이션 파라미터 | 상태 이력에서 뽑는 법 |
|---|---|
| 공정시간 분포 | `Execute` 구간 길이 ÷ 그 구간의 생산 수량, 전체 샘플의 평균·CV |
| MTBF | 두 `Aborted`/`Held` 진입 사이의 `Execute` 누적 시간 평균 |
| MTTR | `Aborted` → `Idle` 복귀까지 걸린 시간 평균 |
| 기아/막힘 실측 | `Suspended` 구간을 원인 태그(앞/뒤)로 나눈 누적 시간 |

```python
import pandas as pd

hist = pd.read_parquet("state_history.parquet")   # equip, state, t_in, t_out
hist["dur"] = hist.t_out - hist.t_in

ex = hist[(hist.equip == "가공") & (hist.state == "Execute")]
cycle = ex.dur.sum() / ex.qty.sum()
cv = ex.eval("dur / qty").std() / cycle

fail = hist[(hist.equip == "가공") & (hist.state == "Aborted")]
mttr = fail.dur.mean()
mtbf = ex.dur.sum() / len(fail)
print(f"cycle={cycle:.2f}s  cv={cv:.2f}  mtbf={mtbf:.0f}s  mttr={mttr:.0f}s")
```

추정했으면 **검증(validation)**을 해야 합니다. 절차는 단순합니다.

1. 지난주 실제 가동 조건(교대 시간, 투입량)으로 시뮬레이션을 30회 돌린다
2. 시뮬레이션 생산량의 분포(평균 ± 95% 구간)를 구한다
3. 그 구간 안에 **실제 생산량**이 들어오는지 본다

들어오지 않으면 모델이 틀린 것이고, 보통 원인은 셋 중 하나입니다 — 빠뜨린 비가동(점심시간, 금형 교체, 품질 불량 재작업), 과소평가한 변동, 그리고 **버퍼 용량을 실제보다 크게 잡은 것**입니다. 한 번에 맞히려 하지 말고, 검증에 실패한 항목을 하나씩 모델에 추가하는 식으로 좁혀 가세요.

> 💡 **실무 팁**: DES는 난수 기반이므로 **한 번 돌린 결과는 아무 의미가 없습니다.** 시드를 바꿔 최소 20~30회 복제(replication)를 돌리고 평균과 신뢰구간으로 말하세요. 또 라인이 비어 있는 상태에서 시작하므로 초반 30~60분은 **워밍업 구간으로 버려야**(warm-up truncation) 정상 상태 지표가 나옵니다.

---

## 5. 병목은 가동률 1등이 아니다

여기가 오늘의 핵심입니다. 현장에서 병목을 찾을 때 가장 흔한 방법이 "가동률이 제일 높은 설비"를 꼽는 것인데, 이 방법은 **고장이 잦은 설비 앞에서 틀립니다.** 자주 멈추는 설비는 가동률이 낮게 찍히지만 라인 전체를 굶기는 주범일 수 있기 때문입니다.

쓸 만한 판별 기준 세 가지입니다.

**① 기아·막힘의 방향**
병목 공정은 **스스로 굶지도, 막히지도 않습니다.** 늘 일감이 있고 뒤는 늘 비어 있습니다. 그러니 `starved ≈ 0`이고 `blocked ≈ 0`인 공정을 찾으세요. 그리고 그 **앞쪽 공정은 막힘(blocked)이 크고, 뒤쪽 공정은 기아(starved)가 큽니다.** 이 "막힘↔기아 전환점"이 병목의 위치입니다.

```
투입   blocked 22%  ← 뒤가 꽉 참
가공   blocked  1%  starved  2%   ← ★ 전환점 = 병목
검사   starved 19%  ← 앞에서 안 옴
포장   starved 24%
```

**② 대기열 길이의 추세**
정상 상태라면 버퍼 재고는 일정 수준에서 진동해야 합니다. 어떤 버퍼의 재고가 **시간에 따라 단조 증가**한다면 그 버퍼 뒤 공정의 처리 능력이 투입을 못 따라간다는 뜻입니다. 시뮬레이션 중 버퍼 길이를 주기적으로 기록해 두고 추세선을 보세요([Monitoring 가이드](https://simpy.readthedocs.io/en/latest/topical_guides/monitoring.html) 참고).

**③ 민감도 실험 (가장 확실함)**
각 공정의 공정시간을 **한 번에 하나씩 5% 줄여** 돌려 보고, 라인 전체 산출량이 가장 많이 올라가는 공정을 찾습니다. 이건 추론이 아니라 측정이라 반박의 여지가 없고, "그 설비를 개선하면 얻는 것이 얼마인지"까지 숫자로 나옵니다.

```python
base = run_line(STATIONS, reps=30).mean()
for i, cfg in enumerate(STATIONS):
    mod = [list(c) for c in STATIONS]
    mod[i][1] *= 0.95                      # 해당 공정만 5% 빠르게
    gain = run_line(mod, reps=30).mean() - base
    print(f"{cfg[0]}: +{gain:.1f}개/교대  (탄력도 {gain/base/0.05:.2f})")
```

탄력도가 1에 가까우면 완전한 단일 병목, 0.3~0.6이면 **부하가 분산된 라인**이라 한 설비만 손봐서는 효과가 제한적이라는 뜻입니다. 그리고 병목을 개선하면 **병목은 사라지지 않고 다른 공정으로 이동**하므로, 개선안을 적용한 모델에서 민감도 실험을 다시 돌려야 다음 타깃이 나옵니다.

마지막으로 리틀의 법칙(`WIP = 처리율 × 체류시간`)을 검산에 쓰세요. 시뮬레이션이 보고한 평균 WIP, 산출량, 평균 리드타임 셋이 이 식을 만족하지 않으면 집계 로직에 버그가 있는 겁니다. 모델 디버깅에 생각보다 자주 걸립니다.

---

## 6. DES 결과를 트윈 화면으로 되돌리기

DES는 보통 Python 쪽에서 배치로 돌리고, Unity 트윈은 결과를 **표시**하는 역할을 맡는 게 현실적입니다. 매 프레임 DES를 돌릴 이유가 없기 때문입니다. 연결 방식은 셋 정도입니다.

| 방식 | 구조 | 쓰임 |
|---|---|---|
| 배치 리포트 | 야간에 전일 데이터로 재추정 + 시뮬레이션 → 결과 JSON | 매일 아침 병목 브리핑 |
| 온디맨드 | 트윈 UI에서 "지금 조건으로 돌려보기" → API 호출 → 수 초 뒤 결과 | 운전원 판단 지원 |
| 사전계산 시나리오 | 시나리오 N개를 미리 돌려 테이블로 저장 | 즉답이 필요한 What-if (Day 27) |

화면에 올릴 때는 숫자 테이블보다 **3D 모델 위에 직접 얹는 쪽**이 훨씬 잘 읽힙니다. 병목 공정 위에 마커를 띄우고, 각 공정의 색을 기아/막힘/가동 비율로 칠하고, 버퍼 위치에 현재 재고를 막대로 세우는 식입니다. Day 20에서 만든 데이터 바인딩 구조에 소스만 실시간 MQTT 대신 시뮬레이션 결과로 바꿔 끼우면 됩니다.

주의할 것은 **시뮬레이션 결과와 실측을 화면에서 반드시 구분**해야 한다는 점입니다. 색이나 아이콘으로 "이건 예측값"이라는 표시가 없으면, 운전원은 시뮬레이션의 병목 마커를 실제 알람으로 오해합니다. 예측값에는 점선 테두리나 반투명 처리 같은 일관된 시각 규칙을 정해 두세요 — Day 32에서 불확실성 표현을 다룰 때 다시 쓸 규칙입니다.

---

## 📝 핵심 요약

1. DES는 시간을 고정 간격이 아니라 **다음 이벤트 시각으로 점프**시킨다. 설비 내부 거동이 아니라 **설비 사이의 흐름**(생산량, 리드타임, 병목)을 묻는 질문에 쓴다.
2. 모델은 **이벤트 캘린더·엔티티·자원** 셋으로 구성된다. 흐르는 것이 엔티티, 점유당하는 것이 자원이다.
3. 비가동 시간은 반드시 **기아·막힘·고장**으로 쪼개서 집계해야 한다. 뭉뚱그리면 병목 진단이 불가능하다.
4. 파라미터(공정시간 분포, MTBF/MTTR)는 감이 아니라 **Day 25의 상태 이력에서 추정**하고, 과거 실적으로 검증한 뒤 쓴다. 복제 20~30회 + 워밍업 절삭은 필수다.
5. 병목은 가동률 1등이 아니라 **기아·막힘의 전환점**이며, 가장 확실한 판별은 공정시간을 하나씩 5% 줄여 보는 **민감도 실험**이다. 개선하면 병목은 사라지지 않고 이동한다.

---

## 🔗 참고 자료

- [SimPy Documentation](https://simpy.readthedocs.io/en/latest/) — 제너레이터 기반 DES 프레임워크 공식 문서
- [SimPy — Machine Shop 예제](https://simpy.readthedocs.io/en/latest/examples/machine_shop.html) — 고장·수리 인터럽트가 있는 설비 모델의 레퍼런스 구현
- [AWS IoT TwinMaker — What is TwinMaker](https://docs.aws.amazon.com/iot-twinmaker/latest/guide/what-is-twinmaker.html) — 시뮬레이션 결과를 트윈 씬에 연결하는 상용 플랫폼의 구성

---

*⬅️ 이전: [Day 25 — 상태 머신으로 설비 거동과 공정 표현하기](../day-25/)  |  다음: [Day 27 — What-if 시나리오 실행과 결과 비교](../day-27/) ➡️*
