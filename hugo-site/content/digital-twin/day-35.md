---
title: "Day 35 — Azure Digital Twins에 DTDL 모델 올리고 쿼리하기"
date: 2026-12-18
weight: 35
---

> **Phase 7: 플랫폼과 운영** | 예상 학습 시간: 40분

---

## 🎯 학습 목표

- DTDL 모델 파일을 ADT 인스턴스에 업로드하고, 모델 버전·상속·확장 규칙에 맞춰 수정·폐기할 수 있다
- 모델을 바탕으로 트윈 인스턴스와 관계를 생성해 공장 자산 그래프를 실제로 구성할 수 있다
- ADT 질의 언어로 모델 필터·관계 탐색·속성 조건 질의를 작성하고, 홉 제한과 일관성 특성을 고려해 질의를 설계할 수 있다

---

## 1. 실습 전에 정리할 ADT의 객체 모델

Day 34에서 ADT를 "자산 그래프 데이터베이스"라고 정리했습니다. 실습에 들어가기 전에 그 안의 객체가 정확히 몇 종류인지부터 확정합시다. ADT를 처음 다룰 때 헤매는 거의 모든 경우가 **모델(Model)과 트윈(Twin)을 섞어 생각해서** 생깁니다.

| 객체 | 정체 | 비유 | 변경 빈도 |
| --- | --- | --- | --- |
| Model | DTDL로 쓴 **타입 정의** | 클래스 / 테이블 스키마 | 드물게, 버전 올려서 |
| Twin | 모델을 인스턴스화한 **개별 자산** | 객체 / 행 | 설비 도입·폐기 시 |
| Relationship | 트윈 사이의 **간선** | 외래 키 (단, 방향·이름 있음) | 배치 변경 시 |
| Property 값 | 트윈에 저장된 **현재 상태** | 컬럼 값 | 초 단위 |

순서도 고정돼 있습니다. **모델 업로드 → 트윈 생성 → 관계 생성 → 속성 갱신.** 모델 없이 트윈을 만들 수 없고, 양쪽 트윈이 없으면 관계를 만들 수 없습니다. 이 순서가 그대로 배포 스크립트의 순서가 됩니다.

그리고 Day 34에서 한 번 짚은 구분을 다시 강조합니다. **Property는 그래프에 저장되고 질의할 수 있지만, Telemetry는 ADT를 통과해 라우팅될 뿐 저장되지 않습니다.** 오늘 작성할 질의는 전부 Property를 대상으로 합니다. "진동값이 임계치를 넘은 펌프를 찾아라" 같은 질의를 하려면, 어딘가에서 Telemetry를 받아 Property에 써 넣는 코드가 반드시 있어야 합니다.

---

## 2. 모델 작성 — 상속과 컴포넌트로 중복 줄이기

Day 17에서 DTDL 문법 자체는 다뤘으니, 여기서는 **여러 모델을 함께 올릴 때 생기는 설계 문제**에 집중합니다.

설비 종류가 늘어나면 `serialNumber`, `installedAt`, `manufacturer` 같은 속성이 모든 모델에 복사되기 시작합니다. DTDL은 이를 두 가지 방법으로 정리합니다.

### 2.1 상속(`extends`) — "~은(는) ~이다"

```json
{
  "@context": "dtmi:dtdl:context;3",
  "@id": "dtmi:factory:Equipment;1",
  "@type": "Interface",
  "displayName": "설비 공통",
  "contents": [
    { "@type": "Property", "name": "serialNumber", "schema": "string" },
    { "@type": "Property", "name": "manufacturer", "schema": "string" },
    { "@type": "Property", "name": "status", "schema": "string" }
  ]
}
```

```json
{
  "@context": "dtmi:dtdl:context;3",
  "@id": "dtmi:factory:Pump;1",
  "@type": "Interface",
  "displayName": "펌프",
  "extends": "dtmi:factory:Equipment;1",
  "contents": [
    { "@type": "Property", "name": "flowRate", "schema": "double" },
    { "@type": "Property", "name": "vibrationRms", "schema": "double" },
    { "@type": "Telemetry", "name": "vibrationRaw", "schema": "double" },
    {
      "@type": "Relationship",
      "name": "feeds",
      "target": "dtmi:factory:Tank;1"
    }
  ]
}
```

상속의 실질적 이득은 중복 제거보다 **질의에서 나옵니다.** `IS_OF_MODEL(twin, 'dtmi:factory:Equipment;1')` 한 줄로 펌프·컨베이어·압축기를 전부 잡을 수 있습니다. 상속 계층을 설계할 때는 "어떤 묶음으로 한 번에 조회하고 싶은가"를 기준으로 잡으세요. 물리적 분류학을 그대로 베끼면 질의할 때 쓸모없는 중간 계층이 잔뜩 생깁니다.

### 2.2 컴포넌트 — "~은(는) ~을(를) 가진다"

모터처럼 여러 설비에 공통으로 들어가지만 그 자체가 독립 자산은 아닌 부분은 컴포넌트로 묶습니다.

```json
{
  "@type": "Component",
  "name": "motor",
  "schema": "dtmi:factory:Motor;1"
}
```

관계와 컴포넌트를 가르는 기준은 명확합니다. **독립적으로 조회·교체·추적해야 하면 별도 트윈 + 관계, 부모와 생사를 같이 하면 컴포넌트.** 컴포넌트는 별도 트윈이 아니므로 그래프 간선 수를 늘리지 않습니다. 모터를 부품 이력 관리 대상으로 삼을 계획이 있다면 처음부터 관계로 가는 편이 낫습니다. 나중에 컴포넌트를 트윈으로 승격하려면 데이터 마이그레이션이 필요합니다.

### 2.3 버전은 올리는 것이지 고치는 것이 아니다

DTDL 모델 ID 끝의 `;1`이 버전입니다. 그리고 **이미 업로드한 모델은 내용을 수정할 수 없습니다.** 속성을 하나 추가하고 싶으면 `dtmi:factory:Pump;2`를 새로 올리고, 기존 트윈을 새 모델로 옮기는 작업을 따로 해야 합니다.

> 💡 **실무 팁**: 그래서 ADT 모델 파일은 **반드시 Git 저장소를 원본으로 두고 업로드는 단방향**으로만 흐르게 하세요(Day 34에서 말한 "경계 긋기"의 가장 구체적인 실천입니다). 개발 인스턴스에서 포털로 직접 고친 모델은 추적이 안 되고, 운영 인스턴스로 옮길 때 반드시 사고가 납니다. 초반 설계 단계에서는 개발용 인스턴스를 통째로 지우고 다시 만드는 편이 버전을 어설프게 올리는 것보다 깔끔합니다.

---

## 3. 업로드와 그래프 구성

### 3.1 CLI로 모델 올리기

Azure CLI의 `az dt` 명령군이 가장 손에 익기 쉽습니다. 디렉터리 전체를 한 번에 올릴 수 있습니다.

```bash
# 인스턴스 이름과 리소스 그룹
ADT_NAME=twin-factory-dev
RG=rg-digitaltwin

# models/ 디렉터리의 모든 .json을 한 번에 업로드
az dt model create --dt-name "$ADT_NAME" --from-directory ./models

# 올라간 모델 확인
az dt model list --dt-name "$ADT_NAME" --output table
```

**한 번에 올리는 것이 중요합니다.** `Pump;1`이 `Equipment;1`을 `extends`하고 `Tank;1`을 `target`으로 참조하는데 참조 대상이 아직 없으면 업로드가 실패합니다. 디렉터리 업로드는 의존 관계를 해결해 주지만, 파일을 하나씩 올리면 순서를 직접 맞춰야 합니다.

### 3.2 트윈과 관계 만들기

```bash
# 트윈 생성 (초기 속성과 함께)
az dt twin create --dt-name "$ADT_NAME" \
  --dtmi "dtmi:factory:Pump;1" \
  --twin-id "PUMP-A-01" \
  --properties '{"serialNumber":"SN-77120","manufacturer":"Acme","status":"RUNNING","flowRate":0,"vibrationRms":0}'

az dt twin create --dt-name "$ADT_NAME" \
  --dtmi "dtmi:factory:Tank;1" --twin-id "TANK-A-01"

# 관계 생성 (방향: PUMP-A-01 --feeds--> TANK-A-01)
az dt twin relationship create --dt-name "$ADT_NAME" \
  --relationship "feeds" \
  --twin-id "PUMP-A-01" \
  --target "TANK-A-01" \
  --relationship-id "PUMP-A-01-feeds-TANK-A-01"
```

관계 ID를 직접 정하는 점에 주목하세요. 자동 생성에 맡기면 나중에 특정 관계를 지우거나 갱신할 때 찾기 어렵습니다. `{source}-{name}-{target}` 같은 규칙을 정해 두면 멱등한 배포 스크립트를 쓸 수 있습니다. Day 16에서 정한 설비 태그 명명 규칙을 트윈 ID로 그대로 쓰는 것이 이 모든 것의 출발점입니다.

### 3.3 SDK로 그래프를 코드에서 만들기

설비가 수백 대면 CLI로는 감당이 안 됩니다. 설비 대장(CSV·사내 EAM 시스템)을 읽어 그래프를 생성하는 스크립트를 쓰게 됩니다.

```python
from azure.identity import DefaultAzureCredential
from azure.digitaltwins.core import DigitalTwinsClient

client = DigitalTwinsClient(
    "https://twin-factory-dev.api.koreacentral.digitaltwins.azure.net",
    DefaultAzureCredential(),
)

def upsert_pump(tag: str, serial: str, line_tag: str) -> None:
    twin = {
        "$metadata": {"$model": "dtmi:factory:Pump;1"},
        "serialNumber": serial,
        "status": "UNKNOWN",
        "flowRate": 0.0,
        "vibrationRms": 0.0,
    }
    client.upsert_digital_twin(tag, twin)

    client.upsert_relationship(
        line_tag,
        f"{line_tag}-contains-{tag}",
        {
            "$relationshipName": "contains",
            "$targetId": tag,
        },
    )

for row in read_equipment_master("equipment.csv"):
    upsert_pump(row.tag, row.serial, row.line_tag)
```

`upsert_*` 계열을 쓰면 같은 스크립트를 여러 번 돌려도 결과가 같습니다. **그래프 구성 스크립트는 반드시 멱등하게 쓰세요.** 설비 대장은 계속 바뀌고, 그때마다 전체를 다시 돌리는 것이 변경분만 골라내는 것보다 훨씬 안전합니다.

### 3.4 속성 갱신은 JSON Patch로

실시간 데이터가 들어오는 경로는 보통 IoT Hub → Azure Function → ADT입니다. 이때 트윈 전체를 덮어쓰지 않고 JSON Patch로 필요한 속성만 바꿉니다.

```python
patch = [
    {"op": "replace", "path": "/vibrationRms", "value": 4.7},
    {"op": "replace", "path": "/status", "value": "ALARM"},
]
client.update_digital_twin("PUMP-A-01", patch)
```

> 💡 **실무 팁**: 모든 센서 샘플을 그대로 ADT에 써 넣지 마세요. ADT는 시계열 저장소가 아니고, 쓰기 요청 수가 그대로 과금과 스로틀링으로 돌아옵니다. Day 11에서 만든 엣지 전처리와 같은 발상으로 **"의미 있게 변했을 때만 쓰기"**(데드밴드)를 Function 안에 넣으세요. 원시 시계열은 Day 10의 시계열 DB나 Azure Data Explorer로 따로 흘려보내고, ADT에는 집계값과 상태만 남기는 것이 표준 구성입니다.

---

## 4. 질의 언어 제대로 쓰기

ADT 질의는 SQL을 닮았지만 **관계를 따라가는 JOIN의 문법이 다릅니다.** 자주 쓰는 패턴을 모아 봅시다.

### 4.1 기본 — 모델로 거르기

```sql
SELECT * FROM DIGITALTWINS T
WHERE IS_OF_MODEL(T, 'dtmi:factory:Equipment;1')
```

`IS_OF_MODEL`은 기본적으로 **파생 모델까지 포함**합니다. 정확히 그 모델만 원하면 exact 옵션을 붙입니다. 2.1절에서 상속 계층을 질의 기준으로 설계하라고 한 이유가 여기 있습니다.

### 4.2 관계 탐색 — `JOIN ... RELATED`

```sql
SELECT pump, tank
FROM DIGITALTWINS pump
JOIN tank RELATED pump.feeds
WHERE pump.$dtId = 'PUMP-A-01'
```

`RELATED pump.feeds`는 "pump에서 나가는 feeds 관계를 따라간 상대"를 tank에 바인딩한다는 뜻입니다. 주의할 점 둘:

- **방향이 있습니다.** 위 질의는 펌프에서 탱크로만 갑니다. 탱크에서 역방향으로 "나에게 공급하는 펌프"를 찾으려면 관계를 양방향으로 만들어 두거나, 탱크 ID로 관계를 조회하는 별도 호출을 씁니다. 그래프 모델링 단계에서 **"어느 방향으로 자주 묻는가"**를 먼저 정해야 하는 이유입니다.
- **홉마다 JOIN이 쌓입니다.** 공장 → 라인 → 설비 → 부품 4계층을 한 번에 훑으면 JOIN이 세 개입니다. ADT는 한 질의에서 허용하는 JOIN 수에 상한이 있어, 깊은 조상 탐색은 한 방에 안 됩니다.

### 4.3 계층이 깊을 때의 현실적 대처

```sql
-- 라인 아래 알람 상태인 설비를 찾는다 (2홉)
SELECT equip
FROM DIGITALTWINS line
JOIN equip RELATED line.contains
WHERE line.$dtId = 'LINE-A'
  AND IS_OF_MODEL(equip, 'dtmi:factory:Equipment;1')
  AND equip.status = 'ALARM'
```

이 정도는 문제없지만, "이 부품이 속한 공장이 어디인가"처럼 임의 깊이를 거슬러 올라가는 질의는 한 번에 안 됩니다. 실무에서 쓰는 방법은 셋입니다.

1. **비정규화 속성을 심는다.** 각 트윈에 `siteId`, `lineId` 같은 조상 식별자를 속성으로 복사해 두고 평면 질의로 거릅니다. 가장 흔하고 가장 효과적인 방법입니다. 대신 배치가 바뀔 때 갱신 책임이 생깁니다.
2. **애플리케이션에서 반복 호출한다.** 한 홉씩 올라가며 캐시합니다. 호출 횟수가 늘어나니 UI에서 매번 하지 말고 결과를 캐싱하세요.
3. **그래프를 통째로 내려받아 메모리에 둔다.** 설비 수천 대 수준이면 자산 그래프 자체는 수 MB에 불과합니다. 구조는 거의 안 바뀌고 자주 바뀌는 것은 속성값뿐이므로, **"구조는 캐시, 값은 실시간"**으로 나누는 설계가 Unity 클라이언트에서 특히 잘 맞습니다.

### 4.4 Unity에서 쓸 때의 구조

Day 19~23에서 만든 Unity 트윈에 ADT를 붙인다면, 권장되는 배선은 이렇습니다.

```
[시작 시] Unity → 백엔드 API → ADT 질의 → 자산 그래프(구조) 수신 → 씬 노드와 매핑
[운영 중] Unity ← MQTT/SignalR ← 실시간 값 스트림
```

Unity 클라이언트가 ADT를 직접 부르게 만들지 마세요. 자격 증명이 빌드에 들어가고(Day 37의 주제), 질의 비용 제어가 불가능해지며, 프레임마다 REST 호출을 하는 코드가 반드시 생깁니다. **구조 조회는 세션당 한 번, 값 갱신은 푸시 스트림으로** — 이 원칙 하나면 성능 문제의 대부분이 사라집니다.

> 💡 **실무 팁**: 질의 결과는 페이지 단위로 돌아옵니다. SDK의 페이지네이션을 끝까지 돌지 않고 첫 페이지만 쓰면 "설비가 몇 대 빠지는" 버그가 생기는데, 개발 환경에서는 데이터가 적어 절대 재현되지 않습니다. 반복자를 끝까지 소비하는 코드를 처음부터 써 두세요.

---

## 5. 실습 과제 — 미니 공장 그래프 올리기

오늘 배운 것을 한 줄기로 묶는 과제입니다. Day 40 캡스톤에서 쓸 자산이기도 합니다.

1. `models/` 디렉터리에 `Site`, `Line`, `Equipment`(공통), `Pump`, `Tank` 다섯 모델을 작성합니다. `Pump`는 `Equipment`를 `extends`하고, `Line`은 `contains` 관계로 설비를 가집니다.
2. `az dt model create --from-directory`로 한 번에 업로드하고 `az dt model list`로 확인합니다.
3. Python SDK로 라인 2개, 펌프 6대, 탱크 2대를 멱등하게 생성하고 `contains`·`feeds` 관계를 연결합니다.
4. 다음 세 질의를 작성해 결과를 확인합니다.
   - 전체 설비 중 `status = 'ALARM'`인 것
   - `LINE-A`가 포함하는 설비 전부
   - 특정 펌프가 공급하는 탱크
5. 스크립트를 한 번 더 실행해 **중복 트윈이 생기지 않는지** 확인합니다. 생긴다면 멱등성이 깨진 것입니다.
6. 마지막으로 `vibrationRms`를 JSON Patch로 갱신하고, 4번의 첫 질의가 그 변화를 반영하는지 봅니다.

이 과제를 마치면 Day 05에서 쓴 범위 정의서의 자산 목록이 실제 그래프로 존재하게 됩니다. 다음 회차에서는 같은 자산을 **씬 쪽에서** 다룹니다 — Omniverse와 USD로 대규모 공장 씬을 레이어로 쌓는 방법입니다.

---

## 📝 핵심 요약

1. ADT의 객체는 Model(타입) / Twin(인스턴스) / Relationship(간선) / Property 값(상태)의 네 층이며, **모델 → 트윈 → 관계 → 속성**의 순서가 그대로 배포 스크립트의 순서가 된다.
2. 모델 설계에서 `extends`는 "한 번에 조회하고 싶은 묶음"을 기준으로 잡고, 독립 추적이 필요한 부분은 컴포넌트가 아니라 별도 트윈 + 관계로 만든다. 승격은 나중에 마이그레이션 비용을 부른다.
3. 업로드된 모델은 수정할 수 없고 버전을 올려야 한다. 따라서 DTDL 원본은 Git에 두고 업로드는 단방향으로만 흐르게 한다.
4. 그래프 구성 스크립트는 `upsert`로 **멱등하게** 쓴다. 설비 대장이 바뀔 때마다 전체를 다시 돌리는 편이 변경분을 추려내는 것보다 안전하다.
5. 질의는 `IS_OF_MODEL`로 거르고 `JOIN ... RELATED`로 관계를 따라가되, 관계에 방향이 있고 JOIN 수에 상한이 있음을 전제로 설계한다. 깊은 탐색은 조상 ID 비정규화나 구조 캐싱으로 푼다.
6. Unity 클라이언트가 ADT를 직접 호출하게 두지 말고, **구조는 세션당 한 번 조회해 캐시하고 값은 푸시 스트림으로 받는다.** 모든 센서 샘플을 ADT에 쓰지 말고 데드밴드로 걸러 쓰기 횟수를 줄인다.

---

## 🔗 참고 자료

- [Microsoft Learn — Azure Digital Twins 모델 이해하기(DTDL)](https://learn.microsoft.com/en-us/azure/digital-twins/concepts-models)
- [Microsoft Learn — 모델 관리: 업로드·조회·폐기](https://learn.microsoft.com/en-us/azure/digital-twins/how-to-manage-model)
- [Microsoft Learn — 트윈 그래프 질의하기](https://learn.microsoft.com/en-us/azure/digital-twins/how-to-query-graph)
- [Microsoft Learn — `az dt` CLI 레퍼런스](https://learn.microsoft.com/en-us/cli/azure/dt)
- [DTDL v3 언어 명세 (GitHub)](https://github.com/Azure/opendigitaltwins-dtdl/blob/master/DTDL/v3/DTDL.v3.md)

---

*⬅️ 이전: [Day 34 — 상용 플랫폼 비교: Azure Digital Twins / AWS IoT TwinMaker / NVIDIA Omniverse](../day-34/)  |  다음: [Day 36 — Omniverse와 USD: 대규모 씬의 실시간 협업](../day-36/)  ➡️*
