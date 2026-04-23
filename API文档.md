# API 设计文档

## 文档信息

| 项目名称 | Desktop AI Pet（桌面智能宠物） |
|---------|-------------------------------|
| 文档版本 | v1.0.0 |
| 编写日期 | 2024-01-01 |
| 文档状态 | 初稿 |
| 编写人 | 技术团队 |

---

## 目录

- [1. 概述](#1-概述)
- [2. API 基础信息](#2-api-基础信息)
- [3. AI 对话接口](#3-ai-对话接口)
  - [3.1 发送消息](#31-发送消息)
  - [3.2 流式发送消息](#32-流式发送消息)
  - [3.3 创建对话](#33-创建对话)
  - [3.4 获取对话历史](#34-获取对话历史)
  - [3.5 清空对话](#35-清空对话)
- [4. 新闻接口](#4-新闻接口)
  - [4.1 获取新闻列表](#41-获取新闻列表)
  - [4.2 拉取最新新闻](#42-拉取最新新闻)
  - [4.3 标记新闻已读](#43-标记新闻已读)
- [5. 最近文件接口](#5-最近文件接口)
  - [5.1 获取最近文件列表](#51-获取最近文件列表)
  - [5.2 打开文件](#52-打开文件)
  - [5.3 固定文件](#53-固定文件)
  - [5.4 取消固定文件](#54-取消固定文件)
  - [5.5 搜索文件](#55-搜索文件)
- [6. 备忘录接口](#6-备忘录接口)
  - [6.1 创建备忘录](#61-创建备忘录)
  - [6.2 获取备忘录列表](#62-获取备忘录列表)
  - [6.3 获取单个备忘录](#63-获取单个备忘录)
  - [6.4 更新备忘录](#64-更新备忘录)
  - [6.5 删除备忘录](#65-删除备忘录)
  - [6.6 标记完成](#66-标记完成)
  - [6.7 获取即将到期的提醒](#67-获取即将到期的提醒)
- [7. 设置接口](#7-设置接口)
  - [7.1 获取设置](#71-获取设置)
  - [7.2 更新设置](#72-更新设置)
  - [7.3 重置设置](#73-重置设置)
- [8. 文档生成接口](#8-文档生成接口)
  - [8.1 生成 PRD 文档](#81-生成-prd-文档)
  - [8.2 生成 TDD 文档](#82-生成-tdd-文档)
  - [8.3 生成 API 文档](#83-生成-api-文档)
  - [8.4 生成测试用例](#84-生成测试用例)
- [9. 错误码定义](#9-错误码定义)
- [10. 附录](#10-附录)

---

## 1. 概述

本文档描述了 Desktop AI Pet 应用的内部 API 设计。这些 API 主要用于 Electron 主进程和渲染进程之间的通信（IPC），以及后端服务的内部调用。

### 1.1 通信方式

| 通信类型 | 说明 | 使用场景 |
|---------|------|---------|
| IPC 同步调用 | 主进程和渲染进程之间的同步调用 | 需要立即返回结果的操作 |
| IPC 异步调用 | 主进程和渲染进程之间的异步调用 | 耗时操作（如 AI 请求） |
| IPC 流式传输 | 主进程向渲染进程流式传输数据 | AI 流式响应 |
| 事件通知 | 主进程向渲染进程推送事件 | 通知、提醒等 |

### 1.2 通用响应格式

**成功响应**：
```json
{
  "success": true,
  "data": {
    // 响应数据
  },
  "timestamp": "2024-01-01T10:00:00.000Z"
}
```

**错误响应**：
```json
{
  "success": false,
  "error": {
    "code": "ERROR_CODE",
    "message": "错误描述信息",
    "details": {
      // 详细错误信息（可选）
    }
  },
  "timestamp": "2024-01-01T10:00:00.000Z"
}
```

---

## 2. API 基础信息

### 2.1 IPC 通道列表

| 通道名 | 方向 | 类型 | 说明 |
|--------|------|------|------|
| `chat:send` | Renderer → Main | 异步 | 发送聊天消息 |
| `chat:stream` | Main → Renderer | 流式 | 流式接收 AI 响应 |
| `chat:create` | Renderer → Main | 异步 | 创建新对话 |
| `chat:history` | Renderer → Main | 同步 | 获取对话历史 |
| `chat:clear` | Renderer → Main | 异步 | 清空对话 |
| `news:list` | Renderer → Main | 同步 | 获取新闻列表 |
| `news:fetch` | Renderer → Main | 异步 | 拉取最新新闻 |
| `news:mark-read` | Renderer → Main | 异步 | 标记新闻已读 |
| `files:recent` | Renderer → Main | 同步 | 获取最近文件列表 |
| `files:open` | Renderer → Main | 异步 | 打开文件 |
| `files:pin` | Renderer → Main | 异步 | 固定文件 |
| `files:unpin` | Renderer → Main | 异步 | 取消固定文件 |
| `files:search` | Renderer → Main | 同步 | 搜索文件 |
| `todo:create` | Renderer → Main | 异步 | 创建备忘录 |
| `todo:list` | Renderer → Main | 同步 | 获取备忘录列表 |
| `todo:get` | Renderer → Main | 同步 | 获取单个备忘录 |
| `todo:update` | Renderer → Main | 异步 | 更新备忘录 |
| `todo:delete` | Renderer → Main | 异步 | 删除备忘录 |
| `todo:complete` | Renderer → Main | 异步 | 标记完成 |
| `todo:upcoming` | Renderer → Main | 同步 | 获取即将到期的提醒 |
| `settings:get` | Renderer → Main | 同步 | 获取设置 |
| `settings:set` | Renderer → Main | 异步 | 更新设置 |
| `settings:reset` | Renderer → Main | 异步 | 重置设置 |
| `document:generate` | Renderer → Main | 异步 | 生成文档 |

### 2.2 通用参数

| 参数名 | 类型 | 必填 | 说明 |
|--------|------|------|------|
| `requestId` | string | 否 | 请求唯一标识，用于追踪请求 |
| `timestamp` | number | 否 | 请求时间戳 |

---

## 3. AI 对话接口

### 3.1 发送消息

**通道名**：`chat:send`

**类型**：异步调用

**功能描述**：发送用户消息给 AI，获取 AI 回复。

#### 请求参数

| 参数名 | 类型 | 必填 | 说明 |
|--------|------|------|------|
| `conversationId` | string | 否 | 对话 ID，不传则创建新对话 |
| `message` | string | 是 | 用户消息内容 |
| `stream` | boolean | 否 | 是否使用流式响应，默认 false |
| `options` | object | 否 | 额外选项 |

**options 参数**：
| 参数名 | 类型 | 说明 |
|--------|------|------|
| `temperature` | number | 温度参数，0-2，默认使用设置值 |
| `maxTokens` | number | 最大 token 数 |
| `systemPrompt` | string | 自定义系统提示词 |

**请求示例**：
```json
{
  "conversationId": "conv_123456",
  "message": "你好，帮我写一个产品需求文档",
  "stream": false,
  "options": {
    "temperature": 0.7
  }
}
```

#### 响应参数

| 参数名 | 类型 | 说明 |
|--------|------|------|
| `conversationId` | string | 对话 ID |
| `message` | object | AI 回复消息 |
| `message.id` | string | 消息 ID |
| `message.role` | string | 角色，固定为 "assistant" |
| `message.content` | string | 消息内容 |
| `message.timestamp` | number | 时间戳 |
| `usage` | object | token 使用情况 |
| `usage.promptTokens` | number | 提示词 token 数 |
| `usage.completionTokens` | number | 回复 token 数 |
| `usage.totalTokens` | number | 总 token 数 |

**响应示例**：
```json
{
  "success": true,
  "data": {
    "conversationId": "conv_123456",
    "message": {
      "id": "msg_789012",
      "role": "assistant",
      "content": "好的！我来帮你写一个产品需求文档。请告诉我：\n1. 产品名称是什么？\n2. 目标用户是谁？\n3. 核心功能有哪些？",
      "timestamp": 1704099600000
    },
    "usage": {
      "promptTokens": 15,
      "completionTokens": 45,
      "totalTokens": 60
    }
  },
  "timestamp": "2024-01-01T10:00:00.000Z"
}
```

#### 错误码

| 错误码 | 说明 |
|--------|------|
| `INVALID_INPUT` | 消息内容为空 |
| `API_KEY_MISSING` | 未配置 OpenAI API Key |
| `API_ERROR` | OpenAI API 调用失败 |
| `NETWORK_ERROR` | 网络连接失败 |
| `QUOTA_EXCEEDED` | API 配额不足 |

---

### 3.2 流式发送消息

**通道名**：`chat:stream`

**类型**：流式传输（Main → Renderer）

**功能描述**：当 `chat:send` 请求中 `stream=true` 时，AI 回复将通过此通道以流式方式推送给渲染进程。

#### 数据流格式

每次推送的数据格式：
```json
{
  "conversationId": "conv_123456",
  "delta": "你",
  "done": false
}
```

当流式传输结束时：
```json
{
  "conversationId": "conv_123456",
  "delta": "",
  "done": true,
  "usage": {
    "promptTokens": 15,
    "completionTokens": 45,
    "totalTokens": 60
  }
}
```

#### 字段说明

| 参数名 | 类型 | 说明 |
|--------|------|------|
| `conversationId` | string | 对话 ID |
| `delta` | string | 增量内容（每次推送的部分文本） |
| `done` | boolean | 是否结束 |
| `usage` | object | 仅在 done=true 时返回，token 使用情况 |

---

### 3.3 创建对话

**通道名**：`chat:create`

**类型**：异步调用

**功能描述**：创建一个新的对话会话。

#### 请求参数

| 参数名 | 类型 | 必填 | 说明 |
|--------|------|------|------|
| `title` | string | 否 | 对话标题，默认使用第一条消息 |
| `options` | object | 否 | 对话选项 |

**请求示例**：
```json
{
  "title": "PRD 文档编写",
  "options": {
    "personality": "professional"
  }
}
```

#### 响应参数

| 参数名 | 类型 | 说明 |
|--------|------|------|
| `conversationId` | string | 对话 ID |
| `title` | string | 对话标题 |
| `createdAt` | string | 创建时间 |

**响应示例**：
```json
{
  "success": true,
  "data": {
    "conversationId": "conv_123456",
    "title": "PRD 文档编写",
    "createdAt": "2024-01-01T10:00:00.000Z"
  },
  "timestamp": "2024-01-01T10:00:00.000Z"
}
```

---

### 3.4 获取对话历史

**通道名**：`chat:history`

**类型**：同步调用

**功能描述**：获取指定对话的历史消息。

#### 请求参数

| 参数名 | 类型 | 必填 | 说明 |
|--------|------|------|------|
| `conversationId` | string | 是 | 对话 ID |
| `limit` | number | 否 | 获取消息数量，默认 50 |
| `offset` | number | 否 | 偏移量，用于分页，默认 0 |

**请求示例**：
```json
{
  "conversationId": "conv_123456",
  "limit": 20,
  "offset": 0
}
```

#### 响应参数

| 参数名 | 类型 | 说明 |
|--------|------|------|
| `conversationId` | string | 对话 ID |
| `title` | string | 对话标题 |
| `messages` | array | 消息列表 |
| `messages[].id` | string | 消息 ID |
| `messages[].role` | string | 角色：user / assistant / system |
| `messages[].content` | string | 消息内容 |
| `messages[].timestamp` | number | 时间戳 |
| `total` | number | 总消息数 |
| `limit` | number | 当前限制 |
| `offset` | number | 当前偏移 |

**响应示例**：
```json
{
  "success": true,
  "data": {
    "conversationId": "conv_123456",
    "title": "PRD 文档编写",
    "messages": [
      {
        "id": "msg_001",
        "role": "user",
        "content": "你好，帮我写一个产品需求文档",
        "timestamp": 1704099600000
      },
      {
        "id": "msg_002",
        "role": "assistant",
        "content": "好的！我来帮你写一个产品需求文档...",
        "timestamp": 1704099605000
      }
    ],
    "total": 2,
    "limit": 20,
    "offset": 0
  },
  "timestamp": "2024-01-01T10:00:00.000Z"
}
```

---

### 3.5 清空对话

**通道名**：`chat:clear`

**类型**：异步调用

**功能描述**：清空指定对话的所有消息。

#### 请求参数

| 参数名 | 类型 | 必填 | 说明 |
|--------|------|------|------|
| `conversationId` | string | 是 | 对话 ID |

**请求示例**：
```json
{
  "conversationId": "conv_123456"
}
```

#### 响应参数

| 参数名 | 类型 | 说明 |
|--------|------|------|
| `success` | boolean | 是否成功 |
| `deletedCount` | number | 删除的消息数量 |

**响应示例**：
```json
{
  "success": true,
  "data": {
    "deletedCount": 10
  },
  "timestamp": "2024-01-01T10:00:00.000Z"
}
```

---

## 4. 新闻接口

### 4.1 获取新闻列表

**通道名**：`news:list`

**类型**：同步调用

**功能描述**：获取缓存的新闻列表。

#### 请求参数

| 参数名 | 类型 | 必填 | 说明 |
|--------|------|------|------|
| `category` | string | 否 | 新闻分类，不传则获取所有分类 |
| `limit` | number | 否 | 获取数量，默认 20 |
| `offset` | number | 否 | 偏移量，默认 0 |
| `unreadOnly` | boolean | 否 | 是否只获取未读新闻，默认 false |

**category 可选值**：
| 值 | 说明 |
|------|------|
| `technology` | 科技 |
| `entertainment` | 娱乐 |
| `international` | 国际 |
| `finance` | 财经 |
| `sports` | 体育 |
| `health` | 健康 |

**请求示例**：
```json
{
  "category": "technology",
  "limit": 10,
  "offset": 0,
  "unreadOnly": false
}
```

#### 响应参数

| 参数名 | 类型 | 说明 |
|--------|------|------|
| `items` | array | 新闻列表 |
| `items[].id` | string | 新闻 ID |
| `items[].title` | string | 新闻标题 |
| `items[].description` | string | 新闻描述 |
| `items[].url` | string | 新闻链接 |
| `items[].imageUrl` | string | 封面图片链接（可选） |
| `items[].category` | string | 分类 |
| `items[].source` | string | 来源（可选） |
| `items[].author` | string | 作者（可选） |
| `items[].publishedAt` | string | 发布时间 |
| `items[].isRead` | boolean | 是否已读 |
| `total` | number | 总数量 |
| `limit` | number | 当前限制 |
| `offset` | number | 当前偏移 |

**响应示例**：
```json
{
  "success": true,
  "data": {
    "items": [
      {
        "id": "news_001",
        "title": "OpenAI 发布最新 AI 模型，性能提升 50%",
        "description": "OpenAI 今日宣布推出新一代 AI 模型，在多项基准测试中表现出色...",
        "url": "https://example.com/news/openai-new-model",
        "imageUrl": "https://example.com/images/news_001.jpg",
        "category": "technology",
        "source": "科技日报",
        "author": "张三",
        "publishedAt": "2024-01-01T08:00:00.000Z",
        "isRead": false
      }
    ],
    "total": 25,
    "limit": 10,
    "offset": 0
  },
  "timestamp": "2024-01-01T10:00:00.000Z"
}
```

---

### 4.2 拉取最新新闻

**通道名**：`news:fetch`

**类型**：异步调用

**功能描述**：从外部 API 拉取最新新闻。

#### 请求参数

| 参数名 | 类型 | 必填 | 说明 |
|--------|------|------|------|
| `categories` | array | 否 | 要拉取的分类列表，不传则使用用户设置的分类 |
| `force` | boolean | 否 | 是否强制刷新，忽略缓存，默认 false |

**请求示例**：
```json
{
  "categories": ["technology", "entertainment"],
  "force": false
}
```

#### 响应参数

| 参数名 | 类型 | 说明 |
|--------|------|------|
| `fetchedCount` | number | 拉取的新闻数量 |
| `categories` | object | 各分类拉取情况 |
| `fromCache` | boolean | 是否来自缓存 |

**响应示例**：
```json
{
  "success": true,
  "data": {
    "fetchedCount": 15,
    "categories": {
      "technology": 8,
      "entertainment": 7
    },
    "fromCache": false
  },
  "timestamp": "2024-01-01T10:00:00.000Z"
}
```

#### 错误码

| 错误码 | 说明 |
|--------|------|
| `NEWS_API_ERROR` | 新闻 API 调用失败 |
| `NETWORK_ERROR` | 网络连接失败 |

---

### 4.3 标记新闻已读

**通道名**：`news:mark-read`

**类型**：异步调用

**功能描述**：将指定新闻标记为已读。

#### 请求参数

| 参数名 | 类型 | 必填 | 说明 |
|--------|------|------|------|
| `newsId` | string | 是 | 新闻 ID |

**请求示例**：
```json
{
  "newsId": "news_001"
}
```

#### 响应参数

| 参数名 | 类型 | 说明 |
|--------|------|------|
| `success` | boolean | 是否成功 |

**响应示例**：
```json
{
  "success": true,
  "data": {
    "success": true
  },
  "timestamp": "2024-01-01T10:00:00.000Z"
}
```

---

## 5. 最近文件接口

### 5.1 获取最近文件列表

**通道名**：`files:recent`

**类型**：同步调用

**功能描述**：获取用户最近打开的文件列表。

#### 请求参数

| 参数名 | 类型 | 必填 | 说明 |
|--------|------|------|------|
| `category` | string | 否 | 文件分类，不传则获取所有分类 |
| `limit` | number | 否 | 获取数量，默认 50 |
| `includePinned` | boolean | 否 | 是否包含固定文件，默认 true |

**category 可选值**：
| 值 | 说明 |
|------|------|
| `document` | 文档 |
| `code` | 代码 |
| `image` | 图片 |
| `video` | 视频 |
| `audio` | 音频 |
| `other` | 其他 |

**请求示例**：
```json
{
  "category": "document",
  "limit": 20,
  "includePinned": true
}
```

#### 响应参数

| 参数名 | 类型 | 说明 |
|--------|------|------|
| `pinned` | array | 固定文件列表（优先显示） |
| `recent` | array | 最近文件列表 |
| `pinned[].id` | string | 记录 ID |
| `pinned[].filePath` | string | 文件完整路径 |
| `pinned[].fileName` | string | 文件名 |
| `pinned[].fileExt` | string | 文件扩展名 |
| `pinned[].category` | string | 分类 |
| `pinned[].accessCount` | number | 访问次数 |
| `pinned[].lastAccessedAt` | string | 最后访问时间 |
| `pinned[].isPinned` | boolean | 是否固定 |
| `pinned[].pinnedAt` | string | 固定时间 |

**响应示例**：
```json
{
  "success": true,
  "data": {
    "pinned": [
      {
        "id": "file_001",
        "filePath": "C:\\Users\\User\\Documents\\项目报告.docx",
        "fileName": "项目报告.docx",
        "fileExt": ".docx",
        "category": "document",
        "accessCount": 15,
        "lastAccessedAt": "2024-01-01T09:30:00.000Z",
        "isPinned": true,
        "pinnedAt": "2024-01-01T08:00:00.000Z"
      }
    ],
    "recent": [
      {
        "id": "file_002",
        "filePath": "C:\\Users\\User\\Documents\\会议记录.md",
        "fileName": "会议记录.md",
        "fileExt": ".md",
        "category": "document",
        "accessCount": 5,
        "lastAccessedAt": "2024-01-01T09:00:00.000Z",
        "isPinned": false
      }
    ]
  },
  "timestamp": "2024-01-01T10:00:00.000Z"
}
```

---

### 5.2 打开文件

**通道名**：`files:open`

**类型**：异步调用

**功能描述**：使用系统默认程序打开指定文件。

#### 请求参数

| 参数名 | 类型 | 必填 | 说明 |
|--------|------|------|------|
| `filePath` | string | 是 | 文件完整路径 |

**请求示例**：
```json
{
  "filePath": "C:\\Users\\User\\Documents\\项目报告.docx"
}
```

#### 响应参数

| 参数名 | 类型 | 说明 |
|--------|------|------|
| `success` | boolean | 是否成功打开 |

**响应示例**：
```json
{
  "success": true,
  "data": {
    "success": true
  },
  "timestamp": "2024-01-01T10:00:00.000Z"
}
```

#### 错误码

| 错误码 | 说明 |
|--------|------|
| `FILE_NOT_FOUND` | 文件不存在 |
| `FILE_ACCESS_ERROR` | 无法访问文件（权限问题等） |

---

### 5.3 固定文件

**通道名**：`files:pin`

**类型**：异步调用

**功能描述**：将指定文件固定到列表顶部。

#### 请求参数

| 参数名 | 类型 | 必填 | 说明 |
|--------|------|------|------|
| `filePath` | string | 是 | 文件完整路径 |

**请求示例**：
```json
{
  "filePath": "C:\\Users\\User\\Documents\\项目报告.docx"
}
```

#### 响应参数

| 参数名 | 类型 | 说明 |
|--------|------|------|
| `success` | boolean | 是否成功 |
| `file` | object | 文件信息 |

**响应示例**：
```json
{
  "success": true,
  "data": {
    "success": true,
    "file": {
      "id": "file_001",
      "filePath": "C:\\Users\\User\\Documents\\项目报告.docx",
      "fileName": "项目报告.docx",
      "isPinned": true,
      "pinnedAt": "2024-01-01T10:00:00.000Z"
    }
  },
  "timestamp": "2024-01-01T10:00:00.000Z"
}
```

---

### 5.4 取消固定文件

**通道名**：`files:unpin`

**类型**：异步调用

**功能描述**：取消固定指定文件。

#### 请求参数

| 参数名 | 类型 | 必填 | 说明 |
|--------|------|------|------|
| `filePath` | string | 是 | 文件完整路径 |

**请求示例**：
```json
{
  "filePath": "C:\\Users\\User\\Documents\\项目报告.docx"
}
```

#### 响应参数

| 参数名 | 类型 | 说明 |
|--------|------|------|
| `success` | boolean | 是否成功 |

**响应示例**：
```json
{
  "success": true,
  "data": {
    "success": true
  },
  "timestamp": "2024-01-01T10:00:00.000Z"
}
```

---

### 5.5 搜索文件

**通道名**：`files:search`

**类型**：同步调用

**功能描述**：按文件名搜索最近文件。

#### 请求参数

| 参数名 | 类型 | 必填 | 说明 |
|--------|------|------|------|
| `keyword` | string | 是 | 搜索关键词 |
| `limit` | number | 否 | 返回数量限制，默认 20 |

**请求示例**：
```json
{
  "keyword": "项目",
  "limit": 10
}
```

#### 响应参数

| 参数名 | 类型 | 说明 |
|--------|------|------|
| `items` | array | 匹配的文件列表 |
| `total` | number | 匹配总数 |

**响应示例**：
```json
{
  "success": true,
  "data": {
    "items": [
      {
        "id": "file_001",
        "filePath": "C:\\Users\\User\\Documents\\项目报告.docx",
        "fileName": "项目报告.docx",
        "fileExt": ".docx",
        "category": "document",
        "lastAccessedAt": "2024-01-01T09:30:00.000Z"
      }
    ],
    "total": 5
  },
  "timestamp": "2024-01-01T10:00:00.000Z"
}
```

---

## 6. 备忘录接口

### 6.1 创建备忘录

**通道名**：`todo:create`

**类型**：异步调用

**功能描述**：创建新的备忘录和提醒事项。

#### 请求参数

| 参数名 | 类型 | 必填 | 说明 |
|--------|------|------|------|
| `content` | string | 是 | 备忘内容 |
| `remindAt` | string | 否 | 提醒时间（ISO 格式字符串），不传则为普通备忘 |
| `priority` | string | 否 | 优先级：high / medium / low，默认 medium |
| `repeat` | object | 否 | 重复规则 |
| `tags` | array | 否 | 标签列表 |
| `notes` | string | 否 | 备注信息 |

**repeat 参数**：
| 参数名 | 类型 | 必填 | 说明 |
|--------|------|------|------|
| `type` | string | 是 | 重复类型：daily / weekly / monthly / yearly / weekday |
| `interval` | number | 否 | 间隔（如每 2 天），默认 1 |
| `daysOfWeek` | array | 否 | 每周的哪几天（0-6，0 为周日），仅 type=weekly 时有效 |
| `endDate` | string | 否 | 结束日期（ISO 格式） |

**请求示例**：
```json
{
  "content": "下午 3 点参加项目评审会议",
  "remindAt": "2024-01-01T15:00:00.000Z",
  "priority": "high",
  "repeat": {
    "type": "weekly",
    "interval": 1,
    "daysOfWeek": [1, 3, 5]
  },
  "tags": ["工作", "会议"],
  "notes": "会议室 A，准备演示文稿"
}
```

#### 响应参数

| 参数名 | 类型 | 说明 |
|--------|------|------|
| `id` | string | 备忘 ID |
| `content` | string | 备忘内容 |
| `priority` | string | 优先级 |
| `status` | string | 状态：pending / completed / cancelled |
| `remindAt` | string | 提醒时间 |
| `repeat` | object | 重复规则 |
| `isDismissed` | boolean | 是否已取消提醒 |
| `createdAt` | string | 创建时间 |
| `updatedAt` | string | 更新时间 |
| `tags` | array | 标签列表 |
| `notes` | string | 备注信息 |

**响应示例**：
```json
{
  "success": true,
  "data": {
    "id": "todo_001",
    "content": "下午 3 点参加项目评审会议",
    "priority": "high",
    "status": "pending",
    "remindAt": "2024-01-01T15:00:00.000Z",
    "repeat": {
      "type": "weekly",
      "interval": 1,
      "daysOfWeek": [1, 3, 5]
    },
    "isDismissed": false,
    "createdAt": "2024-01-01T10:00:00.000Z",
    "updatedAt": "2024-01-01T10:00:00.000Z",
    "tags": ["工作", "会议"],
    "notes": "会议室 A，准备演示文稿"
  },
  "timestamp": "2024-01-01T10:00:00.000Z"
}
```

#### 错误码

| 错误码 | 说明 |
|--------|------|
| `INVALID_INPUT` | 内容为空或格式错误 |
| `INVALID_DATE` | 提醒时间格式无效 |

---

### 6.2 获取备忘录列表

**通道名**：`todo:list`

**类型**：同步调用

**功能描述**：获取备忘录列表，支持筛选和分页。

#### 请求参数

| 参数名 | 类型 | 必填 | 说明 |
|--------|------|------|------|
| `status` | string | 否 | 状态筛选：pending / completed / cancelled / all，默认 all |
| `priority` | string | 否 | 优先级筛选：high / medium / low |
| `startDate` | string | 否 | 开始日期（ISO 格式），用于筛选创建时间 |
| `endDate` | string | 否 | 结束日期（ISO 格式） |
| `tag` | string | 否 | 标签筛选 |
| `limit` | number | 否 | 数量限制，默认 50 |
| `offset` | number | 否 | 偏移量，默认 0 |
| `sortBy` | string | 否 | 排序字段：remindAt / createdAt / priority，默认 remindAt |
| `sortOrder` | string | 否 | 排序方向：asc / desc，默认 asc |

**请求示例**：
```json
{
  "status": "pending",
  "priority": "high",
  "limit": 20,
  "offset": 0,
  "sortBy": "remindAt",
  "sortOrder": "asc"
}
```

#### 响应参数

| 参数名 | 类型 | 说明 |
|--------|------|------|
| `items` | array | 备忘列表 |
| `total` | number | 总数 |
| `limit` | number | 当前限制 |
| `offset` | number | 当前偏移 |

**响应示例**：
```json
{
  "success": true,
  "data": {
    "items": [
      {
        "id": "todo_001",
        "content": "下午 3 点参加项目评审会议",
        "priority": "high",
        "status": "pending",
        "remindAt": "2024-01-01T15:00:00.000Z",
        "createdAt": "2024-01-01T10:00:00.000Z",
        "tags": ["工作", "会议"]
      }
    ],
    "total": 5,
    "limit": 20,
    "offset": 0
  },
  "timestamp": "2024-01-01T10:00:00.000Z"
}
```

---

### 6.3 获取单个备忘录

**通道名**：`todo:get`

**类型**：同步调用

**功能描述**：获取单个备忘录的详细信息。

#### 请求参数

| 参数名 | 类型 | 必填 | 说明 |
|--------|------|------|------|
| `id` | string | 是 | 备忘 ID |

**请求示例**：
```json
{
  "id": "todo_001"
}
```

#### 响应参数

同 6.1 创建备忘录的响应参数。

**响应示例**：
```json
{
  "success": true,
  "data": {
    "id": "todo_001",
    "content": "下午 3 点参加项目评审会议",
    "priority": "high",
    "status": "pending",
    "remindAt": "2024-01-01T15:00:00.000Z",
    "repeat": {
      "type": "weekly",
      "interval": 1,
      "daysOfWeek": [1, 3, 5]
    },
    "isDismissed": false,
    "createdAt": "2024-01-01T10:00:00.000Z",
    "updatedAt": "2024-01-01T10:00:00.000Z",
    "tags": ["工作", "会议"],
    "notes": "会议室 A，准备演示文稿"
  },
  "timestamp": "2024-01-01T10:00:00.000Z"
}
```

#### 错误码

| 错误码 | 说明 |
|--------|------|
| `NOT_FOUND` | 备忘不存在 |

---

### 6.4 更新备忘录

**通道名**：`todo:update`

**类型**：异步调用

**功能描述**：更新备忘录信息。

#### 请求参数

| 参数名 | 类型 | 必填 | 说明 |
|--------|------|------|------|
| `id` | string | 是 | 备忘 ID |
| `content` | string | 否 | 备忘内容 |
| `remindAt` | string | 否 | 提醒时间 |
| `priority` | string | 否 | 优先级 |
| `status` | string | 否 | 状态 |
| `repeat` | object | 否 | 重复规则（传 null 则清除重复） |
| `tags` | array | 否 | 标签列表 |
| `notes` | string | 否 | 备注信息 |

**请求示例**：
```json
{
  "id": "todo_001",
  "content": "下午 4 点参加项目评审会议（时间调整）",
  "remindAt": "2024-01-01T16:00:00.000Z",
  "notes": "会议室 B，准备演示文稿和 Q&A"
}
```

#### 响应参数

同 6.1 创建备忘录的响应参数。

**响应示例**：
```json
{
  "success": true,
  "data": {
    "id": "todo_001",
    "content": "下午 4 点参加项目评审会议（时间调整）",
    "priority": "high",
    "status": "pending",
    "remindAt": "2024-01-01T16:00:00.000Z",
    "updatedAt": "2024-01-01T11:00:00.000Z",
    "notes": "会议室 B，准备演示文稿和 Q&A"
  },
  "timestamp": "2024-01-01T11:00:00.000Z"
}
```

#### 错误码

| 错误码 | 说明 |
|--------|------|
| `NOT_FOUND` | 备忘不存在 |
| `INVALID_INPUT` | 更新内容无效 |

---

### 6.5 删除备忘录

**通道名**：`todo:delete`

**类型**：异步调用

**功能描述**：删除指定备忘录。

#### 请求参数

| 参数名 | 类型 | 必填 | 说明 |
|--------|------|------|------|
| `id` | string | 是 | 备忘 ID |

**请求示例**：
```json
{
  "id": "todo_001"
}
```

#### 响应参数

| 参数名 | 类型 | 说明 |
|--------|------|------|
| `success` | boolean | 是否成功 |

**响应示例**：
```json
{
  "success": true,
  "data": {
    "success": true
  },
  "timestamp": "2024-01-01T10:00:00.000Z"
}
```

#### 错误码

| 错误码 | 说明 |
|--------|------|
| `NOT_FOUND` | 备忘不存在 |

---

### 6.6 标记完成

**通道名**：`todo:complete`

**类型**：异步调用

**功能描述**：将备忘标记为完成状态。

#### 请求参数

| 参数名 | 类型 | 必填 | 说明 |
|--------|------|------|------|
| `id` | string | 是 | 备忘 ID |

**请求示例**：
```json
{
  "id": "todo_001"
}
```

#### 响应参数

同 6.1 创建备忘录的响应参数。

**响应示例**：
```json
{
  "success": true,
  "data": {
    "id": "todo_001",
    "content": "下午 3 点参加项目评审会议",
    "priority": "high",
    "status": "completed",
    "remindAt": "2024-01-01T15:00:00.000Z",
    "completedAt": "2024-01-01T15:30:00.000Z",
    "updatedAt": "2024-01-01T15:30:00.000Z"
  },
  "timestamp": "2024-01-01T15:30:00.000Z"
}
```

#### 错误码

| 错误码 | 说明 |
|--------|------|
| `NOT_FOUND` | 备忘不存在 |

---

### 6.7 获取即将到期的提醒

**通道名**：`todo:upcoming`

**类型**：同步调用

**功能描述**：获取即将在指定时间内到期的提醒事项。

#### 请求参数

| 参数名 | 类型 | 必填 | 说明 |
|--------|------|------|------|
| `windowMinutes` | number | 否 | 时间窗口（分钟），默认 60 |

**请求示例**：
```json
{
  "windowMinutes": 30
}
```

#### 响应参数

| 参数名 | 类型 | 说明 |
|--------|------|------|
| `items` | array | 即将到期的备忘列表 |
| `windowMinutes` | number | 时间窗口 |

**响应示例**：
```json
{
  "success": true,
  "data": {
    "items": [
      {
        "id": "todo_001",
        "content": "下午 3 点参加项目评审会议",
        "priority": "high",
        "status": "pending",
        "remindAt": "2024-01-01T15:00:00.000Z",
        "minutesUntilReminder": 15
      }
    ],
    "windowMinutes": 30
  },
  "timestamp": "2024-01-01T14:45:00.000Z"
}
```

---

## 7. 设置接口

### 7.1 获取设置

**通道名**：`settings:get`

**类型**：同步调用

**功能描述**：获取用户设置和偏好。

#### 请求参数

| 参数名 | 类型 | 必填 | 说明 |
|--------|------|------|------|
| `keys` | array | 否 | 要获取的设置键列表，不传则获取全部 |

**keys 可选值**：
| 值 | 说明 |
|------|------|
| `pet` | 宠物设置 |
| `chat` | 聊天设置 |
| `notification` | 通知设置 |
| `news` | 新闻设置 |
| `appearance` | 外观设置 |

**请求示例**：
```json
{
  "keys": ["pet", "notification"]
}
```

#### 响应参数

| 参数名 | 类型 | 说明 |
|--------|------|------|
| `pet` | object | 宠物设置 |
| `pet.name` | string | 宠物名字 |
| `pet.personality` | string | 人格类型：lively / professional / cute / scholar |
| `pet.alwaysOnTop` | boolean | 是否始终置顶 |
| `pet.opacity` | number | 透明度（0-100） |
| `pet.position` | object | 默认位置 |
| `pet.position.x` | number | X 坐标 |
| `pet.position.y` | number | Y 坐标 |
| `chat` | object | 聊天设置 |
| `chat.temperature` | number | 温度参数（0-2） |
| `chat.contextLength` | number | 上下文长度 |
| `chat.streamingEnabled` | boolean | 是否启用流式响应 |
| `notification` | object | 通知设置 |
| `notification.enabled` | boolean | 是否启用通知 |
| `notification.sound` | boolean | 是否播放提示音 |
| `notification.reminderAdvanceMinutes` | number | 提前提醒分钟数 |
| `news` | object | 新闻设置 |
| `news.categories` | array | 关注的分类 |
| `news.pushTimes` | array | 推送时间列表（格式：HH:mm） |
| `news.personalized` | boolean | 是否启用个性化推荐 |

**响应示例**：
```json
{
  "success": true,
  "data": {
    "pet": {
      "name": "小助手",
      "personality": "lively",
      "alwaysOnTop": true,
      "opacity": 100,
      "position": {
        "x": 100,
        "y": 100
      }
    },
    "notification": {
      "enabled": true,
      "sound": true,
      "reminderAdvanceMinutes": 10
    }
  },
  "timestamp": "2024-01-01T10:00:00.000Z"
}
```

---

### 7.2 更新设置

**通道名**：`settings:set`

**类型**：异步调用

**功能描述**：更新用户设置。

#### 请求参数

| 参数名 | 类型 | 必填 | 说明 |
|--------|------|------|------|
| `pet` | object | 否 | 宠物设置 |
| `chat` | object | 否 | 聊天设置 |
| `notification` | object | 否 | 通知设置 |
| `news` | object | 否 | 新闻设置 |

**请求示例**：
```json
{
  "pet": {
    "name": "小企鹅",
    "personality": "cute",
    "opacity": 90
  },
  "notification": {
    "sound": false
  }
}
```

#### 响应参数

| 参数名 | 类型 | 说明 |
|--------|------|------|
| `updatedKeys` | array | 更新的设置键列表 |
| `settings` | object | 更新后的完整设置 |

**响应示例**：
```json
{
  "success": true,
  "data": {
    "updatedKeys": ["pet", "notification"],
    "settings": {
      "pet": {
        "name": "小企鹅",
        "personality": "cute",
        "alwaysOnTop": true,
        "opacity": 90
      },
      "notification": {
        "enabled": true,
        "sound": false,
        "reminderAdvanceMinutes": 10
      }
    }
  },
  "timestamp": "2024-01-01T10:00:00.000Z"
}
```

---

### 7.3 重置设置

**通道名**：`settings:reset`

**类型**：异步调用

**功能描述**：重置所有设置为默认值。

#### 请求参数

无参数。

#### 响应参数

| 参数名 | 类型 | 说明 |
|--------|------|------|
| `success` | boolean | 是否成功 |
| `defaultSettings` | object | 默认设置 |

**响应示例**：
```json
{
  "success": true,
  "data": {
    "success": true,
    "defaultSettings": {
      "pet": {
        "name": "小助手",
        "personality": "lively",
        "alwaysOnTop": true,
        "opacity": 100
      },
      "chat": {
        "temperature": 0.7,
        "contextLength": 20,
        "streamingEnabled": true
      },
      "notification": {
        "enabled": true,
        "sound": true,
        "reminderAdvanceMinutes": 10
      },
      "news": {
        "categories": ["technology", "entertainment"],
        "pushTimes": ["09:00", "12:00", "18:00"],
        "personalized": true
      }
    }
  },
  "timestamp": "2024-01-01T10:00:00.000Z"
}
```

---

## 8. 文档生成接口

### 8.1 生成 PRD 文档

**通道名**：`document:generate`

**类型**：异步调用

**功能描述**：根据项目描述生成产品需求文档（PRD）。

#### 请求参数

| 参数名 | 类型 | 必填 | 说明 |
|--------|------|------|------|
| `type` | string | 是 | 文档类型：prd / tdd / api / testcase |
| `project` | object | 是 | 项目信息 |
| `project.name` | string | 是 | 项目名称 |
| `project.type` | string | 是 | 项目类型：web / app / desktop / api |
| `project.targetUsers` | string | 是 | 目标用户描述 |
| `project.coreFeatures` | string | 是 | 核心功能描述 |
| `project.techStack` | string | 否 | 技术栈偏好 |
| `project.specialRequirements` | string | 否 | 特殊要求 |
| `options` | object | 否 | 生成选项 |
| `options.language` | string | 否 | 输出语言：zh / en，默认 zh |
| `options.detailLevel` | string | 否 | 详细程度：brief / standard / detailed，默认 standard |

**请求示例**：
```json
{
  "type": "prd",
  "project": {
    "name": "在线学习平台",
    "type": "web",
    "targetUsers": "学生和老师",
    "coreFeatures": "课程浏览和购买、视频播放和学习进度跟踪、作业提交和批改、在线讨论和问答",
    "techStack": "前后端分离，推荐使用 React + Node.js",
    "specialRequirements": "需要支持多语言（中英文）、需要支付集成"
  },
  "options": {
    "language": "zh",
    "detailLevel": "detailed"
  }
}
```

#### 响应参数

| 参数名 | 类型 | 说明 |
|--------|------|------|
| `documentId` | string | 文档 ID |
| `type` | string | 文档类型 |
| `title` | string | 文档标题 |
| `content` | string | 文档内容（Markdown 格式） |
| `generatedAt` | string | 生成时间 |
| `usage` | object | token 使用情况 |

**响应示例**：
```json
{
  "success": true,
  "data": {
    "documentId": "doc_001",
    "type": "prd",
    "title": "在线学习平台产品需求文档",
    "content": "# 在线学习平台产品需求文档\n\n## 1. 项目概述\n\n### 1.1 项目背景\n\n随着在线教育的快速发展...",
    "generatedAt": "2024-01-01T10:00:00.000Z",
    "usage": {
      "promptTokens": 150,
      "completionTokens": 850,
      "totalTokens": 1000
    }
  },
  "timestamp": "2024-01-01T10:00:00.000Z"
}
```

---

### 8.2 生成 TDD 文档

**通道名**：`document:generate`

**类型**：异步调用

**功能描述**：生成技术设计文档（TDD）。

#### 请求参数

同 8.1 生成 PRD 文档，`type` 设置为 `"tdd"`。

**请求示例**：
```json
{
  "type": "tdd",
  "project": {
    "name": "在线学习平台",
    "type": "web",
    "targetUsers": "学生和老师",
    "coreFeatures": "课程浏览和购买、视频播放和学习进度跟踪、作业提交和批改",
    "techStack": "React + Node.js + PostgreSQL + Redis"
  }
}
```

#### 响应参数

同 8.1 生成 PRD 文档的响应参数。

---

### 8.3 生成 API 文档

**通道名**：`document:generate`

**类型**：异步调用

**功能描述**：生成 API 文档。

#### 请求参数

同 8.1 生成 PRD 文档，`type` 设置为 `"api"`。

**请求示例**：
```json
{
  "type": "api",
  "project": {
    "name": "在线学习平台",
    "coreFeatures": "用户管理、课程管理、订单管理、学习进度跟踪",
    "techStack": "RESTful API + JWT 认证"
  }
}
```

#### 响应参数

同 8.1 生成 PRD 文档的响应参数。

---

### 8.4 生成测试用例

**通道名**：`document:generate`

**类型**：异步调用

**功能描述**：生成测试用例文档。

#### 请求参数

同 8.1 生成 PRD 文档，`type` 设置为 `"testcase"`。

**请求示例**：
```json
{
  "type": "testcase",
  "project": {
    "name": "在线学习平台",
    "coreFeatures": "用户登录注册、课程购买、视频播放、作业提交",
    "specialRequirements": "需要包含边界测试、异常测试"
  }
}
```

#### 响应参数

同 8.1 生成 PRD 文档的响应参数。

---

## 9. 错误码定义

### 9.1 通用错误码

| 错误码 | HTTP 状态码 | 说明 |
|--------|------------|------|
| `SUCCESS` | 200 | 操作成功 |
| `INVALID_INPUT` | 400 | 输入参数无效 |
| `UNAUTHORIZED` | 401 | 未授权 |
| `FORBIDDEN` | 403 | 禁止访问 |
| `NOT_FOUND` | 404 | 资源不存在 |
| `TOO_MANY_REQUESTS` | 429 | 请求过于频繁 |
| `INTERNAL_ERROR` | 500 | 服务器内部错误 |
| `SERVICE_UNAVAILABLE` | 503 | 服务暂时不可用 |

### 9.2 业务错误码

| 错误码 | 说明 |
|--------|------|
| `API_KEY_MISSING` | 未配置 OpenAI API Key |
| `API_KEY_INVALID` | API Key 无效 |
| `QUOTA_EXCEEDED` | API 配额不足 |
| `API_ERROR` | OpenAI API 调用失败 |
| `NETWORK_ERROR` | 网络连接失败 |
| `FILE_NOT_FOUND` | 文件不存在 |
| `FILE_ACCESS_ERROR` | 无法访问文件 |
| `NEWS_API_ERROR` | 新闻 API 调用失败 |
| `DATABASE_ERROR` | 数据库操作失败 |

### 9.3 错误响应示例

```json
{
  "success": false,
  "error": {
    "code": "API_KEY_MISSING",
    "message": "未配置 OpenAI API Key",
    "details": {
      "hint": "请在设置中配置您的 OpenAI API Key",
      "docUrl": "https://example.com/docs/api-key-setup"
    }
  },
  "timestamp": "2024-01-01T10:00:00.000Z"
}
```

---

## 10. 附录

### 10.1 IPC 通信最佳实践

#### 10.1.1 同步 vs 异步

| 场景 | 推荐方式 | 原因 |
|------|---------|------|
| 读取设置 | 同步调用 | 快速返回，用户等待 |
| AI 请求 | 异步调用 | 耗时操作，不阻塞 UI |
| 文件操作 | 异步调用 | 可能阻塞，异步更安全 |
| 状态查询 | 同步调用 | 快速返回 |

#### 10.1.2 错误处理

```javascript
// 渲染进程调用示例
const { ipcRenderer } = require('electron');

async function sendChatMessage(message) {
  try {
    const response = await ipcRenderer.invoke('chat:send', {
      message,
      stream: true
    });
    
    if (!response.success) {
      throw new Error(response.error.message);
    }
    
    return response.data;
  } catch (error) {
    console.error('发送消息失败:', error);
    throw error;
  }
}

// 主进程处理示例
const { ipcMain } = require('electron');

ipcMain.handle('chat:send', async (event, args) => {
  try {
    // 参数验证
    if (!args.message || args.message.trim() === '') {
      return {
        success: false,
        error: {
          code: 'INVALID_INPUT',
          message: '消息内容不能为空'
        },
        timestamp: new Date().toISOString()
      };
    }
    
    // 业务逻辑
    const result = await chatService.sendMessage(args);
    
    return {
      success: true,
      data: result,
      timestamp: new Date().toISOString()
    };
  } catch (error) {
    // 错误处理
    console.error('处理聊天消息失败:', error);
    
    return {
      success: false,
      error: {
        code: error.code || 'INTERNAL_ERROR',
        message: error.message || '内部错误'
      },
      timestamp: new Date().toISOString()
    };
  }
});
```

### 10.2 版本历史

| 版本 | 日期 | 修订人 | 修订内容 |
|------|------|--------|---------|
| v1.0.0 | 2024-01-01 | 技术团队 | 初始版本，完成核心 API 设计 |

---

**文档维护**：技术团队  
**最后更新**：2024-01-01
