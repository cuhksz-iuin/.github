# profile/assets · 素材与来源

组织主页 `profile/README.md` 用到的图片，以及它们的来源。**改图之前先看这里。**

| 文件 | 是什么 | 来源 |
| --- | --- | --- |
| `banner.png` | 组织主页头图：`logo01` 官方锁版右接 IUIN 字标（含中文字标） | 由学院官网 `CUHK-SAI-Logo-01_1.png`、IUIN 字标与 `产学研创新网络` 中文字标拼合；字标用 Noto Serif Display Black 排版，取色自 AICC 视觉（藏蓝 `#011071` / 橙 `#FD6B05`） |
| `logo01.webp` | 校徽 + 中英文校名 + 学院标识 + 中英文院名（完整横版） | 学院官网 `CUHK-SAI-Logo-01_1.png` |
| `avatar.png` | 组织头像（460×460）：IUIN 字标 + 橙色短线 | 由 `iuin-wordmark.png` 排版生成 |
| `iuin-wordmark.png` | IUIN 字标（透明底，720×217） | 排版生成；学院官网没有 IUIN 的独立 logo |

字标用 Noto Serif Display Black 排版，中文字标用 Noto Serif CJK SC Medium；字体均为 SIL Open Font License。

## 三处不能违反的约定

1. **英文名只有一种写法**：`Industry-University Innovation Network (IUIN)`；中文名 `产学研创新网络`。
2. **头图用绝对 raw URL 引用**，不要用相对路径 —— 组织主页渲染 `profile/README.md` 时的相对路径基准没有官方说明。
3. **改 `banner.png` 要同时改 `README.md` 与 `README_en.md`**，两份主页共用这一张图。

## 关于 IUIN 字标

学院官网没有提供 IUIN 的独立 logo；当前字标是排版生成的占位，不是官方标识。若课题组后续提供正式 logo，替换 `banner.png` 与 `avatar.png`，并同步改组织头像。
