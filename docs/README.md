# 职引通 - AI求职教练

> 一款专为大学生求职准备设计的纯前端 AI 助手应用，集成 DeepSeek 大语言模型，提供智能化的求职辅导服务。

## 项目概述

职引通（ZhiYinTong）是一款面向高校应届毕业生的 AI 求职教练工具。它通过在浏览器中直接调用 DeepSeek API，为用户提供四大核心功能：**JD 深度解读**、**人岗匹配诊断**、**行动清单生成**和**模拟面试训练**。

所有数据均存储在浏览器本地（localStorage），无需后端服务器即可运行，保护用户隐私安全。

## 功能列表

| 功能模块 | 功能点 | 说明 |
|---------|--------|------|
| **JD 解读器** | 岗位描述智能解析 | 将岗位 JD 翻译为大学生能理解的语言，提取核心任务、隐藏需求和必备技能 |
| **差距诊断** | 简历与 JD 匹配分析 | 上传 JD 和简历，自动分析人岗匹配度，输出匹配点和关键差距 |
| **行动清单** | 定制化求职准备计划 | 根据目标岗位自动生成 4 周可量化的行动清单 |
| **模拟面试** | 多岗位面试实战 | 支持自定义岗位，模拟真实面试官提问与点评回答 |
| **常规对话** | AI 求职顾问 | 自由提问求职相关问题，获得专业建议 |
| **侧边栏调整** | 左侧菜单宽度拖拽 | 支持 180px~400px 范围的可视化宽度调节，实时保存偏好 |
| **消息管理** | 打字机逐字效果 | AI 响应以打字机动画逐字呈现，带闪烁光标，约 2.5 秒完成 |
| **消息管理** | 加载状态提示 | API 调用期间显示三点加载动画 |
| **消息管理** | 自动滚动 | 新消息自动滚屏，防止消息溢出 |
| **消息管理** | 对话清空 | 一键清空全部对话记录 |
| **排版渲染** | Markdown 全格式支持 | 表格、标题、列表、代码块、引用等完整样式渲染 |
| **API 管理** | DeepSeek API 对接 | 支持 API Key 本地存储、有效性检测、错误弹窗提示 |

## 技术栈

| 技术 | 版本/用途 | 说明 |
|------|----------|------|
| **HTML5** | 语义化标签 | 应用骨架、响应式布局结构 |
| **Tailwind CSS** | CDN v3.4.1 | 原子化样式，快速构建 UI 界面 |
| **Vanilla JavaScript** | ES6+ | 纯原生 JS 实现全部业务逻辑，零框架依赖 |
| **DeepSeek API** | deepseek-chat | AI 对话引擎，支持 JSON 结构化输出 |
| **marked.js** | CDN v12.0.0 | 服务端 Markdown → HTML 转换渲染 |
| **DOMPurify** | CDN v3.1.0 | HTML 安全过滤，防止 XSS 攻击 |
| **highlight.js** | CDN v11.9.0 | 代码块语法高亮 |
| **localStorage** | Web Storage API | 消息历史、设置偏好、API Key 持久化存储 |

## 快速开始

### 前置准备

1. 注册 [DeepSeek 开放平台](https://platform.deepseek.com/) 账号
2. 创建 API Key 并充值（新用户通常赠送 500 万 token）

### 运行方式

职引通为纯前端应用，无需安装任何依赖，支持以下三种方式启动：

#### 方式一：直接打开（推荐）

```bash
# 使用浏览器直接打开 index.html
start docs/index.html
```

或双击文件管理器中的 `index.html` 文件。

#### 方式二：本地 HTTP 服务器

```bash
# 使用 Python 内置 HTTP 服务器
python -m http.server 8000 -d d:\code\interesting_prd\zhiyintong

# 或使用 Node.js http-server
npx http-server d:\code\interesting_prd\zhiyintong -p 8000
```

然后访问 `http://localhost:8000`

#### 方式三：VS Code Live Server

在 VS Code 中安装 **Live Server** 插件，右键 `index.html` → **Open with Live Server**。

### 初始配置

1. 首次打开应用，系统将弹出 API Key 设置窗口
2. 输入你的 DeepSeek API Key 并点击"保存"
3. 系统将发送测试请求验证 Key 的有效性
4. 验证通过后即可开始使用全部 AI 功能

## 部署说明

### 静态托管部署

由于是纯前端应用，可直接部署到任意静态文件服务器：

| 平台 | 部署方式 |
|------|----------|
| **GitHub Pages** | 将 `index.html` 推送到 GitHub 仓库，启用 Pages 服务 |
| **Vercel** | 拖拽 `index.html` 或连接 Git 仓库，自动部署 |
| **Netlify** | 拖拽文件夹到 Netlify Drop，自动生成上线 URL |
| **阿里云 OSS** | 上传 `index.html` 到 OSS Bucket，开启静态网站托管 |
| **腾讯云 COS** | 类似 OSS，上传后开启静态网站功能 |

### 跨域注意事项

DeepSeek API 支持浏览器端跨域调用（CORS），无需配置代理服务器即可直接访问。如使用自定义域名，无需额外配置。

## 目录结构

```
zhiyintong/
├── index.html              # 单页面应用入口（全部代码）
├── docs/
│   ├── README.md           # 项目概述文档
│   ├── ARCHITECTURE.md     # 架构设计文档
│   ├── REQUIREMENTS.md     # 需求说明文档
│   ├── IMPLEMENTATION.md   # 实现方式说明
│   ├── USER_GUIDE.md       # 用户使用手册
│   ├── TESTING.md          # 测试文档
│   └── messages.txt        # 消息缓存示例数据
└── README.md               # 本文件
```

## 浏览器兼容性

| 浏览器 | 最低版本 |
|--------|---------|
| Chrome | 90+ |
| Firefox | 90+ |
| Safari | 15+ |
| Edge | 90+ |

## 许可说明

本项目仅供学习交流使用。DeepSeek API 的使用请遵守 [DeepSeek 服务条款](https://platform.deepseek.com/terms)。
