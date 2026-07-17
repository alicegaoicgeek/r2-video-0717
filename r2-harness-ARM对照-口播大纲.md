# r2-harness · ARM 六条 × 模块对照（一页口播骨架）

> 主题句：**效率来自反馈，持续交付可工作的内容**  
> 母本链：252（Why 显形）→ 657（How Loop）→ 665（What 硬件交付）→ OpenScience（实现旁证，非产线）  
> 用途：进口播大纲；不写厂商软文，不把科研 workbench 当成芯片 CI。

---

## 0. 一句话因果

硬件缺的不是「更多计划」，是**短闭环反馈**。  
Harness 把判断显形；Loop 让显形后的标准自动跑；交付物必须是 **feature deliverable**（可用、可集成），不是 feature complete。

---

## 1. ARM 六条 × R2-harness 模块

| # | ARM 需求（665） | 可判定事态 | R2-harness 模块 | 口播钉一句 | OpenScience 旁证 |
|---|---|---|---|---|---|
| **1** | 缺快速反馈 | 变更进入冒烟/CI 的时间可测；失败当天可见 | **Oracle + Loop**（停机条件=测试/门禁变绿，非模型自评） | 反馈不在会议室，在门禁 | research loop 有停机条件；域换 EDA |
| **2** | 需求理解不一致 | Spec/验收条款进 Git，可被 agent 与人同读 | **显形层（252）+ Skill/Spec**（意图写成可执行文本） | 写不清就验不准 | plan/skills 逼意图落地 |
| **3** | feature deliverable ≠ complete | 每次交付相对当下验收标准「刚好够用」 | **三刀法短闭环 + 发布火车**（可工作切片） | 完成≠可交付 | goal 直到条件成立；完成定义自建 |
| **4** | CI/CD 是稳定基建 | 全员同仓同数据；构建机制稳定可响应变化 | **Harness 控制面 + 共享基建**（工作区/权限/状态/证据）；EDA farm 外挂为 syscall | 产线是基建，不是英雄脚本 | 本机 workspace≠共享 farm |
| **5** | smoke 门禁 / 回归成本可控 | 小变更短迭代有 lean smoke；full regression 不堵火车 | **verismart Oracle + metrics**（选测/成本）；生成≠检查 | 用算力换时间，门禁要瘦 | ml skills 在科研域；DV 套件自建 |
| **6** | delivery=IP→SOC→板→软件 | 下游使用者真实接收后产生信号，并写回改进 | **Memory 写回 + 人签核（0）**；IP/交付 QA 进 skill | 持续交付换持续反馈 | 科研环停在 paper；芯片要跨下游 |

---

## 2. 模块叠层（口播用一张图的文字版）

```
[252 镜子] 意图 / 执行 / 判断 显形
      ↓
[657 Loop] Automation · Worktree · Skill · MCP · Sub-agent · Memory
      ↓
[R2 控制面] Harness × Oracle × Memory × Loop ；人签核
      ↓
[665 验收] feature deliverable → 共享 CI → 下游反馈写回
```

657 五模块在芯片口播里的落点（避免空转）：

| 657 模块 | 芯片落点 |
|---|---|
| Automations | 定时 triage CI 失败 / issue / 昨日 diff |
| Worktrees | 并行修回归互不踩仓 |
| Skills | 总线/IP/验收/「我们不这么做」写死 |
| Plugins/MCP | 接 issue、仿真队列、覆盖率库 |
| Sub-agents | 生成 RTL/TB 与检查（对照 Spec/测试）拆开 |
| Memory | 状态在仓里：已试什么、门禁过什么、下一刀切什么 |

---

## 3. 明确不说 / 不承诺

- 不说「装了 OpenScience 就能做 ARM DevOps」。  
- 不说「AI 替代签核」——657/1314520：**完成是声明，签核是证明**。  
- 不把科学数据库 skill 当芯片产线；只借 **agent + skill + tool + memory + critique** 同构。

---

## 4. 建议口播顺序（约 12–15 分骨架）

1. **开场（665）**：三痛——可预测差、需求不一致、反馈慢 → 效率来自反馈。  
2. **定义交付**：feature deliverable；IP→下游才是真反馈。  
3. **镜子（252）**：为何必须把 Spec/Eval 写进 harness。  
4. **Loop（657）**：五模块+memory；生成≠检查。  
5. **对照表过一遍**：上表 1–6，每条一句模块名。  
6. **旁证一句**：科研域 OpenScience 已跑通同构；芯片换 Oracle/CI/IP 交付链。  
7. **收束**：持续交付可工作内容；人设计 loop、人签核、机器跑门禁。

---

## 5. 下一步（可选）

- [x] 按本表写口播正文 → `185-r2-harness.md`（原句优先：252/657/665）  
- [ ] 配 Swiss 一层图：六条需求 → 四个算子（Harness/Oracle/Memory/Loop）  
- [x] 视频制作提示词 → `185-视频制作提示词.md`
