# 你好，我是 ibhYin 👋

Python 后端开发，做**能真实跑起来、被测试保护着**的工具，而不是 demo 集合。

 Currently：电商 ERP（进销存全链路）· LLM Agent · RAG · NL2SQL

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

### [🤖 Agent](https://github.com/ibhYin/Agent) `Django 5 · 原生前端`

从零手写的 LLM Agent：手写 ReAct 循环与工具 schema 生成，同一份工具注册表既是 LLM 的工具、又是 MCP 服务端；支持 MCP 客户端、A2A 与 SSE 流式输出。

### [📚 RAG](https://github.com/ibhYin/RAG) `Python · 混合检索`

面向中文文档的本地 RAG：向量 + BM25 双路检索 + RRF 融合，回答带原文引用；含索引原子重建与检索评估（Hit@K / MRR）、单路失败降级诊断。

### [🕸️ GraphRAG](https://github.com/ibhYin/GraphRAG) `NetworkX · 知识图谱`

基于知识图谱的 RAG：LLM 抽取实体关系建图，查询时从种子实体 BFS 扩张检索，逐句引用与证据校验，不依赖向量库。

### [🗄️ askdb](https://github.com/ibhYin/askdb) `NL2SQL · 评测驱动`

评测驱动的 NL2SQL Agent：在 BIRD mini_dev 496 题上把执行准确率从 **57.7% 提到 65.1%**，含四组单变量消融、六类失败归因与只读 SQL 沙箱。

### [⚡ FastAPI](https://github.com/ibhYin/FastAPI) `刻意练习`

FastAPI 闭卷练习关卡：每关 TASK.md + check.py 自动评分，全 ✓ 才算掌握。

---

<p align="center"><i>喜欢某个项目的话，点个 star 就是最好的鼓励 ☕</i></p>
