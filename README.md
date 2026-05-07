# 智能语义层平台

## 当前状态

项目已完成“语义查询 + 工作流编排 + 组件调度 + 提示词治理 + 知识补足治理”一体化实现，并提供自动化综合验收脚本。

## 快速开始

```bash
# 开机后一键启动（推荐）
bash scripts/one_click_start.sh

# 查看状态
bash scripts/one_click_status.sh

# 停止平台（可选：STOP_MIDDLEWARES=1）
bash scripts/one_click_stop.sh

# macOS 双击文件入口（与上面脚本等价）
# start.command / status.command / stop.command

# ------------------------------
# 分步启动（如需手工控制）
# 1) 部署中间件
bash scripts/deploy_middlewares.sh

# Neo4j 启动异常时的一键修复
bash scripts/repair_neo4j.sh

# 2) 初始化 PostgreSQL 示例数据
bash scripts/init_postgres_schema.sh

# 3) 启动后端
bash scripts/start_platform.sh
```

前端（另开终端）：

```bash
cd frontend/workflow-app
npm install
npm run dev
```

## 交付验收

```bash
# 全量交付校验（综合验收 + 后端测试 + 前端构建）
bash scripts/deliverable_check.sh
```

验收报告输出到：

- `docs/综合验收测试报告-自动化.md`
- `docs/综合验收测试报告-自动化.json`

## 文档入口

- [文档索引](/Users/liumudong/Claude/yuyiceng/docs/文档索引.md)
- [系统交付及部署文档](/Users/liumudong/Claude/yuyiceng/docs/系统交付及部署文档.md)
- [系统使用说明文档](/Users/liumudong/Claude/yuyiceng/docs/系统使用说明文档.md)
- [配套脚本说明文档](/Users/liumudong/Claude/yuyiceng/docs/配套脚本说明文档.md)
# yuyiceng
# yuyiceng
# yuyiceng
# yuyiceng
