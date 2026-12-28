# Cursor MK2 1.3 开发日志

版本：1.3.0
日期：2026-08-31

## 本次新增：对话记忆（rollmem + 会话制）

桌宠现在能记住最近几轮对话，跨天会自动开新会话，避免上下文断裂或串戏。

### 方案
- 采用 [rollmem](https://pypi.org/project/rollmem/) 的 `RollingMemory`：零运行时依赖，纯 Python，对 PyInstaller 打包几乎无体积影响。
- 近期对话原文保留在缓冲区；超过 token 预算时，更早的内容由 DeepSeek 折叠成一段摘要，作为 system 消息前置，保证上下文不丢且 token 可控。
- 会话制：用户空闲超过 30 分钟自动 `clear()` 开新会话，跨天不串戏。
- 记忆范围：用户主动对话、基础交互（喂食/摸摸/玩耍/睡觉/戳一下等护理动作）、挂机碎碎念都接入上下文记忆；护理动作以自然短语（如「摸摸」）作为用户轮次记录，挂机独白只记宠物轮次并避免连续 assistant 堆积。

### 改动文件
- `helper/conversation_memory.py`（新增）：`ConversationMemory` 封装 rollmem，含会话超时、持久化（`~/.shizuku-cursor-pet/conversation-memory.json`）、`make_summarizer` 用现有 API 做摘要、软失败（摘要失败则丢弃被淘汰轮次，不阻塞对话）。
- `helper/pet_agent.py`：`ask_model` / `ask_openai_compat` 新增 `history` / `summary` 参数；消息拼装改为 `[system] + history + [当前用户消息]`（history 为上文，当前轮由 text 追加），无 history 时维持原 `[system, user]`；工具失败重试路径在有 history 时改为前置联网资料 system 消息并保留当前用户消息，不再覆盖历史。
- `src/shizuku_pet.py`：`__init__` 初始化 `self.memory`；`ask_cursor` 在 worker 线程内 `touch_session` → 取上文 `history_messages` + `summary` 传给 `ask_model`，回复后 `add_user` + `add_assistant`；`_request_care_line` 接入记忆（取上文、回复后记 `add_user(动作标签)` + `add_assistant`，失败回退也记录）；`_request_idle_line` 接入记忆（取上文、回复后只在上一轮非 assistant 时记 `add_assistant`，避免连续独白）；`react` / `begin_command_wait` / `_finish_care_line` / `_speak_idle` 取消「仅对话框打开时才记录」的判断，改为始终写入聊天历史，未打开对话框时交互信息也会在下次打开时显示；新增 `reconfigure_memory`，在 `save_settings` 后按新配置重配。
- `src/chat_window.py`：`clear_history` 同时清空对话记忆。
- `src/settings_window.py`：能力区新增「对话记忆」开关 + 「记忆预算(token)」输入（400–8000，默认 2000），保存写入 `conversationMemory` / `memoryMaxTokens`。
- `Shizuku.spec`：hiddenimports 增加 `conversation_memory`、`rollmem`。
- `CursorMK2.iss` / `package.json` / `scripts/build-installer.cmd`：版本号升到 1.3.0，输出文件名 `CursorMK2-Setup1.3.exe`。

### 后续修复：对话框要点两次才弹出
- 原因：第一次点击会新建对话框，随后立刻改 `WS_EX_TOOLWINDOW`。Windows 改这个样式时可能把窗口卸掉，而 `SetWindowPos` 没带 `SWP_SHOWWINDOW`，窗口其实已经建好但看不见。第二次点击走已有窗口的 `deiconify()`，才显示出来。
- 处理：先在隐藏状态下套 overlay 样式，再定位、再 `deiconify`；样式变更后刷新 HWND，窗口已显示时补 `SWP_SHOWWINDOW`。

### 用户可见变化
- 连续追问时宠物能接上上文（例如「我喜欢猫」→「帮我推荐一只」会记得你喜欢猫）。
- 基础交互（喂食/摸摸/玩耍等）和挂机碎碎念也进入上下文记忆，宠物能记住你刚喂过它、能延续之前的碎碎念。
- 未打开陪伴对话框时发生的交互（护理回复、状态提示、挂机独白）现在也会写入对话框历史，下次打开能看到。
- 设置里可关闭对话记忆或调小预算以省 token。
- 清空聊天记录会一并清空记忆。

### 构建产物
- `dist/Cursor MK2.exe`
- `release/CursorMK2-Setup1.3.exe`（约 85 MB）
