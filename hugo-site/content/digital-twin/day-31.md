---
title: "Day 31 — 잔여수명(RUL) 예측: 모델과 평가 지표"
date: 2026-12-14
weight: 31
---

> **Phase 6: AI와 예지보전** | 예상 학습 시간: 40분

---

## 🎯 학습 목표

- RUL 문제를 라벨 생성 방식에 따라 run-to-failure 회귀·생존분석·건전성 지표 외삽 세 갈래로 구분하고, 보유 데이터에 맞는 접근을 고를 수 있다
- piecewise-linear RUL 라벨과 윈도우 분할이 왜 필요한지 설명하고, 시간 누수 없는 학습/검증 분할을 설계할 수 있다
- RMSE가 RUL 평가에 부적합한 이유를 이해하고, NASA 점수 함수·PH·α-λ 정확도로 모델을 판정할 수 있다

---

## 1. RUL은 "회귀 문제"가 아니라 "라벨 만들기 문제"다

Day 29~30에서 우리는 "지금 이상한가?"를 판정했습니다. RUL(Remaining Useful Life)은 질문이 한 단계 더 나갑니다 — **"언제 못 쓰게 되는가?"** 모델링 자체는 평범한 지도학습처럼 보이지만, 실무에서 RUL 프로젝트가 무너지는 지점은 거의 항상 모델이 아니라 **타깃 라벨**입니다.

생각해 보면 당연합니다. 학습에 쓸 "남은 수명 = 342시간" 같은 숫자는 센서가 측정해 주지 않습니다. 설비가 실제로 고장 나서 교체된 시점을 알아야만 역산할 수 있습니다. 그런데 잘 관리되는 공장일수록 설비는 고장 전에 교체됩니다. 즉 **데이터가 좋은 공장일수록 고장 라벨이 없습니다.** 이것이 RUL의 근본적인 역설입니다.

그래서 접근법은 보유한 라벨의 성격에 따라 세 갈래로 갈립니다.

| 접근 | 필요한 데이터 | 출력 | 현실적 적용처 |
| --- | --- | --- | --- |
| Run-to-failure 회귀 | 고장까지 완주한 이력 수십~수백 건 | 시간 단위 RUL 추정값 | 동일 모델 다수 보유(펌프 200대, 모터 플릿), 소모품 |
| 생존분석 (survival) | 일부만 고장, 나머지는 **중도절단(censored)** | 시점별 생존확률 곡선 | 교체 이력은 있으나 고장 이력이 드문 설비 |
| 건전성 지표(HI) 외삽 | 고장 라벨 없음, 열화 추세만 | 임계선 도달 예상 시점 | 데이터가 가장 흔한 경우 — 신규 도입 설비 |

> 💡 **실무 팁**: 첫 RUL 프로젝트를 "고장 데이터가 없어서" 포기하지 마세요. 세 번째 접근(HI 외삽)은 라벨이 전혀 없어도 시작할 수 있고, 운영하면서 쌓이는 교체 이력이 두 번째·첫 번째 접근으로 가는 사다리가 됩니다. 반대로 첫 번째부터 시도하면 보통 30건 남짓한 고장 이력으로 딥러닝을 돌리다 끝납니다.

중도절단을 "고장이 없었으니 버리자"고 처리하는 실수가 특히 비쌉니다. 2년을 멀쩡히 돌다가 예방정비로 교체된 베어링은 "수명 2년"이 아니라 "**적어도** 2년"이라는 정보입니다. 이 구간을 버리면 학습 데이터에 고장 난 개체만 남아 모델이 수명을 체계적으로 과소평가합니다. 생존분석은 바로 이 "적어도"를 수식으로 다루기 위한 도구입니다.

---

## 2. 열화를 하나의 축으로 압축하기 — 건전성 지표(HI)

Day 30에서 뽑은 특징은 보통 수십 개입니다. RMS, 첨도, BPFO 피크, 권선 온도, 전류 불평형… 이걸 그대로 RUL 모델에 넣으면 고장 이력 30건으로는 절대 학습되지 않습니다. 그래서 먼저 **1차원 건전성 지표**로 압축합니다.

실무에서 잘 동작하는 HI는 세 가지 성질을 만족해야 합니다.

- **단조성(monotonicity)**: 열화는 되돌아오지 않으므로 지표도 한 방향으로 움직여야 한다
- **추세성(trendability)**: 여러 개체에서 같은 모양의 궤적을 그려야 한다
- **예후성(prognosability)**: 고장 시점의 지표 값이 개체마다 비슷해야 한다 (고장 임계선이 하나로 그어진다)

가장 간단하면서 실제로 자주 쓰이는 방식은 **정상 구간 기준 마할라노비스 거리**입니다. 설비가 건강하던 초기 구간의 특징 분포를 기준으로, 현재 벡터가 얼마나 떨어졌는지를 하나의 숫자로 만듭니다.

```python
import numpy as np

class HealthIndex:
    """정상 베이스라인 대비 마할라노비스 거리로 HI를 만든다."""

    def __init__(self, baseline_features):
        # baseline_features: (n_samples, n_features), 설치 직후 건강 구간
        self.mu = baseline_features.mean(axis=0)
        cov = np.cov(baseline_features, rowvar=False)
        # 특징 간 상관이 높으면 공분산이 특이해지므로 리지 정규화
        cov += np.eye(cov.shape[0]) * 1e-6 * np.trace(cov) / cov.shape[0]
        self.inv_cov = np.linalg.inv(cov)

    def transform(self, X):
        d = X - self.mu
        return np.sqrt(np.einsum("ij,jk,ik->i", d, self.inv_cov, d))


def monotonicity(hi):
    """0~1. 1에 가까울수록 단조 증가. 특징 선별에 쓴다."""
    diff = np.diff(hi)
    return abs((diff > 0).sum() - (diff < 0).sum()) / len(diff)
```

`monotonicity()`로 후보 특징을 하나씩 점수 매겨 상위 5~10개만 HI 계산에 넣으면, 노이즈만 많고 열화와 무관한 특징이 걸러집니다. 이 단계에서 걸러지는 특징이 보통 절반이 넘습니다.

HI가 만들어지면 **라벨이 없어도** 할 일이 생깁니다. 최근 N일의 HI에 선형·지수 추세선을 적합해 고장 임계선 `HI_fail`과 만나는 지점을 외삽하면 그 자체가 1차 RUL 추정입니다. 조잡해 보이지만, 운영자에게 "이 펌프는 지금 추세면 6주 뒤 임계선"이라고 말할 수 있다는 것만으로 예지보전의 첫 단추는 끼워집니다.

---

## 3. 지도학습 RUL — 라벨 설계가 성능의 8할

고장까지 완주한 이력이 있다면 지도학습으로 넘어갑니다. 여기서 반드시 짚고 가야 할 설계 결정이 둘 있습니다.

### 3.1 piecewise-linear 라벨

가장 흔한 실수는 RUL 라벨을 전체 구간에 대해 선형으로 매기는 것입니다. 설치 직후 "RUL = 8,000시간", 10시간 뒤 "7,990시간"… 문제는 **초기 구간의 센서 데이터가 전부 똑같다**는 점입니다. 열화가 시작되지 않았으므로 8,000과 7,990을 구분할 물리적 근거가 없습니다. 모델은 구분할 수 없는 입력에 다른 정답을 강요받고, 그 모순을 평균으로 때우면서 전 구간 성능이 망가집니다.

그래서 표준 관행은 **상한을 두는 piecewise-linear 라벨**입니다. 열화가 감지되기 전까지는 라벨을 상수 `R_early`로 고정하고, 그 이후부터만 선형으로 감소시킵니다.

```python
def piecewise_rul(n_cycles, r_early=125):
    """사이클 인덱스 -> RUL 라벨. 초기 구간은 r_early로 clip."""
    rul = np.arange(n_cycles - 1, -1, -1, dtype=float)
    return np.minimum(rul, r_early)
```

`r_early`를 얼마로 둘지는 HI가 알려줍니다. HI가 정상 범위를 벗어나기 시작하는 평균 시점이 곧 "예측이 의미를 갖기 시작하는 지점"입니다. 감으로 125를 쓰지 말고 데이터에서 정하세요.

### 3.2 시간 누수 없는 분할

RUL 데이터는 한 개체(엔진 #17, 펌프 #3)에서 수천 개의 윈도우가 나옵니다. 이 윈도우들을 무작위로 섞어 train/test로 나누면, 거의 동일한 시점의 데이터가 양쪽에 들어가면서 테스트 RMSE가 비현실적으로 좋게 나옵니다. **분할은 반드시 개체 단위(group split)로** 해야 합니다.

```python
import numpy as np
from sklearn.ensemble import RandomForestRegressor
from sklearn.model_selection import GroupKFold

def make_windows(df, unit_col, feat_cols, window=30, r_early=125):
    """개체별 슬라이딩 윈도우 -> (X, y, groups)"""
    X, y, groups = [], [], []
    for unit, g in df.groupby(unit_col):
        g = g.sort_values("cycle")
        feats = g[feat_cols].to_numpy()
        rul = piecewise_rul(len(g), r_early)
        for i in range(window, len(g) + 1):
            w = feats[i - window:i]
            # 윈도우 요약: 마지막 값 + 평균 + 기울기 (추세 정보가 핵심)
            slope = np.polyfit(np.arange(window), w, 1)[0]
            X.append(np.concatenate([w[-1], w.mean(axis=0), slope]))
            y.append(rul[i - 1])
            groups.append(unit)
    return np.array(X), np.array(y), np.array(groups)


X, y, groups = make_windows(df, "unit_id", FEATURES)

cv = GroupKFold(n_splits=5)
for tr, te in cv.split(X, y, groups):
    model = RandomForestRegressor(n_estimators=300, min_samples_leaf=5, n_jobs=-1)
    model.fit(X[tr], y[tr])
    pred = model.predict(X[te])
    # 평가는 다음 절의 전용 지표로
```

윈도우 요약에 **기울기를 넣는 것**이 핵심입니다. "현재 RMS가 2.1"보다 "RMS가 지난 30 사이클 동안 사이클당 0.004씩 오르고 있다"가 남은 수명에 훨씬 직접적인 정보이기 때문입니다. 이 한 가지만으로 성능이 크게 달라지는 경우가 흔합니다.

모델 선택은 의외로 덜 중요합니다. 특징이 잘 설계되어 있으면 랜덤 포레스트나 그래디언트 부스팅이 LSTM과 비슷하거나 더 나은 경우가 많고, 학습이 몇 초에 끝나며 특징 중요도까지 읽힙니다. 개체 수가 수백 대 이상이고 원시 시계열을 그대로 쓰고 싶을 때만 딥러닝을 고려하세요.

---

## 4. RMSE로 평가하면 안 되는 이유와 대안 지표

RUL 모델을 RMSE로만 평가하면 치명적인 것을 놓칩니다. **과대예측(실제보다 길게 봄)과 과소예측(짧게 봄)의 비용이 전혀 다르기 때문입니다.** 남은 수명을 50시간 짧게 본 모델은 정비를 조금 일찍 부르지만, 50시간 길게 본 모델은 설비를 세웁니다. RMSE는 둘을 똑같이 2500으로 셉니다.

### 4.1 비대칭 점수 함수

PHM 대회에서 표준처럼 쓰이는 비대칭 지수 점수가 이 문제를 직접 다룹니다. 오차 `d = 예측 − 실제`일 때:

```python
def phm_score(y_true, y_pred, a_late=10.0, a_early=13.0):
    """과대예측(d>0)에 더 큰 벌점. 낮을수록 좋다."""
    d = y_pred - y_true
    return float(np.sum(np.where(
        d < 0,
        np.exp(-d / a_late) - 1,    # 일찍 봄: 완만한 벌점
        np.exp(d / a_early) - 1,    # 늦게 봄: 가파른 벌점
    )))
```

지수라는 점이 중요합니다. 작은 오차는 거의 무시되고 큰 오차 하나가 점수를 지배합니다. 실제 운영에서도 "평균적으로 10시간 틀리는 모델"보다 "대체로 정확한데 가끔 200시간 틀리는 모델"이 훨씬 위험하므로, 이 성질은 버그가 아니라 의도입니다. `a_early`/`a_late` 값은 현장의 실제 비용비로 바꿔 쓰세요 — 계획정비 비용과 비계획 정지 비용의 비율이 그 자리에 들어갈 숫자입니다.

### 4.2 α-λ 정확도와 예후 지평(PH)

RUL은 **시간에 따라 정확도가 달라지는** 예측입니다. 고장 100시간 전의 예측과 5시간 전의 예측을 하나의 숫자로 뭉개면 "언제부터 이 예측을 믿어도 되는가"라는 가장 중요한 질문에 답할 수 없습니다.

- **α-λ 정확도**: 수명의 λ 비율이 지난 시점에서 예측이 실제 RUL의 ±α% 안에 들어오는지 본다. 보통 α=0.2로 두고, λ=0.5·0.7·0.9 세 시점의 적중률을 각각 보고한다.
- **예후 지평(Prognostic Horizon, PH)**: 예측이 ±α 밴드 안에 **들어온 뒤 다시 나가지 않는** 최초 시점부터 고장까지의 시간. 이 값이 곧 "이 모델이 벌어주는 리드타임"이며, 정비 계획에 필요한 리드타임보다 짧으면 모델이 아무리 정확해도 쓸모가 없다.

```python
def alpha_lambda(y_true, y_pred, life, alpha=0.2, lam=0.5):
    """수명의 lam 지점에서 ±alpha 밴드 적중 여부"""
    idx = int(len(y_true) * lam)
    lo, hi = y_true[idx] * (1 - alpha), y_true[idx] * (1 + alpha)
    return lo <= y_pred[idx] <= hi


def prognostic_horizon(y_true, y_pred, alpha=0.2):
    """밴드에 안착한 시점부터 고장까지 남은 시간"""
    inside = np.abs(y_pred - y_true) <= alpha * y_true
    ph = 0
    for i in range(len(inside) - 1, -1, -1):
        if not inside[i]:
            break
        ph = y_true[i]
    return ph
```

> 💡 **실무 팁**: 보고서에 RMSE 한 줄만 쓰지 말고 **PH를 반드시 포함**하세요. "RMSE 18.4" 는 정비팀에게 아무 의미가 없지만 "고장 6주 전부터 ±20% 안에서 맞힙니다"는 곧바로 의사결정에 쓰입니다. 부품 조달 리드타임이 8주인 설비에 PH 6주짜리 모델을 붙이면, 모델은 정확한데 현장은 여전히 급하게 돌아갑니다.

### 4.3 점 추정이 아니라 구간으로

마지막으로, RUL은 본질적으로 불확실한 양입니다. "RUL = 340시간"이라는 점 추정은 운영자에게 실제보다 훨씬 강한 확신을 줍니다. 분위수 회귀(quantile regression)로 10/50/90 분위를 함께 내면 "보수적으로 보면 210시간, 중앙값 340시간" 같은 형태로 전달할 수 있습니다.

```python
from sklearn.ensemble import GradientBoostingRegressor

models = {
    q: GradientBoostingRegressor(loss="quantile", alpha=q).fit(X[tr], y[tr])
    for q in (0.1, 0.5, 0.9)
}
bands = {q: m.predict(X[te]) for q, m in models.items()}
```

정비 계획에 실제로 쓰이는 숫자는 중앙값이 아니라 **하위 분위수**인 경우가 많습니다. 보수적 추정으로 일정을 잡는 게 합리적이기 때문입니다. 이 구간을 화면에 어떻게 올릴지 — 불확실성을 어떻게 시각화해야 운영자가 과신하지도, 무시하지도 않는지 — 가 바로 다음 Day 32의 주제입니다.

---

## 5. 트윈 파이프라인에 올리기

학습된 RUL 모델을 Day 18~23에서 만든 Unity 트윈에 붙일 때는, 추론을 Unity 안에서 돌리지 않는 구조가 거의 항상 맞습니다. RUL 예측은 밀리초가 아니라 시간 단위로 갱신되는 값이기 때문입니다.

```
[특징 저장소(시계열 DB)]
        │  1시간마다 배치
        ▼
[RUL 추론 서비스] ──> [예측 결과 테이블: asset_id, ts, rul_p10/p50/p90, model_version]
        │
        ▼  MQTT retained 또는 REST
[Unity 트윈] ──> 설비 상세 패널의 "예상 잔여수명" 카드
```

여기서 `model_version`을 결과와 함께 저장하는 것을 빠뜨리지 마세요. 몇 달 뒤 "이 예측은 왜 틀렸나"를 되짚을 때 당시 어떤 모델이 어떤 특징으로 냈는지 알 수 없으면 분석이 불가능합니다. Day 39의 모델 드리프트 관리도 이 기록 위에서만 성립합니다.

MQTT로 보낼 때는 **retained 메시지**가 특히 잘 맞습니다. RUL은 1시간에 한 번만 갱신되므로, retained가 아니면 트윈을 켠 직후 최대 1시간 동안 "예상 잔여수명: --" 가 떠 있게 됩니다.

---

## 📝 핵심 요약

1. RUL 프로젝트의 난이도는 모델이 아니라 라벨에 있다. 보유 데이터에 따라 run-to-failure 회귀 / 생존분석 / HI 외삽 중에서 고르고, 고장 이력이 없다면 HI 외삽부터 시작한다.
2. 중도절단 이력("적어도 2년은 버텼다")을 버리면 모델이 수명을 체계적으로 과소평가한다. 생존분석은 이 정보를 살리기 위한 도구다.
3. 수십 개 특징은 단조성·추세성·예후성을 만족하는 1차원 건전성 지표로 압축한 뒤 쓴다. 정상 구간 기준 마할라노비스 거리가 가장 실용적인 출발점이다.
4. RUL 라벨은 반드시 piecewise-linear로 상한을 둔다. 열화 전 구간은 입력이 동일하므로 서로 다른 정답을 강요하면 전 구간 성능이 무너진다. 분할은 개체 단위 GroupKFold로 해야 시간 누수가 없다.
5. 평가에 RMSE만 쓰면 과대예측과 과소예측을 같은 비용으로 센다. 비대칭 점수 함수, α-λ 정확도, 그리고 "모델이 벌어주는 리드타임"인 예후 지평(PH)을 함께 보고한다.
6. 운영에서는 점 추정 대신 분위수 구간을 내고, 예측 결과를 `model_version`과 함께 테이블에 적재한 뒤 MQTT retained로 트윈에 흘린다.

---

## 🔗 참고 자료

- [scikit-learn — Metrics and scoring: quantifying the quality of predictions](https://scikit-learn.org/stable/modules/model_evaluation.html)
- [NASA Prognostics Center of Excellence — Data Set Repository (C-MAPSS 터보팬 등)](https://www.nasa.gov/intelligent-systems-division/discovery-and-systems-health/pcoe/pcoe-data-set-repository/)
- [lifelines — Python 생존분석 라이브러리 문서](https://lifelines.readthedocs.io/en/latest/)
- [XGBoost — Introduction to Boosted Trees](https://xgboost.readthedocs.io/en/stable/tutorials/model.html)

---

*⬅️ 이전: [Day 30 — 진동·전류 신호로 설비 고장 징후 잡기](../day-30/)  |  다음: [Day 32 — 예측을 화면에 올리기: 신뢰구간과 불확실성 표현](../day-32/) ➡️*
