<div align="center">

```text
╔══════════════════════════════════════════════════════════════╗
║  ▶ INSERT COIN · OPEN TO INTERN · HI-SCORE 2028              ║
║  PLAYER  ZWJ-2028   STAGE  齐鲁工业大学   MODE  找日常实习    ║
║  SKILL   模型提议 · 规则判定 · 人工确认 · 失败不藏            ║
╚══════════════════════════════════════════════════════════════╝
```

# 🕹️ 赵伟健

### `AI AGENT DEVELOPER` — AI 应用 / Agent 开发

**模型提议 · 规则判定 · 人工确认**

齐鲁工业大学软件工程 2028 届在读，GPA 4.0/5.0，专业前 10%，CET-4 489。
找日常实习：5 天/周 · 6 个月以上 · 北上广深济杭，接受异地。
本人定规则、判据与验收，AI 生成代码初稿，逐项复核后合入。

[3454134177@qq.com](mailto:3454134177@qq.com) · [worldvel.com](https://worldvel.com/)（作品集部署中）

`🏆 TOP 10` `0/2,000 超发` `19/25 真实模型` `197 TESTS` `9/9 CLEAR` `BeeAI 已合并`

</div>

---

## 🎮 SELECT QUEST — 选关

| 关卡 | 任务 | 通关奖励 |
|---|---|---|
| QUEST 01 | [Lucky Look](#quest-01--lucky-look) | SHEIN 挑战赛 TOP 10 / 200+，活动配置 Agent |
| QUEST 02 | [Science Workbench](#quest-02--science-workbench) | 数据工作流与 Agent 验收台，197 项测试 |
| QUEST 03 | [WrenAI 二次开发](#quest-03--wrenai-二次开发) | SQL 失败诊断增量，9/9 用例 |
| QUEST 04 | [Energy Trust Space](#quest-04--energy-trust-space团队) | 团队全国三等奖，能源可信协作空间 |
| QUEST 05 | [视频与音乐](#quest-05--视频与音乐) | SC 科普工作流 27 条成片 + 短片 + 音乐 |
| QUEST 06 | [开源贡献](#quest-06--开源贡献) | BeeAI PR 已合并，余三待审 |

> 🏅 荣誉墙：SHEIN AI 创新挑战赛 O4 子赛项 **TOP 10**（200+ 有效作品，独立完成）；
> 全国大学生数字媒体科技作品及创意竞赛**全国三等奖（团队）**；蓝桥杯省三等奖。

---

### QUEST 01 · [Lucky Look](https://github.com/zwjym1/lucky-look)

活动配置 Agent。运营一句话生成大促活动，模型只出结构化草稿，
程序校验时区 / 概率 / 库存，预览确认后才生效，修改保留已发奖励、可回滚。

`验收样本 14/14`　`本地压测超发 0/2,000`　`64 线程 · 合成数据`

### QUEST 02 · [Science Workbench](https://github.com/zwjym1/science-workbench)

数据工作流与 Agent 验收台。CSV/JSON 归一导入、复合键去重、异常整批回滚、重启回执；
stdio MCP、Function Calling / ReAct；BM25 + 哈希向量检索带来源摘录。

`真实模型 19/25（普通 18/19 · 边界 1/6）`　`检索用例 17 条`　`197 项测试 · CI 四 job`

失败逐个归因，不藏。离线检索，非生产向量库。

### QUEST 03 · [WrenAI 二次开发](https://github.com/zwjym1/WrenAI/tree/625758d3c98ebccfad04a357ff1f87ff4b9356e7/examples/sql-task-diagnosis)

fork 上游（约 18.6k stars），增量在 `examples/sql-task-diagnosis`：
确定性 SQL 失败诊断，六类归因、未知转人工、权限错误禁用重跑。`用例 9/9`
增量与上游边界在 README 写明。

### QUEST 04 · [Energy Trust Space（团队）](https://gitee.com/MarvinQin/energy-trustspace)

能源可信协作空间，全国三等奖、团队软件著作权。Gitee 团队仓需项目权限，
基于 SecretPad / SecretFlow 定制。本人做 DID 公钥查询、签名/验签接口与拒绝路径，
参与双节点 Apache Ratis 本地部署/恢复演练与 SQLite 投影核对。

### QUEST 05 · 视频与音乐

本人定题材/脚本/分镜并验收，AI 生成画面，明示不冒充实拍。时长为文件实测。

| 成品 | 规格 | 说明 |
|---|---|---|
| 奶蛙 × 豆奶 · 仓库 Rave DJ | 竖屏 720×1280 · 20.0s | 90 年代仓库 rave 双人 DJ，奶蛙替本人出场 |
| 电锯头少年 vs 火焰恶魔 | 竖屏 720×1280 · 10.0s | 打斗小样，带音效 |
| A3 火柴人 · 原始人订阅 | 横屏 1280×720 · 15.0s | 分镜提示词包先行 |
| [SC 科普视频工作流](https://github.com/zwjym1/video-workflows) | 公开仓 ✓ · 27 条 mp4 | science-studio 成片：反物质 / 黑洞 / 离心泵 / 大坝 / 光遗传学 / V8 发动机 / 车轮效应 / 水上自行车等；另有 gradient-descent、pi-lesson、tesla-roadster Remotion 工程 |
| [ai-video-portfolio](https://github.com/zwjym1/ai-video-portfolio) | 公开仓 | 配套仓：科普视频流水线（04-science-video-pipeline）与成片终检，立绘说话 / 姿势切换等工具示例 |
| 音乐：《凌晨两点半》《打工人 Cypher》 | 41.5s / 74.0s | 代码编曲 + 合成演唱 |

其余成品：Shadow Echo 影子回声（JS/TS Canvas 小游戏，3 秒影子追击、S–D 评级，单文件可玩）；
产品/工程文档（Lucky Look PRD、活动配置 Agent 教程、数据建模说明、移动课题方案）；
独立站作品集（worldvel.com 部署中）。

### QUEST 06 · 开源贡献

| 项目 | PR | 内容 | 状态 |
|---|---|---|---|
| BeeAI Framework（约 3.5k stars） | [#2179](https://github.com/i-am-bee/beeai-framework/pull/2179) | SlidingMemory clone 配置隔离修复 + 5 条回归（2/5 → 5/5） | ✅ 已合并 |
| DB-GPT（约 20.4k stars） | [#3521](https://github.com/eosphoros-ai/DB-GPT/pull/3521) | 财务报表 CLI 非有限值防护 | ⏳ 待审 |
| openapi-python-client | #1541 | 上游修复 | ⏳ 待审 |
| freezegun | #626 | 上游修复 | ⏳ 待审 |

---

## 🧰 装备栏 — SKILLS

`Python` `SQL` `FastAPI` `SQLAlchemy` `SQLite` `MCP` `Function Calling` `ReAct`
`BM25 检索与来源引用` `评测设计与失败归因` `自动化测试 / CI` `Git / GitHub PR`

```text
规则校验  ██████████████████░░  模型提议，程序守门
评测归因  █████████████████░░░  19/25，失败逐个归因
视频工作流 ██████████████████░░  SC 科普 27 条成片
```

## 📜 玩家守则 — METHOD

一、先定判据，再写代码，验收样本先行。
二、模型提议、规则判定、人工确认；涉及钱、库存、权限，模型不直接生效。
三、失败不藏：19/25 就写 19/25，边界 1/6 也写；合成数据明确标注。
四、AI 协助明示，逐项复核，验收责任在本人。

> 还没解锁：分布式、模型训练/微调、K8s、生产向量库。不写进简历，也不假装做过。

---

<div align="center">

```text
GAME NOT OVER · LET'S BUILD
```

找日常实习 — 5 天/周 · 6 个月以上 · 北上广深济杭 — [3454134177@qq.com](mailto:3454134177@qq.com)

</div>

---

## 📊 GitHub Stats · 代码统计

<p align="center">
  <img height="165" src="https://github-readme-stats.vercel.app/api?username=zwjym1&show_icons=true&theme=tokyonight&hide_border=true&include_all_commits=true" alt="zwjym1 GitHub stats" />
  <img height="165" src="https://github-readme-stats.vercel.app/api/top-langs/?username=zwjym1&layout=compact&theme=tokyonight&hide_border=true" alt="Top languages" />
</p>

<p align="center">
  <img src="https://streak-stats.demolab.com?user=zwjym1&theme=tokyonight&hide_border=true" alt="GitHub streak" />
</p>

<p align="center">
  <img src="https://readme-typing-svg.demolab.com?font=Fira+Code&size=18&duration=2800&pause=900&color=7AA2F7&center=true&vCenter=true&width=560&lines=AI+Agent+Developer;Building+reliable+AI+workflows;Open+to+internship+opportunities" alt="Typing introduction" />
</p>
