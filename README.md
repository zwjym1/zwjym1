### 赵伟健 · AI 应用 / Agent 开发

齐鲁工业大学软件工程 2028 届在读（GPA 4.0/5.0，专业前 10%，CET-4 489）。找日常实习：**5 天/周、6 个月以上，北上广深济杭，接受异地**。
工作方式：本人定规则、判据与验收，AI 生成代码初稿，逐项复核后合入。

**独立站**：[worldvel.com](https://worldvel.com/)（作品集部署中）

**亮点**

- SHEIN AI 创新挑战赛 O4 子赛项 **200+ 有效作品 TOP 10**（独立完成）
- 全国大学生数字媒体科技作品及创意竞赛**全国三等奖（团队）** · 蓝桥杯省三等奖
- BeeAI Framework（上游约 3.5k stars）PR **已合并** · DB-GPT（上游约 20.4k stars）PR 待审
- **197 项自动化测试，CI 四个 job**

**项目**

- **[lucky-look](https://github.com/zwjym1/lucky-look)** — 活动配置 Agent：运营一句话生成大促活动，模型出结构化草稿，程序校验时区/概率/库存，预览确认后生效，修改保留已发奖励可回滚。14 条验收样本全过；本地 64 线程 2,000 请求超发 **0/2,000**（合成数据）。
- **[science-workbench](https://github.com/zwjym1/science-workbench)** — 数据工作流与 Agent 验收台：CSV/JSON 归一导入、复合键去重、异常整批回滚、重启回执；stdio MCP、Function Calling/ReAct；BM25+哈希向量检索带来源摘录（17 条用例）；真实模型 25 case 通过 **19/25**（普通 18/19、边界 1/6），失败逐个归因。**197 项测试，CI 四 job。**离线检索，非生产向量库。
- **[WrenAI 二次开发](https://github.com/zwjym1/WrenAI/tree/625758d3c98ebccfad04a357ff1f87ff4b9356e7/examples/sql-task-diagnosis)** — fork 上游约 18.6k stars，新增确定性 SQL 任务失败诊断：六类归因、未知转人工、权限错误禁用重跑，**9/9 用例**。增量与上游边界在 README 写明。
- **Energy Trust Space（团队）** — 全国三等奖项目；本人做 DID 公钥查询、签名/验签接口与拒绝路径，参与双节点 Apache Ratis 本地部署/恢复演练与 SQLite 投影核对。

**开源**

| 项目 | PR | 内容 | 状态 |
|---|---|---|---|
| BeeAI Framework（约 3.5k stars） | [#2179](https://github.com/i-am-bee/beeai-framework/pull/2179) | SlidingMemory clone 配置隔离修复 + 5 条回归（2/5 → 5/5） | **已合并** |
| DB-GPT（约 20.4k stars） | [#3521](https://github.com/eosphoros-ai/DB-GPT/pull/3521) | 财务报表 CLI 非有限值防护 | 待审 |
| openapi-python-client | #1541 | 上游修复 | 待审 |
| freezegun | #626 | 上游修复 | 待审 |

**技能**：Python · SQL · FastAPI · SQLAlchemy/SQLite · MCP · Function Calling/ReAct · 检索与来源引用 · 评测设计与失败归因 · 自动化测试/CI

**还没做**：分布式、模型训练/微调、K8s、生产向量库 —— 不写进简历，也不假装做过。

**方法**：模型提议、规则判定、人工确认；先定判据再写代码；失败不藏，合成数据标注。

📧 3454134177@qq.com
