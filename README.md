# MealPilot-Agent

面向“今天吃什么”场景的对话式饮食推荐系统。项目以编排中枢驱动多个专职 Agent，完成意图识别、槽位澄清、候选检索与重排、推荐理由生成，并通过 Trace、离线评估和用户反馈形成可回溯的优化闭环。

## 核心能力

- 多 Agent 协作：Intent、Clarify、Recommend、Plan 与 Evaluation Judge 各自负责独立推理任务。
- 确定性编排：会话状态和流程跳转由 Java Orchestrator 管控，LLM 只返回结构化结果。
- 双数据源推荐：支持公共餐食库和用户个人餐食库，并基于七维槽位检索与重排。
- 全链路可观测：记录模型调用、检索、排序、降级与最终响应等 Trace 事件。
- 评估闭环：组合后端规则、LLM Judge 和用户反馈，输出批量评估报告。
- 异常降级：LLM 超时、异常或解析失败时由规则和模板接管，保证对话有结果。

## 技术栈

- Java 21、Spring Boot 3.3
- AgentScope Java、DashScope 模型服务
- MyBatis、MySQL 8
- 原生 HTML、CSS、JavaScript
- Maven

## 系统链路

```mermaid
flowchart LR
    U[用户请求] --> O[Diet Orchestrator]
    O --> I[Intent Agent]
    I --> C[Clarify Agent]
    I --> S[餐食检索]
    S --> R[规则重排]
    R --> G[Recommend / Plan Agent]
    G --> A[回复与推荐卡片]
    O -.关键节点事件.-> T[Trace 存储]
    T --> E[规则评估 + LLM Judge + 用户反馈]
    E --> P[指标报告与低分样本]
```

更详细的模块职责与数据流见 [架构说明](docs/architecture.md)。

## 本地启动

### 1. 环境要求

- JDK 21
- Maven 3.9+
- MySQL 8
- 可用的 DashScope API Key

### 2. 初始化数据库

创建 MySQL 数据库并导入：

```text
src/main/resources/db/diet_db.sql
```

默认连接为 `jdbc:mysql://localhost:3306/diet_db`，可通过配置文件或运行环境覆盖数据库连接信息。

### 3. 配置本地凭据

API Key 不应写入仓库。在 PowerShell 当前会话中设置：

```powershell
$env:DASHSCOPE_API_KEY="你的 API Key"
$env:DB_PASSWORD="你的 MySQL 密码"
```

### 4. 运行项目

```powershell
mvn spring-boot:run
```

访问 `http://localhost:8080`。

## 主要功能页面

- 对话推荐：自然语言输入、主动澄清、推荐卡片与反馈。
- 餐食管理：维护个人餐食及其多维标签，浏览公共餐食数据。
- Trace 排查：查询请求链路、查看阶段事件并标注标准结果。
- 批量评估：选择 Trace 样本并生成多指标评分报告。

## API 概览

接口统一使用 `/api/v1/diet` 前缀，主要包括：

- `POST /sessions`：创建会话
- `POST /chat`：执行一次对话推荐
- `/meals/personal`：个人餐食增删改查
- `GET /meals/public`：公共餐食列表
- `/debug/traces`：Trace 查询、详情与标注
- `POST /evaluations`：批量离线评估

## 安全说明

- 仓库不包含可用的 API Key，模型凭据通过 `DASHSCOPE_API_KEY` 环境变量注入。
- 请勿提交真实数据库密码、生产数据或包含个人信息的 Trace。
- 如果凭据曾意外进入提交历史，应立即在服务提供方轮换，而不只是删除文件中的字符串。

