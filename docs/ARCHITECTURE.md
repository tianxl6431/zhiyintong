# 架构设计文档

## 一、系统架构总览

### 架构图

```mermaid
graph TB
    subgraph 用户层
        User[用户/浏览器]
    end

    subgraph 表现层
        UI[HTML + Tailwind CSS 界面]
        ANIM[CSS 动画与打字机效果]
        RESP[响应式布局<br>桌面侧边栏/移动端底部导航]
    end

    subgraph 应用层
        SR[屏幕渲染<br>renderMessages / updateMessageElement]
        SM[状态管理<br>state 对象 / localStorage]
        EV[事件绑定<br>bindEvents / sendMessage]
        CMD[命令解析<br>handleCommand]
        API[AI 通信<br>callAI / callDeepSeek]
        TYP[打字机引擎<br>startTypewriter]
        SBR[侧边栏调整<br>initSidebarResize]
    end

    subgraph 持久层
        LS[localStorage<br>zhiyintong_messages<br>zhiyintong_settings<br>zhiyintong_api_key<br>zhiyintong_sidebar_width]
    end

    subgraph 外部服务
        DS[DeepSeek API<br>api.deepseek.com]
    end

    User -->|交互操作| UI
    UI -->|触发事件| EV
    EV --> SM
    EV --> CMD
    CMD --> SM
    SM --> SR
    SM --> LS
    EV --> API
    API -->|HTTP POST| DS
    DS -->|SSE/JSON| API
    API --> SM
    TYP --> SR
    SBR --> LS
    UI --> ANIM
    UI --> RESP
```

### 分层说明

| 层次 | 职责 | 关键技术 |
|------|------|----------|
| **表现层** | DOM 结构、样式、动画 | HTML5、Tailwind CSS、CSS Animation |
| **应用层** | 业务逻辑、状态管理、API 通信 | Vanilla JS ES6+、marked.js、DOMPurify、highlight.js |
| **持久层** | 本地数据持久化 | Web Storage API (localStorage) |
| **外部服务** | AI 智能引擎 | DeepSeek Chat API (RESTful JSON) |

## 二、模块划分

### 2.1 状态管理模块 (`state` 对象)

系统核心状态管理，所有 UI 变化均通过 state 驱动。

```javascript
const state = {
    apiKey: '',                    // DeepSeek API Key
    currentMode: 'chat',           // 当前功能模式
    messages: [],                  // 消息列表（上限20条）
    interviewState: {              // 面试状态机
        isInterviewing: false,
        position: '',
        questionCount: 0
    },
    settings: {
        showSettings: false,       // 设置面板开关
        autoScroll: true           // 自动滚屏开关
    },
    _isAutoScrolling: false        // 滚动重入守卫
};
```

### 2.2 UI 渲染模块

| 函数 | 职责 |
|------|------|
| `init()` | 应用入口初始化，调用 loadState、renderMessages、updateUI、bindEvents |
| `renderMessages()` | 增量式消息渲染，只更新变化的 DOM 节点，避免全量重建 |
| `updateMessageElement()` | 原地更新单条消息的 DOM 内容 |
| `createMessageElement()` | 创建新消息的 DOM 元素 |
| `updateUI()` | 更新 UI 控件状态（输入框占位符、字符计数等） |
| `render()` | 统一渲染入口（renderMessages + updateUI） |

### 2.3 交互控制模块

| 函数 | 职责 |
|------|------|
| `bindEvents()` | 绑定按钮点击、键盘事件、侧边栏快捷键等 |
| `sendMessage()` | 发送消息主流程：输入检测 → 命令解析 → 添加消息 → 触发AI |
| `handleCommand()` | 命令识别与模式切换（解读JD、诊断差距、/action、/interview） |
| `addMessage()` | 添加消息到 state 并触发渲染，检测 loading 状态自动调用 AI |

### 2.4 AI 通信模块

| 函数 | 职责 |
|------|------|
| `callAI()` | AI 调用主流程：模式检测 → 构建消息 → 调用 API → 更新消息 → 启动打字机 |
| `callDeepSeek()` | DeepSeek API 封装：构建请求体、处理响应、错误处理 |
| `getSystemPrompt()` | 根据 currentMode 返回对应的系统提示词 |

### 2.5 打字机引擎模块

| 函数 | 职责 |
|------|------|
| `startTypewriter()` | 定时器逐字输出，每 45ms 追加一批字符，约 2.5 秒完成 |
| `cancelAllTypewriters()` | 用户发新消息时取消进行中的打字机动画 |

### 2.6 工具模块

| 函数 | 职责 |
|------|------|
| `formatTime()` | 相对时间格式化（刚刚 / N分钟前 / 时间 / 日期+时间） |
| `tryParseJson()` | 安全尝试 JSON 解析（支持截断后的 JSON） |
| `renderJsonContent()` | 将 JSON 渲染为卡片式 HTML（解读JD/诊断差距） |
| `escapeHtml()` | HTML 转义，防止 XSS |
| `showModal()` / `hideModal()` | 模态框控制 |
| `showError()` | 错误弹窗（标题 + 消息 + 时间戳） |
| `clearChat()` | 清空对话记录 |
| `loadState()` / `saveState()` | localStorage 读写封装 |

### 2.7 侧边栏调整模块

| 函数 | 职责 |
|------|------|
| `initSidebarResize()` | 拖拽调整侧边栏宽度，支持鼠标和触屏事件 |
| `loadSidebarWidth()` / `saveSidebarWidth()` | 侧边栏宽度持久化 |

## 三、数据流设计

### 3.1 消息发送流程

```mermaid
sequenceDiagram
    participant U as 用户
    participant UI as 输入框
    participant SM as sendMessage
    participant HC as handleCommand
    participant AM as addMessage
    participant AI as callAI
    participant DS as DeepSeek API
    participant TW as 打字机引擎

    U->>UI: 输入内容 + 点击发送
    UI->>SM: trigger sendMessage()
    SM->>SM: 输入验证、取消打字机、清空输入框
    SM->>AM: addMessage('user', content)
    AM->>AM: push到messages, saveState, render
    SM->>HC: await handleCommand(content)

    alt 是命令消息
        HC->>HC: 设置 currentMode
        HC-->>SM: 返回响应字符串
        
        alt action_plan 模式
            SM->>AM: addMessage('assistant', '') — 触发 AI 调用
            AM->>AI: callAI()
        else 其他命令
            SM->>AM: addMessage('assistant', response)
        end
    else 非命令消息
        HC-->>SM: 返回 null
        SM->>AM: addMessage('assistant', '') — 设置 loading 状态
        AM->>AI: callAI()
    end

    AI->>AI: 构建 system prompt + 历史消息
    AI->>DS: POST /v1/chat/completions
    DS-->>AI: { choices: [{ message: { content } }] }
    AI->>AI: 更新 loading 消息为实际内容
    AI->>AM: saveState, render
    AI->>TW: startTypewriter() — 启动逐字动画
    TW->>UI: 每 45ms 追加文本，完成后替换为 Markdown 渲染
```

### 3.2 状态持久化流程

```mermaid
sequenceDiagram
    participant App as 应用
    participant State as state 对象
    participant LS as localStorage

    App->>State: 修改数据（添加消息、切换模式、设置API Key）
    State->>LS: saveState()
    LS->>LS: 序列化 JSON
    LS->>LS: 分别存储：
    Note over LS: zhiyintong_messages<br>zhiyintong_settings<br>zhiyintong_api_key<br>zhiyintong_sidebar_width

    App->>App: 页面刷新/重新打开
    App->>LS: loadState()
    LS-->>App: 读取各 key 值
    App->>App: 反序列化，合并到 state
    App->>App: render() — 恢复 UI 状态
```

### 3.3 打字机与滚动协同流程

```mermaid
sequenceDiagram
    participant AI as callAI
    participant TW as startTypewriter
    participant DOM as DOM 操作
    participant SC as autoScrollToBottom

    AI->>TW: startTypewriter(msgId, fullText)
    TW->>DOM: 每 45ms 追加字符到 textContent
    DOM->>SC: 自动滚屏请求
    SC->>SC: 检查 _isAutoScrolling 守卫锁
    
    alt 锁空闲
        SC->>SC: 设置 _isAutoScrolling = true
        SC->>SC: requestAnimationFrame 调度
        SC->>DOM: scrollTop = scrollHeight
        SC->>SC: 重置 _isAutoScrolling = false
    else 已被锁定
        SC->>SC: 跳过本次滚屏
    end

    Note over TW: 打字完成 (约2.5s后)
    TW->>DOM: _typingActive = false
    TW->>DOM: 替换为完整 Markdown 渲染
    TW->>TW: 清理定时器
```

## 四、技术选型理由

### 4.1 为什么选择纯前端架构？

| 因素 | 说明 |
|------|------|
| **零部署成本** | 无需后端服务器，HTML 文件直接运行 |
| **用户隐私** | API Key、对话数据全部保存在本地浏览器，不经过第三方服务器 |
| **开发效率** | 单文件维护，快速迭代，适合个人/小团队项目 |
| **使用门槛** | 大学生用户无需任何配置，双击即可使用 |

### 4.2 为什么选择 DeepSeek API？

| 因素 | 说明 |
|------|------|
| **性价比** | 价格远低于 GPT-4，新用户赠送大量免费 token |
| **中文能力** | 针对中文场景优化，理解中文 JD 和简历更准确 |
| **JSON 模式** | 支持 `response_format: { type: 'json_object' }`，便于结构化输出 |
| **CORS 支持** | 支持浏览器端直接调用，无需代理中转 |

### 4.3 为什么选择 Vanilla JS 而非框架？

| 因素 | 说明 |
|------|------|
| **零依赖** | 单 HTML 文件即可运行，无需 npm install 或构建工具 |
| **性能可控** | 针对 20 条消息上限的应用场景，原生 DOM 操作足够高效 |
| **学习友好** | 适合大学生理解前端原理，无框架黑盒 |
| **体积** | 整体应用 < 200KB（含所有 CDN 资源） |

### 4.4 为什么选择 Tailwind CDN 而非构建版？

| 因素 | 说明 |
|------|------|
| **零配置** | 引入 CDN 即可使用全部工具类，无需 PostCSS 和配置文件 |
| **快速原型** | 原子化 CSS 直接写入 HTML class 属性，开发效率高 |
| **按需生成** | CDN 版 Tailwind 会在运行时解析 HTML 并生成对应样式，无需手动编写大部分 CSS |

### 4.5 安全性设计

| 措施 | 说明 |
|------|------|
| **DOMPurify 过滤** | marked.js 渲染后的 HTML 经过 DOMPurify.sanitize 处理，防止 XSS |
| **API Key 本地存储** | Key 仅存储在浏览器 localStorage，不发送到任何第三方服务器 |
| **内容转义** | 用户输入内容通过 `escapeHtml()` 转义后渲染 |
| **无后端架构** | 没有服务端接收或存储用户数据，从架构层面消除数据泄露风险 |
