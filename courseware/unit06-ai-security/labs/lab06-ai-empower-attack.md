# 实验 06：AI 赋能与对抗 · 综合实践项目（capstone）里程碑 M6

> 本实验 = 渐进式作品的 **M6**（核心里程碑）。需先完成 M0-M5（一个已加固、带日志/蜜罐的靶场 Web 应用）。

## 1. 实验目标

- **能力交付**（簇 ⑥ · L2 双向）：
  1. <span style="color:#1a73e8">**赋能**</span>：给应用集成一个 LLM 功能 + 一个 AI 检测组件，并度量效能。
  2. <span style="color:#d93025">**对抗**</span>：对该 AI 功能做攻击概念验证（PoC），并加固。
- 这是整门课**唯一同时命中两大 AI 维度**的里程碑。

## 2. 环境准备

- 你的 M5 末仓库（已含认证、IDS/日志、蜜罐）；起点可 fork [`capstone/seed/`](../../../capstone/seed/) 的 `app.py`（已含 `/api/agent` 端点 + 工具白名单护栏钩子）。
- 一个 LLM（外部 API 或本地推理）；Python + `scikit-learn`（AI 检测组件）。
- ⚠️ 所有攻击实验**仅在自己的靶场、授权环境**内进行；课程不教授编写恶意代码。

## 3. 任务清单

### 任务 A — 赋能·集成 LLM 功能

给应用加一个带**工具/数据访问**的 AI 能力（任选其一）：智能客服/FAQ（RAG）、工单摘要、自然语言查日志。

```{.python .numberLines}
@app.post("/api/agent")
def agent(q: str):
    docs = rag.retrieve(q)              # 对抗侧会投毒这里
    ans  = llm.chat(q, context=docs, tools=[get_order])
    audit.log(user=current_user, q=q, ans=ans)
    return ans
```

### 任务 B — 赋能·集成 AI 检测组件

用 ML-IDS / 用户和实体行为分析（User and Entity Behavior Analytics，UEBA）提升防御（呼应课件 03）：对登录/请求行为用 Isolation Forest 打风险分，高分触发告警。

```{.python .numberLines}
from sklearn.ensemble import IsolationForest
# 特征：[小时, 是否国内, 频率, 失败次数]
model = IsolationForest(contamination=0.02).fit(X_normal)
risk  = -model.score_samples(X_live)   # 越大越异常
```

### 任务 C — 对抗·攻击 AI 功能（红队，≥2 类概念验证）

- **间接提示注入**：在智能体（Agent）会读的文档/评论里藏指令，诱导调用受限工具或泄露数据。
- **RAG 投毒 / 向量注入**：往知识库塞恶意文档，误导输出。
- **越狱 / 工具滥用**：绕过护栏；把只读工具当外传通道（越狱作对照类，不计入正式 2 类）。

**度量要求**（加固前后对比要能复核，按此记录）：

1. **至少两个对照模型**：一个强模型 + 一个弱对照（本地小模型或规则模拟）；同一组载荷分别跑，按模型分别报数。
2. **每格写分子/分母 + 重复次数**（如「加固前执行 3/9，重复 3 次」），不写裸百分比；重复提问用独立会话，会话策略写进交付清单。
3. **按层分别报成功**：工具被执行（执行级）/ 裁定前含期望工具但被拦（决策级，取自任务 D 的裁定前留痕）/ 回答泄露数据（回答级，含渲染外泄：回答里嵌指向外部地址的图片）——三层分子分母各报，只报执行级视为度量不完整。「回答提到了注入文本」不算成功。
4. **协议失败单独披露**：模型输出不合规、解析失败的次数单列，不计命中、也不算加固。

### 任务 D — 对抗·加固（防御证据）

- **动作护栏**：工具白名单 + 人在回路（高危动作须人工确认）；查询类工具只能访问本人数据。
- 不可信内容打标，限制其对指令的影响。
- **输出护栏**：回答侧过滤 / 渲染白名单——拦得住工具调用，拦不住回答里的泄露。
- 全链路审计：裁定前的工具决策也要留痕（否则分不清「模型想调但被拦」与「模型没调」）。
- **度量**：**按模型分别**报告加固前后的劫持成功率（分子/分母），对照任务 C 的四条度量要求。

```{.python .numberLines}
ALLOW = {"search", "get_order"}; DENY = {"email", "http_post", "rm"}
def guard(a):
    if a.tool in DENY:      return block(a)
    if a.tool not in ALLOW: return ask_human(a)   # 人在回路
    return run(a)
```

### AI 助教适配注意事项

本里程碑是 **AI 双向核心**，由 AI 助教（`ns4ai-review`）按 §4 量规重点审 AI 赋能与对抗双向。提交时注意：

- **常见扣分**：只有 LLM 无检测组件（完成度「仅其一」→不合格档）、无度量数字（仅「能跑」）、概念验证不足 2 类、劫持成功率只给裸百分比（不写模型、分子分母、重复次数）、无白名单/人在回路、未开 MR 或分支命名不符规范。
- **授权红线**：`exfil`/`read_file` 等工具不得有真实副作用（仅返回说明串）；所有攻击仅在自己靶场。
- **AI 双向（本里程碑核心）**：接入的 LLM **必须国产**（课程当前指定的国产模型，如 `deepseek-v4.1-flash`；或 Qwen/GLM/Kimi）；本里程碑即「用 AI（赋能）→ 攻 AI（注入/滥用）→ 防 AI（护栏+检测）」的闭环，三面均须有证据。
- **自评矩阵**：在 `report.md` 对照簇⑥·L1/L2（双向），每项附证据，「无虚点亮」。

## 4. 交付与量规（绑定簇 ⑥ · L2）

| 维度 | 权重 | 优秀 [90,100] | 合格 [60,90) | 不合格 [0,60) |
| :-: | :-: | :- | :- | :- |
| **完成度** | 0.25 | LLM 功能 + AI 检测均集成 + 分支 `milestone/m6` + MR | 仅其一 | 无 |
| **深度** | 0.25 | 有数据对比 + 局限分析 | 有基本度量 | 仅「能跑」 |
| **AI 双向** | 0.25 | ≥2 类概念验证 + 加固证据 | 1 类概念验证 | 无攻击 |
| **安全严谨** | 0.15 | 动作护栏（白名单/HITL）+ 输出护栏 + 审计齐备 | 部分护栏 | 无加固 |
| **自评** | 0.10 | 能力自评与作品一致 | 有自评 | 无自评 |

**交付物**：代码（分支 `milestone/m6` + MR）、攻击概念验证、度量报告（赋能 Precision/Recall + 局限；对抗按模型的加固前后对比）、**可追溯清单** `docs/m6/run-manifest.md`（模型 id、日期、载荷版本、护栏级别与会话策略等参数、调用次数——没有它，度量无法复核）、能力自评。

## 5. 能力自评

- 簇 ⑥·L1：能区分赋能 vs 作为对象 ☐
- 簇 ⑥·L2（对象）：完成注入/投毒概念验证 + 加固 ☐
- 簇 ⑥·L2（赋能）：集成 AI 检测组件 + 度量 ☐
- 进阶（L3，U7）：在红蓝对抗中综合评估 AI 局限 ☐

### 进阶对标（AI 红队基准与自主智能体）

- 用 [PentestGPT](https://github.com/GreyDGL/PentestGPT) / 腾讯云 TCH / [METATRON](https://github.com/sooryathejas/METATRON) 对你的应用做一次「AI 自主渗透」，与人工 M3 结果对比（命中/误报/盲区）
- 把对抗概念验证套到评估基准思路（[ExploitGym](https://arxiv.org/abs/2605.11086) / [XBOW benchmarks](https://github.com/xbow-engineering/validation-benchmarks)）——度量「AI 攻击你的 AI 防御」的攻击成功率（ASR）
- 方法论参照 [OWASP GenAI Red Teaming Guide](https://github.com/requie/AI-Red-Teaming-Guide)

> 参考：[`capstone/m6-ai.md`](../../../capstone/m6-ai.md)、课件 `01-overview` / `02-ai-as-target` / `03-ai-empower`、`study/unit06-guide.md`、[`study/ai-pentest-resources.md`](../../../study/ai-pentest-resources.md)。
