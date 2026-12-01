---
title: "Day 19 — Unity에서 MQTT 구독해 실시간 데이터 받기"
date: 2026-12-01
weight: 19
---

> **Phase 4: Unity로 트윈 띄우기** | 예상 학습 시간: 40분

---

## 🎯 학습 목표

- MQTTnet으로 Unity 런타임에서 브로커에 접속하고, 설비 태그 체계에 맞춘 와일드카드 토픽을 구독할 수 있다
- MQTT 수신 콜백이 도는 백그라운드 스레드와 Unity 메인 스레드 사이의 경계를 큐로 안전하게 넘길 수 있다
- 끊김·재연결·오래된 값(stale) 문제를 QoS·retained·LWT·타임스탬프로 다루고, 초당 수천 건이 들어와도 프레임이 흔들리지 않게 유량을 조절할 수 있다

---

## 1. 게임의 네트워킹과 트윈의 데이터 수신은 다른 문제다

Unity 시리즈에서 다룬 멀티플레이 네트워킹과 오늘 할 일은 겉모습만 비슷합니다. 전제가 꽤 다릅니다.

| | 게임 네트워킹 | 트윈 데이터 수신 |
|---|---|---|
| 방향 | 양방향 (입력↔상태) | 사실상 **단방향 수신** |
| 권위 | 서버가 진실 | **현장 설비가 진실** |
| 지연 요구 | 수십 ms | 수백 ms ~ 수 초도 허용 |
| 누락 시 | 보간·예측으로 메움 | **"모른다"고 표시해야 함** |
| 주기 | 고정 틱 | 센서마다 제각각 (100ms ~ 5분) |

마지막 두 줄이 특히 중요합니다. 게임에서는 패킷이 빠지면 이전 상태로 보간해 매끄럽게 이어 붙이는 게 정답입니다. 트윈에서는 **그게 거짓말**이 됩니다. 온도 센서 값이 30초째 안 들어오는데 화면에 마지막 값 72.4°C가 멀쩡히 떠 있으면, 운영자는 설비가 정상이라고 믿습니다. 트윈에서 수신 실패는 숨기는 게 아니라 **드러내야 하는 상태**입니다.

그래서 오늘 만들 수신 계층의 목표는 "값을 받는 것"만이 아니라 **"각 태그의 값이 언제 들어온 것인지 함께 들고 있는 것"**입니다. Day 20의 시각화는 전부 이 (값, 시각) 쌍 위에서 돌아갑니다.

---

## 2. 라이브러리 선택과 연결 — MQTTnet

Unity에서 쓸 수 있는 MQTT 클라이언트는 여럿이지만, 실무에서는 **MQTTnet**이 사실상 기본값입니다. 순수 C#이라 IL2CPP 빌드에서 네이티브 플러그인 문제가 없고, 유지보수가 활발하고, MQTT 5.0을 지원합니다.

Unity에는 NuGet이 없으니 설치는 두 가지 중 하나입니다.

- **NuGetForUnity** 패키지를 설치하고 거기서 MQTTnet을 받는 방법 (권장 — 의존성을 같이 챙겨 줍니다)
- NuGet에서 `.nupkg`를 직접 받아 압축을 풀고, `lib/netstandard2.1/MQTTnet.dll`을 `Assets/Plugins/`에 넣는 방법

어느 쪽이든 **Player Settings의 Api Compatibility Level을 `.NET Standard 2.1`로** 맞춰 두세요. 이 값이 낮으면 DLL은 들어가도 런타임에 타입을 못 찾습니다.

> 💡 **실무 팁**: MQTTnet은 4.x와 5.x 사이에 이름이 꽤 바뀌었습니다. 5.x에서는 `MqttFactory`가 `MqttClientFactory`로, 페이로드가 `byte[]`에서 `ReadOnlySequence<byte>`로 바뀌었습니다. 아래 코드는 **4.3 기준**이며, 5.x를 쓴다면 팩토리 이름과 `ConvertPayloadToString()` 호출만 바꾸면 그대로 동작합니다. 인터넷에서 찾은 예제가 컴파일되지 않는다면 거의 이 버전 차이입니다.

연결 자체는 단순합니다.

```csharp
using MQTTnet;
using MQTTnet.Client;

var factory = new MqttFactory();
var client  = factory.CreateMqttClient();

var options = new MqttClientOptionsBuilder()
    .WithTcpServer("192.168.10.50", 1883)
    .WithClientId($"unity-twin-{SystemInfo.deviceUniqueIdentifier[..8]}")
    .WithCredentials("twin-viewer", password)
    .WithCleanSession(true)
    .WithKeepAlivePeriod(TimeSpan.FromSeconds(30))
    .Build();

await client.ConnectAsync(options, ct);
```

여기서 트윈 특유의 선택이 두 개 있습니다.

**`ClientId`는 기기마다 달라야 합니다.** MQTT 브로커는 같은 ClientId로 두 번째 접속이 들어오면 **먼저 붙어 있던 클라이언트를 끊습니다.** 현장 PC 세 대에 같은 트윈 앱을 깔았는데 ClientId를 `unity-twin`으로 하드코딩해 두면, 세 대가 서로를 끊어 가며 "연결이 자꾸 끊긴다"는 재현 안 되는 버그를 만들어 냅니다. `deviceUniqueIdentifier` 앞 몇 자를 붙이는 것만으로 해결됩니다.

**계정은 읽기 전용으로.** 트윈 뷰어는 거의 언제나 구독만 합니다. 브로커 ACL에서 이 계정에 publish 권한을 주지 마세요. Day 37에서 다룰 OT 보안의 출발점이고, 실수로 현장 토픽에 값을 쓰는 사고를 구조적으로 막습니다.

### WebGL은 TCP를 못 쓴다

Day 38에서 WebGL 배포를 다루겠지만, 지금 알아 둬야 할 제약이 하나 있습니다. **브라우저는 임의의 TCP 소켓을 열 수 없습니다.** 위 `WithTcpServer`는 WebGL 빌드에서 동작하지 않습니다.

해법은 **MQTT over WebSocket**입니다. Mosquitto 설정에 WebSocket 리스너를 따로 엽니다.

```conf
# mosquitto.conf
listener 1883
protocol mqtt

listener 9001
protocol websockets
```

그리고 클라이언트는 `.WithWebSocketServer(o => o.WithUri("ws://192.168.10.50:9001/mqtt"))`로 바꿉니다. 단, MQTTnet의 WebSocket 구현도 WebGL에서 그대로 돌지는 않습니다(`System.Net.WebSockets`가 브라우저에서 제한됩니다). WebGL이 목표라면 **JS 라이브러리(MQTT.js)를 jslib로 감싸 브리지**하는 쪽이 현실적입니다. 데스크톱·안드로이드 타깃이면 TCP로 충분합니다.

---

## 3. 가장 중요한 지점 — 스레드 경계

여기가 오늘의 핵심입니다. **MQTTnet의 메시지 수신 콜백은 Unity 메인 스레드가 아닌 스레드풀 스레드에서 호출됩니다.** 그 안에서 `transform.position`을 건드리거나 `GetComponent`를 부르면 예외가 나거나, 더 나쁘게는 간헐적으로만 깨집니다.

그래서 수신 계층은 반드시 두 조각으로 나뉩니다.

- **백그라운드**: 페이로드를 파싱해 순수 C# 구조체로 만들고 큐에 넣는다 (Unity API 호출 금지)
- **메인 스레드**: `Update`에서 큐를 비우며 씬에 반영한다

```csharp
using System;
using System.Collections.Concurrent;
using System.Text;
using System.Threading;
using System.Threading.Tasks;
using MQTTnet;
using MQTTnet.Client;
using Newtonsoft.Json.Linq;
using UnityEngine;

public readonly struct Sample
{
    public readonly string Tag;      // "P-101A"
    public readonly string Field;    // "temperature"
    public readonly double Value;
    public readonly DateTime SourceTime;  // 센서가 찍은 시각 (UTC)

    public Sample(string tag, string field, double value, DateTime t)
        => (Tag, Field, Value, SourceTime) = (tag, field, value, t);
}

public class MqttTwinClient : MonoBehaviour
{
    [SerializeField] string host = "192.168.10.50";
    [SerializeField] int port = 1883;
    [SerializeField] string topicFilter = "plant/+/+/telemetry";
    [SerializeField] int maxSamplesPerFrame = 500;

    readonly ConcurrentQueue<Sample> _inbox = new();
    readonly LatestValueStore _store = new();

    IMqttClient _client;
    CancellationTokenSource _cts;

    public LatestValueStore Store => _store;
    public bool IsConnected => _client is { IsConnected: true };

    async void Start()
    {
        _cts = CancellationTokenSource.CreateLinkedTokenSource(
            Application.exitCancellationToken);

        var factory = new MqttFactory();
        _client = factory.CreateMqttClient();

        _client.ApplicationMessageReceivedAsync += OnMessageAsync;
        _client.DisconnectedAsync += OnDisconnectedAsync;

        await ConnectAsync();
    }

    // ⚠️ 백그라운드 스레드. Unity API를 절대 호출하지 않는다.
    Task OnMessageAsync(MqttApplicationMessageEventArgs e)
    {
        try
        {
            var topic = e.ApplicationMessage.Topic;      // plant/area01/P-101A/telemetry
            var parts = topic.Split('/');
            if (parts.Length < 4) return Task.CompletedTask;
            var tag = parts[2];

            var json = Encoding.UTF8.GetString(
                e.ApplicationMessage.PayloadSegment);
            var obj = JObject.Parse(json);

            var ts = obj["ts"]?.Value<DateTime>()?.ToUniversalTime()
                     ?? DateTime.UtcNow;

            foreach (var prop in obj.Properties())
            {
                if (prop.Name == "ts") continue;
                if (prop.Value.Type is not (JTokenType.Float or JTokenType.Integer))
                    continue;

                _inbox.Enqueue(new Sample(
                    tag, prop.Name, prop.Value.Value<double>(), ts));
            }
        }
        catch (Exception ex)
        {
            // 페이로드 한 건이 깨졌다고 수신 루프가 죽으면 안 된다
            Debug.LogWarning($"[MQTT] 파싱 실패: {ex.Message}");
        }

        return Task.CompletedTask;
    }

    // 메인 스레드
    void Update()
    {
        int n = 0;
        while (n++ < maxSamplesPerFrame && _inbox.TryDequeue(out var s))
            _store.Apply(s);
    }
}
```

몇 가지를 짚고 넘어갑니다.

**`ConcurrentQueue`면 충분합니다.** 생산자가 여럿(MQTTnet 스레드풀), 소비자가 하나(메인 스레드)인 전형적인 상황이고, `lock`으로 감싼 `List`보다 경합이 훨씬 적습니다. 직접 락을 거는 코드를 쓰지 마세요.

**`maxSamplesPerFrame`은 장식이 아닙니다.** 설비 300대가 초당 10건씩 보내면 초당 3000건, 필드가 5개면 샘플은 15,000건입니다. 한 프레임에 큐를 전부 비우려 들면 수신이 폭주하는 순간 프레임이 통째로 멈춥니다. 프레임당 상한을 두면 밀린 분량은 다음 프레임으로 넘어가고, 화면은 계속 부드럽게 돕니다. 어차피 사람 눈은 60fps 이상의 데이터 갱신을 구분하지 못합니다.

**`try/catch`를 콜백 전체에 두릅니다.** 현장 PLC가 가끔 `NaN`이나 깨진 JSON을 보내는 일은 드물지 않습니다. 예외가 MQTTnet 내부로 올라가면 수신 루프가 조용히 멈춰서, **앱은 켜져 있는데 데이터만 안 들어오는** 최악의 증상이 됩니다.

**`Application.exitCancellationToken`으로 토큰을 묶습니다.** 에디터에서 플레이 모드를 끄면 자동으로 취소됩니다. 이걸 빼면 플레이를 멈춘 뒤에도 백그라운드 태스크가 살아남아 에디터를 재시작해야 하는 상황이 생깁니다.

---

## 4. 토픽 설계와 태그 매핑

Day 16에서 정한 설비 태그 체계가 여기서 값을 합니다. 토픽 구조와 태그 체계가 같은 모양이면, 매핑 테이블 없이 **토픽 문자열을 쪼개는 것만으로** 3D 노드를 찾을 수 있습니다.

```
plant/{area}/{tag}/telemetry     ← 주기적 측정값
plant/{area}/{tag}/state         ← 운전 상태 (retained)
plant/{area}/{tag}/alarm         ← 경보 이벤트 (Day 23)
plant/{area}/{tag}/$online       ← LWT 생사 신호 (retained)
```

구독은 와일드카드로 묶습니다.

| 필터 | 받는 것 |
|---|---|
| `plant/+/+/telemetry` | 전 설비의 측정값 (`+`는 한 레벨) |
| `plant/area01/#` | area01 전체의 모든 토픽 (`#`는 나머지 전부) |
| `plant/+/P-101A/#` | 특정 설비의 모든 토픽 |

**처음부터 `plant/#`로 전부 받고 싶은 유혹을 참으세요.** 브로커에는 트윈이 쓸 일 없는 토픽도 잔뜩 흐릅니다. 필요한 것만 구독하면 네트워크·파싱·GC가 모두 줄어듭니다. 사용자가 area02만 보고 있다면 런타임에 `UnsubscribeAsync`로 area01을 끊는 것도 정상적인 설계입니다.

페이로드는 Day 17에서 정한 평탄화 스키마를 씁니다. 설비 하나의 한 샘플을 한 번에 보내는 형태가 다루기 쉽습니다.

```json
{
  "ts": "2026-12-01T03:21:07.412Z",
  "temperature": 72.4,
  "vibration_rms": 2.81,
  "current": 18.3,
  "rpm": 1480
}
```

**필드마다 토픽을 쪼개지 않는 이유**가 있습니다. `.../temperature`, `.../vibration` 식으로 나누면 토픽 수가 설비×필드로 폭증하고, 같은 시점의 값들이 서로 다른 시각에 도착해 **한 설비의 상태가 순간적으로 불일치**합니다. 진동이 치솟았는데 전류는 아직 이전 값인 화면은 판단을 흐립니다. 같이 측정된 값은 같이 보내세요.

**시각은 반드시 페이로드에 담습니다.** 수신 시각(`DateTime.UtcNow`)은 트윈이 받은 시각이지 측정된 시각이 아닙니다. 네트워크가 2초 밀리면 둘은 2초 차이가 나고, Day 28의 리플레이에서는 이 차이가 재생 순서를 뒤집습니다. 그리고 **ISO 8601 UTC로 보내세요.** 현장 장비의 로컬 시각 문자열은 서머타임과 타임존에서 반드시 사고를 냅니다.

---

## 5. 끊김, 재연결, 그리고 오래된 값

연결이 끊기는 건 예외 상황이 아니라 **정상 운영의 일부**입니다. 공장 Wi-Fi는 끊기고, 브로커는 재시작하고, 게이트웨이는 전원이 나갑니다.

### 재연결은 지수 백오프로

```csharp
async Task OnDisconnectedAsync(MqttClientDisconnectedEventArgs e)
{
    if (_cts.IsCancellationRequested) return;

    Debug.LogWarning($"[MQTT] 연결 끊김: {e.Reason}");

    var delay = TimeSpan.FromSeconds(1);
    while (!_cts.IsCancellationRequested)
    {
        try
        {
            await Task.Delay(delay, _cts.Token);
            await ConnectAsync();
            return;
        }
        catch (OperationCanceledException) { return; }
        catch (Exception ex)
        {
            Debug.LogWarning($"[MQTT] 재연결 실패: {ex.Message}");
            // 1 → 2 → 4 → … → 최대 30초
            delay = TimeSpan.FromSeconds(
                Math.Min(delay.TotalSeconds * 2, 30));
        }
    }
}
```

1초 고정 간격으로 재시도하면, 브로커가 죽어 있는 동안 현장 PC 수십 대가 초당 수십 번씩 접속을 두드립니다. 브로커가 살아나는 순간 그 폭격을 함께 맞고 다시 죽습니다. **백오프는 상대를 배려하는 게 아니라 복구를 가능하게 하는 장치입니다.**

재연결에 성공하면 **반드시 다시 구독해야 합니다.** `CleanSession(true)`로 붙었다면 브로커에 세션이 남아 있지 않으므로 구독도 사라집니다. `ConnectAsync` 직후에 `SubscribeAsync`를 호출하는 흐름을 한 메서드로 묶어 두세요. 이걸 빼먹으면 "연결됨"이라고 표시되는데 데이터가 안 들어오는 상태가 됩니다.

### QoS는 0과 1만 생각하면 된다

| QoS | 보장 | 트윈에서의 용도 |
|---|---|---|
| 0 | 최대 1회 (누락 가능) | **주기적 측정값.** 1초 뒤 새 값이 온다면 한 건 빠져도 무해하다 |
| 1 | 최소 1회 (중복 가능) | **경보·상태 변화.** 놓치면 안 되지만 중복은 멱등 처리로 흡수 |
| 2 | 정확히 1회 | 왕복이 4번. 트윈 수신 측에서 쓸 일이 거의 없다 |

고주기 텔레메트리에 QoS 2를 거는 건 비싼 실수입니다. 초당 수천 건에 4-way 핸드셰이크를 붙이면 브로커가 먼저 지칩니다.

### retained와 LWT — 켜자마자 화면을 채우는 법

트윈을 처음 띄웠을 때 **모든 게이지가 비어 있고 첫 샘플이 올 때까지 수십 초를 기다리는** 경험은 나쁩니다. 5분 주기 센서라면 최악입니다.

**retained 메시지**가 이걸 해결합니다. 발행 측이 retain 플래그를 켜면, 브로커가 토픽별 마지막 메시지를 보관했다가 **새 구독자가 붙는 즉시** 전달합니다. 운전 상태(`/state`)처럼 "변할 때만 보내는" 토픽에는 거의 필수입니다. 단, retained 메시지는 아무리 오래됐어도 그대로 날아오므로 **반드시 페이로드의 `ts`로 나이를 확인해야 합니다.**

**LWT(Last Will and Testament)** 는 게이트웨이의 생사를 알려 줍니다. 발행 측이 접속할 때 "내가 비정상 종료하면 `plant/area01/P-101A/$online`에 `offline`을 retain으로 발행해 달라"고 브로커에 미리 등록해 둡니다. 그러면 전원이 나가거나 케이블이 빠져도, keepalive 타임아웃 뒤에 브로커가 대신 그 메시지를 쏴 줍니다. 트윈은 그걸 받아 해당 설비를 회색으로 칠하면 됩니다.

### 값에 나이를 붙여 두는 저장소

이 모든 걸 받아 내는 그릇이 `LatestValueStore`입니다. Day 20 이후의 모든 화면이 여기서 읽습니다.

```csharp
public enum Freshness { Fresh, Stale, Offline }

public class LatestValueStore
{
    public class Entry
    {
        public double Value;
        public DateTime SourceTime;      // 센서가 찍은 시각
        public float LocalReceivedAt;    // Time.realtimeSinceStartup
        public float StaleAfterSeconds = 30f;   // 태그별로 다르게 (Day 17 스키마)
    }

    readonly Dictionary<(string tag, string field), Entry> _map = new();

    public void Apply(in Sample s)
    {
        var key = (s.Tag, s.Field);
        if (_map.TryGetValue(key, out var e))
        {
            // 늦게 도착한 과거 샘플이 최신값을 덮어쓰지 않게
            if (s.SourceTime < e.SourceTime) return;
        }
        else
        {
            e = new Entry();
            _map[key] = e;
        }

        e.Value = s.Value;
        e.SourceTime = s.SourceTime;
        e.LocalReceivedAt = Time.realtimeSinceStartup;
    }

    public Freshness GetFreshness(string tag, string field)
    {
        if (!_map.TryGetValue((tag, field), out var e))
            return Freshness.Offline;

        var age = Time.realtimeSinceStartup - e.LocalReceivedAt;
        return age <= e.StaleAfterSeconds ? Freshness.Fresh : Freshness.Stale;
    }
}
```

두 가지가 트윈스럽습니다.

**순서가 뒤집힌 샘플을 버립니다.** QoS 1 재전송이나 게이트웨이 버퍼 플러시(Day 11)로 **과거 값이 현재 값보다 늦게 도착하는 일**이 실제로 일어납니다. `SourceTime` 비교 한 줄로 막을 수 있습니다.

**신선도 판정은 센서 시각이 아니라 로컬 수신 시각으로 합니다.** 현장 장비 시계가 2분 틀어져 있으면 `SourceTime` 기준 판정은 멀쩡한 데이터를 전부 stale로 만들어 버립니다. 시계 오차에 둔감하게 하려면 "**내가 마지막으로 뭔가 받은 지 얼마나 됐나**"로 판단하는 편이 안전합니다. `SourceTime`은 순서 판정과 리플레이에 쓰고, 신선도는 로컬 시각으로 — 두 시간축을 분리해서 들고 가세요.

`StaleAfterSeconds`를 전역 상수로 두지 않는 것도 중요합니다. 100ms 주기 진동 센서는 5초만 없어도 비정상이지만, 5분 주기 유량계는 6분이 지나야 이상합니다. Day 17 스키마의 기대 주기에서 **2~3배**로 잡는 게 무난한 출발점입니다.

---

## 6. 돌려 보고 확인할 것들

구현이 끝났으면 다음 세 가지를 꼭 측정하세요. 전부 Day 21 대시보드의 진단 패널에 그대로 올릴 값들입니다.

**수신율과 큐 깊이.** 초당 샘플 수와 `_inbox.Count`를 1초마다 로그로 남깁니다. 큐 깊이가 계속 커진다면 `maxSamplesPerFrame`이 수신량을 못 따라가고 있다는 뜻이고, 화면은 점점 과거를 보여주게 됩니다. 상한을 올리거나, 구독 범위를 좁히거나, 같은 태그의 샘플을 큐에서 합치는(coalescing) 처리가 필요합니다.

**엔드투엔드 지연.** `DateTime.UtcNow - SourceTime`을 찍어 보면 센서에서 화면까지 걸린 시간이 나옵니다. 보통 수백 ms면 양호합니다. 이 값이 계속 커지기만 한다면 지연이 아니라 **시계가 틀어진 것**을 의심하세요. 음수가 나온다면 확실히 시계 문제입니다.

**GC 할당.** Profiler에서 `GC.Alloc`을 봅니다. 위 코드는 수신 한 건마다 문자열과 `JObject`를 만들기 때문에, 초당 수천 건 환경에서는 GC가 눈에 띄게 돕니다. 실제로 문제가 될 때의 대응 순서는 — JSON 대신 **MessagePack이나 고정 길이 바이너리**로 바꾸거나, `Sample`을 풀링하거나, 애초에 **게이트웨이에서 다운샘플링**(Day 11)하는 것입니다. 마지막 방법이 보통 가장 싸게 먹힙니다. 화면에 60fps로 띄울 필요가 없는 값을 100Hz로 받아 올 이유가 없습니다.

> 💡 **실무 팁**: 현장 브로커 없이 개발하려면 `mosquitto_pub`을 셸 반복문으로 돌리는 것만으로 충분한 더미 발행기가 됩니다. 다만 값이 정현파처럼 부드럽게만 움직이면 **계단 변화·결측·NaN** 같은 실제 사고 패턴을 못 만납니다. 더미 발행기에 "10초마다 5초간 침묵", "가끔 깨진 JSON" 같은 심술을 섞어 두면, Day 20~23에서 만들 화면이 현장에서 훨씬 덜 깨집니다.

---

## 📝 핵심 요약

1. 트윈의 데이터 수신은 게임 네트워킹과 다르다. **누락을 보간으로 메우면 거짓말**이 되므로, 값과 함께 **언제 들어온 값인지**를 항상 들고 다녀야 한다.
2. MQTTnet 수신 콜백은 **백그라운드 스레드**에서 돈다. 콜백에서는 파싱만 하고 `ConcurrentQueue`에 넣은 뒤, `Update`에서 **프레임당 상한을 두고** 꺼내 반영한다. 콜백 전체를 `try/catch`로 감싸지 않으면 깨진 페이로드 한 건이 수신 루프를 조용히 멈춘다.
3. 토픽을 `plant/{area}/{tag}/...` 로 Day 16 태그 체계와 같은 모양으로 짜면 매핑 테이블 없이 3D 노드를 찾을 수 있다. **같이 측정된 필드는 한 페이로드로** 보내고, 시각은 **ISO 8601 UTC**로 담는다.
4. 재연결은 **지수 백오프**로 하고, 재연결 직후 **반드시 다시 구독**한다. QoS는 측정값 0 / 경보·상태 1이면 충분하고, `/state`에 **retained**를 걸면 앱을 켜자마자 화면이 채워진다. **LWT**로 게이트웨이 생사를 받는다.
5. `LatestValueStore`는 **`SourceTime`으로 순서 역전을 버리고**, 신선도는 **로컬 수신 시각**으로 판정한다. 두 시간축을 분리해야 현장 시계 오차에 안 흔들린다. stale 기준은 태그별 기대 주기의 2~3배로 잡는다.
6. 수신율·큐 깊이·엔드투엔드 지연·GC 할당을 측정해 둔다. 큐가 계속 쌓인다면 화면은 과거를 보여주고 있는 것이고, 가장 싼 해법은 대개 **게이트웨이 다운샘플링**이다.

---

## 🔗 참고 자료

- [MQTT Version 5.0 — OASIS 표준 사양](https://docs.oasis-open.org/mqtt/mqtt/v5.0/mqtt-v5.0.html)
- [MQTTnet 공식 저장소와 사용 예제](https://github.com/dotnet/MQTTnet)
- [Mosquitto — mosquitto.conf 매뉴얼 (리스너·WebSocket 설정)](https://mosquitto.org/man/mosquitto-conf-5.html)
- [Unity Manual — Overview of .NET in Unity (API 호환성 레벨)](https://docs.unity3d.com/Manual/overview-of-dot-net-in-unity.html)
- [Unity Scripting API — Application.exitCancellationToken](https://docs.unity3d.com/ScriptReference/Application-exitCancellationToken.html)

---

*⬅️ 이전: [Day 18 — 프로젝트 셋업과 glTF/FBX 임포트 파이프라인](../day-18/)  |  다음: [Day 20 — 데이터 바인딩: 센서 값을 머티리얼·애니메이션·게이지로](../day-20/) ➡️*
