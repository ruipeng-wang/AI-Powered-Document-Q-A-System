# AI-Powered-Document-Q&A-System

基于 RAG（检索增强生成）和 Agent 系统的智能文档分析与问答系统，目标是能够通过上传文档，自动提取并存储文本信息，然后用户可以通过提问来获取文档中的相关信息。系统不仅能回答直接的问题，还能够调用外部工具进行数据分析和处理，提升智能化的水平！

## ✨ 主要功能

- 📄 **智能文档解析** - 支持多种格式文档上传（PDF、Word、TXT 等）
- 🔍 **语义检索** - 基于向量数据库的高效语义搜索
- 🗣️ **智能问答** - 利用大语言模型进行准确的文档内容问答
- 🤖 **Agent 能力** - 支持多工具链接，进行复杂的数据分析和处理
- 💾 **知识库管理** - 支持文档的增删改查和版本管理
- ⚡ **流式响应** - 实时流式输出，提升用户体验

## 🏗️ 系统架构

```
┌─────────────────┐
│   前端界面      │ (Web UI / API)
└────────┬────────┘
         │
┌────────▼────────────────────────────┐
│      API 服务层                      │
│  (FastAPI / Flask / Django)          │
└────────┬────────────────────────────┘
         │
    ┌────┼────┬──────────┬────────────┐
    │    │    │          │            │
┌───▼──┐│   │ 文档处理  │ RAG 引擎   │ Agent 系统
│ 认证  ││   │ 模块      │            │
└──────┘│   │          │            │
    ├────▼──────────────────────────┤
    │  LLM (LangChain / LLaMA / GPT) │
    ├────────────────────────────────┤
    │  向量数据库 (Pinecone / Milvus)  │
    ├────────────────────────────────┤
    │  文档存储 (MongoDB / PostgreSQL)  │
    └────────────────────────────────┘
```

## 🛠️ 技术栈

### 后端
- **框架**: FastAPI / Flask
- **LLM**: OpenAI API / LangChain / LLaMA
- **向量数据库**: Pinecone / Milvus / FAISS
- **文档数据库**: MongoDB / PostgreSQL
- **缓存**: Redis
- **任务队列**: Celery

### 前端
- **框架**: React / Vue.js
- **UI 组件**: Material-UI / Ant Design
- **API 请求**: Axios

### DevOps
- **容器化**: Docker
- **编排**: Docker Compose / Kubernetes
- **CI/CD**: GitHub Actions

## 📋 系统要求

- Python >= 3.9
- Node.js >= 14 (前端)
- Docker (可选)
- 4GB+ RAM
- 10GB+ 磁盘空间

## 🚀 快速开始

### 1. 克隆项目
```bash
git clone https://github.com/yourusername/AI-Powered-Document-Q-A-System.git
cd AI-Powered-Document-Q-A-System
```

### 2. 创建虚拟环境
```bash
python -m venv venv
source venv/bin/activate  # Linux/Mac
# 或
venv\Scripts\activate  # Windows
```

### 3. 安装依赖
```bash
pip install -r requirements.txt
```

### 4. 配置环境变量
```bash
cp .env.example .env
# 编辑 .env 文件，填写 API key 等配置
```

### 5. 启动服务
```bash
# 启动后端服务
python app.py

# 启动前端服务 (新终端)
cd frontend
npm install
npm start
```

访问 `http://localhost:3000` 打开应用

## 📁 项目结构

```
AI-Powered-Document-Q-A-System/
├── backend/                    # 后端代码
│   ├── app.py                 # 应用入口
│   ├── config.py              # 配置文件
│   ├── requirements.txt        # 依赖列表
│   ├── models/                # 数据模型
│   ├── routes/                # API 路由
│   ├── services/              # 业务逻辑
│   │   ├── document_service.py      # 文档处理
│   │   ├── rag_service.py           # RAG 引擎
│   │   ├── llm_service.py           # LLM 服务
│   │   └── agent_service.py         # Agent 系统
│   ├── utils/                 # 工具函数
│   └── tests/                 # 测试文件
├── frontend/                  # 前端代码
│   ├── public/
│   ├── src/
│   │   ├── components/        # React 组件
│   │   ├── pages/             # 页面
│   │   ├── services/          # API 服务
│   │   └── App.js
│   └── package.json
├── docker-compose.yml         # Docker 编排
├── .env.example              # 环境变量样例
├── .gitignore
├── LICENSE
└── README.md
```

## 🔌 API 端点

### 文档管理
- `POST /api/documents/upload` - 上传文档
- `GET /api/documents` - 获取文档列表
- `GET /api/documents/{id}` - 获取文档详情
- `DELETE /api/documents/{id}` - 删除文档

### 问答
- `POST /api/qa/ask` - 提问
- `GET /api/qa/history` - 获取历史记录
- `DELETE /api/qa/history/{id}` - 删除历史记录

### Agent
- `POST /api/agent/execute` - 执行 Agent 任务
- `GET /api/agent/tools` - 获取可用工具列表

## ⚙️ 配置说明

### 环境变量 (.env)

```env
# LLM 配置
OPENAI_API_KEY=your_openai_api_key
LLM_MODEL=gpt-3.5-turbo

# 向量数据库配置
VECTOR_DB_TYPE=milvus  # 或 pinecone, faiss
VECTOR_DB_HOST=localhost
VECTOR_DB_PORT=19530

# 文档数据库配置
DB_TYPE=mongodb  # 或 postgresql
DB_HOST=localhost
DB_PORT=27017
DB_NAME=document_qa

# Redis 配置
REDIS_HOST=localhost
REDIS_PORT=6379

# 应用配置
DEBUG=False
SECRET_KEY=your_secret_key
MAX_FILE_SIZE=50  # MB
```

## 📖 使用示例

### Python 客户端
```python
import requests

# 上传文档
files = {'file': open('document.pdf', 'rb')}
response = requests.post('http://localhost:8000/api/documents/upload', files=files)
doc_id = response.json()['id']

# 提问
data = {
    'document_id': doc_id,
    'question': '文档的主要内容是什么？'
}
response = requests.post('http://localhost:8000/api/qa/ask', json=data)
answer = response.json()['answer']
```

### cURL
```bash
# 上传文档
curl -X POST -F "file=@document.pdf" http://localhost:8000/api/documents/upload

# 提问
curl -X POST http://localhost:8000/api/qa/ask \
  -H "Content-Type: application/json" \
  -d '{
    "document_id": "doc_123",
    "question": "文档的主要内容是什么？"
  }'
```

## 🤝 贡献指南

欢迎贡献代码！请遵循以下步骤：

1. Fork 项目
2. 创建特性分支 (`git checkout -b feature/AmazingFeature`)
3. 提交更改 (`git commit -m 'Add some AmazingFeature'`)
4. 推送到分支 (`git push origin feature/AmazingFeature`)
5. 打开 Pull Request

## 📝 许可证

本项目采用 [MIT License](LICENSE) - 详见 LICENSE 文件

## 🙋 获取帮助

- 📧 邮件: support@example.com
- 💬 讨论: [GitHub Discussions](https://github.com/yourusername/AI-Powered-Document-Q-A-System/discussions)
- 🐛 问题: [GitHub Issues](https://github.com/yourusername/AI-Powered-Document-Q-A-System/issues)

## 🗺️ 路线图

- [ ] 支持更多文档格式（PPT、Excel 等）
- [ ] 多语言支持
- [ ] 知识图谱集成
- [ ] 本地化 LLM 支持
- [ ] 高级角色权限管理
- [ ] 性能优化和分布式部署

## ⭐ 致谢

感谢所有贡献者的支持！
