---
title: "Day 17 — 메타데이터 모델링: DTDL과 Asset Administration Shell"
date: 2026-11-29
weight: 17
---

> **Phase 3: 가상 모델 준비하기** | 예상 학습 시간: 40분

---

## 🎯 학습 목표

- 인스턴스와 모델(타입)을 분리해야 하는 이유를 설명하고, 트윈 메타데이터를 "스키마가 있는 자산 정보"로 설계할 수 있다
- DTDL v3로 Interface·Property·Telemetry·Relationship·Component를 구분해 펌프 한 대의 모델을 직접 작성하고, `extends`로 타입 계층을 만들 수 있다
- AAS의 Submodel 구조와 DTDL의 차이를 설명하고, 둘 중 무엇을 기준으로 삼을지 프로젝트 조건에 맞게 판단할 수 있다

---

## 1. Day 16에서 멈춘 자리 — 태그만으로는 부족하다

어제 우리는 `P-101A`라는 태그를 3D 노드와 신호에 묶었습니다. 이제 씬에서 펌프를 클릭하면 시스템이 "이건 P-101A"라고 말할 수 있습니다.

그런데 그 다음 화면을 그리려는 순간 막힙니다. 상세 패널에 무엇을 띄워야 할까요?

- 정격 유량이 몇 m³/h인지
- 지금 들어오는 진동값의 단위가 mm/s인지 g인지
- 경보 임계값이 얼마인지
- 이 펌프가 어느 모터에 물려 있는지
- 마지막 정비일이 언제인지

이 정보들은 3D 메시에도 없고, MQTT 페이로드에도 없습니다. 센서는 숫자만 보냅니다. 단위도, 의미도, 정상 범위도 보내지 않습니다. **그 숫자를 해석하는 데 필요한 모든 것이 메타데이터**이고, 오늘은 그걸 어디에 어떤 모양으로 둘 것인지를 정합니다.

처음에는 다들 이렇게 시작합니다.

```json
{
  "tag": "P-101A",
  "name": "1호기 냉각수 펌프 A",
  "rated_flow": 120,
  "vib_warn": 4.5,
  "vib_alarm": 7.1,
  "motor": "M-101A"
}
```

설비가 열 대일 때는 잘 돌아갑니다. 문제는 300대가 되고, 그중 절반이 펌프가 아닐 때 생깁니다.

- 어떤 펌프는 `rated_flow`를, 어떤 펌프는 `ratedFlow`를 씁니다. 다른 날 다른 사람이 썼으니까요
- `vib_warn`의 단위가 뭔지는 아무 데도 적혀 있지 않습니다. 최초 작성자의 머릿속에만 있습니다
- "모든 펌프의 정격 유량 합계"를 구하려면 JSON 전체를 뒤져야 하고, 키 이름이 흔들린 순간 틀린 답이 나옵니다
- 새 설비 종류가 들어올 때마다 누군가 임의로 필드를 추가하고, 아무도 막지 못합니다

이건 **스키마 없는 자산 데이터베이스**의 전형적인 말로입니다. 그래서 디지털 트윈 업계는 이 문제를 정면으로 다루는 표준을 만들었습니다. 마이크로소프트 진영의 **DTDL**과, 독일 Industrie 4.0 진영의 **Asset Administration Shell(AAS)** 입니다.

---

## 2. 모델과 인스턴스를 분리한다

두 표준이 공유하는 출발점은 하나입니다. **"펌프라는 것이 일반적으로 무엇인가"(모델)** 와 **"P-101A라는 구체적 개체"(인스턴스)** 를 떼어 놓는 것입니다.

| | 모델(타입) | 인스턴스(트윈) |
|---|---|---|
| 답하는 질문 | 원심펌프는 어떤 속성과 신호를 갖는가 | P-101A의 지금 값은 얼마인가 |
| 개수 | 수십 개 | 수천~수만 개 |
| 변경 주기 | 느림, 버전 관리 대상 | 실시간 |
| 누가 만드나 | 트윈 설계자 (1회성 설계) | 임포트 스크립트 / 현장 데이터 |

이 분리가 주는 이득은 실무에서 아주 구체적입니다.

- **검증이 가능해집니다.** 새 펌프를 등록할 때 `ratedFlow`가 빠졌거나 문자열로 들어오면 등록 단계에서 거부됩니다
- **UI를 한 번만 만듭니다.** "원심펌프 상세 패널"을 모델 기준으로 한 번 만들면 펌프 80대에 그대로 적용됩니다. 설비마다 화면을 그리지 않습니다
- **질의가 됩니다.** "모델이 `dtmi:plant:CentrifugalPump;1`인 트윈 중 진동이 경보값을 넘은 것"처럼 타입 기준으로 물어볼 수 있습니다
- **계약이 생깁니다.** 데이터 수집팀과 시각화팀이 "이 모델의 `vibrationRms`는 mm/s, 1초 주기"라는 문서가 아닌 **기계가 읽는 약속**을 공유합니다

> 💡 **실무 팁**: 모델을 먼저 쓰고 데이터를 모으는 순서를 지키세요. 데이터를 다 모은 뒤 스키마를 역으로 맞추려 하면, 이미 쌓인 수천만 행의 단위가 제각각이라는 사실만 확인하게 됩니다. 모델은 하루면 쓰고, 데이터 정제는 반년이 걸립니다.

---

## 3. DTDL — 트윈을 JSON-LD로 기술하기

**DTDL(Digital Twins Definition Language)** 은 Azure Digital Twins와 IoT Plug and Play의 모델링 언어입니다. JSON-LD 기반이고, MIT 라이선스로 공개돼 있어 Azure를 쓰지 않아도 **형식만 빌려 쓸 수 있습니다.** 실제로 "Azure는 안 쓰지만 모델 기술은 DTDL로" 하는 프로젝트가 많습니다.

핵심 개념은 다섯 개뿐입니다.

| 요소 | 의미 | 펌프 예시 |
|---|---|---|
| **Interface** | 모델 그 자체. 타입 하나 | `CentrifugalPump` |
| **Property** | 느리게 변하거나 고정된 상태 | 정격 유량, 제조사, 설치일, 현재 운전모드 |
| **Telemetry** | 흘러가는 이벤트 스트림. 저장 보장 없음 | 진동 RMS, 전류, 토출 압력 |
| **Relationship** | 다른 트윈과의 연결 | `feeds` → 열교환기, `drivenBy` → 모터 |
| **Component** | 재사용 가능한 부품 인터페이스를 끼워 넣기 | 베어링, 메카니컬 실 |

**Property와 Telemetry의 구분이 제일 중요하고, 제일 자주 틀립니다.** 기준은 "이 값을 지금 조회해야 하는가, 흘러가는 것을 받기만 하면 되는가"입니다. Property는 트윈 그래프에 **저장**되어 언제든 읽고 질의할 수 있고, Telemetry는 **지나가는 이벤트**라 그래프에 남지 않습니다. 진동 원시값은 Telemetry지만, "최근 10분 평균 진동"은 Property로 두어야 질의에 걸립니다.

### 펌프 모델 작성

```json
{
  "@context": "dtmi:dtdl:context;3",
  "@id": "dtmi:daylogs:plant:CentrifugalPump;1",
  "@type": "Interface",
  "displayName": { "ko": "원심펌프", "en": "Centrifugal Pump" },
  "extends": "dtmi:daylogs:plant:RotatingEquipment;1",
  "contents": [
    {
      "@type": "Property",
      "name": "ratedFlow",
      "displayName": "정격 유량",
      "schema": "double",
      "unit": "cubicMetrePerHour",
      "writable": false
    },
    {
      "@type": "Property",
      "name": "operatingMode",
      "schema": {
        "@type": "Enum",
        "valueSchema": "string",
        "enumValues": [
          { "name": "running",  "enumValue": "RUN" },
          { "name": "standby",  "enumValue": "STBY" },
          { "name": "stopped",  "enumValue": "STOP" },
          { "name": "faulted",  "enumValue": "FAULT" }
        ]
      },
      "writable": true
    },
    {
      "@type": ["Telemetry", "Velocity"],
      "name": "vibrationRms",
      "displayName": "진동 RMS",
      "schema": "double",
      "unit": "millimetrePerSecond"
    },
    {
      "@type": "Relationship",
      "name": "drivenBy",
      "target": "dtmi:daylogs:plant:Motor;1",
      "maxMultiplicity": 1
    },
    {
      "@type": "Component",
      "name": "driveEndBearing",
      "schema": "dtmi:daylogs:plant:Bearing;1"
    }
  ]
}
```

읽을 때 눈여겨볼 점 몇 가지입니다.

**`@id`는 DTMI(Digital Twin Model Identifier)** 라는 고유 식별자입니다. `dtmi:<경로>;<버전>` 형식이고, 끝의 `;1`이 버전입니다. 경로에는 소문자·숫자·언더스코어만 쓸 수 있고 세그먼트는 숫자로 시작할 수 없습니다 — 회사 도메인을 역순으로 깔아 두면(`dtmi:daylogs:plant:...`) 나중에 외부 온톨로지와 섞일 때 충돌하지 않습니다.

**`extends`로 타입 계층을 만듭니다.** `RotatingEquipment`에 태그·설치일·운전시간처럼 회전기기 공통 속성을 모아 두면 펌프·팬·압축기가 전부 상속받습니다. DTDL v3는 다중 상속도 허용하므로 `"extends": ["...:RotatingEquipment;1", "...:Serviceable;1"]`처럼 섞을 수 있습니다. 다만 상속을 3단 이상 쌓으면 어느 속성이 어디서 왔는지 사람이 추적하지 못합니다 — 2단에서 멈추는 게 좋습니다.

**`unit`은 장식이 아닙니다.** DTDL은 의미 타입(semantic type)이라는 걸 갖고 있어서, `@type`에 `Velocity`를 넣으면 `unit`은 속도 단위 목록에서만 고를 수 있게 제약됩니다. 단위를 문자열로 아무렇게나 적는 것과 차원이 다릅니다. Day 15에서 겪었던 "mm인 줄 알았는데 m였다" 사고를 모델 레벨에서 막아 줍니다.

**Component와 Relationship을 헷갈리면 안 됩니다.** 베어링은 펌프에서 떼어 독립적으로 존재할 이유가 없으니 Component이고, 모터는 자기 ID와 생애주기를 가진 별개 설비니 Relationship입니다. 판단 기준은 **"이것만 따로 조회·교체·이력관리할 일이 있는가"** 입니다. 있으면 Relationship, 없으면 Component입니다.

### 인스턴스는 이렇게 생깁니다

```json
{
  "$dtId": "P-101A",
  "$metadata": { "$model": "dtmi:daylogs:plant:CentrifugalPump;1" },
  "assetTag": "P-101A",
  "ratedFlow": 120.0,
  "operatingMode": "RUN",
  "driveEndBearing": { "modelNumber": "6310-2RS", "installedOn": "2024-03-11" }
}
```

Day 16에서 정한 태그가 `$dtId`로 들어왔습니다. 이제 트리가 세 개가 아니라, **태그를 축으로 3D 노드·신호·메타데이터가 한 점에서 만납니다.**

### 버전과 온톨로지

모델은 반드시 바뀝니다. DTDL의 원칙은 **"게시된 모델은 수정하지 않고 버전을 올린다"** 입니다. `;1`에 속성을 추가하는 게 아니라 `;2`를 새로 올리고, 인스턴스를 순차적으로 옮깁니다. 이미 그 모델로 쌓인 데이터와 질의가 있기 때문입니다.

그리고 모델을 백지에서 쓰지 마세요. 마이크로소프트가 공개한 **DTDL 기반 산업 온톨로지**가 있습니다 — 건물은 RealEstateCore(Brick/Haystack 계보), 제조는 제조 온톨로지, 에너지는 그리드 온톨로지입니다. 남의 모델을 그대로 쓰는 게 목적이 아니라, **"펌프에 보통 어떤 속성을 두는가"에 대한 합의된 답을 보고 시작하는 것**이 목적입니다. 빈 파일에서 시작하면 반드시 중요한 걸 빠뜨립니다.

---

## 4. Asset Administration Shell — 자산이 스스로 들고 다니는 서류철

**AAS**는 독일 Plattform Industrie 4.0과 IDTA(Industrial Digital Twin Association)가 만든 표준으로, IEC 63278로 국제 표준화가 진행 중입니다. DTDL이 "클라우드의 트윈 그래프를 기술하는 언어"라면, AAS는 **"자산 하나가 자기 정보를 담아 들고 다니는 표준 서류철"** 에 가깝습니다.

출발점이 다릅니다. AAS는 **공급망**에서 태어났습니다. 펌프 제조사가 고객에게 펌프를 납품할 때, 제품 사양서·CAD 파일·사용설명서·에너지 효율 등급·탄소발자국을 PDF 묶음이 아니라 **기계가 읽는 표준 포맷**으로 함께 넘기자는 발상입니다. EU 디지털 제품 여권(DPP) 논의와 맞물리면서 유럽 제조 공급망에서 존재감이 커졌습니다.

### 구조

```
AAS (자산 하나당 하나)
├─ Asset Information     ← globalAssetId (IRI/IRDI 같은 전역 식별자)
└─ Submodels             ← 측면별로 쪼갠 정보 묶음
   ├─ Nameplate          ← 제조사, 모델명, 시리얼, 제조일
   ├─ TechnicalData      ← 정격 유량, 양정, 재질
   ├─ Documentation      ← 매뉴얼, 도면 (첨부 파일 포함)
   ├─ OperationalData    ← 운전 데이터
   └─ CarbonFootprint    ← 제품 탄소발자국
```

핵심은 **Submodel**입니다. 하나의 자산에 대한 정보를 목적별로 분리된 묶음으로 담고, 각 묶음을 **독립적으로 표준화**합니다. IDTA는 Submodel Template을 계속 발행하고 있어서, 어느 제조사의 AAS를 받아도 Nameplate Submodel의 "제조사명" 필드는 같은 자리에 같은 이름으로 있습니다.

필드마다 **semanticId**가 붙는 것도 특징입니다. `ManufacturerName`이라는 필드 이름 옆에 ECLASS나 IEC CDD의 사전 ID가 달려서, 이름이 달라도 같은 개념임을 기계가 압니다. DTDL의 `unit`·의미 타입보다 한 단계 더 나아간, **외부 사전에 의미를 위임하는** 방식입니다.

AAS는 교환 방식도 정해 놓았습니다.

- **AASX** — 자산 정보와 첨부 파일(도면·매뉴얼)을 한 패키지로 묶은 파일. USB로 건네거나 메일로 보낼 수 있습니다
- **REST API** — 서버에 올려 두고 조회하는 방식. `GET /shells/{id}/submodels/{idShort}` 형태
- Type 1(정적 파일) / Type 2(조회 가능 서버) / Type 3(능동적으로 협상하는 자산)로 성숙도를 나눕니다

> 💡 **실무 팁**: 유럽 설비를 들여올 때 제조사에 "AASX 패키지가 있느냐"고 물어보는 것만으로 작업 몇 주가 줄 수 있습니다. 명판 사진을 찍어 수기 입력하던 Nameplate 정보를 그대로 임포트할 수 있기 때문입니다. 없다고 해도 손해는 없습니다.

### DTDL vs AAS

| | DTDL | AAS |
|---|---|---|
| 출신 | 마이크로소프트 / 클라우드 IoT | Plattform Industrie 4.0 / 독일 제조 |
| 표준화 | 공개 사양 (MIT), 사실상 표준 | IEC 63278 국제 표준화 진행 |
| 단위 | 모델(타입) 중심 | 자산 인스턴스 중심 |
| 강점 | 그래프 질의, 타입 상속, 클라우드 런타임 | 공급망 교환, 첨부 파일, 외부 사전 연계 |
| 약점 | Azure 생태계 바깥 런타임이 적음 | 질의·관계 표현이 약하고 구조가 장황함 |
| 잘 맞는 경우 | 실시간 모니터링·시각화 트윈 | 제품 이력·공급망·규제 대응 |

**둘은 경쟁 관계라기보다 층이 다릅니다.** 실무에서 흔한 조합은 이렇습니다. 제조사에게서 **AAS로 자산 기본 정보를 받아**(명판·사양·문서), 운영 트윈에서는 **DTDL 모델로 실시간 상태를 다룹니다.** 둘을 잇는 변환은 완전 자동화되지 않지만, Nameplate·TechnicalData 수준의 매핑은 한 번 짜 두면 설비 종류마다 재사용됩니다.

선택 기준을 하나로 줄이면 이렇습니다. **외부(공급사·고객·규제기관)와 자산 정보를 주고받을 일이 있으면 AAS를 고려하고, 사내에서 실시간 트윈을 돌리는 게 전부면 DTDL 하나로 충분합니다.** 그리고 어느 쪽도 쓰지 않기로 했더라도, **둘 중 하나의 구조를 베껴서 자체 스키마를 만드세요.** 백지에서 만든 스키마는 반드시 Property/Telemetry 구분과 단위 처리에서 같은 실수를 반복합니다.

---

## 5. 모델을 Unity 쪽으로 가져오기

모델을 썼다면 이제 런타임이 그걸 알아야 합니다. Day 16에서 만든 `AssetRegistry`에 **"이 태그의 타입은 무엇이고, 그 타입은 어떤 속성을 갖는가"** 가 추가되는 형태입니다.

여기서 흔한 함정 하나. **DTDL JSON을 Unity 런타임에서 직접 파싱하려 들지 마세요.** JSON-LD 해석, `extends` 전개, DTMI 해석은 생각보다 복잡하고 모바일/WebGL 빌드에서 비용이 큽니다. 대신 **빌드 시점에 평탄화(flatten)** 합니다.

```python
# 빌드 파이프라인: DTDL 모델 → Unity가 읽을 평탄화 스키마
# extends 를 모두 전개하고, 런타임에 필요한 것만 남긴다.

def flatten(dtmi, models, seen=None):
    seen = seen or set()
    if dtmi in seen:
        raise ValueError(f"상속 순환: {dtmi}")
    seen.add(dtmi)

    model = models[dtmi]
    parents = model.get("extends", [])
    if isinstance(parents, str):
        parents = [parents]

    contents = {}
    for p in parents:                      # 부모 먼저, 자식이 덮어쓴다
        contents.update(flatten(p, models, set(seen)))

    for c in model.get("contents", []):
        kinds = c["@type"] if isinstance(c["@type"], list) else [c["@type"]]
        contents[c["name"]] = {
            "kind": next(k for k in kinds
                         if k in ("Property", "Telemetry",
                                  "Relationship", "Component")),
            "schema": c.get("schema"),
            "unit": c.get("unit"),
            "display": c.get("displayName", {}).get("ko") or c["name"],
        }
    return contents
```

결과는 설비 타입별 평탄 딕셔너리이고, 이걸 `Resources`나 Addressable에 JSON 하나로 떨어뜨립니다. 런타임 쪽은 이 정도만 알면 됩니다.

```csharp
[Serializable]
public class FieldSpec
{
    public string kind;      // Property | Telemetry | Relationship | Component
    public string schema;    // double | string | boolean | ...
    public string unit;      // millimetrePerSecond ...
    public string display;   // 진동 RMS
}

public class TwinSchema
{
    readonly Dictionary<string, Dictionary<string, FieldSpec>> _byModel;

    public FieldSpec Resolve(string modelId, string field)
    {
        return _byModel.TryGetValue(modelId, out var fields)
               && fields.TryGetValue(field, out var spec) ? spec : null;
    }
}
```

이 한 겹을 두는 것만으로 생기는 변화가 큽니다.

- **상세 패널을 설비마다 만들지 않습니다.** 모델 ID로 필드 목록을 받아 라벨·단위·포맷을 자동 생성합니다. 새 설비 타입이 들어와도 UI 코드는 그대로입니다
- **단위가 화면까지 따라옵니다.** 게이지에 `4.2`만 찍히는 게 아니라 `4.2 mm/s`가 찍히고, 단위 환산도 한 곳에서 처리됩니다
- **모델에 없는 필드가 들어오면 잡힙니다.** 수집 측이 오타 난 키를 보냈을 때 조용히 무시되는 대신 경고가 뜹니다
- **Telemetry와 Property의 처리 경로가 갈립니다.** Telemetry는 실시간 버퍼로, Property는 캐시해 두고 변경 시에만 갱신하는 식으로 — 이 구분이 Day 19~20에서 성능 차이로 직결됩니다

> 💡 **실무 팁**: 평탄화 결과를 git에 커밋해 두면, 모델 변경이 PR diff로 보입니다. "누가 언제 `vibrationRms`의 단위를 g에서 mm/s로 바꿨는가"가 추적 가능해지는 것만으로도 할 일이 하나 줄어듭니다.

---

## 📝 핵심 요약

1. 센서는 숫자만 보내고 단위·의미·정상범위는 보내지 않는다. 그 숫자를 해석하는 데 필요한 전부가 **메타데이터**이고, 스키마 없는 JSON에 쌓으면 설비 수백 대 규모에서 반드시 무너진다.
2. **모델(타입)과 인스턴스를 분리**하는 것이 모든 트윈 메타데이터 표준의 출발점이다. 분리하면 검증·타입 기준 질의·UI 재사용·팀 간 계약이 한꺼번에 따라온다.
3. **DTDL**은 Interface·Property·Telemetry·Relationship·Component 다섯 개로 모델을 기술한다. **Property는 그래프에 저장되어 질의 가능하고 Telemetry는 흘러가는 이벤트**라는 구분이 가장 자주 틀리는 지점이다.
4. Component는 떼어서 따로 관리할 일이 없는 부품, **Relationship은 자기 ID와 생애주기를 가진 별개 설비**에 쓴다. 모델은 수정하지 않고 `;2`로 버전을 올리며, 산업 온톨로지를 출발점으로 삼아 백지에서 시작하지 않는다.
5. **AAS**는 자산 인스턴스가 Submodel 묶음으로 자기 정보를 들고 다니는 표준이다. 공급망 교환·첨부 파일·외부 사전(semanticId) 연계가 강점이고, 유럽 설비에서는 AASX 패키지를 받을 수 있는지 먼저 물어볼 가치가 있다.
6. 외부와 자산 정보를 주고받으면 AAS, 사내 실시간 트윈이 전부면 DTDL이면 충분하다. **자체 스키마를 만들더라도 둘 중 하나의 구조를 베낄 것.**
7. Unity에는 DTDL을 그대로 넣지 말고 **빌드 시점에 `extends`를 전개한 평탄화 스키마**를 전달한다. 상세 패널·단위 표기·필드 검증이 설비 타입과 무관하게 한 번의 코드로 해결된다.

---

## 🔗 참고 자료

- [DTDL v3 언어 사양 (Azure/opendigitaltwins-dtdl)](https://github.com/Azure/opendigitaltwins-dtdl/blob/master/DTDL/v3/DTDL.v3.md)
- [Azure Digital Twins — 사용자 지정 모델 이해하기](https://learn.microsoft.com/en-us/azure/digital-twins/concepts-models)
- [Azure Digital Twins — 산업 온톨로지로 모델 시작하기](https://learn.microsoft.com/en-us/azure/digital-twins/concepts-ontologies)
- [IDTA — Asset Administration Shell 사양 문서](https://industrialdigitaltwin.org/en/content-hub/aasspecifications)

---

*⬅️ 이전: [Day 16 — 자산 계층 구조와 명명 규칙: 설비 태그와 3D 노드 매핑](../day-16/)  |  다음: [Day 18 — 프로젝트 셋업과 glTF/FBX 임포트 파이프라인](../day-18/) ➡️*
