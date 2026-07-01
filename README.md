# 🎨 Agnes AI 图像生成器

> 基于 **Agnes Image 2.0 Flash** 的 Web 图像生成工具 —— 输入提示词，即刻获得高质量 AI 图像。

<div align="center">

![License](https://img.shields.io/badge/license-MIT-blue.svg)
![Model](https://img.shields.io/badge/model-agnes--image--2.0--flash-purple.svg)
![Price](https://img.shields.io/badge/price-$0%20/%20image-green.svg)

</div>

## ✨ 特性

| 特性 | 说明 |
|------|------|
| 🚀 **零依赖** | 纯 HTML + CSS + JS，无需安装任何框架 |
| 🎯 **即开即用** | 双击 `index.html` 即可在浏览器中使用 |
| 💾 **本地存储** | 历史记录自动保存在浏览器 `localStorage` 中 |
| 🔒 **隐私安全** | API Key 仅存储在本地，不会上传到第三方服务器 |
| 📱 **响应式设计** | 完美适配桌面端和移动端 |
| 🌙 **暗色主题** | 精心设计的深色 UI，保护双眼 |

## 🖼️ 预览

简洁优雅的暗色界面，顶部配置 API，中间输入提示词，下方展示生成历史和结果。

## 📦 快速开始

### 1. 准备 API Key

前往 [Agnes AI](https://agnes-ai.com) 注册并获取你的 API Key。

### 2. 配置环境变量

复制 `.env.example` 为 `.env`，填入你的 API Key：

```bash
cp .env.example .env
```

编辑 `.env` 文件：

```env
AGNES_BASE_URL=https://apihub.agnes-ai.com/v1
AGNES_MODEL=agnes-image-2.0-flash
AGNES_API_KEY=your_api_key_here
```

> **注意：** 本应用为纯前端静态页面，API Key 直接在浏览器 UI 的配置面板中输入并存储于 `localStorage`，无需后端服务器。

### 3. 启动应用

直接用浏览器打开 `index.html`：

```bash
# macOS
open index.html

# Linux
xdg-open index.html

# Windows
start index.html
```

或在 VS Code 中安装 **Live Server** 插件后右键 `index.html` → Open with Live Server。

## ⚙️ API 配置

| 参数 | 值 | 说明 |
|------|-----|------|
| **Base URL** | `https://apihub.agnes-ai.com/v1` | Agnes AI API 端点 |
| **Model** | `agnes-image-2.0-flash` | 图像生成模型 |
| **Endpoint** | `POST /v1/images/generations` | 图像生成接口 |
| **认证方式** | `Bearer Token` | 通过 Authorization 头部传递 |

### 请求示例

```bash
curl https://apihub.agnes-ai.com/v1/images/generations \
  -H "Authorization: Bearer YOUR_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
    "model": "agnes-image-2.0-flash",
    "prompt": "A clean product photo of a glass cube on a white studio background, soft shadows, high detail",
    "size": "1024x768",
    "extra_body": {
      "response_format": "url"
    }
  }'
```

### 响应格式

```json
{
  "created": 1780000000,
  "data": [{
    "url": "https://storage.googleapis.com/agnes-aigc/xxx.png",
    "b64_json": null,
    "revised_prompt": null
  }]
}
```

## 🎮 使用说明

1. **配置 API** —— 展开顶部「⚙️ API 配置」面板，填入 Base URL 和 API Key
2. **输入提示词** —— 在文本框中用自然语言描述你想要的图像（支持中文和英文）
3. **选择尺寸** —— 从预设尺寸中选择：1024×1024 / 1024×768 / 768×1024 等
4. **选择输出格式** —— URL 链接 或 Base64 编码
5. **点击生成** —— 等待片刻，图像将出现在下方历史网格中
6. **管理历史** —— 每条记录支持复制链接、下载图片和删除

### 快捷键

- **Ctrl/Cmd + Enter** —— 快速触发生成

## 🏗️ 项目结构

```
agnes-image-app/
├── index.html      # 主应用页面（单文件，含全部 CSS & JS）
├── .env.example    # 环境变量模板
├── .env            # 你的环境变量配置
└── README.md       # 项目文档
```

## 📐 支持的图像尺寸

| 尺寸 | 比例 | 适用场景 |
|------|------|----------|
| 1024×1024 | 1:1 | 社交媒体、头像、缩略图 |
| 1024×768 | 4:3 | 横版海报、Banner |
| 768×1024 | 3:4 | 竖版海报、手机壁纸 |
| 1280×720 | 16:9 | 宽屏展示、桌面壁纸 |
| 720×1280 | 9:16 | 手机全屏、Stories |

## 💡 提示词技巧

好的提示词能显著提升生成质量：

- **具体描述主体**：「一只戴着墨镜的柯基犬」优于「一只狗」
- **指定场景环境**：「坐在沙滩上，夕阳西下」增加画面感
- **标注艺术风格**：「水彩风格」「赛博朋克」「极简主义」
- **描述光影效果**：「柔和的自然光」「霓虹灯照射」
- **说明构图方式**：「特写」「全景」「俯视角度」

## 🔧 技术细节

- **无后端架构**：纯前端 SPA，所有请求直接从浏览器发送至 Agnes AI API
- **CORS 兼容**：Agnes AI API 支持跨域请求，可直接从浏览器调用
- **本地持久化**：使用 `localStorage` 保存 API 配置和生成历史
- **现代 CSS**：CSS 变量 + Grid 布局 + 动画过渡，暗色主题设计

## 📄 许可证

MIT License

## 🔗 相关链接

- [Agnes AI 官方文档](https://agnes-ai.com/doc/)
- [Agnes Image 2.0 Flash API](https://agnes-ai.com/zh-Hans/docs/overview)
- [Sapiens AI](https://agnes-ai.com)
