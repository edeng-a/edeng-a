<div align="center">

# Kim Jeoung Jung · 김정중

**Mechanical Engineering student at Tech University of Korea (TUKOREA) ·
Building AI tools for engineers with Grok (CAD agents, engineering automation)**

<a href="https://github.com/edeng-a"><img alt="GitHub" src="https://img.shields.io/badge/GitHub-edeng--a-181717?logo=github&logoColor=white"></a>
<a href="https://x.com/JJK250547171690"><img alt="X @JJK250547171690" src="https://img.shields.io/badge/X-@JJK250547171690-000000?logo=x&logoColor=white"></a>
<img alt="Python" src="https://img.shields.io/badge/Python-3776AB?logo=python&logoColor=white">
<img alt="CadQuery" src="https://img.shields.io/badge/CadQuery-BRep-4C6EF5">
<img alt="Grok" src="https://img.shields.io/badge/Grok-xAI-000000">

</div>

---

I design mechanical parts all day and automate the boring half of it. Right now that means
putting an LLM inside the CAD loop: let it write the geometry script, run it in a real
kernel, and make it read its own error until the part builds.

## Now Building

### 🔧 Grok CAD Self-Correction Agent

Describe a part in a sentence — or photograph a sketch — and it produces a real, editable
solid, not a picture of one.

```
text / sketch  →  Grok writes CadQuery  →  runs locally  →  traceback  →  repairs itself (≤3)
                                                                          ↓
                                                          STL + STEP + volume / bbox / watertight check
```

- **Agent, not autocomplete** — the model calls a client-side tool `execute_cadquery`; it never
  claims a part exists without the kernel confirming it.
- **Self-correction loop** — syntax errors, bad selectors and OpenCASCADE geometry failures go
  back as tracebacks, up to three repair rounds, each one visible in the UI.
- **Verified output** — bounding box, volume, surface area and an independent `trimesh`
  watertightness check before you download anything.
- **Runs without a key** — `python agent.py --demo flange` replays a shipped part through the
  real executor, so the demo is reproducible.

→ **[github.com/edeng-a/grok-cad-agent](https://github.com/edeng-a/grok-cad-agent)**

## Shipped Projects

| Project | What it does | Stack |
|---|---|---|
| **[grok-cad-agent](https://github.com/edeng-a/grok-cad-agent)** | Grok-powered text/sketch-to-CAD agent with a self-correction loop; CadQuery → STL/STEP with geometry validation | Python · CadQuery · Streamlit · Grok API |
| **Battery test-rig dashboard** *(capstone, write-up in progress)* | Condition-monitoring view for a student battery pack: live cell temperature / voltage / swelling traces with a rule-based early-warning panel. Detection limits and data stay with the project | Python · serial I/O · dashboards |

## Tech Stack & Links

<div align="center">

`Python` · `CadQuery` · `Streamlit` · `xAI Grok API` · `trimesh` · `Plotly` · `Git` · `SOLIDWORKS`

[**GitHub**](https://github.com/edeng-a) · [**X**](https://x.com/JJK250547171690)

</div>

<!--
  Still to add once it exists:
  · YouTube link  → same, when the channel is live
-->

---

<div align="center">

**한국어 소개** — 한국공학대학교 기계공학과에 재학 중이며, 기계 설계 업무를 LLM으로 자동화하는
도구를 만듭니다. 지금은 부품을 말이나 손스케치로 설명하면 CadQuery 코드를 생성하고, 실행 중
발생한 에러를 traceback으로 받아 스스로 고쳐(최대 3회) STL/STEP으로 내보내는 **Grok 기반 CAD
에이전트**를 만들고 있습니다. 형상 커널은 로컬에서 돌고, 결과는 체적·바운딩박스·수밀성까지
검증한 뒤 전달합니다.

</div>
