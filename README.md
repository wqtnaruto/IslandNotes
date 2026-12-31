# IslandNotes

**Mac 屏幕顶部的笔记本。** 点一下顶部中央，记下想法和待办。收起面板，下一件事就留在眼前。把鼠标移到小岛上，还能查看正在运行的 Codex 任务，点一下回到对话。

适用于 macOS 14 及以上版本。无需账号，笔记和截图保存在本机。

[快速开始](#快速开始) · [常用快捷键](#常用快捷键) · [数据与备份](#数据与备份) · [开发与打包](#开发与打包)

## 一分钟看懂 IslandNotes

跟着动画给旅行网站换张封面，从列待办到对比两版截图。两个版本都配有中文字幕，画面为操作示意。

**在线播放**　[中文旁白](https://cdn.jsdelivr.net/gh/wqtnaruto/IslandNotes@d327d356ff4b0d336d998553e29849a53ba61876/Design/IslandNotes.mp4) · [日语旁白](https://cdn.jsdelivr.net/gh/wqtnaruto/IslandNotes@d327d356ff4b0d336d998553e29849a53ba61876/Design/IslandNotes-ja.mp4)

[![播放 IslandNotes 一分钟功能演示，中文旁白和字幕](Design/IslandNotes.webp)](https://cdn.jsdelivr.net/gh/wqtnaruto/IslandNotes@d327d356ff4b0d336d998553e29849a53ba61876/Design/IslandNotes.mp4)

**下载视频**　[中文版](https://github.com/wqtnaruto/IslandNotes/raw/refs/heads/main/Design/IslandNotes.mp4) · [日语版（中文字幕）](https://github.com/wqtnaruto/IslandNotes/raw/refs/heads/main/Design/IslandNotes-ja.mp4)

00:04 笔记 · 00:13 待办 · 00:19 Codex · 00:30 文件架 · 00:37 截图 · 00:47 专注

## 快速开始

准备一台运行 macOS 14 或更高版本的 Mac，安装支持 Swift 5.10 的 Xcode 或 Swift 工具链。打开终端，从源码运行应用。

```bash
git clone https://github.com/wqtnaruto/IslandNotes.git
cd IslandNotes
swift run IslandNotes
```

启动后，在菜单栏找笔记图标。IslandNotes 不占用 Dock 位置，有刘海和无刘海的显示器都能用。

1. **打开笔记。** 点屏幕顶部中央或菜单栏图标，按 `⌘N` 新建一页。双击标签，就能把它改名为「网站改版」。
2. **列两条待办。** 把下面的示例粘贴到笔记中，按 `⌘W` 收起面板。
3. **在小岛上勾选。** 鼠标悬停在小岛上，选择「笔记」，勾掉「挑一张雪山照片」。原笔记会同步打勾，小岛接着显示「检查新版首页」。

```markdown
## 首页封面

- [ ] 挑一张雪山照片
- [ ] 检查新版首页
```

小岛会显示**当前笔记中第一条未完成的待办**。切换笔记页，跟进的事项也会随之改变。

![深色笔记面板示意图，顶部切换笔记页，底部放参考文件和专注计时](Design/island-notes-top-tabs-v3.png)

## 工作时怎么用

### 查看 Codex 任务

有本机任务在运行时，小岛会显示任务数。悬停后选择「Codex」，按标题和项目名找到任务，点击这一行即可回到对应对话。下次悬停会打开上次选中的页面。

这里显示的是运行中的任务。要跳回对话，Mac 上需要安装能打开 `codex://` 链接的 Codex 客户端。平时只用笔记、文件架和截图，无需安装 Codex。

### 暂存文件和截图

**文件架**适合稍后还要用的原件。从访达把文件拖到屏幕顶部中央，面板会自动展开。放入文件架后，可以双击打开、拖到其他应用，或在访达中显示。文件架只记录位置，原件不会被复制或移动，移除引用也不会删除原件。

**最近截图**适合对比前后变化。按 `⌥⌘2` 直接框选区域，或点面板右上角的相机，再选「截取新截图」。在相机菜单里可以复制、打开、拖出截图，或在访达中显示。

> 只保留最近 5 张截图。第 6 张保存成功后，最早一张会自动移除。要长期保留的图片，请提前另存一份。

<details>
<summary>查看最近截图面板</summary>

![最近截图面板示意图，包含截图预览、时间和复制按钮](Design/island-notes-recent-screenshots-v1.png)

</details>

### 编辑笔记和安排休息

- **多页笔记**　点击顶部标签切换，双击改名，右键可删除。编辑时当前行保留 Markdown 标记，其他行显示排版效果。任务列表支持连续换行和缩进。
- **专注与休息**　在右上角「…」里选择 25、45 或 60 分钟，默认 45 分钟。点击面板底部的「专注」开始计时，到点提醒起身活动，再次点击可停止。
- **面板与显示**　点图钉固定面板。在「…」里可以切换深色、浅色或跟随系统，也能选择「仅菜单栏」、关闭「灵动岛状态」或开启「保持 Mac 唤醒」。

## 常用快捷键

| 操作 | 快捷键 |
| --- | --- |
| 新建笔记页 | `⌘N` |
| 收起面板 | `⌘W` 或 `Esc` |
| 区域截图 | `⌥⌘2` |
| 添加待办 / 二级标题 | `⇧⌘L` / `⇧⌘H` |
| 粗体 / 斜体 | `⌘B` / `⌘I` |
| 行内代码 / 链接 | `⌘E` / `⌘K` |
| 查找 / 下一处 / 上一处 | `⌘F` / `⌘G` / `⇧⌘G` |

## 数据与备份

IslandNotes 不提供云同步。备份前请先从「…」菜单退出应用，再复制整个工作区。**文件架引用的原件需要另外备份。**

```text
~/Library/Application Support/IslandNotes/
├── workspace.json    # 各页笔记、文件引用、截图索引和偏好设置
└── Screenshots/      # 最近的截图文件
```

- 笔记以 Markdown 文本保存在 `workspace.json` 中，每页不会单独生成 `.md` 文件。
- 首次截图时，macOS 可能会请求屏幕录制权限。
- Codex 任务的标题、项目和运行状态来自本机会话记录。任务列表不会写入笔记工作区。
- 「保持 Mac 唤醒」使用系统自带的 `caffeinate`，关闭该选项或退出应用后停止。

## 开发与打包

项目使用 Swift、SwiftUI、AppKit 和 Foundation 构建，无第三方运行时依赖。详见[独立实现与来源说明](PROVENANCE.md)。

在项目根目录执行以下命令，即可生成并打开本地应用。

```bash
./Scripts/package-app.sh
open dist.noindex/IslandNotes.app
```

同一目录下还会生成 `IslandNotes.zip` 和 `IslandNotes.zip.sha256`。脚本默认使用临时签名，适合本机测试，不会自动完成公证。

<details>
<summary>自定义打包参数与验证步骤</summary>

可通过环境变量覆盖应用名称、标识、版本、构建号、输出目录和签名身份。使用自己的证书时，请将示例中的签名身份替换为钥匙串里的实际名称。

```bash
PRODUCT_NAME="My App" \
BUNDLE_ID="com.example.myapp" \
VERSION="1.0.0" \
BUILD_NUMBER="1" \
OUTPUT_DIR="$PWD/dist.noindex" \
SIGN_IDENTITY="Developer ID Application: Example" \
./Scripts/package-app.sh
```

使用默认参数时，可按以下步骤运行测试、打包并验证产物。

```bash
swift test --disable-sandbox
swift build -c release --disable-sandbox
./Scripts/package-app.sh
codesign --verify --deep --strict dist.noindex/IslandNotes.app
plutil -lint dist.noindex/IslandNotes.app/Contents/Info.plist
(cd dist.noindex && shasum -a 256 -c IslandNotes.zip.sha256)
```

推送到 `main` 或提交合并请求时，[GitHub Actions](.github/workflows/ci.yml) 会自动执行测试、打包和产物校验。

</details>
