<!--
  ucm-system · GitHub Organization Profile README
  ───────────────────────────────────────────────
  Where this file lives: a PUBLIC repo named ".github" under the org,
  at path  profile/README.md   →  https://github.com/ucm-system/.github
  GitHub renders it on the org homepage automatically.
-->

<div align="center">

<picture>
  <source media="(prefers-color-scheme: dark)" srcset="https://raw.githubusercontent.com/ModelEngine-Group/unified-cache-management/main/docs/source/logos/UCM-dark.png">
  <img alt="UCM · Unified Cache Management" src="https://raw.githubusercontent.com/ModelEngine-Group/unified-cache-management/main/docs/source/logos/UCM-light.png" width="300">
</picture>

# ⚙️ ucm-system

**The systems toolbox that carries [Unified Cache Management](https://github.com/ModelEngine-Group/unified-cache-management)
from `git clone` → production traffic.**

[UCM](https://github.com/ModelEngine-Group/unified-cache-management) is the unified KV-Cache layer between LLM inference
engines and storage — *persist and reuse KV Cache to speed up your LLM*.
**We build everything around that core:** installers, routers, monitors, benchmarks, acceptance kits
and air-gapped supply chains.

[![Upstream stars](https://img.shields.io/github/stars/ModelEngine-Group/unified-cache-management?style=flat-square&logo=github&labelColor=181717)](https://github.com/ModelEngine-Group/unified-cache-management)
[![Docs](https://img.shields.io/badge/docs-ucm.readthedocs.io-6F42C1?style=flat-square&logo=readthedocs&logoColor=white)](https://ucm.readthedocs.io/en/latest/)
[![Engines](https://img.shields.io/badge/engines-vLLM%20%7C%20vLLM--Ascend%20%7C%20SGLang-F9A03C?style=flat-square)](https://github.com/ModelEngine-Group/unified-cache-management)
[![Hardware](https://img.shields.io/badge/hardware-Ascend%20NPU%20%2B%20NVIDIA%20GPU-00B8A9?style=flat-square)](https://ucm.readthedocs.io/en/latest/user-guide/support-matrix/)
[![License](https://img.shields.io/badge/license-MIT%20%2F%20Apache--2.0-3D8AF7?style=flat-square)](#)
[![Repos](https://img.shields.io/badge/public%20repos-17-181717?style=flat-square&logo=github)](https://github.com/orgs/ucm-system/repositories)

`🛠 Develop` → `🚀 Deploy` → `🧪 Test` → `📦 Deliver` — **one tool for every step of the way.**

[English](#english) · [简体中文](#中文) ·
[🛠️](#develop) [🚀](#deploy) [🧪](#test) [📦](#deliver)

</div>

---

<a id="english"></a>

## 🧭 What this org is

> Inference keeps re-computing context it has already seen. **[UCM](https://github.com/ModelEngine-Group/unified-cache-management)**
> fixes that at the storage layer: a unified KV-Cache layer between engines and storage that manages
> reuse, placement and movement — so agent traces, multi-turn chats and multimodal prefixes
> become **free tokens**.
>
> **ucm-system is the toolbox around that core.** We don't compete with UCM — we make it
> installable, observable, provable and shippable.

<div align="center">
  <b>🛠 Develop</b> &nbsp;→&nbsp; <b>🚀 Deploy</b> &nbsp;→&nbsp; <b>🧪 Test</b> &nbsp;→&nbsp; <b>📦 Deliver</b>
</div>

```mermaid
flowchart LR
    CORE["🧠 UCM core<br/>unified-cache-management<br/>KV reuse · PD transfer · pluggable stores"]

    subgraph DEV["🛠 Develop"]
        direction TB
        FMW["fake-model-weights<br/>any model, one NPU"]
        REC["ucm-recipes · skill<br/>serve commands on tap"]
        IPT["AISBench-Prefix-Tools<br/>prefix-cache plumbing"]
    end

    subgraph OPS["🚀 Deploy / Operate"]
        direction TB
        DEPL["UCM-Deployer<br/>5-step wizard + fleet batch"]
        RT["router<br/>PD disaggregation"]
        OBS["ucm-observability<br/>Prometheus + Grafana"]
    end

    subgraph TST["🧪 Test / Benchmark"]
        direction TB
        ARGUS["Argus<br/>test orchestration on K8s"]
        SLA["aisbench-sla<br/>TTFT / TPOT P90 search"]
        CLAW["ClawPerf · agentx-offline<br/>long-context load"]
        PREFIX["aisbench-prefix-tester<br/>hit-rate lab"]
    end

    subgraph DLV["📦 Deliver"]
        direction TB
        ACC["ucm-accept<br/>offline acceptance reports"]
        MX["mirrorx · registry-mirror<br/>air-gapped image sync"]
        STUDIO["uc-community-studio<br/>dashboard + posters"]
    end

    CORE --> DEV --> OPS --> TST --> DLV
```

### 🚦 Jump to what you need

| You are… | Start here |
|---|---|
| 🖥️ Bringing UCM onto a new fleet | [UCM-Deployer](https://github.com/ucm-system/UCM-Deployer) |
| 🌐 Running PD-disaggregated serving | [router](https://github.com/ucm-system/router) |
| 📊 Proving performance / meeting an SLA | [aisbench-sla](https://github.com/ucm-system/aisbench-sla) · [ClawPerf](https://github.com/ucm-system/ClawPerf) |
| 🤝 Handing the system to a customer | [ucm-accept](https://github.com/ucm-system/ucm-accept) |
| 🕳️ Working in an air-gapped network | [mirrorx](https://github.com/ucm-system/mirrorx) · [registry-mirror](https://github.com/ucm-system/registry-mirror) |
| 👀 Watching cache hit & TTFT live | [ucm-observability](https://github.com/ucm-system/ucm-observability) |
| 🤖 An AI agent looking for context | [ucm-recipes-skill](https://github.com/ucm-system/ucm-recipes-skill) · [Argus](https://github.com/ucm-system/Argus) |

---

## 🛠 <a id="develop"></a>Develop & Debug

*Make any model reproducible anywhere before a single real weight is involved.*

| Repo | What it does |
|---|---|
| [**unified-cache-management**](https://github.com/ucm-system/unified-cache-management) | The core, mirrored in-org — the upstream [UCM](https://github.com/ModelEngine-Group/unified-cache-management) engine & storage layer |
| [**fake-model-weights**](https://github.com/ucm-system/fake-model-weights) ![Python](https://img.shields.io/badge/Python-3572A5?logo=python&logoColor=white) | Spin up *any* architecture on a single NPU — fake configs & weights with official layer distributions (HF / ModelScope / local) |
| [**AISBench-Prefix-Tools**](https://github.com/ucm-system/AISBench-Prefix-Tools) ![Python](https://img.shields.io/badge/Python-3572A5?logo=python&logoColor=white) | Shared plumbing behind our prefix-cache benchmark toolchain (dataset synthesis · hit-rate collection) |
| [**ucm-recipes**](https://github.com/ucm-system/ucm-recipes) ![JS](https://img.shields.io/badge/JavaScript-F1E05A?logo=javascript&logoColor=black) | Battle-tested serving recipes & deployment configurations for UCM |
| [**ucm-recipes-skill**](https://github.com/ucm-system/ucm-recipes-skill) ![Shell](https://img.shields.io/badge/Shell-89E051?logo=gnu-bash&logoColor=white) | An AI-agent skill that hands your coding assistant the right `ucm serve` commands |

## 🚀 <a id="deploy"></a>Deploy & Operate

*From bare metal to a serving endpoint — guided, repeatable, observable.*

| Repo | What it does |
|---|---|
| [**UCM-Deployer**](https://github.com/ucm-system/UCM-Deployer) ⭐ ![Python](https://img.shields.io/badge/Python-3572A5?logo=python&logoColor=white) | **Flagship.** A Windows desktop wizard that walks UCM onto a server in five steps — environment detection → image prep → container setup → pre-check (`ucm-toolkit`) → service launch — plus **fleet-scale batch deployment** on Ascend NPU / NVIDIA GPU. [📘 Docs](https://ucm-system.github.io/UCM-Deployer/) |
| [**router**](https://github.com/ucm-system/router) ![Python](https://img.shields.io/badge/Python-3572A5?logo=python&logoColor=white) | A lean OpenAI-compatible router for UCM **PD-disaggregated** serving: two-phase prefill/decode orchestration, session affinity (HRW), failover, Prometheus metrics, zero heavy dependencies |
| [**ucm-observability**](https://github.com/ucm-system/ucm-observability) ![Python](https://img.shields.io/badge/Python-3572A5?logo=python&logoColor=white) | One command → a Prometheus + Grafana stack that makes KV reuse & TTFT visible |

```text
UCM-Deployer · the five steps
─────────────────────────────────────────────────────────────────────────
① server mgmt ──▶ ② image prep ──▶ ③ container env ──▶ ④ pre-check ──▶ ⑤ serve
   env detect      pull / import     mounts + UCM cfg    ucm-toolkit     health ✓
                                          │
                                          └──▶ ⚡ batch deploy: image → N servers → re-check
```

> *"The Router decides where a request goes. UCM decides when the KV is ready. The engine decides when compute runs."*
> — from the ucm-router design notes

## 🧪 <a id="test"></a>Test & Benchmark

*If we can't measure it, we don't ship it.*

| Repo | What it does |
|---|---|
| [**Argus**](https://github.com/ucm-system/Argus) ⭐ ![Go](https://img.shields.io/badge/Go-00ADD8?logo=go&logoColor=white) | **Flagship.** Cloud-native LLM service test orchestration platform (fka *TestPlane*): declarative Tasks, pluggable Runners on Kubernetes Jobs, Go control plane + Web UI — designed to be AI-agent friendly |
| [**aisbench-sla**](https://github.com/ucm-system/aisbench-sla) ![Python](https://img.shields.io/badge/Python-3572A5?logo=python&logoColor=white) | SLA auto-tuner: pre-check + exponential ladder + binary search until **TTFT / TPOT P90** is met at max concurrency & throughput |
| [**aisbench-prefix-tester**](https://github.com/ucm-system/aisbench-prefix-tester) ![Python](https://img.shields.io/badge/Python-3572A5?logo=python&logoColor=white) | Prefix-cache performance lab — desktop & container: concurrency ladders, hit-rate collection, SLA auto-tune |
| [**ClawPerf**](https://github.com/ucm-system/ClawPerf) 🦞 ![Python](https://img.shields.io/badge/Python-3572A5?logo=python&logoColor=white) | Production-grade CLI load generator: multi-user, long-conversation, long-context (OpenClaw-style) workloads against LLM serving backends |
| [**agentx-offline**](https://github.com/ucm-system/agentx-offline) ![HTML](https://img.shields.io/badge/HTML-e34c26?logo=html5&logoColor=white) | Offline AgentX benchmark image: official harness + pinned corpus, X/Y report explorer, context-window presets, SLA concurrency tuning |

## 📦 <a id="deliver"></a>Deliver & Accept

*Hand it to the customer — or hand the customer nothing at all, on purpose.*

| Repo | What it does |
|---|---|
| [**ucm-accept**](https://github.com/ucm-system/ucm-accept) ![Python](https://img.shields.io/badge/Python-3572A5?logo=python&logoColor=white) | Customer-site acceptance kit for UCM-accelerated inference: GUI + CLI, EvalScope-native orchestration, **fully offline HTML reports**, multi-arch packages built by Actions (runs on Kylin) |
| [**mirrorx**](https://github.com/ucm-system/mirrorx) ![Python](https://img.shields.io/badge/Python-3572A5?logo=python&logoColor=white) | Container-image sync system powered by skopeo — FastAPI + React, x86 & arm64. Your air-gapped cluster's best friend |
| [**registry-mirror**](https://github.com/ucm-system/registry-mirror) ![Shell](https://img.shields.io/badge/Shell-89E051?logo=gnu-bash&logoColor=white) | Skopeo-based registry sync that also speaks to **non-OCI-compliant** registries — the ones nobody else can mirror |
| [**uc-community-studio**](https://github.com/ucm-system/uc-community-studio) ![TS](https://img.shields.io/badge/TypeScript-3178C6?logo=typescript&logoColor=white) | The community cockpit: UC community activity dashboard + editable 4K tech-talk posters |

---

<a id="中文"></a>

## 🀄 简体中文

> 推理引擎总在重复计算已经算过的上下文。**[UCM（Unified Cache Management）](https://github.com/ModelEngine-Group/unified-cache-management)**
> 在存储层解决这个问题：它是推理引擎与存储之间的统一 KV Cache 层，管理缓存的复用、放置与搬移，
> 让 Agent 轨迹、多轮对话、多模态前缀都变成**免费的 token**。
>
> **ucm-system 是围绕这个核心的工具箱**：我们不与 UCM 竞争，我们让它装得快、看得见、测得准、交得出。
> （四阶段架构图见上方 Mermaid 图）

### 🛠 开发与调试

| 仓库 | 一句话 |
|---|---|
| [**unified-cache-management**](https://github.com/ucm-system/unified-cache-management) | 上游核心的镜像仓库 |
| [**fake-model-weights**](https://github.com/ucm-system/fake-model-weights) | 按官方层分布生成假模型配置与权重（HF / ModelScope / 本地），**单卡 NPU 验证 KV Cache 架构** |
| [**AISBench-Prefix-Tools**](https://github.com/ucm-system/AISBench-Prefix-Tools) | 前缀缓存基准工具链的共享底座（数据集合成 · 命中率采集） |
| [**ucm-recipes**](https://github.com/ucm-system/ucm-recipes) | 实战检验过的 UCM 部署与拉起配方 |
| [**ucm-recipes-skill**](https://github.com/ucm-system/ucm-recipes-skill) | 给 AI Agent 用的技能包：直接产出正确的 `ucm serve` 命令 |

### 🚀 部署与运维

| 仓库 | 一句话 |
|---|---|
| [**UCM-Deployer**](https://github.com/ucm-system/UCM-Deployer) ⭐ | **旗舰。** Windows 桌面向导，五步把 UCM 装上服务器：环境检测 → 镜像准备 → 容器环境 → 预检（`ucm-toolkit`）→ 服务拉起；支持**多服务器批量部署**（Ascend NPU / NVIDIA GPU）。[📘 文档](https://ucm-system.github.io/UCM-Deployer/) |
| [**router**](https://github.com/ucm-system/router) | 面向 UCM **PD 分离部署**的轻量 LLM Router：OpenAI 兼容入口、prefill/decode 两阶段编排、HRW 会话亲和、故障转移、Prometheus 指标 |
| [**ucm-observability**](https://github.com/ucm-system/ucm-observability) | 一条命令拉起 Prometheus + Grafana 监控栈，让 KV 复用与 TTFT 肉眼可见 |

### 🧪 测试与基准

| 仓库 | 一句话 |
|---|---|
| [**Argus**](https://github.com/ucm-system/Argus) ⭐ | **旗舰。** 云原生 LLM 服务测试编排平台（原名 *TestPlane*）：声明式 Task、可插拔 Runner 跑在 K8s Job 上，Go 控制面 + Web UI，AI Agent 友好 |
| [**aisbench-sla**](https://github.com/ucm-system/aisbench-sla) | SLA 自动调优 CLI：预检 + 指数阶梯 + 二分，搜出满足 **TTFT / TPOT P90** 的最大并发与最高吞吐 |
| [**aisbench-prefix-tester**](https://github.com/ucm-system/aisbench-prefix-tester) | 前缀缓存性能实验室——桌面与容器双形态：并发阶梯、命中率采集、SLA 自动调优 |
| [**ClawPerf**](https://github.com/ucm-system/ClawPerf) 🦞 | 生产级 CLI 压测工具：多用户、长对话、长上下文（OpenClaw 式）负载模拟 |
| [**agentx-offline**](https://github.com/ucm-system/agentx-offline) | 离线 AgentX 基准镜像：官方 harness + 固定语料，X/Y 报告浏览器、上下文窗口预设、SLA 并发调优 |

### 📦 交付与验收

| 仓库 | 一句话 |
|---|---|
| [**ucm-accept**](https://github.com/ucm-system/ucm-accept) | UCM 推理加速产品的客户现网验收工具：GUI + CLI、EvalScope 原生编排、**完全离线的 HTML 报告**、Actions 多架构构建（麒麟可用） |
| [**mirrorx**](https://github.com/ucm-system/mirrorx) | 基于 skopeo 的容器镜像同步系统——FastAPI + React，x86 / arm64 双架构，离线集群的贴心补给线 |
| [**registry-mirror**](https://github.com/ucm-system/registry-mirror) | skopeo 镜像同步，还能对接**不兼容 OCI manifest 格式**的镜像仓库 |
| [**uc-community-studio**](https://github.com/ucm-system/uc-community-studio) | 社区驾驶舱：UC 社区活动看板 + 可编辑 4K 技术沙龙海报 |

---

<div align="center">

### ⚡ Every repeated token deserves to be free.

[UCM upstream](https://github.com/ModelEngine-Group/unified-cache-management) ·
[📖 Documentation](https://ucm.readthedocs.io/en/latest/) ·
[🌐 Website](https://modelengine-ai.net/#/ucm) ·
[🈶 中文 README](https://github.com/ModelEngine-Group/unified-cache-management/blob/develop/README_zh.md)

**ucm-system** — build · deploy · test · deliver

</div>
