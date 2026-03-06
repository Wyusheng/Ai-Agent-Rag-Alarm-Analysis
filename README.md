 🚨 Intelligent Alert Analysis Agent

基于 RAG + LLM Agent 的智能运维告警分析系统

> 将海量监控告警自动转化为 **可执行的根因分析与排障建议**



📌 项目背景

在真实生产环境中，大规模监控系统每天会产生海量告警：

* 3W+ 设备
* 5k+ 告警 / 天
* 大量重复告警
* 故障排查依赖人工经验

传统运维存在三个核心问题：

1️⃣ 告警噪声严重
同一故障可能触发几十条重复告警。

2️⃣ 知识无法复用
历史故障报告、排障手册难以检索。

3️⃣ 根因定位效率低
需要人工逐条分析。

---

本项目构建了一个 AI Agent 运维助手：

能够自动完成：

```
告警解析
    ↓
语义检索历史故障
    ↓
推理根因
    ↓
生成排障步骤
```

最终输出 结构化故障分析报告。

---

 ✨ 核心能力

1️⃣ 告警语义分析

输入：

```
CPU usage > 95% on server-01
```

输出：

```
异常类型: CPU资源异常

可能原因:
- 业务流量突增
- 死循环任务
- 资源泄漏

排查步骤:
1. top -c 查看CPU占用
2. 检查最近部署任务
3. 查看应用日志
```

---

2️⃣ RAG 知识增强

系统会自动检索：

* 历史故障报告
* 运维手册
* 处理成功案例

再结合 LLM 推理。

---

 3️⃣ 告警聚合降噪

将 5 分钟内同一资源告警自动聚合。

```
原始告警: 23条
聚合后: 6条
```

---

 4️⃣ Agent 自动决策

Agent 会根据告警类型选择：

| 工具                  | 功能     |
| ------------------- | ------ |
| Alert Query Tool    | 查询历史告警 |
| Knowledge Search    | 检索运维知识 |
| Root Cause Analyzer | 根因推理   |

---

 🏗 系统架构

```
                +-------------------+
                |   Monitoring      |
                | Zabbix / Prom     |
                +---------+---------+
                          |
                          v
                +-------------------+
                |  Alert Ingestion  |
                | Python + Redis    |
                +---------+---------+
                          |
                          v
               +--------------------+
               |  Alert Processing  |
               |  Cleaning / Merge  |
               +---------+----------+
                         |
                         v
        +----------------------------------+
        |            RAG Engine             |
        |  Embedding + Milvus + Retrieval   |
        +----------------+------------------+
                         |
                         v
                +-------------------+
                |     LLM Agent     |
                | Reasoning Engine  |
                +---------+---------+
                          |
                          v
                +-------------------+
                | Root Cause Report |
                +-------------------+
```

---

⚙️ 技术栈

AI / LLM

* LangChain
* Qwen / OpenAI
* RAG
* Prompt Engineering

向量数据库

Milvus / FAISS

后端

* Python
* FastAPI
* Celery
* Redis

数据处理

* Pandas
* Elasticsearch

---

🚀 快速开始

1️⃣ 克隆项目

```bash
git clone https://github.com/yourname/alert-agent
cd alert-agent
```

---

## 2️⃣ 安装依赖

```
pip install -r requirements.txt
```

---

## 3️⃣ 启动向量数据库

```
docker run milvus
```

---

## 4️⃣ 启动服务

```
python app.py
```

---

## 5️⃣ 测试

```
curl localhost:8000/analyze
```

---

# 📊 示例结果

输入告警：

```
Disk usage > 90% on db-server-02
```

系统输出：

```
异常类型: 磁盘空间异常

可能原因:
1. 日志文件过大
2. 数据库临时文件未清理
3. 备份任务异常

排查步骤:
1. df -h 查看磁盘占用
2. du -sh /var/log/*
3. 检查数据库临时目录
```

---

# 📈 项目亮点

* RAG + Agent 结合
* 实现告警语义聚合
* 多源知识库融合
* 可扩展运维智能助手

---

# 📚 Roadmap

* [ ] Agent自动执行排障脚本
* [ ] Grafana集成
* [ ] 多模态日志分析
* [ ] 告警预测

---

# 📖 技术细节

详见：

```
docs/architecture.md
docs/rag_design.md
docs/agent_design.md
```

---

# 👨‍💻 作者

**AI Application Engineer Learning Project**

如果对项目感兴趣欢迎 Star ⭐

---
