# koa-anthropic-sdk-chatbot

基于 Koa + TypeScript 的 Anthropic API 代理服务，提供兼容的 `/anthropic` 接口，支持流式（SSE）和非流式响应。

## 功能特性

- 🔄 **Anthropic 协议兼容** — 前端可直接使用 Anthropic SDK 调用
- 📡 **流式响应（SSE）** — 支持 `stream: true`，实时逐字输出
- 📦 **参数透传** — 前端传入 `messages`、`model`、`temperature` 等参数，后端直接转发
- 🔑 **API Key 后端托管** — 密钥存放在后端环境变量，前端无需暴露

## 技术栈

- **Koa** - Web 框架
- **TypeScript** - 类型支持
- **Anthropic SDK** - 对接 Anthropic API
- **dotenv** - 环境变量管理

## 快速开始

### 1. 安装依赖

```bash
npm install
```

### 2. 配置环境变量

复制 `.env.example` 并填入你的配置：

```bash
cp .env.example .env
```

```env
ANTHROPIC_API_KEY=your-api-key-here
ANTHROPIC_BASE_URL=https://api.anthropic.com
ANTHROPIC_MODEL=claude-sonnet-4-20250514
```

### 3. 启动开发服务

```bash
npm run dev
```

服务默认运行在 `http://localhost:3001`。

## API 接口

### `GET /`

健康检查，返回服务状态。

### `POST /anthropic`

透传前端参数到 Anthropic，支持流式和非流式。

**非流式请求：**

```bash
curl -X POST http://localhost:3001/anthropic \
  -H "Content-Type: application/json" \
  -d '{
    "model": "claude-sonnet-4-20250514",
    "messages": [{"role": "user", "content": "你好"}]
  }'
```

**流式请求：**

```bash
curl -X POST http://localhost:3001/anthropic \
  -H "Content-Type: application/json" \
  -d '{
    "model": "claude-sonnet-4-20250514",
    "messages": [{"role": "user", "content": "你好"}],
    "stream": true
  }'
```

### 前端通过 Anthropic SDK 调用

```typescript
import Anthropic from '@anthropic-ai/sdk';

const client = new Anthropic({
  baseURL: 'http://localhost:3001',
  apiKey: 'any',  // API Key 在后端管理，这里随意填
});

// 非流式
const completion = await client.messages.create({
  model: 'claude-sonnet-4-20250514',
  messages: [{ role: 'user', content: '你好' }],
});

// 流式
const stream = await client.messages.create({
  model: 'claude-sonnet-4-20250514',
  messages: [{ role: 'user', content: '你好' }],
  stream: true,
});

for await (const chunk of stream) {
  process.stdout.write(chunk.type === 'content_block_delta' ? chunk.delta.text : '');
}
```

## 可用脚本

| 命令 | 说明 |
|------|------|
| `npm run dev` | 启动开发服务 |
| `npm run build` | 编译 TypeScript |
| `npm start` | 运行编译后的代码 |

## 项目结构

```
koa-anthropic-sdk-chatbot/
├── src/
│   └── app.ts          # 入口文件（包含路由、Anthropic 配置）
├── .env                # 环境变量（不提交到 git）
├── .env.example        # 环境变量模板
├── package.json
└── tsconfig.json
```