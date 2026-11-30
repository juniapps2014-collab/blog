---
title: "Day 18 — 프로젝트 셋업과 glTF/FBX 임포트 파이프라인"
date: 2026-11-30
weight: 18
---

> **Phase 4: Unity로 트윈 띄우기** | 예상 학습 시간: 35분

---

## 🎯 학습 목표

- 디지털 트윈용 Unity 프로젝트를 게임 프로젝트와 다른 기준(렌더 파이프라인·색공간·단위·카메라 정밀도)으로 셋업할 수 있다
- 에디터 임포트(FBX)와 런타임 로딩(glTF)을 목적에 따라 나눠 쓰고, glTFast로 런타임에 모델을 불러와 태그 기준으로 등록할 수 있다
- `AssetPostprocessor`로 스케일·머티리얼·읽기 플래그를 자동 교정해 수백 개 설비 자산을 사람 손 없이 일관되게 들여올 수 있다

---

## 1. Phase 3까지 만든 것을 Unity로 가져오는 자리

지난 2주 동안 만든 것을 정리하면 이렇습니다.

- **Phase 2**: MQTT/OPC UA로 들어오는 센서 스트림과, 그걸 쌓는 시계열 DB
- **Day 13**: STEP/IFC에서 경량화해 뽑은 **glTF 자산**
- **Day 15**: Z-up → Y-up, mm → m로 정렬된 **좌표계와 원점**
- **Day 16**: `P-101A` 같은 **설비 태그**와 3D 노드의 매핑
- **Day 17**: 태그마다 붙은 **평탄화 스키마**(타입·필드·단위)

오늘부터 Phase 4는 이 네 갈래를 Unity 씬 하나에서 합칩니다. 그리고 그 첫 단계가 **프로젝트를 어떻게 세팅하고 자산을 어떤 경로로 들여올 것인가**입니다.

이 결정을 대충 하고 넘어가면 나중에 반드시 되돌아옵니다. 설비 300개를 다 임포트한 뒤에 "색공간이 Gamma였다"거나 "메시 Read/Write가 전부 켜져 있어 메모리가 두 배"라는 걸 알게 되면, 고치는 비용이 처음 설정하는 비용의 수십 배가 됩니다. Day 18은 **되돌아올 일을 줄이는 날**입니다.

---

## 2. 트윈 프로젝트의 초기 설정 — 게임과 다른 지점

Unity 60일 시리즈에서 프로젝트를 만드는 법은 이미 다뤘으니(/unity/day-02/ 참고), 여기서는 **트윈이라서 달라지는 것만** 봅니다.

### 렌더 파이프라인은 URP

트윈의 최종 목적지는 대개 현장 사무실 PC, 벽걸이 대시보드, 태블릿, 그리고 WebGL입니다. HDRP의 고급 조명은 쓸 일이 거의 없고, 반대로 WebGL 지원이 없다는 게 치명적입니다. **URP를 기본값으로 두세요.**

설정에서 먼저 손봐야 할 것들입니다.

| 항목 | 게임 기본값 | 트윈 권장 | 이유 |
|---|---|---|---|
| Color Space | Linear | **Linear** (확인 필수) | 금속·플라스틱 재질 구분이 제대로 나온다 |
| Shadow Distance | 50m | **150~300m** | 공장 전체 뷰에서 그림자가 중간에 끊기지 않게 |
| Shadow Cascades | 4 | **2~4** | 넓은 씬에서 2단은 계단이 보인다 |
| Anti-aliasing | FXAA | **SMAA 또는 MSAA 4x** | 배관·프레임 같은 가는 직선이 많아 에일리어싱이 심하다 |
| Static Batching | 켜짐 | **켜짐** | 움직이지 않는 구조물이 씬의 90%다 |

마지막 항목이 트윈의 특징을 잘 보여줍니다. **게임은 대부분이 움직이지만, 공장은 대부분이 안 움직입니다.** 배관·철골·바닥·벽은 영원히 그 자리에 있고, 실제로 변하는 건 색깔·게이지·몇 개의 회전축뿐입니다. 이 비대칭을 활용하는 것이 트윈 최적화의 거의 전부입니다.

### 카메라 클리핑과 깊이 정밀도

트윈에서 가장 흔한 초보 실수가 이것입니다. 공장 전체가 보여야 하니 Far Clip을 `10000`으로 올리고, 밸브 손잡이를 가까이서 봐야 하니 Near Clip을 `0.01`로 내립니다.

그 순간 **Z-fighting**이 시작됩니다. 멀리 있는 벽과 배관이 서로 깜빡이며 겹쳐 그려집니다. 깊이 버퍼 정밀도는 Far가 아니라 **Far/Near 비율**에 지배되기 때문입니다. `10000/0.01 = 1,000,000`은 24비트 깊이 버퍼가 감당할 범위를 넘어섭니다.

실무 기준은 이렇습니다.

- **Near를 0.1 이상으로 올립니다.** 0.01을 0.1로 바꾸는 것만으로 정밀도가 10배 좋아집니다. 설비를 10cm 앞까지 붙어서 볼 일은 없습니다
- **Far는 실제 필요한 만큼만.** 공장 한 동이면 500m면 충분합니다. 1000을 넘길 이유가 거의 없습니다
- 그래도 모자라면 **카메라를 두 대로 나눕니다.** 원경 카메라(10~2000m)와 근경 카메라(0.1~10m)를 `clearFlags`로 겹쳐 그리는 고전적인 방법이 여전히 유효합니다

> 💡 **실무 팁**: Z-fighting이 보이면 반사적으로 메시를 의심하지 말고 카메라 Near부터 확인하세요. CAD에서 온 모델은 면이 겹쳐 있는 경우도 많지만, 현장에서 만나는 깜빡임의 절반 이상은 Near Clip이 너무 작아서 생깁니다.

### 폴더 구조와 패키지

자산이 수백 개로 늘어나므로 처음부터 규칙을 박아 둡니다. Day 16에서 정한 태그 체계를 폴더 구조에도 그대로 씁니다.

```
Assets/
├─ Twin/
│  ├─ Models/           ← 임포트된 FBX/glTF (영역별 하위 폴더)
│  │  ├─ Area01/
│  │  └─ Area02/
│  ├─ Materials/        ← 공유 머티리얼 (설비별로 만들지 않는다)
│  ├─ Schema/           ← Day 17 평탄화 스키마 JSON
│  └─ Prefabs/          ← 설비 타입별 프리팹
├─ Scripts/
│  ├─ Data/             ← MQTT 수신, 버퍼 (Day 19)
│  ├─ Binding/          ← 값 → 시각 요소 (Day 20)
│  └─ Editor/           ← AssetPostprocessor 등 임포트 자동화
└─ StreamingAssets/
   └─ Runtime/          ← 런타임에 로드할 .glb
```

패키지는 Package Manager에서 두 개만 먼저 넣습니다.

- **Unity glTFast** (`com.unity.cloud.gltfast`) — glTF/GLB 런타임 로딩과 에디터 임포트
- **Newtonsoft Json** (`com.unity.nuget.newtonsoft-json`) — Day 17 스키마와 MQTT 페이로드 파싱. `JsonUtility`로는 중첩 딕셔너리를 못 다룹니다

---

## 3. glTF와 FBX — 어느 쪽을 언제 쓰나

Day 13에서 "경량화 결과는 glTF로"라고 했는데, Unity 안에서는 FBX도 여전히 쓸모가 있습니다. 둘은 **경쟁 포맷이 아니라 쓰이는 시점이 다릅니다.**

| | FBX | glTF / GLB |
|---|---|---|
| 성격 | 저작 도구 교환 포맷 | 런타임 전송 포맷 |
| Unity 임포트 | 네이티브 지원 | glTFast 패키지 필요 |
| **런타임 로딩** | 사실상 불가 | **핵심 용도** |
| 머티리얼 | 변환 필요, 손실 많음 | PBR 메탈릭-러프니스 그대로 |
| 파일 크기 | 큼 | Draco/메시 압축 시 1/5~1/10 |
| 단위 | 모호 (스케일 팩터 지옥) | **미터 고정** |
| 좌표계 | 도구마다 다름 | **Y-up 고정** |

표 아래 두 줄이 트윈에서 특히 중요합니다. **glTF는 단위와 좌표계를 사양 차원에서 못 박아 놓았습니다.** Day 15에서 그렇게 고생했던 "mm인가 m인가" 문제가 glTF 경로에서는 생기지 않습니다. FBX는 저작 도구가 심어 놓은 스케일 팩터를 Unity가 재해석하면서 0.01배/100배 사고가 주기적으로 터집니다.

그래서 실무의 기본 전략은 이렇게 갈립니다.

**빌드에 포함되는 고정 구조물 → FBX 또는 glTF 에디터 임포트.** 건물, 철골, 바닥, 주요 배관처럼 프로젝트 수명 동안 거의 안 바뀌는 것들입니다. 에디터에서 임포트해 두면 정적 배칭·라이트맵·LOD를 전부 미리 구워 둘 수 있습니다.

**현장마다 달라지는 설비 → GLB 런타임 로딩.** 같은 애플리케이션을 공장 A와 공장 B에 배포해야 하는데 설비 배치가 다르다면, 모델을 빌드에 넣지 않고 서버에서 내려받습니다. 설비 한 대 추가에 앱 재빌드가 필요 없어집니다.

> 💡 **실무 팁**: "전부 런타임 로딩으로 하면 유연하지 않나?"는 유혹을 조심하세요. 런타임 로딩은 라이트맵을 못 굽고, 정적 배칭이 제한되고, 첫 로딩에 수 초가 걸립니다. **바뀌는 것만 런타임으로** 두는 게 맞습니다.

---

## 4. glTFast로 런타임에 설비 불러오기

Day 16에서 만든 `AssetRegistry`에 모델을 실제로 연결하는 부분입니다. 태그별로 GLB를 하나씩 받아 씬에 붙이고, 로드가 끝난 노드를 레지스트리에 등록합니다.

```csharp
using System;
using System.Threading;
using System.Threading.Tasks;
using GLTFast;
using UnityEngine;

[Serializable]
public class AssetPlacement
{
    public string tag;        // "P-101A"
    public string modelUrl;   // "models/pump_cf_80.glb"
    public Vector3 position;  // Day 15에서 정렬된 월드 좌표 (m)
    public Vector3 rotation;
}

public class TwinSceneLoader : MonoBehaviour
{
    [SerializeField] string baseUrl = "http://twin-assets.local/";
    [SerializeField] Transform sceneRoot;

    readonly AssetRegistry _registry = new();

    public async Task LoadAsync(AssetPlacement[] placements, CancellationToken ct)
    {
        foreach (var p in placements)
        {
            ct.ThrowIfCancellationRequested();

            var gltf = new GltfImport();
            bool ok = await gltf.Load(baseUrl + p.modelUrl, cancellationToken: ct);
            if (!ok)
            {
                Debug.LogError($"[Twin] 모델 로드 실패: {p.tag} / {p.modelUrl}");
                continue;   // 설비 한 대 때문에 전체가 멈추면 안 된다
            }

            var node = new GameObject(p.tag);
            node.transform.SetParent(sceneRoot, false);
            node.transform.localPosition = p.position;
            node.transform.localEulerAngles = p.rotation;

            await gltf.InstantiateMainSceneAsync(node.transform);

            _registry.Register(p.tag, node.transform);
        }
    }
}
```

눈여겨볼 지점 세 가지입니다.

**실패를 삼키지 말고 건너뛰되 반드시 로그를 남깁니다.** 트윈은 설비 수백 대를 로드하는데, 그중 하나의 URL이 틀렸다고 전체 화면이 비면 운영자가 원인을 못 찾습니다. 어느 태그가 실패했는지가 로그에 남아야 합니다.

**`GltfImport`를 모델 URL 단위로 캐시해야 합니다.** 위 코드는 설명을 위해 매번 새로 만들었지만, 같은 모델(`pump_cf_80.glb`)을 쓰는 펌프가 80대라면 80번 다운로드·파싱합니다. 실제로는 URL → `GltfImport` 딕셔너리를 두고 **한 번 로드해 여러 번 인스턴스화**합니다. `InstantiateMainSceneAsync`는 같은 `GltfImport`에 대해 여러 번 호출할 수 있습니다.

**부모 GameObject를 따로 만들고 거기에 인스턴스화합니다.** glTF 내부의 루트 노드 이름은 CAD 변환 결과라 제멋대로입니다(`Part_00173` 같은). 태그 이름의 빈 부모를 만들어 그 아래에 붙이면, 씬 하이어라키에서 설비를 이름으로 찾을 수 있고 위치/회전을 적용할 안정적인 기준점도 생깁니다.

### 수백 대를 동시에 로드하면 생기는 일

`foreach`로 순차 로드하면 설비 300대에 수십 초가 걸립니다. 그렇다고 전부 `Task.WhenAll`로 던지면 네트워크와 메인 스레드가 동시에 터지면서 더 느려지거나 프레임이 완전히 멈춥니다.

현실적인 타협은 **동시 실행 수를 제한하는 것**입니다.

```csharp
using var gate = new SemaphoreSlim(4);   // 동시 4개까지만

var tasks = placements.Select(async p =>
{
    await gate.WaitAsync(ct);
    try   { await LoadOneAsync(p, ct); }
    finally { gate.Release(); }
});

await Task.WhenAll(tasks);
```

그리고 **로드 순서를 카메라 기준으로 정렬**하면 체감이 크게 달라집니다. 초기 카메라에서 가까운 설비부터 로드하면, 전체가 끝나기 전에 이미 화면이 그럴듯해집니다. 사용자가 느끼는 로딩 시간은 "전부 뜰 때까지"가 아니라 "볼 만해질 때까지"입니다.

---

## 5. AssetPostprocessor로 임포트를 자동 교정하기

에디터 임포트 쪽의 핵심 도구입니다. 설비 자산이 300개면, 임포트 설정을 사람이 클릭으로 맞추는 건 불가능합니다. 반드시 한 번은 빠뜨리고, 그 하나가 나중에 문제를 일으킵니다.

`AssetPostprocessor`는 **에셋이 임포트되는 순간 코드로 설정을 강제**합니다.

```csharp
using UnityEditor;
using UnityEngine;

public class TwinModelPostprocessor : AssetPostprocessor
{
    const string TwinModelRoot = "Assets/Twin/Models/";

    void OnPreprocessModel()
    {
        if (!assetPath.StartsWith(TwinModelRoot)) return;

        var importer = (ModelImporter)assetImporter;

        // 1. 스케일 사고를 원천 차단한다 (Day 15)
        importer.useFileScale = false;
        importer.globalScale  = 1f;

        // 2. 설비 모델에 카메라/라이트가 섞여 들어오는 것을 막는다
        importer.importCameras = false;
        importer.importLights  = false;

        // 3. 정적 구조물에는 애니메이션도 리그도 필요 없다
        importer.importAnimation = false;
        importer.animationType   = ModelImporterAnimationType.None;

        // 4. 메모리 두 배를 먹는 주범. 런타임에 메시를 건드릴 때만 켠다
        importer.isReadable = false;

        // 5. 충돌체는 피킹용으로 필요한 것만 나중에 코드로 붙인다 (Day 22)
        importer.addCollider = false;

        // 6. CAD 모델은 법선이 깨져 오는 경우가 많다
        importer.importNormals = ModelImporterNormals.Calculate;
        importer.normalSmoothingAngle = 60f;

        // 7. 머티리얼은 임포트하지 않고 공용 머티리얼로 교체한다
        importer.materialImportMode = ModelImporterMaterialImportMode.None;
    }

    void OnPostprocessModel(GameObject root)
    {
        if (!assetPath.StartsWith(TwinModelRoot)) return;

        // Day 16 명명 규칙 위반을 임포트 시점에 잡는다
        foreach (var t in root.GetComponentsInChildren<Transform>(true))
        {
            if (t.name.Contains(" "))
                Debug.LogWarning(
                    $"[Twin] 노드 이름에 공백: '{t.name}' ({assetPath})", root);
        }
    }
}
```

각 항목이 왜 거기 있는지가 중요합니다.

**`isReadable = false`** 가 체감 효과가 가장 큽니다. 켜져 있으면 메시가 GPU와 CPU 메모리에 **양쪽 다** 올라갑니다. 공장 전체 모델에서 이것 하나로 메모리가 2배 차이 납니다. 런타임에 메시 정점을 읽어야 하는 특수한 경우에만 개별적으로 켜세요.

**`materialImportMode = None`** 은 처음엔 이상해 보입니다. 머티리얼을 안 가져오면 전부 회색으로 나오니까요. 하지만 이게 트윈에서는 맞습니다. CAD에서 변환된 모델은 파트마다 머티리얼이 따로 생겨서, 설비 300대를 임포트하면 **머티리얼이 수천 개**로 늘어납니다. 그러면 배칭이 전혀 안 되고 드로우콜이 폭발합니다. 대신 `Assets/Twin/Materials/`에 **금속/플라스틱/도장/배관** 같은 공용 머티리얼 10여 개를 만들어 두고, 노드 이름 규칙이나 수작업으로 할당합니다. 드로우콜이 수천에서 수십으로 떨어집니다.

**`importNormals = Calculate`** 는 CAD 출신 모델 특유의 문제에 대한 대응입니다. STEP/IFC를 삼각형으로 변환하는 과정에서 법선이 뒤집히거나 빠지는 경우가 흔하고, 그 결과가 "특정 각도에서만 면이 새까맣게 보이는" 증상입니다. 부드러움 각도 60도는 기계 부품에 무난한 출발값입니다.

> 💡 **실무 팁**: `AssetPostprocessor`를 나중에 추가하면 **이미 임포트된 자산에는 적용되지 않습니다.** 프로젝트 첫날에 이 스크립트부터 쓰세요. 뒤늦게 넣었다면 `Assets/Twin/Models` 폴더를 선택하고 우클릭 → Reimport로 전부 다시 임포트해야 합니다.

---

## 6. 씬에 300대를 올리기 전에 정할 것들

자산을 들여왔으면 이제 씬에 배치합니다. 이때 미리 정해 두면 Phase 4 내내 편한 것들입니다.

**하이어라키는 Day 16의 자산 계층을 그대로 따릅니다.**

```
TwinRoot
├─ Area01_Utility
│  ├─ P-101A        ← Day 16 태그 = GameObject 이름
│  ├─ P-101B
│  └─ HX-201
└─ Area02_Process
   └─ ...
```

씬 하이어라키가 설비 트리와 같으면 `transform.Find("Area01_Utility/P-101A")`가 그냥 동작하고, 영역 단위 토글·카메라 프리셋·권한 분리가 전부 트리 조작으로 끝납니다. **하이어라키를 데이터 구조로 쓰는 것**이 트윈에서 가장 값싼 설계 결정입니다.

**움직이지 않는 것은 전부 Static으로 표시합니다.** 배관·철골·바닥·벽은 Static 체크박스를 켭니다. 정적 배칭과 라이트맵이 동작하기 시작합니다. 예외는 **회전하는 축, 움직이는 로봇암, 색이 변하는 설비 본체**뿐입니다. 참고로 머티리얼 색상 변경은 Static이어도 가능합니다 — Static이 막는 것은 Transform 변경입니다.

**LOD는 영역 단위로 거는 게 효율적입니다.** 설비 한 대씩 LOD Group을 만들면 관리가 불가능해집니다. 멀리서 볼 때는 영역 전체를 단순화된 덩어리 하나로 바꾸고, 가까이 가면 개별 설비로 교체하는 방식이 트윈에 더 잘 맞습니다. Day 13에서 경량화 단계를 여러 개 뽑아 뒀다면 여기서 쓰입니다.

**첫 프레임의 드로우콜을 지금 측정해 두세요.** Stats 창 하나면 됩니다. 설비를 다 올린 시점의 드로우콜·삼각형 수·SetPass 호출을 기록해 두면, 나중에 UI와 실시간 바인딩을 얹었을 때 무엇이 느려졌는지 비교할 기준이 생깁니다. 기준선 없이 최적화를 시작하면 추측만 하게 됩니다.

---

## 📝 핵심 요약

1. 트윈 프로젝트는 **URP + Linear 색공간**으로 시작하고, 넓은 씬에 맞춰 **Shadow Distance를 150~300m**로, 가는 직선이 많으므로 **SMAA/MSAA**를 켠다. 씬의 90%가 안 움직인다는 비대칭이 트윈 최적화의 출발점이다.
2. **카메라 Near Clip을 0.1 이상으로.** 깊이 정밀도는 Far가 아니라 Far/Near 비율에 지배되므로, Near를 0.01로 두면 Z-fighting이 반드시 생긴다. 현장에서 보는 깜빡임의 절반은 메시가 아니라 Near Clip 탓이다.
3. **FBX와 glTF는 쓰이는 시점이 다르다.** 빌드에 들어가는 고정 구조물은 에디터 임포트, 현장마다 달라지는 설비는 GLB 런타임 로딩. glTF는 **미터·Y-up이 사양으로 고정**되어 Day 15의 단위 사고를 원천 차단한다.
4. glTFast 런타임 로딩에서는 **실패한 태그를 로그에 남기고 건너뛰고**, **같은 모델의 `GltfImport`를 캐시해 여러 번 인스턴스화**하며, **태그 이름의 빈 부모 아래**에 붙인다. 동시 로드는 세마포어로 4개 정도로 제한하고, **카메라에서 가까운 것부터** 로드한다.
5. `AssetPostprocessor`의 `OnPreprocessModel`로 **스케일·법선·Read/Write·머티리얼 모드를 강제**한다. `isReadable = false`는 메모리를 절반으로 줄이고, `materialImportMode = None` + 공용 머티리얼 10여 개는 드로우콜을 수천에서 수십으로 낮춘다.
6. **씬 하이어라키를 Day 16 자산 트리와 일치**시키면 조회·토글·권한이 전부 트리 조작으로 해결된다. 설비를 다 올린 시점의 드로우콜을 기록해 Phase 4의 성능 기준선으로 삼는다.

---

## 🔗 참고 자료

- [Unity Manual — Importing models into Unity](https://docs.unity3d.com/Manual/models-importing.html)
- [Unity Manual — Managing importers with scripts (ScriptedImporter / AssetPostprocessor)](https://docs.unity3d.com/Manual/ScriptedImporters.html)
- [Unity glTFast 공식 문서](https://docs.unity3d.com/Packages/com.unity.cloud.gltfast@6.0/manual/index.html)
- [Khronos — glTF 2.0 사양](https://registry.khronos.org/glTF/specs/2.0/glTF-2.0.html)

---

*⬅️ 이전: [Day 17 — 메타데이터 모델링: DTDL과 Asset Administration Shell](../day-17/)  |  다음: [Day 19 — Unity에서 MQTT 구독해 실시간 데이터 받기](../day-19/) ➡️*
