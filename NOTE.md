# agent-browser 笔记

## 问题 1: agent-browser 如何跟浏览器沟通？

agent-browser 采用 **三层通信架构**: `CLI 进程 ↔ 守护进程 ↔ Chrome 浏览器`

### 1. CLI ↔ 守护进程 (本地 IPC)

- **传输层**:
  - Unix/macOS: Unix Domain Socket (`~/.agent-browser/{session}.sock`)
  - Windows: TCP (127.0.0.1,会话名哈希到 49152-65535 端口)
- **协议**: JSON over IPC,每行一个 JSON 消息(换行符分隔)
- **请求**: `{ id, action, ...extra }`
- **响应**: `{ success, data, error, warning }`
- 关键文件: `cli/src/connection.rs:20-36`(消息结构)、`cli/src/connection.rs:118`(socket 路径)

### 2. 守护进程 ↔ Chrome 浏览器

- **协议**: Chrome DevTools Protocol (CDP)
- **传输**: WebSocket
- **实现**: `cli/src/native/cdp/client.rs`
- 守护进程拉起浏览器后,通过 CDP 执行点击、导航、截屏、注入脚本等操作

### 3. 命令完整流程

```
CLI 命令
  └─→ ensure_daemon() 检查/启动守护进程  (connection.rs:574-755)
       └─→ 连接 socket/TCP
            └─→ 发送 JSON + "\n"  (connection.rs:829-849)
                 └─→ 守护进程 handle_connection 接收  (daemon.rs:153-430)
                      └─→ execute_command()  (native/actions.rs)
                           └─→ CDP WebSocket → Chrome
                                └─→ 响应原路返回
```

启动守护进程时会带上 `AGENT_BROWSER_DAEMON=1` 环境标记,Unix 用 `setsid()` 脱离会话,Windows 用 `CREATE_NEW_PROCESS_GROUP`,然后以 100ms 间隔轮询最多 50 次确认就绪。

### 4. 视频流旁路通道 (实时预览)

除了主命令通道,还有独立的 WebSocket **流服务器**:

- 文件: `cli/src/native/stream/mod.rs:45-96`
- 端口写入 `~/.agent-browser/{session}.stream`
- 推送 JPEG 帧 (`type: "frame"`) 给前端
- 接收输入事件回流: `input_mouse`、`input_keyboard`,再通过 CDP 注入浏览器

### 5. 容错与生命周期

- 重试: 最多 5 次,200ms 间隔,处理 EAGAIN/连接拒绝等(`connection.rs:774-827`)
- 空闲超时: `AGENT_BROWSER_IDLE_TIMEOUT_MS` 控制守护进程自动退出
- 版本校验: CLI 版本与守护进程不匹配时会重启守护进程(`connection.rs:584-591`)

### 关键文件速查

| 文件 | 职责 |
|---|---|
| `cli/src/main.rs` | CLI 入口 |
| `cli/src/connection.rs` | IPC 连接、守护进程拉起 |
| `cli/src/native/daemon.rs` | 守护进程主循环 |
| `cli/src/native/actions.rs` | 命令分发与执行 |
| `cli/src/native/cdp/client.rs` | CDP WebSocket 客户端 |
| `cli/src/native/stream/mod.rs` | 实时预览流服务器 |

简而言之: **CLI 通过 JSON-over-Socket 与守护进程通信,守护进程通过 CDP-over-WebSocket 控制 Chrome**,另有一条独立 WebSocket 通道用于实时画面与输入事件。

---

## 问题 2: `agent-browser find role button click --name "登录"` 这样的命令是如何实现的？

### 整体调用链

```
CLI 解析 → JSON 命令 → 守护进程分发 → JS 注入定位 → 子操作执行 → CDP 点击
```

### 1. CLI 解析 (`cli/src/commands.rs:2146-2308`)

`parse_find()` 把 CLI 拆成结构化字段:
- 定位符: `role` → 角色: `button`
- 子动作: `click`
- 选项: `--name "登录"`、`--exact` 等

最终构造出 JSON 请求:
```json
{
  "action": "getbyrole",
  "role": "button",
  "subaction": "click",
  "name": "登录",
  "exact": false
}
```

注意 **find 是单条命令**,不是两条 — `subaction` 字段把"找+点"打包到一个动作里。

### 2. 守护进程分发 (`cli/src/native/actions.rs:1401`)

`execute_command()` 路由:
```rust
"getbyrole" => handle_getbyrole(cmd, state).await,
```

### 3. 角色定位 (`actions.rs:5694-5776` `handle_getbyrole`)

**没有用 CDP 的 Accessibility 域**,而是注入 JS 直接遍历 DOM:

```js
(() => {
  const els = document.querySelectorAll('[role="button"], button');
  for (const el of els) {
    if ((el.getAttribute('aria-label') || '').includes("登录") ||
        el.textContent.includes("登录")) {
      el.setAttribute('data-agent-browser-located', 'true');
      return true;
    }
  }
  return false;
})()
```

要点:
- 同时匹配 `[role="button"]` 显式角色与 `<button>` 隐式角色
- 名称匹配 `aria-label` 或 `textContent`,`exact=false` 时用 `includes`
- **关键技巧**: 命中后给元素打临时属性 `data-agent-browser-located="true"`,作为后续操作的"句柄"

JS 通过 CDP 的 `Runtime.evaluate` 提交执行。

### 4. 子操作派发 (`actions.rs:5605-5682` `execute_subaction`)

定位完成后,把临时选择器传给子操作:
```rust
let selector = "[data-agent-browser-located='true']";
execute_subaction(cmd, state, selector).await
```

`click` 分支 (5617-5629):
```rust
"click" => {
    interaction::click(&mgr.client, &session_id, &state.ref_map,
                      selector, "left", 1,
                      &state.iframe_sessions).await?;
    Ok(json!({ "clicked": selector }))
}
```

执行完会清理掉 `data-agent-browser-located` 属性 (5764-5772),避免污染 DOM。

### 5. 点击执行 (`cli/src/native/interaction.rs`)

#### 5.1 解析坐标 (`resolve_element_center` → `resolve_by_selector` 441-468)

再注入一段 JS 拿元素的 `getBoundingClientRect()`,计算视口中心点 `(x, y)`。

#### 5.2 派发鼠标事件 (`dispatch_click` 887-959)

通过 CDP `Input.dispatchMouseEvent` **连发三次事件**模拟真实点击:

```rust
// 1. mouseMoved   → (x, y)
// 2. mousePressed → button=left, buttons=1, clickCount=1
// 3. mouseReleased → button=left, buttons=0, clickCount=1
```

这比直接调用 `element.click()` 更接近真实用户行为,能触发 hover、focus 等副作用。

### 设计要点

| 关注点 | 选择 |
|---|---|
| 元素查找 | **JS 注入** (非 Accessibility tree),实现简单、可定制 |
| 元素句柄传递 | 临时 DOM 属性 `data-agent-browser-located` |
| 动作链 | 单条命令带 `subaction`,不需要客户端二次往返 |
| 点击实现 | CDP `Input.dispatchMouseEvent` 三段式,模拟真人 |
| 名称匹配 | 默认子串匹配 (`includes`),`--exact` 切换为精确 |

简言之: **CLI 编一条 JSON,守护进程注入 JS 找到元素并打标记,再用 CDP 鼠标事件点击,最后清理标记**。
