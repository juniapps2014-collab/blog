---
title: "Day 28 — 리플레이: 과거 데이터로 시간을 되감는 트윈"
date: 2026-12-11
weight: 28
---

> **Phase 5: 시뮬레이션과 물리** | 예상 학습 시간: 35분

---

## 🎯 학습 목표

- 라이브 스트림과 과거 질의를 **하나의 시간 소스 추상화**로 묶어, 실시간·리플레이 모드를 같은 바인딩 코드로 돌릴 수 있다
- 시계열 DB에서 구간 데이터를 **창(window) 단위로 선인출**하고 보간해 1배속–60배속 재생을 끊김 없이 만들 수 있다
- 희소하게 들어오는 이벤트·상태 신호를 **마지막 값 유지(LOCF)** 규칙으로 복원해, 되감기 후에도 화면이 일관되게 보이도록 할 수 있다

---

## 1. 리플레이는 "예쁜 기능"이 아니라 트윈의 증거 기능이다

Day 27까지의 트윈은 시간축의 한쪽만 다뤘습니다. 현재(라이브)와 미래(What-if)입니다. 그런데 현장에서 트윈을 실제로 가장 많이 켜는 순간은 **사고가 난 다음 날 아침**입니다.

- "어제 14시 20분에 왜 라인이 섰나요?"
- "경보가 울리기 전 5분 동안 베어링 온도가 어떻게 움직였죠?"
- "그 시점에 밸브 상태가 열림이었는지 닫힘이었는지 확인됩니까?"

이 질문들은 차트로도 답할 수 있습니다. 실제로 많은 조직이 Grafana 대시보드로 해결합니다. 그렇다면 트윈이 뭘 더 하느냐 — **공간 맥락**입니다. "3번 가공기 스핀들 온도"가 차트에서는 선 하나지만, 트윈에서는 **그 설비가 라인의 어디에 있고, 상류에서 무엇이 밀려오고 있었고, 옆 설비는 그때 멈춰 있었는지**가 한 화면에 들어옵니다. 사람이 원인을 떠올리는 방식에 훨씬 가깝습니다.

그래서 리플레이는 데모용 장식이 아니라, Day 02에서 본 성숙도 사다리에서 **서술(descriptive) 단계를 제대로 완성하는 기능**입니다. 과거를 믿을 수 있게 되감지 못하는 트윈은 예측이 틀렸을 때 왜 틀렸는지 복기할 방법이 없습니다.

구현 관점에서 가장 중요한 원칙은 하나입니다.

> **리플레이는 별도 모드가 아니라, 시간 소스를 바꾼 같은 씬이어야 한다.**

라이브용 바인딩 코드와 리플레이용 바인딩 코드를 따로 만들면 두 화면이 서서히 달라집니다. 새 게이지를 추가할 때 한쪽만 고치고, 몇 달 뒤 "리플레이에서는 이 값이 안 보여요"라는 제보를 받게 됩니다. Day 20에서 만든 데이터 바인딩 계층은 **값이 어디서 왔는지 몰라야** 합니다.

---

## 2. 시간 소스 추상화 — 라이브와 리플레이를 같은 인터페이스로

핵심 설계는 "현재 시각"과 "현재 값"을 바인딩 계층에 공급하는 단일 인터페이스입니다.

```csharp
public interface ITwinClock {
    DateTime Now { get; }          // 트윈 기준 시각 (실시간이든 과거든)
    float    Speed { get; }        // 1.0 = 실시간, 0 = 일시정지, 30 = 30배속
    bool     IsLive { get; }
    event Action<DateTime> Ticked;
}

public interface ITwinDataSource {
    // 현재 트윈 시각 기준으로 해당 신호의 값을 돌려준다
    bool TryGetValue(string signalId, out Sample sample);
}

public readonly struct Sample {
    public readonly DateTime Time;
    public readonly double   Value;
    public readonly Quality  Quality;   // Good / Stale / NoData
}
```

라이브 구현은 Day 19에서 만든 MQTT 구독이 채우는 최신값 딕셔너리를 그대로 읽습니다. 리플레이 구현은 시계열 DB에서 가져온 구간 버퍼를 읽습니다. 바인딩 쪽 코드는 둘을 구분하지 않습니다.

```csharp
public class GaugeBinding : MonoBehaviour {
    [SerializeField] string signalId;
    [SerializeField] Gauge  gauge;

    void Update() {
        if (!Twin.Source.TryGetValue(signalId, out var s)) {
            gauge.SetNoData();
            return;
        }
        gauge.SetValue((float)s.Value);
        gauge.SetStale(s.Quality == Quality.Stale);
    }
}
```

`Quality`를 Sample에 넣어 둔 것이 실무적으로 중요합니다. 리플레이에서는 **데이터가 없는 구간**이 반드시 생깁니다. 센서가 점검 중이었거나, 게이트웨이가 끊겼거나, Day 11에서 설정한 변화량 기반 보고(report-by-exception) 때문에 애초에 값이 안 올라온 구간입니다. 이때 마지막 값을 그대로 보여주면 운영자는 **센서가 멀쩡히 동작 중이었다고 오해합니다.** "값 없음"과 "값이 안 변함"은 화면에서 반드시 달라야 합니다.

> 💡 **실무 팁**: 리플레이 중에는 화면 전체에 재생 시각과 배속을 띄운 **별도 색상의 배너**를 강제하세요. Day 27의 시나리오 배너와 같은 이유입니다. 리플레이 창을 띄워 둔 채 자리를 비웠다가 돌아온 사람이 과거 화면을 현재 상황으로 읽는 사고가 생각보다 자주 일어납니다. 경보 패널은 리플레이 모드에서 **소리와 팝업을 반드시 끄세요.**

---

## 3. 시계열 DB에서 구간을 가져오는 법

리플레이의 데이터 요구는 라이브와 성격이 완전히 다릅니다. 라이브는 "신호 200개의 최신값 1개씩"이고, 리플레이는 "신호 200개의 2시간치 전부"입니다. 후자를 순진하게 가져오면 수백만 포인트가 됩니다.

### 창 단위 선인출

전체 구간을 한 번에 로드하지 말고, **재생 위치 앞쪽 일정 구간만 미리 가져오는** 슬라이딩 윈도우 구조로 갑니다.

```csharp
class ReplayBuffer {
    const int WindowSeconds   = 300;   // 한 번에 5분치
    const int PrefetchAtRatio = 60;    // 남은 분량이 60% 아래면 다음 창 요청

    DateTime loadedUntil;
    Dictionary<string, List<Sample>> series = new();

    public void OnTick(DateTime now, float speed) {
        var remaining = (loadedUntil - now).TotalSeconds;
        var budget    = WindowSeconds * (PrefetchAtRatio / 100f);
        // 배속이 빠를수록 더 일찍 당겨와야 한다
        if (remaining < budget * Mathf.Max(1f, speed / 4f))
            RequestNextWindow(loadedUntil, loadedUntil.AddSeconds(WindowSeconds));
    }
}
```

배속을 선인출 임계치에 반영하는 부분을 빼먹기 쉽습니다. 1배속 기준으로 맞춰 두면 30배속에서는 5분치가 10초 만에 소진돼 매번 로딩에 걸립니다.

### 질의는 반드시 다운샘플링해서

화면에 올릴 게이지가 표현할 수 있는 해상도는 제한적입니다. 100ms 간격 원본을 전부 가져올 이유가 거의 없습니다. 시계열 DB의 집계 함수로 서버 쪽에서 줄여서 받습니다.

```sql
-- InfluxDB 3 / SQL 기준: 5분 구간을 1초 격자로
SELECT
  date_bin(INTERVAL '1 second', time) AS t,
  tag_asset,
  avg(value)  AS avg_v,
  min(value)  AS min_v,
  max(value)  AS max_v
FROM sensor_metrics
WHERE time >= '2026-12-10T14:15:00Z'
  AND time <  '2026-12-10T14:20:00Z'
  AND tag_line = 'L1'
GROUP BY 1, 2
ORDER BY t;
```

Flux를 쓰는 InfluxDB 2.x라면 [`aggregateWindow()`](https://docs.influxdata.com/flux/v0/stdlib/universe/aggregatewindow/)가 같은 역할을 합니다.

`avg`만 가져오지 않고 `min`·`max`를 같이 뽑는 이유가 있습니다. 1초 평균만 보면 **그 안에서 튄 스파이크가 사라집니다.** 진동이나 전류처럼 피크가 중요한 신호는 평균만으로 리플레이하면 "아무 일도 없었던 것처럼" 보입니다. 게이지는 평균으로 움직이되, 경보 판정과 트렌드 밴드는 min/max를 쓰는 식으로 나눠 씁니다.

> 💡 **실무 팁**: 리플레이 질의는 **배속에 따라 해상도를 바꾸세요.** 1배속은 1초 격자, 10배속은 5초, 60배속은 30초 격자면 화면 체감 차이는 거의 없는데 전송량은 수십 분의 일이 됩니다. 사람이 60배속으로 훑을 때는 세부 파형이 아니라 **덩어리진 변화**를 찾고 있습니다. 세부가 필요해지는 순간 사용자는 어차피 속도를 늦춥니다.

---

## 4. 샘플 사이를 채우기 — 보간이냐 유지냐

리플레이의 재생 루프는 "현재 트윈 시각"에 해당하는 값을 매 프레임 뽑아야 합니다. 그런데 샘플은 1초 간격이고 화면은 60fps입니다. 사이를 어떻게 채울지는 **신호의 종류에 따라 완전히 다릅니다.** 여기서 틀리면 리플레이가 실제와 다른 이야기를 합니다.

| 신호 종류 | 예 | 보간 규칙 |
|---|---|---|
| 연속 아날로그 | 온도, 압력, 유량 | 선형 보간 |
| 이산 상태 | 운전/정지/고장, 밸브 열림·닫힘 | **계단 유지(LOCF)** — 절대 보간 금지 |
| 누적 카운터 | 생산수량, 적산전력 | 계단 유지, 되감기 시 리셋 주의 |
| 이벤트 | 경보 발생·해제, 작업지시 | 시점에만 존재, 지속구간 별도 계산 |

```csharp
public bool TryGetValue(string signalId, out Sample result) {
    var list = series[signalId];
    int i = UpperBoundIndex(list, clock.Now);   // now 이하인 마지막 샘플

    if (i < 0) { result = Sample.NoData; return false; }

    var prev = list[i];
    // 샘플이 너무 오래됐으면 "값 없음"이 아니라 "오래된 값"으로 표시
    var age = (clock.Now - prev.Time).TotalSeconds;
    if (age > staleThreshold[signalId]) {
        result = prev.AsStale();
        return true;
    }

    if (!IsContinuous(signalId) || i + 1 >= list.Count) {
        result = prev;                                   // LOCF
        return true;
    }

    var next = list[i + 1];
    double t = (clock.Now - prev.Time).TotalSeconds
             / (next.Time - prev.Time).TotalSeconds;
    result = new Sample(clock.Now, Lerp(prev.Value, next.Value, t), Quality.Good);
    return true;
}
```

상태 신호를 선형 보간하면 **존재한 적 없는 중간 상태가 생깁니다.** 밸브 상태를 0(닫힘)·1(열림)로 인코딩해 두고 보간하면 0.37이 나오고, 그걸 색으로 매핑하면 화면에 "37% 열림"처럼 보이는 색이 뜹니다. 실제로는 특정 시점에 딱 열린 것이었는데 말입니다. 사고 조사 중이라면 치명적인 왜곡입니다.

`staleThreshold`는 **신호별로** 둬야 합니다. 1초마다 올라오는 온도가 30초째 조용하면 이상 상황이지만, 변화할 때만 보고하는 밸브 상태는 2시간 동안 안 바뀌는 게 정상입니다. 전역 임계치 하나로 처리하면 둘 중 하나는 반드시 틀립니다.

### 되감기에서 특히 주의할 것

앞으로 재생하는 것보다 **뒤로 가는 것**이 어렵습니다. 상태를 누적해서 들고 있는 컴포넌트가 전부 깨지기 때문입니다.

- 누적 카운터 게이지: 시간을 되감았는데 카운터가 안 줄어들면 명백한 버그
- 파티클·트레일 이펙트: 재생 위치를 점프하면 과거 잔상이 남음
- 경보 목록: "그 시점에 활성이던 경보"를 다시 계산해야 함
- Day 25의 상태 머신: 과거 시점의 상태를 **다시 돌려서 복원**해야 함

실무적인 해법은 **스냅샷 + 리플레이**입니다. 일정 간격(예: 10분)마다 "그 시각의 전체 상태"를 스냅샷으로 남겨 두고, 임의 시점으로 점프할 때는 **직전 스냅샷을 로드한 뒤 거기서부터 빠르게 전진 재생**합니다. 게임 엔진의 결정적 리플레이와 같은 구조이고, 되감기 로직을 따로 만드는 것보다 훨씬 안전합니다.

```csharp
public void SeekTo(DateTime target) {
    var snap = snapshotStore.LatestBefore(target);   // 예: 14:10 스냅샷
    stateMachines.Restore(snap);                      // 전체 상태 복원
    alarmPanel.Restore(snap.ActiveAlarms);
    counters.Restore(snap.Counters);
    effects.ClearAll();                               // 잔상 제거
    FastForwardSilently(snap.Time, target);           // 14:10 → 목표까지 무음 전진
}
```

`FastForwardSilently`에서 경보 소리와 팝업을 반드시 꺼야 합니다. 이걸 빼먹으면 14시 20분으로 점프할 때 그 사이 10분간의 경보가 한꺼번에 터집니다.

---

## 5. 이벤트와 타임라인 — 되감기의 내비게이션

리플레이에서 사용자가 진짜로 하는 일은 "재생 버튼을 누르고 기다리기"가 아닙니다. **흥미로운 지점으로 점프하기**입니다. Day 23에서 만든 이벤트 타임라인이 여기서 내비게이션 장치가 됩니다.

타임라인에 올릴 마커는 트윈이 알고 있는 사건 전부입니다.

- 경보 발생·해제 (심각도별 색)
- 설비 상태 전이 (정지 → 운전)
- 작업지시 시작·종료, 제품 모델 변경
- Day 29 이후에 붙일 이상 탐지 결과

```csharp
// 타임라인 클릭 → 해당 시각으로 점프, 전후 맥락 확보를 위해 조금 앞에서 시작
void OnMarkerClicked(TimelineMarker m) {
    clock.Pause();
    replay.SeekTo(m.Time.AddSeconds(-30));   // 30초 전부터
    clock.SetSpeed(1f);
    clock.Play();
}
```

사건 시각 정각이 아니라 **30초 앞에서 시작**하는 것이 작은 디테일이지만 사용 경험을 크게 바꿉니다. 사람이 알고 싶은 건 "경보가 울렸다"가 아니라 "울리기 직전에 무슨 일이 있었나"이기 때문입니다.

하나 더, 이벤트 데이터는 **시계열 메트릭과 다른 저장소에 있는 경우가 많습니다.** 메트릭은 InfluxDB, 경보는 관계형 DB, 작업지시는 MES 쪽인 식입니다. 리플레이 레이어에서 이것들을 **공통 시간축으로 합쳐 주는 어댑터**가 필요합니다. 이때 시계가 반드시 걸립니다.

> 💡 **실무 팁**: 모든 소스의 타임스탬프를 **UTC로 저장하고, 표시할 때만 현지 시각으로 바꾸세요.** 리플레이는 서머타임 전환 구간이나 장비 시계가 틀어진 구간에서 가장 먼저 깨집니다. 그리고 각 샘플에 **발생 시각(source time)과 수집 시각(ingest time)을 둘 다** 남겨 두면, "센서는 14:20에 측정했는데 게이트웨이 버퍼 때문에 14:23에 들어온" 상황을 사후에 구분할 수 있습니다. 사고 조사에서 이 3분이 결정적일 때가 있습니다.

---

## 6. 리플레이가 열어 주는 것들

리플레이를 제대로 만들어 두면 부가 기능이 거의 공짜로 따라옵니다.

**① 모델 검증 (백테스트)**
Day 26에서 만든 시뮬레이션 모델에 **과거 구간의 실제 투입 데이터를 그대로 먹이고**, 시뮬레이션 출력과 실제 산출량을 겹쳐 봅니다. 모델이 현실을 얼마나 따라가는지 숫자로 나오고, 이게 Day 27 What-if 결과를 믿어도 되는지에 대한 근거가 됩니다. 리플레이가 없으면 모델 검증은 영원히 "느낌상 맞는 것 같다"로 남습니다.

**② 이상 탐지 라벨링 데이터 만들기**
Day 29부터 다룰 이상 탐지는 "정상이 어떤 모양인지"에 대한 데이터가 필요합니다. 리플레이 화면에서 구간을 드래그해 "이 구간은 정상", "여기는 베어링 이상"으로 태깅하면, 그게 그대로 학습·평가 데이터셋이 됩니다. 현장 전문가가 차트가 아니라 **3D 맥락을 보면서** 라벨을 달 수 있다는 게 품질 차이를 만듭니다.

**③ 교육과 사고 리뷰**
신입 운영자에게 실제 트립 사례를 되감아 보여 주는 것, 사고 조사 회의에서 같은 화면을 함께 보며 시각을 맞추는 것. 리플레이 세션에 코멘트를 달고 공유 링크를 만드는 기능까지 붙이면 조직의 사고 분석 품질이 올라갑니다.

**④ 디지털 섀도우로서의 운영 기록**
상용 플랫폼들도 이 지점을 중요하게 봅니다. [Azure Digital Twins의 데이터 히스토리](https://learn.microsoft.com/en-us/azure/digital-twins/concepts-data-history)는 트윈 속성 변경 이력을 자동으로 시계열 저장소에 적재해, 그래프 구조와 과거 값을 함께 질의할 수 있게 합니다. [AWS IoT TwinMaker](https://docs.aws.amazon.com/iot-twinmaker/latest/guide/what-is-twinmaker.html) 역시 커넥터로 과거 데이터를 끌어와 씬 위에 올리는 구조입니다. 직접 만들든 플랫폼을 쓰든 **"과거를 씬 위에 재생한다"는 요구는 공통**이라는 뜻입니다. Day 34–36에서 이 플랫폼들을 자세히 비교합니다.

하나 솔직하게 짚을 점은, 리플레이가 "그때 실제로 있었던 일"을 보여주는 게 아니라 **"그때 우리가 기록한 것"을 보여준다**는 사실입니다. 센서가 안 붙은 곳에서 일어난 일, 다운샘플링으로 지워진 스파이크, 유실된 패킷은 리플레이에 없습니다. 사고 조사에서 "리플레이에 안 보이니 그런 일은 없었다"고 말하면 안 됩니다. 그래서 **커버리지(그 구간에 데이터가 몇 % 있었는지)를 화면에 같이 표시**하는 것이 정직한 설계입니다.

---

## 📝 핵심 요약

1. 리플레이는 별도 모드가 아니라 **시간 소스만 교체한 같은 씬**이어야 한다. `ITwinClock` + `ITwinDataSource`로 추상화하면 라이브용·리플레이용 바인딩이 갈라지지 않는다.
2. 과거 구간은 전체 로드가 아니라 **배속을 반영한 슬라이딩 윈도우 선인출**로 가져오고, 질의 단계에서 `avg`와 함께 `min`·`max`를 뽑아 스파이크가 평균에 묻히지 않게 한다.
3. 샘플 사이를 채울 때 연속 아날로그는 선형 보간, **이산 상태·카운터는 반드시 계단 유지(LOCF)**다. 상태값을 보간하면 존재한 적 없는 중간 상태가 화면에 뜬다.
4. 임의 시점 점프는 되감기 로직 대신 **스냅샷 로드 + 무음 고속 전진**으로 구현한다. 점프 중 경보 소리·팝업을 끄지 않으면 밀린 경보가 한꺼번에 터진다.
5. 리플레이는 모델 백테스트, 이상 탐지 라벨링, 사고 리뷰의 토대가 된다. 다만 보여주는 것은 과거 자체가 아니라 **기록된 과거**이므로 데이터 커버리지를 함께 표시해야 한다.

---

## 🔗 참고 자료

- [InfluxDB — `aggregateWindow()`](https://docs.influxdata.com/flux/v0/stdlib/universe/aggregatewindow/) — 리플레이 구간을 서버 쪽에서 시간 격자로 다운샘플링하기
- [Azure Digital Twins — Data history](https://learn.microsoft.com/en-us/azure/digital-twins/concepts-data-history) — 트윈 속성 변경 이력을 시계열로 적재해 과거를 질의하는 구조
- [AWS IoT TwinMaker 개요](https://docs.aws.amazon.com/iot-twinmaker/latest/guide/what-is-twinmaker.html) — 과거 데이터 커넥터와 씬 바인딩의 상용 구현 레퍼런스

---

*⬅️ 이전: [Day 27 — What-if 시나리오 실행과 결과 비교](../day-27/)  |  다음: [Day 29 — 이상 탐지 입문: 임계값에서 통계·머신러닝까지](../day-29/) ➡️*
