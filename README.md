# AI Promana Backend

面向高校毕业设计（论文）全流程管理的 AI 智能体系统后端，基于 FastAPI 构建，提供用户认证、角色权限、项目协作与过程管理等 RESTful API。

> 系统以 AI 智能体参与毕业设计过程管理；本仓库为后端实现，主要展示接口设计、数据库、权限与业务模块。

## 技术栈

- Python 3.10+
- FastAPI
- MySQL 8.0+
- Pydantic
- JWT（python-jose）
- bcrypt（passlib）
- Uvicorn

## 功能模块

- 用户管理：注册、登录、用户信息维护
- 角色与权限：基于角色的权限控制（RBAC）
- AI 智能体：围绕毕业设计过程管理提供智能辅助
- 毕业设计项目管理：项目信息、项目成员
- 任务管理：任务、里程碑
- 风险管理：风险记录与跟踪
- 过程管理：日报、文档、通知
- 模板与系统设置
- 操作日志、搜索与管理后台

## 项目结构

```text
ai_promana_backend/
├── main.py                    # 应用入口
├── database_setup.py          # 数据库初始化脚本
├── pyproject.toml
├── .env.example
└── src/
    └── ai_promana_backend/
        ├── api/v1/
        │   ├── routes.py
        │   └── endpoints/     # 各业务模块接口
        ├── core/              # 安全与依赖
        ├── models/            # 数据模型
        ├── schemas/           # Pydantic 请求/响应模型
        ├── services/          # 业务逻辑
        ├── middleware/        # 中间件
        └── utils/
```

## 快速开始

1. 配置环境变量

```bash
cp .env.example .env
```

填写 MySQL 连接信息、`SECRET_KEY` 等配置。

2. 安装依赖

```bash
pip install fastapi uvicorn pymysql pydantic pydantic-settings python-jose passlib python-multipart python-dotenv
```

3. 初始化数据库

```bash
python database_setup.py
```

4. 启动服务

```bash
python main.py
```

或：

```bash
uvicorn main:app --reload --host 0.0.0.0 --port 8000
```

5. 查看接口文档

- Swagger UI: http://localhost:8000/docs
- ReDoc: http://localhost:8000/redoc

## 说明

- 密码使用 bcrypt 加密存储。
- 鉴权使用 JWT HS256，默认有效期 30 分钟。
- 业务接口统一使用 `/api/v1` 前缀。
