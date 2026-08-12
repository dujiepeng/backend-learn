# 04 - 工程与运维

> 对应学习计划第 13-14 周。写得出代码，也要跑得起来、看得见问题、发得出去。

## 知识清单

### 容器化
- Docker：镜像分层、Dockerfile 最佳实践、网络与存储
- docker-compose：本地编排整套依赖（MySQL/Redis/Kafka/应用）
- Kubernetes 核心概念：Pod / Deployment / Service / Ingress / ConfigMap

### 可观测性
- 日志：结构化日志、ELK/Loki
- 指标：Prometheus + Grafana、RED 指标（Rate/Errors/Duration）
- 链路追踪：OpenTelemetry / SkyWalking / Jaeger、TraceID 串联

### CI/CD
- Git 分支模型：GitFlow vs Trunk-Based
- 流水线：构建 → 测试 → 镜像 → 部署
- 发布策略：滚动、蓝绿、金丝雀（灰度）

### 安全
- 认证与授权：Session/JWT/OAuth2/SSO
- 常见攻击：SQL 注入、XSS、CSRF、越权（水平/垂直）
- 接口安全：签名、防重放、加密存储敏感数据

## 练习任务

- [ ] 给项目写 Dockerfile + docker-compose，一键拉起完整环境
- [ ] 接入 Prometheus 暴露接口指标，在 Grafana 配一个面板
- [ ] 用 GitHub Actions 配一条流水线：push 触发测试和构建
- [ ] 给项目加 JWT 鉴权，并自查一遍常见越权漏洞

## 自测问题

1. 线上接口突然变慢，用监控三件套分别怎么定位？
2. 镜像为什么要做多阶段构建？
3. 灰度发布时数据库做了不兼容变更怎么办？
