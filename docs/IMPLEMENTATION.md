# 实现方式说明

## 一、核心代码结构

### 1.1 函数调用层级

```
init()
├── loadState()              — 从 localStorage 恢复 state
├── renderMessages()         — 增量式消息渲染
├── updateUI()               — 更新 UI 控件状态
├── bindEvents()             — 绑定事件监听器
├── checkApiKey()            — 检查 API Key 是否已设置
├── initSidebarResize()      — 初始化侧边栏拖拽调整
└── marked/hljs 配置

sendMessage()
├── cancelAllTypewriters()   — 取消进行中的打字机动画
├── addMessage('user', ...)  — 添加用户消息
├── handleCommand()          — 命令解析与模式切换
├── addMessage('assistant')  — 添加 AI 消息（loading 状态）
└── callAI()                 — 触发 AI 调用

callAI()
├── getSystemPrompt()        — 获取系统提示词
├── callDeepSeek()           — API HTTP 请求
├── 更新 loading 消息
├── saveState() / render()
└── startTypewriter()        — 启动打字机逐字动画
```

### 1.2 全局状态定义

```javascript
const state = {
    apiKey: '',
    currentMode: 'chat',
    messages: [],
    interviewState: {
        isInterviewing: false,
        position: '',
        questionCount: 0
    },
    settings: {
        showSettings: false,
        autoScroll: true
    },
    _isAutoScrolling: false
};
```

## 二、关键逻辑详解

### 2.1 消息渲染机制（增量渲染避免闪烁）

**核心思想**：只更新变化的部分，不销毁重建整个容器。

```javascript
function renderMessages() {
    const container = elements.messages;
    const messages = state.messages;

    // 1. 构建当前消息 ID 索引
    const currentIds = {};
    for (const msg of messages) {
        currentIds[msg.id] = true;
    }

    // 2. 移除已不存在的消息 DOM 节点
    for (const child of Array.from(container.children)) {
        const msgId = child.getAttribute('data-msg-id');
        if (msgId && !currentIds[msgId]) {
            container.removeChild(child);
        }
    }

    // 3. 按顺序创建或更新每条消息
    for (let i = 0; i < messages.length; i++) {
        const msg = messages[i];
        let existingEl = container.querySelector(`[data-msg-id="${msg.id}"]`);

        if (existingEl) {
            updateMessageElement(existingEl, msg);  // 原地更新
        } else {
            const el = createMessageElement(msg);    // 新创建
            // 插入到正确的位置
            const nextEl = findNextSibling(container, messages, i);
            container.insertBefore(el, nextEl);
        }
    }

    // 4. 需要时自动滚屏
    if (state.settings.autoScroll && messages.length > 0) {
        autoScrollToBottom();
    }
}
```

**为什么不用框架（React/Vue）**：应用规模小（最多 20 条消息），手动 DOM 操作性能可控且无额外依赖。

### 2.2 打字机引擎

```javascript
let _typewriterTimers = {};

function startTypewriter(msgId, fullText) {
    const totalChars = fullText.length;
    const TICK_INTERVAL = 45;          // 每 45ms 触发一次
    const TARGET_DURATION = 2500;      // 目标总时长 2.5 秒
    const CHAR_PER_TICK = Math.max(1,
        Math.ceil(totalChars / (TARGET_DURATION / TICK_INTERVAL))
    );

    _typewriterTimers[msgId] = setInterval(() => {
        const msg = state.messages.find(m => m.id == msgId);
        if (!msg || !msg._typingActive) {
            clearInterval(_typewriterTimers[msgId]);
            return;
        }

        const currentLen = (msg._typingText || '').length;
        const nextLen = Math.min(currentLen + CHAR_PER_TICK, totalChars);
        msg._typingText = fullText.substring(0, nextLen);

        // 直接操作 DOM textContent（高效渲染，无 XSS 风险）
        const el = document.querySelector(`[data-msg-id="${msgId}"]`);
        if (el) {
            const contentDiv = el.querySelector('.message-content');
            if (contentDiv) contentDiv.textContent = msg._typingText;
        }

        // 打字完成，替换为完整 Markdown 渲染
        if (nextLen >= totalChars) {
            clearInterval(_typewriterTimers[msgId]);
            msg._typingActive = false;
            render();  // 替换为 marked.parse 的完整 HTML
        }
    }, TICK_INTERVAL);
}
```

**设计要点**：

- **`textContent` 更新**——打字过程中使用 `textContent` 直接设置（非 innerHTML），避免 Markdown 解析开销，且天然防止 XSS
- **自动调节速度**——每次追加的字符数 = `totalChars / 目标帧数`，无论内容长短都在约 2.5 秒内完成
- **取消机制**——`cancelAllTypewriters()` 清空所有定时器，用户发新消息时立即中断旧打字机

### 2.3 滚动重入守卫

```javascript
function autoScrollToBottom() {
    const container = elements.messagesContainer;
    if (!container || state._isAutoScrolling) return;

    state._isAutoScrolling = true;
    requestAnimationFrame(() => {
        container.scrollTop = container.scrollHeight;
        state._isAutoScrolling = false;
    });
}
```

**解决的问题**：`scrollTop` 赋值会触发 `scroll` 事件。如果 scroll 监听器里又触发渲染 → 渲染又触发滚动 → 形成正反馈加速循环。`_isAutoScrolling` 锁确保一次滚动操作只执行一次滚屏。

### 2.4 JSON 安全解析（处理截断内容）

```javascript
function tryParseJson(str) {
    if (!str) return null;
    try {
        return JSON.parse(str);
    } catch (e) {
        // 处理被截断的 JSON（AI 输出有时不完整）
        const match = str.match(/\{[\s\S]*\}/);
        if (match) {
            try {
                return JSON.parse(match[0]);
            } catch (e2) {
                return null;
            }
        }
        return null;
    }
}
```

**场景**：AI 输出的 JSON 可能因 token 限制被截断。`tryParseJson` 通过正则提取完整的 JSON 对象部分，提高解析成功率。

### 2.5 命令解析与模式切换

```javascript
async function handleCommand(input) {
    const lowerInput = input.toLowerCase();

    if (lowerInput.includes('解读jd') || lowerInput.startsWith('解读jd')) {
        state.currentMode = 'jd_interpret';
        const jdContent = input.replace(/^解读JD[：:，,]*\s*/i, '').trim();
        if (jdContent) {
            return null;  // 已有 JD 内容，直接触发 AI 调用
        }
        return '请粘贴岗位描述（JD）文本...';
    } else if (lowerInput.includes('诊断差距') || lowerInput.startsWith('诊断差距')) {
        state.currentMode = 'gap_diagnosis';
        const gapContent = input.replace(/^诊断差距[：:，,]*\s*/i, '').trim();
        if (gapContent) {
            return null;  // 已有内容，直接触发 AI 调用
        }
        return '请先粘贴岗位描述（JD）文本，然后粘贴你的简历文本...';
    } else if (lowerInput === '/action') {
        state.currentMode = 'action_plan';
        return '正在为你生成行动清单...';
    } else if (lowerInput === '/interview') {
        state.currentMode = 'interview';
        return startInterview();
    } else {
        return null;  // 保留当前模式，触发 AI 调用
    }
}
```

**关键设计**：
- 使用 `startsWith` + 正则提取前缀后的实际内容，而不是简单的 `includes` 匹配
- 非命令消息不再重置 `currentMode`，允许用户连续发送同一模式的请求
- 命令函数返回 `null` 表示"没有需要显示的响应消息，请直接调用 AI"

### 2.6 发送流程（action_plan 特殊处理）

```javascript
async function sendMessage() {
    const input = elements.messageInput.value.trim();
    if (!input || state.messages.some(m => m.isLoading)) return;

    cancelAllTypewriters();
    elements.messageInput.value = '';
    updateCharCount();
    addMessage('user', input);

    const response = await handleCommand(input);
    if (response) {
        addMessage('assistant', response);
        if (state.currentMode === 'action_plan') {
            addMessage('assistant', '');  // 触发 AI 调用
        }
    } else {
        addMessage('assistant', '');  // 触发 AI 调用
    }
}
```

**特殊处理**：`/action` 命令先显示"正在为你生成行动清单..."，然后紧接着再添加一条空消息触发 `callAI()`。两步确保了用户既看到提示反馈，又能触发实际的 AI 生成。

## 三、API 调用流程

### 3.1 完整的 API 调用链路

```
sendMessage()
  └─ addMessage('user', text)         — 显示用户消息
  └─ handleCommand(text)
       └─ 设置 state.currentMode
       └─ 返回 null（触发 AI）或响应文本
  └─ addMessage('assistant', '')       — 显示加载动画
       └─ callAI()
            ├─ 检查 API Key
            ├─ 检查面试模式初始化
            ├─ getSystemPrompt(mode)   — 获取系统提示词
            ├─ 构建消息数组：
            │   └─ system prompt
            │   └─ 最近 10 轮对话历史
            │   └─ 当前用户消息
            ├─ callDeepSeek(messages, mode)
            │   ├─ 构建请求体（含 response_format）
            │   ├─ POST api.deepseek.com/v1/chat/completions
            │   ├─ 解析响应 JSON
            │   └─ 返回 content 字符串
            ├─ 更新 loading 消息为实际内容
            ├─ saveState() + render()
            └─ startTypewriter()
                 └─ 定时器逐字追加 textContent
                 └─ 完成后替换为 marked.parse 渲染
```

### 3.2 DeepSeek API 请求示例

```json
// POST https://api.deepseek.com/v1/chat/completions
// Headers:
//   Content-Type: application/json
//   Authorization: Bearer <api-key>

// Request Body (jd_interpret 模式示例):
{
    "model": "deepseek-chat",
    "messages": [
        {
            "role": "system",
            "content": "你是一位资深互联网招聘专家...请严格按照 JSON 格式返回..."
        },
        {
            "role": "user",
            "content": "【岗位名称】后端开发工程师\n【岗位职责】\n1. 参与公司核心业务系统的设计..."
        }
    ],
    "temperature": 0.7,
    "max_tokens": 2000,
    "response_format": { "type": "json_object" }
}

// Response Body:
{
    "choices": [
        {
            "message": {
                "content": "{\"core_tasks\":[\"参与核心系统开发...\"],\"hidden_needs\":[\"能抗压...\"],\"required_skills\":[\"Java/Go/Python...\"]}"
            }
        }
    ]
}
```

### 3.3 系统提示词策略

| 模式 | 提示词策略 | 输出格式 |
|------|-----------|---------|
| `chat` | AI 求职教练，友好专业 | Markdown 自由文本 |
| `jd_interpret` | 资深互联网招聘专家，说大白话 | JSON (`core_tasks`, `hidden_needs`, `required_skills`) |
| `gap_diagnosis` | 资深职业规划师，比较 JD 和简历 | JSON (`matching_points`, `gaps`, `suggested_actions`) |
| `action_plan` | 资深职业发展教练，4 周计划 | Markdown 表格 |
| `interview` | 面试官角色扮演，5 轮问答 | Markdown 自由文本 |

## 四、状态管理方案

### 4.1 状态存储结构

localStorage 使用 4 个独立 key 存储，避免大对象读写：

```
zhiyintong_messages      → JSON.stringify([messages])
zhiyintong_settings      → JSON.stringify({ autoScroll })
zhiyintong_api_key       → 原始 API Key 字符串
zhiyintong_sidebar_width → 宽度数值字符串
```

### 4.2 状态加载（loadState）

```javascript
function loadState() {
    // 恢复消息
    const savedMessages = localStorage.getItem('zhiyintong_messages');
    if (savedMessages) {
        try {
            state.messages = JSON.parse(savedMessages);
        } catch (e) {
            state.messages = [];
        }
    }

    // 恢复设置
    const savedSettings = localStorage.getItem('zhiyintong_settings');
    if (savedSettings) {
        try {
            Object.assign(state.settings, JSON.parse(savedSettings));
        } catch (e) { /* 使用默认值 */ }
    }

    // 恢复 API Key
    state.apiKey = localStorage.getItem('zhiyintong_api_key') || '';
}
```

### 4.3 状态保存（saveState）

```javascript
function saveState() {
    localStorage.setItem('zhiyintong_messages',
        JSON.stringify(state.messages.map(m => ({
            id: m.id,
            role: m.role,
            content: m.content,
            timestamp: m.timestamp,
            isLoading: m.isLoading || false
        })))
    );
    localStorage.setItem('zhiyintong_settings',
        JSON.stringify(state.settings)
    );
}
```

**注意**：保存时只序列化核心字段，过滤掉 `_typingActive`、`_typingText` 等运行时临时属性。

## 五、侧边栏拖拽调整实现

```javascript
function initSidebarResize() {
    let isResizing = false;
    let startX, startWidth;

    function onMouseDown(e) {
        isResizing = true;
        startX = e.clientX;
        startWidth = sidebar.getBoundingClientRect().width;

        sidebar.classList.add('resizing');     // 禁用过渡动画
        handle.classList.add('active');         // 手柄高亮

        // 创建覆盖层防止鼠标移出时丢失事件
        const overlay = document.createElement('div');
        overlay.className = 'resize-overlay';
        document.body.appendChild(overlay);

        document.addEventListener('mousemove', onMouseMove);
        document.addEventListener('mouseup', onMouseUp);
        e.preventDefault();
    }

    function onMouseMove(e) {
        const newWidth = e.clientX - sidebar.parentElement.getBoundingClientRect().left;
        sidebar.style.width =
            Math.max(180, Math.min(400, newWidth)) + 'px';
        e.preventDefault();
    }

    function onMouseUp() {
        isResizing = false;
        sidebar.classList.remove('resizing');
        handle.classList.remove('active');

        // 保存宽度
        const finalWidth = parseInt(sidebar.style.width, 10);
        if (finalWidth >= 180 && finalWidth <= 400) {
            localStorage.setItem('zhiyintong_sidebar_width', finalWidth);
        }

        // 清理
        document.querySelector('.resize-overlay')?.remove();
        document.removeEventListener('mousemove', onMouseMove);
        document.removeEventListener('mouseup', onMouseUp);
    }

    handle.addEventListener('mousedown', onMouseDown);
    handle.addEventListener('touchstart', (e) => {
        const touch = e.touches[0];
        onMouseDown({ clientX: touch.clientX, preventDefault: () => e.preventDefault() });
    }, { passive: false });
}
```

**设计要点**：
- 拖拽期间禁用 CSS transition，避免拖拽延迟
- 使用 `resize-overlay` 覆盖层防止鼠标移出 iframe/元素边界时事件丢失
- 同时支持鼠标和触屏事件
- 约束范围 180~400px，防止侧边栏过度缩小或扩大

## 六、Markdown 渲染集成

```javascript
// marked.js 配置（安全模式）
marked.setOptions({
    gfm: true,                  // GitHub Flavored Markdown
    breaks: true,               // 换行转 <br>
    sanitizer: DOMPurify.sanitize  // XSS 过滤
});

// highlight.js 自动初始化
document.addEventListener('DOMContentLoaded', () => {
    document.querySelectorAll('pre code').forEach((block) => {
        hljs.highlightElement(block);
    });
});
```

**渲染链路**：
```
AI 返回文本 → marked.parse(content)
  → DOMPurify.sanitize(html)
    → 插入 DOM (.message-content)
      → highlight.js 扫描 <pre><code> 并高亮
```

## 七、CSS 排版样式体系

完整定义了 `.message-content` 命名空间下的全部 Markdown 元素样式：

```css
.message-content h1 { font-size: 1.25rem; color: #0f172a; }
.message-content h2 { font-size: 1.15rem; color: #1e293b; }
.message-content h3 { font-size: 1.05rem; color: #334155; }
.message-content p  { line-height: 1.7; margin-bottom: 0.75em; }
.message-content ul  { padding-left: 1.5em; margin-bottom: 0.75em; }
.message-content table { width: 100%; border-collapse: collapse; }
.message-content th  { background: #f1f5f9; font-weight: 600; }
.message-content pre { background: #f8fafc; border-radius: 8px; padding: 12px 16px; }
.message-content blockquote { border-left: 3px solid #3b82f6; padding-left: 12px; }
```

**设计原则**：
- `line-height: 1.7` 保证长文本可读性
- 标题用 `color` 梯度区分层级（`#0f172a` > `#1e293b` > `#334155` > `#475569`）
- 表格全宽 + 折叠边框 + 表头灰底，适配工作汇报场景
- 代码块 8px 圆角 + 灰底背景，符合主流 IDE 风格
