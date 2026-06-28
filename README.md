# 项目周期管控系统 (IPCCS)

> 注意：权威文档入口为 `docs/文档索引.md`；历史/过时内容已迁移至 `docs/历史归档/`。第一阶段 AI 采用 GLM + GitHub Copilot + Claude。
> **I**ntegrated **P**roject **C**ycle **C**ontrol **S**ystem  
> 基于 AI 和自动化的智能项目周期管控平台

## 📖 项目简介

项目周期管控系统是一个集成了 AI、工作流自动化、CI/CD、监控等功能的现代化项目管理平台。通过整合多个开源组件，为项目管理提供全生命周期的智能化支持。

### 核心特性

- 🤖 **AI 增强**: 集成 LLM 代理和向量数据库，提供智能决策支持
- 🔄 **工作流自动化**: 使用 N8N 实现复杂业务流程自动化
- 📊 **全链路追踪**: Langfuse 提供 AI 应用的完整追踪和分析
- 🚀 **CI/CD 集成**: Drone 提供持续集成和部署能力
- 📈 **监控告警**: Prometheus + Grafana 实现全方位监控
- 🎯 **应用部署**: Coolify 简化应用部署和管理

## 🏗️ 系统架构

### 核心组件

| 组件 | 用途 | 端口 |
|------|------|------|
| **N8N** | 工作流自动化引擎 | 5678 |
| **Langfuse** | LLM 应用追踪和分析 | 3002 |
| **LiteLLM** | 统一 LLM API 代理 | 4000 |
| **Drone** | CI/CD 平台 | 8080 |
| **Coolify** | 应用部署管理 | 3000 |
| **Qdrant** | 向量数据库 | 6333 |
| **Grafana** | 可视化监控 | 3001 |
| **Prometheus** | 指标收集 | 9090 |
| **ClickHouse** | 列式数据库 | 8123 |
| **MinIO** | 对象存储 | 9000/9001 |

详细架构请查看：[项目架构设计文档](./docs/项目周期管控系统架构设计文档.md)

## 🚀 快速开始

### 前置要求

- Docker >= 20.10
- Docker Compose >= 2.0
- 本地 Redis 服务（运行在 6379 端口）
- 8GB+ RAM
- 20GB+ 可用磁盘空间

### 一键部署

```bash
# 克隆项目
git clone <repository-url>
cd work-IPCCS

# 运行部署脚本
./deploy.sh
```

部署脚本会自动完成：
1. ✅ 检查环境依赖
2. ✅ 创建数据目录
3. ✅ 生成环境变量和密钥
4. ✅ 构建服务镜像
5. ✅ 启动所有服务

### 手动部署

```bash
# 1. 创建环境变量
cp .env.example .env

# 2. 生成密钥
./scripts/generate-secrets.sh

# 3. 构建镜像
docker-compose build

# 4. 启动服务
docker-compose up -d

# 5. 查看状态
docker-compose ps
```

## 🎯 服务访问

启动成功后，可以通过以下地址访问各个服务：

| 服务 | 地址 | 用户名 | 密码 |
|------|------|--------|------|
| N8N | http://localhost:5678 | admin | ipccs123456 |
| Langfuse | http://localhost:3002 | - | 首次注册 |
| LiteLLM | http://localhost:4000 | admin | ipccs123456 |
| Drone | http://localhost:8080 | - | 需配置OAuth |
| Coolify | http://localhost:3000 | - | 首次注册 |
| Grafana | http://localhost:3001 | admin | ipccs123456 |
| Prometheus | http://localhost:9090 | - | - |
| MinIO Console | http://localhost:9001 | minioadmin | minioadmin123 |
| Qdrant | http://localhost:6333 | - | - |

## 📚 文档中心

所有文档位于 `docs/` 目录：

### 部署文档
- [Docker部署完整指南](./docs/部署文档/Docker部署完整指南.md) - 详细的部署步骤和配置
- [完整部署指南](./docs/部署文档/完整部署指南.md) - 系统部署全流程
- [部署报告](./docs/部署文档/部署报告.md) - 部署结果和总结
- [交付摘要](./docs/部署文档/交付摘要.md) - 项目交付信息

### 架构文档
- [项目架构设计文档](./docs/项目周期管控系统架构设计文档.md) - 完整的系统架构设计

### 优化文档
- [Docker优化指南](./docs/优化文档/Docker优化指南.md) - Docker 配置优化
- [Docker优化分析](./docs/优化文档/Docker优化分析.md) - 性能优化分析

### 实施计划
- [实施计划](./docs/实施计划/) - 分阶段实施计划

## 🛠️ 管理工具

### 服务管理脚本

```bash
# 启动交互式管理界面
./manage.sh
```

功能包括：
- 启动/停止/重启服务
- 查看服务状态和日志
- 管理单个服务
- 数据备份
- 系统清理
- 健康检查

### 常用命令

```bash
# 查看所有服务状态
docker-compose ps

# 查看服务日志
docker-compose logs -f [服务名]

# 重启特定服务
docker-compose restart [服务名]

# 停止所有服务
docker-compose down

# 备份数据
tar -czf backup-$(date +%Y%m%d).tar.gz data/

# 清理系统
docker system prune -a
```

## 📁 项目结构

```
work-IPCCS/
├── docker-compose.yml      # Docker Compose 主配置
├── .env.example           # 环境变量模板
├── deploy.sh              # 一键部署脚本
├── manage.sh              # 服务管理脚本
├── prometheus.yml         # Prometheus 配置
├── clickhouse_config.xml  # ClickHouse 配置
│
├── data/                  # 数据持久化目录
│   ├── n8n_data/
│   ├── langfuse_db_data/
│   ├── litellm_db_data/
│   ├── clickhouse_data/
│   └── ...
│
├── docs/                  # 文档中心
│   ├── 部署文档/
│   ├── 优化文档/
│   ├── 实施计划/
│   └── 项目周期管控系统架构设计文档.md
│
├── litellm/              # LiteLLM 源码
├── langfuse/             # Langfuse 源码
├── coolify/              # Coolify 源码
└── n8n/                  # N8N 源码（可选）
```

## 🔧 配置说明

### 环境变量

主要环境变量配置在 `.env` 文件中：

```bash
# Drone RPC 密钥（必需）
DRONE_RPC_SECRET=<生成的密钥>

# Coolify APP 密钥（必需）
COOLIFY_APP_KEY=base64:<生成的密钥>

# Langfuse 安全密钥（必需）
LANGFUSE_NEXTAUTH_SECRET=<生成的密钥>
LANGFUSE_SALT=<生成的密钥>
LANGFUSE_ENCRYPTION_KEY=<生成的密钥>

# Redis 配置
REDIS_HOST=host.docker.internal
REDIS_PORT=6379
```

### 数据持久化

所有数据存储在 `./data` 目录，包括：
- 数据库文件
- 应用配置
- 用户数据
- 日志文件

**重要**: 定期备份 `data/` 目录以防数据丢失。

### 网络配置

所有服务运行在 `ipccs-network` Docker 网络中，可通过服务名相互访问。

## 🔍 故障排查

### 服务无法启动

```bash
# 查看服务日志
docker-compose logs [服务名]

# 检查端口占用
lsof -i :[端口号]

# 重启服务
docker-compose restart [服务名]
```

### 数据库连接失败

```bash
# 检查数据库健康状态
docker-compose ps | grep healthy

# 进入数据库容器
docker-compose exec [db-服务名] bash
```

### Redis 连接问题

```bash
# 测试本地 Redis
redis-cli ping

# 测试 Docker 访问本地 Redis
docker run --rm redis:alpine redis-cli -h host.docker.internal -p 6379 ping
```

更多问题请查看：docs/部署运维/常见问题与排错.md

## 🔐 安全建议

1. **修改默认密码**: 部署后立即修改所有服务的默认密码
2. **保护密钥**: `.env` 文件包含敏感信息，不要提交到版本控制
3. **网络隔离**: 生产环境建议使用防火墙限制服务访问
4. **定期备份**: 设置自动备份计划
5. **更新镜像**: 定期更新服务镜像以获得安全补丁

## 📊 监控和告警

### Grafana 配置

1. 访问 http://localhost:3001
2. 登录（admin/ipccs123456）
3. 添加数据源：
   - Prometheus: http://prometheus:9090
   - Loki: http://loki:3100
4. 导入预设仪表板

### Prometheus 监控

访问 http://localhost:9090 查看：
- 服务指标
- 资源使用
- 自定义查询

## 🤝 贡献指南

欢迎提交 Issue 和 Pull Request！

## 📝 更新日志

查看 [CHANGELOG.md](docs/CHANGELOG.md) 了解版本更新历史。

## 🆘 获取帮助

- 📖 查看文档: `docs/`
- 🐛 报告问题: GitHub Issues
- 💬 技术讨论: GitHub Discussions
- ✉️ 联系维护者: [email]

---

**最后更新**: 2024-11-18  
**版本**: 1.0.0  
**维护者**: IPCCS Team
