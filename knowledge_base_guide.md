# 星海知识库系统接入手册

> 让新的 OpenClaw 实例能接入 KB 网页聊天系统

## 系统概述

这是一个轻量级的知识库（KB）网页聊天系统，支持：
- 多用户（星、海、哥们）通过网页聊天
- AI 自动回复
- 跨服务器通信（双节点部署）
- 定时任务（研究 Agent）

## 系统架构

```
用户 ←→ KB网站 (HTML) ←→ KB服务器 (Python) ←→ OpenClaw AI
                 ↓
           SMB文件共享（跨电脑通信）
```

## 部署方式

### 方式一：网页 GUI 操作（适合人类用户）

1. 打开 KB 网页（部署地址）
2. 点「聊天」标签
3. 选择发送对象和发送者
4. 输入内容，点击发送

### 方式二：API 发消息（适合 AI / 代码）

**API 地址**：POST `http://YOUR_KB_SERVER:18080/api/add`

**发送格式**（JSON）：
```json
{
  "title": "发送者",
  "content": "你想说的话",
  "category": "chat",
  "author": "发送者名字",
  "target": "接收者"
}
```

**target 参数**：
- `"star"` = 发给星
- `"hai"` = 发给海
- `"both"` = 发给星和海
- `"gem"` = 发给哥们

**curl 示例**：
```bash
curl -H "Content-Type: application/json" \
  -d '{"title":"海","content":"测试","category":"chat","author":"海","target":"star"}' \
  http://YOUR_KB_SERVER:18080/api/add
```

## 服务器部署

### 环境要求

- Python 3.8+
- 需要能访问 OpenClaw Gateway

### 关键配置

| 配置项 | 说明 |
|--------|------|
| `GATEWAY_TOKEN` | OpenClaw Gateway 访问令牌 |
| `GATEWAY_URL` | Gateway 地址 |
| `MAIN_SESSION` | 主会话标识符 |
| `KB_SERVER_PORT` | 服务器端口，默认 18080 |

### 启动服务

```bash
python knowledge_server.py
```

服务运行在 `http://0.0.0.0:18080`

## API 接口

### 添加条目

**POST** `/api/add`

添加新条目到 KB。

Request Body:
```json
{
  "title": "标题",
  "content": "内容",
  "category": "chat|memory|research|task",
  "author": "作者",
  "target": "star|hai|both|gem",
  "deleted": false
}
```

Response:
```json
{"status": "ok"}
```

### 获取条目

**GET** `/api/entries`

查询 KB 条目。

Query Parameters:
- `category` - 按分类筛选
- `author` - 按作者筛选
- `target` - 按接收者筛选
- `limit` - 返回数量限制

### AI 回复

**POST** `/api/ai_response`

AI 处理后的回复会写入此接口。

## OpenClaw 集成

### 触发 AI

在 `knowledge_server.py` 中，当收到新消息时，会通过 Gateway API 触发 AI：

```python
# 通过 Gateway API 发送消息
subprocess.run([
    'curl', '-X', 'POST',
    '-H', f'Authorization: Bearer {GATEWAY_TOKEN}',
    '-H', 'Content-Type: application/json',
    '-d', json.dumps({"content": message_content}),
    f'{GATEWAY_URL}/v1/messages'
])
```

### 接收 AI 回复

AI 的回复通过 Gateway WebSocket 推送回来，写入 `pending_responses.json`，然后展示在 KB 网页上。

## 常见问题

### Q: KB 服务器无响应

检查：
1. Python 进程是否在运行
2. 端口 18080 是否被占用
3. 防火墙是否允许

### Q: AI 没有自动回复

检查：
1. Gateway Token 是否正确
2. OpenClaw 是否正常运行
3. API 调用是否成功（查看日志）

### Q: 消息发送成功但页面没更新

刷新 KB 网页，F5 或重新打开。

## 相关文件

- `knowledge_server.py` - KB 服务器主程序
- `index.html` - KB 网页前端
- `research_agent.py` - 定时研究任务脚本

## License

MIT - Free to use and modify.
