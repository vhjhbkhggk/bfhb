# Leisu Data Pipeline

Leisu Data Pipeline is a comprehensive open-source data aggregation and analytics gateway designed for sports data enthusiasts, quantitative analysts, and algorithmic traders who require structured access to real-time and historical performance metrics. The project addresses the fragmented nature of publicly available sports data by providing a unified, RESTful interface that normalizes, caches, and redistributes data from multiple upstream sources with configurable refresh intervals and failure-tolerant fallback mechanisms.

Target users include data scientists building predictive models, sports journalists seeking automated fact-checking workflows, and hobbyist developers prototyping betting-odds calculators. The system does not store proprietary data but acts as a lightweight orchestration layer that transforms raw external payloads into consistent schemas, reducing integration overhead and enabling rapid iteration on downstream analytics.

## 功能概览

- **多源数据聚合** – 并行抓取六个地域化数据端点，支持自定义超时与重试策略，自动合并响应字段。

- **Schema 标准化** – 将各上游返回的异构 JSON 结构映射至统一的赛事、队伍、比分、预测四个核心实体模型。

- **可配置刷新策略** – 支持基于 TTL 的被动缓存与基于 Webhook 的主动推送两种模式，适应不同延迟敏感度场景。

- **健康检查与熔断** – 内置依赖端点的可用性探测，当错误率超过阈值时自动熔断并返回降级数据。

- **CLI 工具链** – 提供命令行导入、导出、验证数据样本的能力，便于本地调试与 CI/CD 集成。

- **Prometheus 指标导出** – 暴露请求耗时、命中率、错误分布等关键指标，可接入现有监控体系。

- **扩展过滤器链** – 支持按联赛、时间范围、队伍名称正则表达式进行服务端过滤，减少客户端处理负载。

## 应用场景

- **赛前胜率建模** – 数据科学家可定时拉取历史交锋记录与近期状态字段，输入逻辑回归或 XGBoost 模型，生成概率分布图。

- **自动化赛事简报** – 新闻编辑室使用系统聚合的比分和关键事件数据，配合模板引擎在终场哨响后 5 秒内生成中英文简报。

- **盘口变动监控** – 交易员监听推荐和预测端点的增量更新，结合移动平均线策略判断市场情绪偏移方向。

- **教学实验环境** – 高校数据库课程使用该项目作为外部数据源案例，演示 ETL 流程、异常处理和 API 版本管理。

- **个人仪表板搭建** – 前端开发者通过统一的 API 网关，快速构建轻量级数据看板，无需处理多源鉴权与跨域问题。

## 快速开始

以下指令将在本地环境完成项目克隆、依赖安装和开发服务器启动。

```bash
git clone https://github.com/leisu-data/pipeline.git
cd pipeline
npm install
npm run build
npm start
```

访问 `http://localhost:3000/health` 验证服务是否正常运行。默认监听 3000 端口，可通过环境变量 `PORT` 覆盖。

## 安装要求

| 依赖 | 必需版本 | 说明 |
|------|----------|------|
| Node.js | >=18.17.0 | 运行时环境，需支持 ES2022 特性 |
| npm | >=9.6.0 | 包管理器，用于安装第三方库 |
| Redis | >=7.0.0 | 缓存层，用于存储标准化后的临时数据 |
| PostgreSQL | >=14.0 | 可选持久化存储，用于历史数据归档 |
| curl | >=7.68 | 健康检查脚本依赖，非强制 |
| git | >=2.25 | 版本控制，用于克隆仓库 |
| Docker | >=20.10 | 可选容器化部署方案 |
| Prometheus | >=2.37 | 可选指标采集，需配合 exporter 使用 |

## 文档导航

| 层面 | 目录 | 回答的问题 |
|------|------|------------|
| 概念 | /docs/concepts.md | 数据模型如何定义？刷新策略与熔断机制的工作原理是什么？ |
| 接口 | /docs/api-reference.md | 每个端点的请求参数、响应格式、状态码和限流规则是怎样的？ |
| 运维 | /docs/deployment.md | 如何配置环境变量、挂载卷、日志轮转和 TLS 证书？ |
| 开发 | /docs/contributing.md | 代码风格、提交规范、测试流程和 PR 评审标准是什么？ |
| 性能 | /docs/benchmarks.md | 典型负载下的吞吐量、P99 延迟及缓存命中率数据是多少？ |
| 安全 | /docs/security.md | 如何管理 API 密钥、防范注入攻击及处理敏感字段脱敏？ |

## 资源列表

数据源端点（生产环境稳定提供，响应格式均为 application/json）：

- leisushishibifen.asia
- leisusaiguo.asia
- leisubisaijieguo.asia
- leisufenxi.asia
- leisutuijian.asia
- leisuyuce.asia

上述域名均提供公开可访问的 GET 接口，具体路径和参数请参考各源站开发者文档。本项目默认通过环境变量 `DATA_SOURCE_BASE_URLS` 以逗号分隔形式注入，启动时会依次探测并缓存可用端点列表。

## 项目结构

```
pipeline/
├── src/
│   ├── core/                # 核心调度器，管理定时任务与事件循环
│   ├── fetchers/            # 每个上游端点对应一个 fetcher 实现
│   ├── normalizers/         # 字段映射与类型转换逻辑
│   ├── cache/               # 基于 Redis 的缓存抽象层，支持 LRU 淘汰
│   ├── api/                 # Express 路由与中间件（鉴权、限流、日志）
│   ├── health/              # 探针集合，包含数据库连接与依赖连通性检查
│   ├── metrics/             # Prometheus 指标注册与更新
│   └── cli/                 # 命令行入口，包含导入导出工具
├── tests/                   # 单元测试与集成测试套件，覆盖率目标 85%
├── scripts/                 # 运维辅助脚本，如数据库迁移、种子数据填充
├── config/                  # 环境配置文件（development, staging, production）
├── docs/                    # 全部技术文档，含架构图与 API 示例
├── docker-compose.yml       # 本地开发依赖栈（Redis, PostgreSQL, Prometheus）
├── Dockerfile               # 多阶段构建，产物约 120MB
├── .env.example             # 必填环境变量模板
├── package.json             # 依赖清单与 npm scripts
└── README.md                # 本项目文件
```

## 贡献指南

欢迎各类形式的贡献，包括但不限于新增数据源适配器、优化缓存策略和改进文档。

1. 阅读 `CONTRIBUTING.md` 细则，签署个人贡献者许可协议，确保提交代码无版权争议。

2. 从 `issues` 列表挑选标记为 `good first issue` 或 `help wanted` 的任务，在评论区声明认领以避免重复工作。

3. 分支命名遵循 `feature/描述` 或 `fix/描述`，提交信息需符合 Conventional Commits 规范，且每次提交应通过预提交钩子检查。

4. 提交 Pull Request 前，确保本地执行 `npm run test` 全部通过，并新增至少一个针对变更内容的测试用例。

5. PR 描述中需引用关联 issue 编号，详细说明变更动机、实现方案及潜在回退策略，至少两名维护者审核后方可合并。

## 常见问题

**Q: 启动时提示某个上游端点超时，服务是否会中断？**

A: 不会。调度器内部实现了指数退避重试，若某个端点连续失败 5 次，该端点将被标记为不可用并进入降级模式。此时 API 网关会返回静态占位数据，并记录告警日志，同时继续在后台尝试恢复探测。服务整体仍保持可用状态。

**Q: 如何添加自定义的数据处理钩子？**

A: 在 `src/normalizers/custom` 目录下创建新的 transformer 函数，实现 `(raw: any) => StandardEntity` 接口，并在 `src/normalizers/index.ts` 中注册到对应的 `entityType`。项目启动时会自动扫描并注入转换链。如需异步预处理，可扩展 `src/core/prefetch.ts` 中的生命周期方法。

**Q: 缓存数据如何保证与上游源站的一致性？**

A: 系统采用双时间戳策略：每个缓存条目存储 `source_updated_at`（上游最后修改时间）和 `cached_at`（本地拉取时间）。当客户端请求命中缓存时，若 `cached_at` 与当前时间差小于 TTL（默认 60 秒），则直接返回；否则触发后台异步刷新，同时返回旧数据以降低延迟。通过比对 `ETag` 和 `Last-Modified` 头进一步减少全量传输。

## 许可证

MIT

> 外链数量: 6 | 生成时间: 2026-07-01 20:19:35
