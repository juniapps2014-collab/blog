---
title: "Day 33 — LLM을 붙인 트윈: 자연어로 설비 상태 질의하기"
date: 2026-12-16
weight: 33
---

> **Phase 6: AI와 예지보전** | 예상 학습 시간: 40분

---

## 🎯 학습 목표

- 트윈에 LLM을 붙일 때 텍스트-투-SQL 한 방이 왜 깨지는지 설명하고, 자산 그래프 조회·시계열 집계·문서 검색을 분리한 도구(tool) 계층을 설계할 수 있다
- 설비 태그·시간 범위·집계 방식을 LLM이 지어내지 못하도록 스키마와 도구 경계로 막는 그라운딩 기법을 적용할 수 있다
- Unity 트윈에서 자연어 질의 패널을 붙여 답변과 함께 카메라 포커스·하이라이트 같은 화면 동작까지 연결하고, 제어 명령에는 승인 게이트를 둘 수 있다

---

## 1. "자연어로 물어보기"가 실제로 요구하는 것

운영자가 트윈 앞에서 던지는 질문은 대체로 이런 모양입니다.

- "3번 라인에서 지난주에 경보가 제일 많이 난 설비가 뭐야?"
- "PUMP-07 진동이 어제부터 왜 올라갔지?"
- "이 베어링 교체 주기가 매뉴얼에 어떻게 돼 있어?"
- "지금 잔여수명 2주 미만인 설비 전부 보여줘"

네 질문이 비슷해 보이지만 **필요한 데이터 소스가 전부 다릅니다.** 첫 번째는 이벤트 테이블 집계, 두 번째는 시계열 + Day 29~32의 예측 결과 + 공정 컨텍스트, 세 번째는 PDF 매뉴얼, 네 번째는 자산 그래프와 예측 테이블 조인입니다.

여기서 첫 번째 설계 실수가 나옵니다. **"데이터베이스 스키마를 프롬프트에 다 넣고 SQL을 생성시키자"**는 접근입니다. 데모에서는 잘 돕니다. 그리고 운영에서 다음과 같이 깨집니다.

| 깨지는 지점 | 실제로 벌어지는 일 |
| --- | --- |
| 태그 이름 | `PUMP-07`, `P-007`, `3번 펌프`가 다 같은 설비인데 LLM이 `WHERE asset_id = '3번 펌프'`를 쓴다 |
| 시간 범위 | "어제"를 서버 UTC 기준으로 잘라 현장의 야간 교대 데이터가 통째로 빠진다 |
| 집계 의미 | 진동 RMS를 단순 `AVG()`로 평균 내서, 10분 스파이크가 8시간 평균에 묻힌다 |
| 성능 | 1초 간격 원시 테이블에 범위 없는 `SELECT *`가 날아가 시계열 DB가 멎는다 |
| 침묵하는 오답 | 테이블이 비어 0행이 나왔는데 "이상 없습니다"로 요약된다 |

마지막 항목이 가장 위험합니다. **데이터가 없는 것과 정상인 것은 완전히 다른데**, 자유 생성된 쿼리의 빈 결과는 그 둘을 구분할 정보를 갖고 있지 않습니다.

그래서 실무에서 쓰는 구조는 "LLM이 SQL을 쓴다"가 아니라 **"LLM이 우리가 만든 도구를 호출한다"**입니다. 쿼리 작성 권한을 모델에서 회수하고, 모델에는 **어떤 도구를 어떤 인자로 부를지 고르는 일**만 맡기는 것이죠.

```
사용자 질의
   ↓
LLM (도구 선택 + 인자 채우기)
   ↓
[resolve_asset] [query_timeseries] [get_prediction] [search_manual] [list_alarms]
   ↓                                                                    ↓
자산 그래프      시계열 DB        예측 결과 테이블      문서 인덱스     이벤트 로그
   ↓
도구 결과(JSON) → LLM 요약 → 답변 + 화면 동작
```

> 💡 **실무 팁**: 도구를 "테이블 하나당 하나"로 만들지 마세요. **운영자의 질문 유형 하나당 하나**로 만듭니다. 질문 로그 50개만 모아 유형별로 묶으면 보통 5~8개 도구로 80%가 덮입니다. 도구가 20개를 넘어가면 모델의 선택 정확도가 눈에 띄게 떨어지기 시작합니다.

---

## 2. 도구 계층 설계 — 모델이 지어낼 수 없게 만들기

### 2.1 자산 해석(resolve)을 1번 도구로

모든 질의의 출발점은 "사용자가 말한 그 설비가 무엇인가"입니다. 이걸 다른 도구 안에 숨기지 말고 **독립된 도구로 노출**하는 게 핵심입니다. 그래야 모호할 때 모델이 되물을 수 있습니다.

```python
RESOLVE_ASSET = {
    "name": "resolve_asset",
    "description": (
        "사용자가 말한 설비 표현(별칭·한글 명칭·부분 태그)을 정규 assetId로 바꾼다. "
        "다른 도구를 부르기 전에 반드시 먼저 호출한다. "
        "후보가 여러 개면 모두 반환하므로, 사용자에게 어느 것인지 되물어라."
    ),
    "input_schema": {
        "type": "object",
        "properties": {
            "query": {"type": "string", "description": "사용자가 쓴 표현 그대로"},
            "line": {"type": "string", "description": "알고 있으면 라인 코드로 범위를 좁힌다"},
        },
        "required": ["query"],
    },
}
```

구현은 Day 16의 명명 규칙과 Day 17의 DTDL 메타데이터를 그대로 활용합니다. 별칭 테이블 + 자산 그래프 경로 검색 + 간단한 문자열 유사도면 충분합니다. 임베딩 검색까지 가지 않아도 되는 경우가 대부분입니다.

```python
def resolve_asset(query: str, line: str | None = None) -> dict:
    cands = alias_index.lookup(normalize(query), line=line)   # 별칭·태그·한글명
    return {
        "candidates": [
            {
                "assetId": c.asset_id,
                "displayName": c.display_name,
                "model": c.dtdl_model,          # dtmi:acme:Pump;1
                "path": c.graph_path,           # Plant-A / Line-3 / PUMP-07
                "score": round(c.score, 3),
            }
            for c in cands[:5]
        ],
        "exact": len(cands) == 1 and cands[0].score > 0.95,
    }
```

`exact` 플래그를 넣어 두면 모델이 "후보가 하나이고 확실하니 바로 다음 도구로 간다"를 판단하기 쉬워집니다. 도구 결과에 **모델이 다음 행동을 고를 때 필요한 메타 정보**를 같이 실어 주는 건 거의 항상 이득입니다.

### 2.2 시계열 조회는 집계를 강제한다

가장 사고가 많이 나는 도구입니다. 원칙은 단순합니다. **원시 데이터는 절대 돌려주지 않고, 집계 방식을 enum으로 가둡니다.**

```python
QUERY_TIMESERIES = {
    "name": "query_timeseries",
    "description": (
        "설비 센서의 시계열을 집계해 반환한다. 원시 샘플은 반환하지 않는다. "
        "진동·전류의 피크를 봐야 하면 agg='max'를, 추세를 보려면 agg='mean'을 쓴다."
    ),
    "input_schema": {
        "type": "object",
        "properties": {
            "assetId": {"type": "string", "description": "resolve_asset이 돌려준 정규 ID"},
            "metric": {"type": "string", "enum": ["vib_rms", "current", "temp", "flow"]},
            "start": {"type": "string", "description": "ISO8601. 상대 표현 금지"},
            "end": {"type": "string"},
            "bucket": {"type": "string", "enum": ["1m", "5m", "1h", "1d"]},
            "agg": {"type": "string", "enum": ["mean", "max", "p95", "count"]},
        },
        "required": ["assetId", "metric", "start", "end", "bucket", "agg"],
    },
}
```

여기에 **서버 쪽 가드**를 반드시 겁니다. 스키마만으로는 부족합니다.

```python
MAX_POINTS = 500

def query_timeseries(assetId, metric, start, end, bucket, agg):
    t0, t1 = parse_iso(start), parse_iso(end)
    n = expected_points(t0, t1, bucket)
    if n > MAX_POINTS:
        # 거절하지 말고 한 단계 거친 버킷으로 올려서 돌려준다
        bucket = coarser_bucket(bucket, target=MAX_POINTS, span=t1 - t0)
        n = expected_points(t0, t1, bucket)

    rows = tsdb.aggregate(assetId, metric, t0, t1, bucket, agg)
    return {
        "assetId": assetId, "metric": metric, "bucket": bucket, "agg": agg,
        "unit": metric_unit(metric),
        "points": [{"t": r.t.isoformat(), "v": round(r.v, 3)} for r in rows],
        "coverage": round(len(rows) / n, 3) if n else 0.0,   # 결측 비율의 반대말
        "note": "coverage가 0.8 미만이면 데이터 결측 가능성을 답변에 명시할 것",
    }
```

`coverage`와 `note`가 1장에서 말한 "침묵하는 오답"을 막는 장치입니다. 0행이 나왔을 때 모델은 `coverage: 0.0`을 보고 "정상"이 아니라 "데이터가 없다"고 말하게 됩니다. **도구 결과 JSON 안에 판단 지침을 끼워 넣는 것**은 프롬프트를 길게 쓰는 것보다 훨씬 잘 듣습니다. 질문과 같은 자리에 있는 지침이니까요.

시간 표현도 모델에게 맡기지 않습니다. `"어제"`를 해석하는 별도 도구를 두거나, 시스템 프롬프트에 **현재 시각과 현장 타임존, 교대 경계**를 박아 둡니다.

```
현재 시각: 2026-12-16T09:12:00+09:00 (Asia/Seoul)
교대 경계: 주간 08:00–20:00, 야간 20:00–08:00
"어제"는 전일 08:00 ~ 당일 08:00(현지시)을 의미한다.
```

### 2.3 예측과 문서는 별도 도구로

Day 32에서 만든 예측 페이로드는 그대로 도구 하나가 됩니다. 중요한 건 `confidence`와 `confidenceReason`을 **그대로 모델에 전달**하는 것입니다.

```python
def get_prediction(assetId: str) -> dict:
    p = prediction_store.latest(assetId)
    return {
        "assetId": assetId,
        "rulDaysP50": p.p50, "rulDaysP10": p.p10, "rulDaysP90": p.p90,
        "confidence": p.confidence,
        "confidenceReason": p.confidence_reason,
        "modelVersion": p.model_version,
        "note": (
            "confidence가 'low'이면 수치를 인용하지 말고 예측 보류 사유만 전달할 것. "
            "'medium'이면 점 추정 대신 범위를 주 단위로 반올림해 말할 것."
        ),
    }
```

Day 32에서 UI에 걸었던 규칙을 **언어 채널에도 똑같이** 거는 것입니다. 화면에서는 숫자를 지워 놓고 챗봇은 "38.2일 남았습니다"라고 답하면, 신뢰도 설계가 통째로 무너집니다. 트윈에 입구가 여러 개 생기면 규칙은 한 곳에 두고 모든 입구가 같은 규칙을 통과하게 만들어야 합니다.

매뉴얼 검색은 전형적인 RAG입니다. 다만 트윈에서는 한 가지가 다릅니다. **검색 범위를 자산 모델로 좁힐 수 있다**는 점입니다.

```python
def search_manual(assetId: str, question: str) -> dict:
    model = asset_graph.model_of(assetId)        # dtmi:acme:Pump;1
    hits = doc_index.search(question, filter={"applies_to": model}, top_k=4)
    return {
        "chunks": [
            {"text": h.text, "source": h.doc_title, "page": h.page, "score": round(h.score, 3)}
            for h in hits
        ],
        "note": "답변에 인용한 내용은 반드시 source와 page를 함께 밝힐 것",
    }
```

DTDL 모델 ID로 필터를 걸면 "다른 기종 매뉴얼을 보고 답하는" 흔한 사고가 구조적으로 사라집니다. Day 17에서 메타데이터 모델링에 들인 품이 여기서 돌아옵니다.

> 💡 **실무 팁**: 모든 도구 결과에 `source`에 해당하는 필드를 넣고, 시스템 프롬프트에 "도구 결과에 없는 내용은 말하지 않는다"를 한 줄 박아 두세요. 환각을 0으로 만들진 못하지만, **답변 검증이 사람 눈으로 30초 안에 끝나는 형태**가 됩니다. 운영에서는 이게 더 중요합니다.

---

## 3. 대화 루프와 화면 동작 연결

도구 호출 루프 자체는 단순합니다. 모델이 도구를 부르면 실행해서 결과를 돌려주고, 더 부를 게 없을 때까지 반복합니다.

```python
import anthropic

client = anthropic.Anthropic()
TOOLS = [RESOLVE_ASSET, QUERY_TIMESERIES, GET_PREDICTION, SEARCH_MANUAL, LIST_ALARMS,
         FOCUS_ASSET]

def ask(messages: list[dict]) -> dict:
    ui_actions = []
    for _ in range(8):                        # 무한 루프 방지 상한
        resp = client.messages.create(
            model="claude-opus-5",
            max_tokens=2048,
            system=SYSTEM_PROMPT,             # 현재 시각·타임존·교대·답변 규칙
            tools=TOOLS,
            messages=messages,
        )
        messages.append({"role": "assistant", "content": resp.content})

        if resp.stop_reason != "tool_use":
            return {"text": text_of(resp), "uiActions": ui_actions}

        results = []
        for block in resp.content:
            if block.type != "tool_use":
                continue
            out = TOOL_IMPL[block.name](**block.input)
            if block.name == "focus_asset":
                ui_actions.append(out)        # 화면 동작은 따로 모은다
            results.append({
                "type": "tool_result",
                "tool_use_id": block.id,
                "content": json.dumps(out, ensure_ascii=False),
            })
        messages.append({"role": "user", "content": results})

    return {"text": "질의를 완료하지 못했습니다.", "uiActions": ui_actions}
```

반복 상한(여기서는 8)은 반드시 둡니다. 도구가 계속 빈 결과를 돌려주면 모델이 인자를 조금씩 바꿔 가며 무한히 시도하는 일이 실제로 일어납니다.

### 3.1 답변만으로 끝내지 않기 — 트윈이기 때문에

LLM을 붙인 트윈이 일반 챗봇과 갈리는 지점이 여기입니다. **답은 3D 화면 위에 있어야 합니다.** "PUMP-07의 진동이 어제부터 올라갔습니다"라는 문장만 주고 끝내면, 운영자는 그 설비를 직접 찾아 클릭해야 합니다.

그래서 `focus_asset` 같은 **화면 동작 도구**를 함께 노출합니다. 반환값은 데이터가 아니라 Unity에 보낼 명령입니다.

```python
FOCUS_ASSET = {
    "name": "focus_asset",
    "description": (
        "특정 설비를 3D 화면에서 강조하고 카메라를 이동시킨다. "
        "답변에서 설비를 언급할 때 함께 호출한다. 여러 설비면 각각 호출한다."
    ),
    "input_schema": {
        "type": "object",
        "properties": {
            "assetId": {"type": "string"},
            "highlight": {"type": "string", "enum": ["normal", "warning", "critical"]},
            "reason": {"type": "string", "description": "강조 사유 한 줄. 라벨로 표시된다"},
        },
        "required": ["assetId", "highlight"],
    },
}
```

Unity 쪽은 Day 22의 오브젝트 피킹·상세 패널 코드를 재사용합니다. 받은 액션을 큐에 넣고 순서대로 소비하면 됩니다.

```csharp
public class TwinChatActions : MonoBehaviour
{
    [SerializeField] private AssetRegistry registry;     // Day 16의 태그↔노드 매핑
    [SerializeField] private CameraRig cameraRig;        // Day 22
    [SerializeField] private HighlightController highlighter;

    public void Apply(IReadOnlyList<UiAction> actions)
    {
        if (actions.Count == 0) return;

        highlighter.ClearAll();
        foreach (var a in actions)
        {
            if (!registry.TryGet(a.assetId, out var node))
            {
                Debug.LogWarning($"미해석 자산 태그: {a.assetId}");
                continue;   // 모델이 엉뚱한 ID를 줘도 화면은 멀쩡해야 한다
            }
            highlighter.Mark(node, a.highlight, a.reason);
        }

        var first = actions.Select(a => registry.Get(a.assetId)).FirstOrDefault(n => n != null);
        if (first != null) cameraRig.FrameOn(first, duration: 0.8f);
    }
}
```

`TryGet` 실패를 조용히 넘기는 처리가 중요합니다. 모델이 존재하지 않는 태그를 만들어 내는 일은 드물지만 분명히 일어나고, 그때 예외가 터져 트윈 화면이 멈추면 **LLM 기능 하나가 모니터링 시스템 전체를 죽인 것**이 됩니다. 부가 기능은 실패해도 본체를 건드리면 안 됩니다.

### 3.2 읽기와 쓰기 사이의 벽

"에어컨 설정 온도를 2도 내려줘", "3번 컨베이어 속도를 80%로"처럼 **제어 명령**을 자연어로 받고 싶다는 요구는 반드시 나옵니다. 기술적으로는 도구 하나 더 만들면 되는 일이지만, 설계 원칙은 분명합니다.

- **읽기 도구와 쓰기 도구는 다른 자격 증명, 다른 네트워크 경로로 분리합니다.** Day 37에서 다룰 OT/IT 분리의 연장선입니다.
- 쓰기 도구는 **실행하지 않고 제안만 반환**합니다. 실제 실행은 사람이 UI에서 누릅니다.
- 제안 카드에는 **대상·현재값·목표값·근거·되돌리는 법**을 모두 적습니다.

```python
def propose_setpoint_change(assetId, parameter, target, rationale) -> dict:
    cur = control_api.read_setpoint(assetId, parameter)       # 읽기 권한만 사용
    limits = control_api.limits(assetId, parameter)
    within = limits.lo <= target <= limits.hi
    return {
        "kind": "proposal",                 # 실행이 아니라 제안이다
        "assetId": assetId, "parameter": parameter,
        "current": cur, "target": target,
        "withinLimits": within,
        "rationale": rationale,
        "rollback": f"{parameter}를 {cur}로 되돌림",
        "requiresApproval": True,
        "note": "이 제안은 아직 적용되지 않았다. 적용되었다고 말하지 말 것.",
    }
```

마지막 `note`가 사소해 보이지만 꼭 필요합니다. 그게 없으면 모델은 도구 호출이 성공했다는 이유로 "속도를 80%로 변경했습니다"라고 과거형으로 답합니다. **도구가 한 일과 모델이 말하는 일이 어긋나는 순간, 사람은 안 일어난 일을 일어났다고 믿고 현장을 떠납니다.**

---

## 4. 틀렸는지 어떻게 아는가 — 평가와 운영

LLM 기능은 "되는 것처럼 보이는" 구간이 길어서, 평가 셋 없이 운영에 올리면 조용히 썩습니다. 트윈 질의에서는 두 층으로 나눠 재는 것이 실용적입니다.

**(1) 도구 선택 정확도** — 사람 평가 없이 자동으로 잴 수 있는 층입니다. 질문 50~100개에 대해 "어떤 도구를 어떤 인자로 불러야 하는가"의 정답을 적어 두고, 호출 시퀀스를 비교합니다.

```python
def eval_tool_calls(cases) -> dict:
    tool_ok = arg_ok = 0
    for c in cases:
        calls = run_and_capture(c["question"])          # [(name, args), ...]
        names = [n for n, _ in calls]
        if names == c["expected_tools"]:
            tool_ok += 1
            if all(args_match(a, e) for (_, a), e in zip(calls, c["expected_args"])):
                arg_ok += 1
    n = len(cases)
    return {"tool_accuracy": tool_ok / n, "arg_accuracy": arg_ok / n}
```

`arg_accuracy`가 `tool_accuracy`보다 한참 낮다면 도구는 잘 고르는데 인자를 못 채우는 것이고, 원인은 거의 항상 **description이 부실하거나 enum이 모호한 것**입니다. 프롬프트가 아니라 스키마를 고치세요.

**(2) 답변 충실성(faithfulness)** — 답변의 각 주장이 도구 결과 JSON에서 뒷받침되는지 봅니다. LLM 심판으로 자동화하되, 주당 20건 정도는 사람이 직접 봐야 심판 자체가 망가지는 것을 잡아냅니다.

운영에 올린 뒤 꼭 남겨야 할 로그는 이 네 가지입니다.

| 로그 항목 | 왜 필요한가 |
| --- | --- |
| 질문 원문 | 도구 커버리지를 넓힐 다음 후보가 여기서 나온다 |
| 도구 호출 시퀀스와 인자 | 재현 가능한 유일한 단서. 답변 텍스트만 남기면 디버깅이 불가능하다 |
| 도구 결과 요약(행 수·coverage) | "데이터가 없어서 틀린 것"과 "모델이 틀린 것"을 가른다 |
| 사용자 피드백(👍/👎)과 후속 질문 | 같은 질문을 다르게 다시 묻는 패턴이 실패의 가장 솔직한 신호다 |

특히 **"운영자가 바로 다시 물어본 비율"**은 만족도 설문보다 훨씬 정직한 지표입니다. 답이 쓸 만했으면 사람은 다시 묻지 않습니다.

마지막으로 범위에 대한 이야기입니다. LLM을 붙였다고 Day 21~23의 대시보드가 필요 없어지지 않습니다. **상시 감시는 화면이, 비정형 질문은 언어가** 맡는 역할 분담이 자연스럽습니다. "모든 걸 챗봇으로"는 트윈에서 거의 항상 나쁜 선택입니다 — 공장 화면은 24시간 켜져 있고, 켜져 있는 화면이 할 수 있는 일을 굳이 타이핑으로 바꿀 이유가 없으니까요.

---

## 📝 핵심 요약

1. 스키마를 통째로 넣고 SQL을 생성시키는 방식은 태그 별칭·타임존·집계 의미·쿼리 비용에서 모두 깨진다. 쿼리 작성 권한을 모델에서 회수하고, **운영자의 질문 유형별로 설계한 도구**를 호출하게 한다.
2. `resolve_asset`을 독립 도구로 두어 모든 질의의 출발점을 정규 assetId로 고정하고, 후보가 여럿이면 모델이 되묻게 한다. Day 16의 명명 규칙과 Day 17의 DTDL 모델이 여기서 값을 한다.
3. 시계열 도구는 원시 샘플을 반환하지 않고 집계 방식을 enum으로 가둔다. 결과 JSON에 `coverage`와 `note` 같은 **판단 지침**을 함께 실어 "데이터 없음"이 "이상 없음"으로 둔갑하는 것을 막는다.
4. 트윈의 답은 문장이 아니라 화면이다. `focus_asset` 같은 화면 동작 도구로 카메라·하이라이트까지 연결하되, 모델이 준 태그가 틀려도 본체 화면은 멈추지 않도록 방어한다.
5. 제어 명령은 실행하지 말고 **제안만 반환**한다. 읽기·쓰기 자격 증명을 분리하고, 제안 카드에 현재값·목표값·근거·롤백을 적어 사람이 누르게 한다.
6. 평가는 도구 선택 정확도(자동)와 답변 충실성(LLM 심판 + 표본 수동)의 두 층으로 재고, 질문 원문·호출 시퀀스·결과 요약·재질문 여부를 로그로 남긴다.

---

## 🔗 참고 자료

- [Anthropic — Tool use (function calling) overview](https://docs.anthropic.com/en/docs/agents-and-tools/tool-use/overview)
- [Model Context Protocol — 소개와 아키텍처](https://modelcontextprotocol.io/docs/getting-started/intro)
- [Microsoft Learn — Azure Digital Twins query language](https://learn.microsoft.com/en-us/azure/digital-twins/concepts-query-language)
- [Microsoft Learn — DTDL 모델 개념](https://learn.microsoft.com/en-us/azure/digital-twins/concepts-models)

---

*⬅️ 이전: [Day 32 — 예측을 화면에 올리기: 신뢰구간과 불확실성 표현](../day-32/)  |  다음: [Day 34 — 상용 플랫폼 비교: Azure Digital Twins / AWS IoT TwinMaker / NVIDIA Omniverse](../day-34/) ➡️*
