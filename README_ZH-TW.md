# Midjourney Best Experience MCP Server

[English](./README_EN.md) | [简体中文](./README.md) | 繁體中文

用於存取 Midjourney Best Experience API 的 MCP 伺服器。

## 🚀 使用 EMCP 平台快速體驗

**[EMCP](https://sit-emcp.kaleido.guru)** 是一個強大的 MCP 伺服器管理平台，讓您無需手動配置即可快速使用各種 MCP 伺服器！

### 快速開始：

1. 🌐 造訪 **[EMCP 平台](https://sit-emcp.kaleido.guru)**
2. 📝 註冊並登入帳號
3. 🎯 進入 **MCP 廣場**，瀏覽所有可用的 MCP 伺服器
4. 🔍 搜尋或找到本伺服器（`bach-midjourney_best_experience`）
5. 🎉 點擊 **「安裝 MCP」** 按鈕
6. ✅ 完成！即可在您的應用中使用

### EMCP 平台優勢：

- ✨ **零配置**：無需手動編輯配置檔案
- 🎨 **視覺化管理**：圖形介面輕鬆管理所有 MCP 伺服器
- 🔐 **安全可靠**：統一管理 API 金鑰和認證資訊
- 🚀 **一鍵安裝**：MCP 廣場提供豐富的伺服器選擇
- 📊 **使用統計**：即時查看服務調用情況

立即造訪 **[EMCP 平台](https://sit-emcp.kaleido.guru)** 開始您的 MCP 之旅！


---

## 簡介

這是一個 MCP 伺服器，用於存取 Midjourney Best Experience API。

- **PyPI 套件名**: `bach-midjourney_best_experience`
- **版本**: 1.0.0
- **傳輸協定**: stdio


## 安装

### 从 PyPI 安装:

```bash
pip install bach-midjourney_best_experience
```

### 从源码安装:

```bash
pip install -e .
```

## 运行

### 方式 1: 使用 uvx（推荐，无需安装）

```bash
# 运行（uvx 会自动安装并运行）
uvx --from bach-midjourney_best_experience bach_midjourney_best_experience

# 或指定版本
uvx --from bach-midjourney_best_experience@latest bach_midjourney_best_experience
```

### 方式 2: 直接运行（开发模式）

```bash
python server.py
```

### 方式 3: 安装后作为命令运行

```bash
# 安装
pip install bach-midjourney_best_experience

# 运行（命令名使用下划线）
bach_midjourney_best_experience
```

## 配置

### API 認證

此 API 需要認證。請設定環境變數:

```bash
export API_KEY="your_api_key_here"
```

### 環境變數

| 變數名 | 說明 | 必需 |
|--------|------|------|
| `API_KEY` | API 金鑰 | 是 |
| `PORT` | 不適用 | 否 |
| `HOST` | 不適用 | 否 |



### 在 Cursor 中使用

編輯 Cursor MCP 配置檔案 `~/.cursor/mcp.json`:


```json
{
  "mcpServers": {
    "bach-midjourney_best_experience": {
      "command": "uvx",
      "args": ["--from", "bach-midjourney_best_experience", "bach_midjourney_best_experience"],
      "env": {
        "API_KEY": "your_api_key_here"
      }
    }
  }
}
```

### 在 Claude Desktop 中使用

編輯 Claude Desktop 配置檔案 `claude_desktop_config.json`:

```json
{
  "mcpServers": {
    "bach-midjourney_best_experience": {
      "command": "uvx",
      "args": ["--from", "bach-midjourney_best_experience", "bach_midjourney_best_experience"],
      "env": {
        "API_KEY": "your_api_key_here"
      }
    }
  }
}
```


## 可用工具

此服务器提供以下工具:


### `action_relaxuu0026v`

- Do the relax action  - You can perform upsample (same as the UI, U2...), variation (V1, V2...), zoom out 1.5x, zoom out 2x, pan, and other operations on the images generated in the first step

**端点**: `POST /mj/action-relax`


**参数**:

- `action` (string) *必需*: the action is the enumeration values returned in the action list in the callback

- `image_id` (string) *必需*: the params image_id in the relax job callback or task_id eg: 9c4410a2-2bb4-2428-b0e4-0a3b41f48e3b

- `hook_url` (string): if set will notify the result to your hook_url



---


### `action_fastuu0026v`

- Do the fast action  - You can perform upsample (same as the UI, U2...), variation (V1, V2...), zoom out 1.5x, zoom out 2x, pan, and other operations on the images generated in the first step

**端点**: `POST /mj/action-fast`


**参数**:

- `action` (string) *必需*: the action is the enumeration values returned in the action list in the callback

- `image_id` (string) *必需*: the params image_id in the fast job callback or task_id eg: 6a028074-884e-7840-2ef4-715a5ab3b6c7

- `hook_url` (string): Example value: https://www.google.com



---


### `generate_relax`

generate the images relax Generate queue asynchronous notifications to hook_ url, overall generation time is Depends on account status and task queuing

**端点**: `POST /mj/generate-relax`


**参数**:

- `prompt` (string) *必需*: Example value: a beautiful cat --ar 1920:1080

- `hook_url` (string): if set will notify the result to your hook_url



---


### `generate_fast`

generate the images fast   Generate queue asynchronous notifications to hook_ url, overall generation time is around 40-60s

**端点**: `POST /mj/generate-fast`


**参数**:

- `prompt` (string) *必需*: Example value: a beautiful cat --ar 1920:1080

- `hook_url` (string): if set will notify the result to your hook_url



---


### `get_job_by_task_id`

you can get the generate job  and  action job status by the task_id, and the task_id will expired at 24 hours after

**端点**: `GET /mj/get-task-id`


**参数**:

- `task_id` (string) *必需*: Example value: 6ddd8121-2ae4-af61-b73d-eaefc8318d09



---



## 技術棧

- **傳輸協定**: stdio
- **HTTP 客戶端**: httpx


## 授權

MIT License - 詳見 [LICENSE](./LICENSE) 檔案。

## 開發

此伺服器由 [API-to-MCP](https://github.com/BACH-AI-Tools/api-to-mcp) 工具生成。

版本: 1.0.0
