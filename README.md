<img src="https://capsule-render.vercel.app/api?type=waving&color=gradient&height=200&section=header&text=ibhYin&fontSize=64&fontColor=ffffff&animation=fadeIn&desc=%E5%81%9A%E8%83%BD%E7%9C%9F%E5%AE%9E%E8%B7%91%E8%B5%B7%E6%9D%A5%E7%9A%84%E5%B7%A5%E5%85%B7&descSize=22&descAlignY=68" width="100%" alt="header"/>

**Python 后端开发。** 在意两件事：代码有测试保护，效果有数据支撑。

- [电商ERP](https://github.com/ibhYin/ecommerce-erp)：101 个测试，`make smoke` 主链路冒烟
- [askdb](https://github.com/ibhYin/askdb)：496 题基准，57.7% → 65.1%，每组提升有消融数据
- [GraphRAG](https://github.com/ibhYin/GraphRAG)：53 项离线回归，评测报告随仓库提交
- [RAG](https://github.com/ibhYin/RAG)：36 题人工标注检索评测，数据与置信区间公开

🛠️ 正在做：[电商ERP](https://github.com/ibhYin/ecommerce-erp)（进销存全链路）

---

## 🧰 技术栈

![Python](https://img.shields.io/badge/Python-3.12-3776AB?logo=python&logoColor=white)
![FastAPI](https://img.shields.io/badge/FastAPI-009688?logo=fastapi&logoColor=white)
![Django](https://img.shields.io/badge/Django-5-092E20?logo=django&logoColor=white)
![SQLAlchemy](https://img.shields.io/badge/SQLAlchemy-2.0-D71F00)
![Celery](https://img.shields.io/badge/Celery-异步任务-37814A?logo=celery&logoColor=white)
![MySQL](https://img.shields.io/badge/MySQL-8-4479A1?logo=mysql&logoColor=white)
![Redis](https://img.shields.io/badge/Redis-7-DC382D?logo=redis&logoColor=white)
![Docker](https://img.shields.io/badge/Docker-2496ED?logo=docker&logoColor=white)
![Vue3](https://img.shields.io/badge/Vue-3-4FC08D?logo=vuedotjs&logoColor=white)
![TypeScript](https://img.shields.io/badge/TypeScript-3178C6?logo=typescript&logoColor=white)
![Element Plus](https://img.shields.io/badge/Element%20Plus-409EFF)
![LLM](https://img.shields.io/badge/LLM-Agent%20·%20RAG%20·%20MCP-412991?logo=ai&logoColor=white)

---

## 🚀 作品导航

### [🛒 电商ERP](https://github.com/ibhYin/ecommerce-erp) `FastAPI · Vue3 · MySQL · Redis · Celery`

完整进销存工具：**采购入库 → 库存锁库 → 发货扣减 → 售后回补**全链路，外加平台订单自动拉取。

- 🔒 条件更新防超卖（50 并发抢 10 份库存，恰好成功 10 个，有并发测试作证）
- 🔁 幂等下单（同 Key 并发 20 次只产生一张订单）
- ⏰ Celery 每 60 秒拉平台订单，at-least-once + 幂等消费，失败可人工重试
- 🧪 101 个测试全绿 · `make smoke` 冒烟 · Excel/CSV 导入导出 · 一键备份恢复 · Docker 一键起

### [🤖 Agent](https://github.com/ibhYin/Agent) `FastAPI · 原生前端 · MCP · A2A`

从零手写的 LLM Agent：模型思考 → 调用工具 → 结果回传 → 最终回答，**每一步实时可见**。

- 🔍 手写 ReAct 循环与工具 schema 生成，思考 / 执行 / 观察在右侧时间线逐条展开，不依赖任何 Agent 框架
- 🔌 同一份工具注册表两种身份：作为 **MCP 服务端**被 Claude Desktop / Cursor 调用，也能反挂外部 MCP 服务（stdio / SSE）
- 🗺️ plan-and-execute 规划模式：复杂任务先拆步骤、确认后并行执行，走不通自动重新规划
- 🤝 A2A v1.0 服务端 + 渐进式披露的 Skill 机制，`/architecture` 交互页可点开每个节点看代码位置

### [📚 RAG](https://github.com/ibhYin/RAG) `Python · FastAPI · LangChain · Ollama`

面向中文文档的本地 RAG：导入 PDF / Markdown，围绕文档连续追问，回答带可点击回溯的原文引用。

- 🔎 向量 + BM25 双路并行召回 + RRF 融合，一路故障另一路兜底，页面明确标注降级原因
- 🚫 无证据不编造：检索未命中自动改写重试，仍无证据就跳过生成、提示补充关键词
- 🧪 36 题人工标注评测：混合检索 Hit@5 **52.8%** 优于任一单路，完整数据与置信区间随仓库公开
- 🧱 指纹比对增量入库 + 新索引校验后原子切换，换嵌入模型自动拒绝旧向量

### [🕸️ GraphRAG](https://github.com/ibhYin/GraphRAG) `NetworkX · FastAPI · Vue3`

不依赖向量库的知识图谱 RAG：实体关系图本身就是检索结构，每一步路径都能在页面上展开检查。

- 🛡️ 先证明后有答案：逐字引用校验 + 句级证据审核，否定边界题 **100% 诚实拒答**、70 道评测题零硬编
- 🕸️ 零向量库零嵌入：种子实体定位 → BFS 扩张 → BM25 二元组重排，检索路径完全可解释
- ⚙️ 数千分块断点续建近乎零重复调用（内容哈希 + 配置指纹自动失效缓存）
- 📊 6927 节点图谱上的可复现评测：来源重排让金标分块平均排名 **50.3 → 1.9**（开销 31-40ms/题）

### [🗄️ askdb](https://github.com/ibhYin/askdb) `NL2SQL · 评测驱动 · BIRD 基准`

把中文问题变成 SQL、在真实库上执行、从报错里自纠——**每一点提升都有分数作证**。

- 📈 BIRD mini_dev 496 题四组单变量消融：EX **57.7% → 65.1%**，并诚实标注「调参与测试同集，不与官方榜比较」
- 🔍 消融结论可复用：schema 检索买的是延迟（P95 −32%），提示词 + 取值样例买的才是准确率（+7.4pt）
- 🔧 手写「生成 → 执行 → 错误/空结果回填」自纠循环，严格只读沙箱（mode=ro + authorizer 白名单）
- 💬 SSE 问数界面 trace 优先：SQL、结果表、每轮耗时与 token 逐步推送

---

<picture>
  <source media="(prefers-color-scheme: dark)" srcset="https://raw.githubusercontent.com/ibhYin/ibhYin/output/github-contribution-grid-snake-dark.svg" />
  <source media="(prefers-color-scheme: light)" srcset="https://raw.githubusercontent.com/ibhYin/ibhYin/output/github-contribution-grid-snake.svg" />
  <img alt="贡献图贪吃蛇" src="https://raw.githubusercontent.com/ibhYin/ibhYin/output/github-contribution-grid-snake.svg" />
</picture>
