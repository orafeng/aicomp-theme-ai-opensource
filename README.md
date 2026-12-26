# Kivo

Kivo 是面向高校学生的本地 AI 工作台。它把模型对话、文件处理、科研绘图、时间线管理、论文写作和演示文稿制作放在同一个 Windows 桌面应用里；数据、会话和凭据默认保存在本机，网络请求只发送到用户自己配置的模型渠道。

## 内置智能体

| 智能体 | 主要工作 | 典型产出 |
|---|---|---|
| 自然润色 | 保留事实、数据和结论强度，按用户指定语气改写中文 | 正文或 DOCX/Markdown |
| 科研绘图 | 区分真实图片生成与数据图表绘制；图表使用 Python + Matplotlib | PNG、PDF 或图片文件 |
| 资料整理 | 读取目录和内容，提出整理方案，按明确授权执行文本文件操作 | 整理清单或工作区文件 |
| 日程编排 | 从通知、课程和任务资料提取时间节点并保存可勾选时间线 | 时间线、ICS 日历文件 |
| 灵感发散 | 通过逐步提问、假设和反例帮助用户推进想法 | 灵感卡片或文本 |
| 贴心闲聊 | 先倾听和确认感受，必要时提供低压力建议 | 对话文本 |
| 论文写作 | 依据可核验资料组织提纲、文献证据和论文段落 | 论文草稿、DOCX/TeX/Markdown |
| 演示文稿 | 先确定 brief 和 storyboard，再导出可编辑原生 PPTX | PPTX 与 storyboard JSON |

## 设计边界

- 每个智能体都有独立的提示词、skills 和工具白名单；未声明的工具不会注册给模型。
- 工作区读写经过路径边界校验，拒绝 `..` 逃逸、越界绝对路径和目录链接逃逸。
- 脚本工具只允许运行工作区内的 `.py`、`.js` 和 `.mjs` 文件，不执行任意 shell 命令。
- 图片附件会交给当前渠道的视觉模型；视觉模型留空时按设置约定回退到主模型。
- 图片生成使用配置的图片模型；数据图表才使用 Python，不用代码替代真实图片生成。
- 导出器支持 DOCX、Markdown、TXT、HTML、CSV、JSON、TeX、XML；PPTX 通过专用导出器生成。当前 PPTX 导出器不会把图片嵌入成品。

## 开发

环境要求：Node.js 22.x，Windows 10 1809 或 Windows 11。

```bash
npm ci
npm run dev        # Electron 开发模式
npm test           # 完整回归测试
npm run build      # 生产构建，产物在 out/
npm run typecheck  # TypeScript 检查
npm run dist:win   # Windows x64 NSIS 安装包
```

打包前会执行磁盘空间预检。NSIS 缓存位于 `.eb-cache/nsis/`，不随源码压缩包提供，可按 `scripts/package/README.md` 的说明重建。

## 目录

| 目录 | 用途 |
|---|---|
| `src/main` | Electron 主进程、IPC、会话、模型调用 |
| `src/preload` | `window.unix` 预加载桥接和权限边界 |
| `src/renderer` | React 界面与交互 |
| `src/core` | 智能体、提示词、工具、导出和数据逻辑 |
| `skills` | 随应用分发的技能提示词文件 |
| `server` | 网页预览桥接 |
| `tests` | 单元、集成和界面逻辑回归测试 |

## 品牌与内部兼容标识

用户可见品牌、窗口标题、安装包和快捷方式均为 **Kivo**。`window.unix`、`unix:` IPC 前缀和 `unix-desktop` npm 包名是历史内部标识，不能随意重命名，否则会破坏兼容性。更早版本的数据目录会迁移到 `%APPDATA%\\Kivo`。

## 数据位置

- 会话：`%APPDATA%\\Kivo\\sessions`
- 设置：`%APPDATA%\\Kivo\\settings.json`
- 加密凭据：`%APPDATA%\\Kivo\\credentials.json`
- 技能文件：安装目录 `resources\\skills`

## 许可证

项目代码采用 MIT 许可证；第三方依赖和许可证信息见 [NOTICE.md](NOTICE.md)。
