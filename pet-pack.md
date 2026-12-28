# pet 包

pet 包是 xianyv pet 的换装单位：一个文件夹里放清单和图集，桌宠按固定格子切动画。社区里也叫 Codex Pet 包，后缀仍可用 `.codex-pet.zip`。

## 最小结构

```text
my-pet/
  pet.json
  spritesheet.webp
```

也可以是 `spritesheet.png`。打成 zip 后，用桌宠设定里的「导入 zip」或拖到角色身上即可。

### pet.json

```json
{
  "id": "my-pet",
  "displayName": "我的宠物",
  "description": "一句话简介，也会用来生成人设。",
  "spritesheetPath": "spritesheet.webp",
  "spriteVersionNumber": 2,
  "kind": "person"
}
```

| 字段 | 必需 | 说明 |
|---|---|---|
| `id` | 是 | 英文数字和短横线 |
| `displayName` | 建议 | 界面名称 |
| `description` | 建议 | 简介 |
| `spritesheetPath` | 建议 | 一般是 `spritesheet.webp` |
| `spriteVersionNumber` | 否 | `2` 表示带朝向行；运行时其实看图有没有 11 行 |
| `kind` | 否 | `person` 或 `object`，给人设用 |

## 图集格子

每格默认 **192×208**，横排 **8 列**。从高清分帧组装时可用 2×（384×416，整图 3072×4576）减少发糊；桌宠会按图集实际格子大小播放。高倍图集存 `spritesheet.png`，避免再压一遍。

| 版本 | 行数 | 整图 |
|---|---|---|
| v1 | 9 | 1536×1872 |
| v2 | 11 | 1536×2288 |

| 行 | 状态 | 帧数 |
|---|---|---|
| 0 | idle | 6 |
| 1 | running-right | 8 |
| 2 | running-left | 8 |
| 3 | waving | 4 |
| 4 | jumping | 5 |
| 5 | failed | 8 |
| 6 | waiting | 6 |
| 7 | running | 6 |
| 8 | review | 6 |
| 9–10 | 看向（仅 v2） | 16，从正上起顺时针 |

未用格保持全透明。不要在角色上用纯品红 `#FF00FF`，桌宠会把它当成镂空。行中间不要留空格，只允许行尾空着。

## 生成器

独立工具 Pet Hatch。把现成分镜拼成 pet 包，或用图像 API 按行出图。

安装包在 [Releases](https://github.com/yuhao1998/xianyv-pet/releases) 里，文件名是 `CursorMK2-PetHatch-Setup1.7.exe`。

窗口顶部会标明当前模式。没填出图密钥时，只能拼现成图集、横条或分帧。填了密钥后，可以按描述出图。推荐先出正面图，确认后再逐帧出图，最后拼成 1536×2288。

输出在 `%USERPROFILE%\.shizuku-cursor-pet\hatch\<id>\`，旁边有 zip，拿去导入桌宠。

## 导入

设定 → 导入 zip / 选择文件夹。右键「选择动画」里也有「导入 zip…」。也可以把 zip 拖到角色身上。`.zip` 和 `.codex-pet.zip` 都能用。

[Codex Pets](https://codex-pets.net/#/?q=big&sort=popular&format=v2) 上的 v1、v2 包都可以直接下。国内打开这个网站通常要 VPN。下载后不用解压，把 zip 拖到宠物图标上即可。
