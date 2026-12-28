# Cursor MK2 1.6 开发日志

版本：1.6.0
日期：2026-09-20

相对 1.5 安装包 `release/CursorMK2-Setup1.5.exe`。

本版安装包：`release/CursorMK2-Setup1.6.exe`

## 本次重点：窗口层级收在截图下面，拖文件仍能投喂

1.5 已经让宠物留在置顶带，但 PixPin 贴图、截图软件托盘仍会把宠物整层按下去；频繁抢置顶也会打断拖放。1.6 把宠物固定成「只比截图功能低一档」，并保证把文件拖到角色身上仍会投喂或换装。

### 窗口层级
- 宠物始终留在置顶带，压在浏览器、微信、Cursor 等普通窗口上面。
- 只钻到**正在截图的遮罩**下面：Win+Shift+S、微信/QQ 截图、PixPin / Snipaste 框选。
- 只让位于 Z 序顶端的截图/输入法窗口压住宠物。埋在下面的 PixPin 贴图不能再把宠物整层按到所有窗口后面。
- 输入法候选仍在宠物上面，避免挡住打字。
- 对话、设定、气泡、状态栏、右键菜单仍在宠物前面。
- 打开对话后不再把宠物和对话框都抢到同一层顶端。层级改为自下而上：宠物 → 拖放层 → 气泡/状态栏 → 对话/设定 → 菜单；截图遮罩仍在最前。
- 不再每次抬窗都强制 Tk `-topmost`，避免截图时宠物闪到遮罩前面。

### 拖文件
- 文件拖到宠物身上时暂停改窗口层级，避免 `SetWindowPos` 打断 OLE 拖放。
- 宠物本体和透明拖放层都接拖放；pet 包仍会换装，其它文件仍会投喂。

### 内置形象
- 「大选帝侯」：2× 高清、v2 朝向。
- 「斯大林格勒」：v2 朝向。
- 设定里可直接切换，不必再手动导入。

### 改动文件
- `helper/cursor_bounds.py`：截图遮罩按显示器覆盖识别；只收集 Z 序顶端的截图/输入法窗口作为插入点。
- `helper/drop_files.py`：记录 OLE 拖放进行中，供桌宠暂停抢层级。
- `src/shizuku_pet.py`：拖放时不改 Z 序；打开对话后按窗口链叠放，宠物不再盖住对话框。
- `assets/pets/大选帝侯/`、`assets/pets/斯大林格勒/`：内置 pet 包。
- `CursorMK2.iss` / `PetHatch.iss` / `package.json` / `scripts/build-*.cmd` / `README.md` / `docs/pet-pack.md`：版本号升到 1.6.0。
- `helper/pet_atlas.py`：朝向姿势签名改为整格 RGB 哈希；验收时朝向不足 12 个不同姿势视为失败。
- `tools/pet-hatch/assemble.py`：`_map_look_poses` 不再把 8 格复制成 16 格；`collect_rows_from_raw` 优先用 `look_f00-03` 分段条带。
- `tools/pet-hatch/generate.py`：朝向分段重复会重试；新增 MiniMax `/v1/image_generation` 协议，宽高适配 512–2048，参考图走 `subject_reference`。
- `tools/pet-hatch/ui.py` / `prompts.py` / `docs/pet-pack.md`：窗口增加 MiniMax 档；朝向提示词要求每格朝向不同。
- `helper/pet_agent.py`：重写默认人设与活人感细则；idle/glance/care 提示词加口语要求；OpenAI 兼容采样参数加温度与惩罚；人设生成器强制说话风格段。
- `helper/humanize_reply.py`（新）：回复后处理，去 AI 书面腔调。
- `src/shizuku_pet.py`：`_speak_idle`/`_finish_care_line`/`_on_agent_done` 接入 `humanize_reply`。

### 用户可见变化
- 打开对话时，对话框会稳定浮在宠物前面，宠物不会再压住输入框。
- PixPin 贴图、截图软件托盘不再把宠物按到浏览器后面。
- 把文件拖到角色身上仍会投喂或导入 pet 包。
- 设定里可直接选「大选帝侯」「斯大林格勒」。
- 安装包改为 `CursorMK2-Setup1.6.exe`；生成器改为 `CursorMK2-PetHatch-Setup1.6.exe`。
- Pet Hatch 朝向不再把 8 个姿势复制成 16 格：按 4+4+4+4 整帧分段出图，每格朝向必须不同；已有 `raw/look.png` 按真实列数切整身。伶星已按此重出 16 个独立朝向。
- 桌宠说话更像真人：去掉「首先/其次/总之/作为…我建议」这类书面腔，允许倒装、断句、一句半、语气词；回复先抛感受再补原因，不再像客服汇报。
- 进一步禁掉 AI 爱用的排比金句：不再凑「抱着，也满着，走不散」这种三段式对仗，不再用「走不散/一直都在」这类升华收尾；后处理会检测并破坏典型排比，保留主干、砍掉凑出来的金句。
- Pet Hatch 新增 MiniMax 出图档：走官方 `POST /v1/image_generation`，不再误拼 OpenAI 的 `/images/generations`。Token Plan 订阅 Key（`sk-cp-`）可用。宽高按 MiniMax 规则压到 512–2048、8 的倍数；图集/横条用 `width`/`height`，图生图用 `subject_reference`。窗口里选 MiniMax，地址 `https://api.minimax.cn/v1`，模型 `image-01`，填订阅 Key 即可。
- 「优化人设」会剥掉 MiniMax 思考标签（`<think>`）和「用户要求我…」套话，只留下 1）外观 2）画风 3）禁止词。
- Pet Hatch 增加「照片转Q版」：选一张照片或立绘，图转图出 Q 版正面全身立绘并锁定为人设图，再去出动作。即梦 / MiniMax / OpenAI 可用。
- 生成器窗口上栏、操作区、预览/日志可用分隔条拖动改大小；预览支持放大、缩小、适应、滚轮缩放和拖动查看。
- 生成器左右面板和日志加滚动条；小窗口不再把控件挤出屏外。
- 切动作条带时丢掉中间的白色竖分隔线，装格时清掉贴边近白像素，避免白边进包围盒后角色缩小、偏移。王先生跳跃第 4、5 帧已按此重切并重新打包。
- 对话跟人设里的原话样本走，不再每轮报饱食/心情/等级，也不再套一层通用「熟人碎碎念」。后处理只去掉「首先/作为…」和列表符，不再随机加呢嘛、不拆冷笑话。
- 切换动画模组会清空上一只的对话记忆、聊天记录和 Cursor 会话；等人设生成完再开口，避免串味。换装期间挂机和对话先等一等。

### 后续：AI 回复活人感
- 人设改为带 4～6 句完整原话样本；默认人设和生成器都要求「会这么说」，不再只写风格标签。
- 主对话 / 闲聊 / 照顾不再塞饱食心情等级数字，也不再盖通用桌宠腔。按人设例句开口。
- `humanize_reply` 只去掉首先/作为…和 markdown 列表，不加语气词、不拆排比。
- 换装清空对话记忆、聊天记录和 Cursor 会话，人设写完再 dress 开口。
- OpenAI 兼容路径采样参数改为温度 0.9~1.0 + presence_penalty 0.4 + frequency_penalty 0.3；探测接口不受影响。

### 构建产物
- `dist/Cursor MK2.exe`
- `release/CursorMK2-Setup1.6.exe`
- `dist/Pet Hatch.exe`
- `release/CursorMK2-PetHatch-Setup1.6.exe`
