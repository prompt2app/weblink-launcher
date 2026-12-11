# WebLink 网页快开

在 macOS 上用 Spotlight 快速打开常用网址：输入名称开头几个字，回车，网址就在浏览器里打开。体验接近 Alfred / uTools 的「网页快开」，但不需要常驻任何第三方启动器。

> ✨ 本项目通过 **[Prompt2App](https://prompt2app.dev)** 在线生成：一句话描述想要的软件，AI 自动写出完整工程并打包。想要类似的软件？[一句话生成一个 →](https://prompt2app.dev/create)
> <br/>
> Generated online with **[Prompt2App](https://prompt2app.dev)** — describe the app you want in one sentence and AI builds it.

## 功能

- 按 `⌘ 空格` 输入名称回车，就能打开对应网址，用的是系统自带的 Spotlight，不用额外装启动器
- 每个网址都有自己的图标，在 Spotlight 里一眼就能认出来
- 支持关键词：中文名称自动支持拼音首字母和全拼（腾讯云 → `txy`、`tengxunyun`），也可以自己加关键词
- 有图形化管理器，可以添加、编辑、删除、排序网址
- 自动抓取网站图标；网站图标太小时，用网站主色生成文字图标
- 提供命令行，方便批量导入，比如从 uTools「网页快开」迁移过来
- 只有一个 Swift 源文件，不依赖任何第三方库
- 有新版本时管理器顶部会提示，也可以在菜单「网页快开管理 → 检查更新…」手动检查

<!-- guide:start -->
## 使用说明

### 用 Spotlight 直接打开网址
**⌘空格，输几个字，回车就开。** `⌘空格` `回车`

![用 Spotlight 直接打开网址](docs/images/icons.png)

按 ⌘空格 调出 Spotlight，输入网站名开头几个字，回车就在浏览器里打开。不用常驻任何启动器，系统自带的搜索就能用。

1. 下载 zip 并解压，打开「网页快开」管理器，把网址添加好
2. 按 ⌘空格，输入名称，例如 gm
3. 回车，网址就在浏览器里打开

### 添加和管理网址
**名称和网址填好，就能用。** `添加` `⌘N` `打开目录`

![添加和管理网址](docs/images/manager.png)

列表里可以添加、编辑、删除网址，也可以拖动调整顺序。每个网址后面的箭头可以直接打开网页。

1. 点右上角「添加」，或按 ⌘N
2. 填名称和网址，关键词可以不填
3. 保存后，列表里就能看到，点「编辑」可以修改

### 每个网址都有图标
**一眼就认出是哪个网站。** `自动获取图标` `文字图标`

![每个网址都有图标](docs/images/spotlight.png)

保存时会自动抓取网站图标。抓不到的，就用网站的主色生成一个文字图标。也可以自己选一张图片。

1. 保存时选「自动获取图标」，等它抓取完成
2. 抓不到，就选「文字图标」，或点「选择图片…」

## 更多实用功能

| 功能 | 怎么用 | 快捷键 |
|---|---|---|
| 拼音和首字母搜索 | 中文名会自动支持拼音首字母和全拼，「腾讯云」输入 txy 就能找到。英文名输入开头几个字母也一样。 | `txy` |
| 从 uTools 批量迁移 | 软件自带命令行工具，可以把 uTools 里的网址批量导入，不用一个个重新添加。 | `命令行` |
| 拖动排序 | 在列表里直接拖动网址，就能调整顺序，最常用的放在最上面。 | `拖动` |
| 反馈问题和检查更新 | 菜单里可以点「反馈问题…」写下问题或建议，还能附上截图；也可以手动检查更新。 | `反馈问题…` `检查更新…` |

## 快捷键一览

| 操作 | 快捷键 |
|---|---|
| 打开 Spotlight（搜索网址） | `⌘空格` |
| 添加网址 | `⌘N` |
| 保存 | `回车` |
| 取消 | `Esc` |

<!-- guide:end -->

## 安装

### 方式一：下载 Release（推荐）

1. 到 [Releases](../../releases) 下载 `weblink-launcher-x.y.z-arm64.zip`，解压
2. 把 `网页快开管理.app` 放到 `~/Applications/网页快开/`。放到其他位置也能用，但放在这里方便统一管理
3. 首次打开：应用没有 Apple 开发者签名，用的是 ad-hoc 签名，系统会拦截。解决办法任选一种：
   - 在 Finder 里右键点应用，选「打开」，再点「打开」
   - 或者在终端执行：
     ```bash
     xattr -dr com.apple.quarantine ~/Applications/网页快开/网页快开管理.app
     ```

> Release 包是 Apple Silicon（arm64）版本，需要 macOS 14 或更高。Intel Mac 请从源码编译，编译前把 `build.sh` 里的 `-target` 改成 `x86_64-apple-macosx14.0`。

### 方式二：从源码编译

```bash
git clone https://github.com/prompt2app/weblink-launcher.git
cd weblink-launcher
./build.sh
```

## 使用

1. 打开「网页快开管理」，点「添加」，填写名称和网址后保存。图标会自动获取
2. 按 `⌘ 空格`，输入名称（或者开头几个字），回车，浏览器就会打开这个网址
3. 想用缩写打开：中文名称会自动支持拼音首字母和全拼，比如输入 `txy` 或 `tengxun` 就能打开「腾讯云」。还想用别的词，在编辑窗口的「关键词」里填，多个用空格或逗号分隔，比如 `tx 腾讯`

## 卸载

```bash
rm -rf ~/Applications/网页快开 ~/Library/Application\ Support/网页快开
```

## 项目结构

```
main.swift   管理器全部源码：数据存储、图标抓取与绘制、入口生成、SwiftUI 界面、命令行
build.sh     编译、生成应用图标、签名，安装到 ~/Applications/网页快开/
tests/       检查更新的测试：./tests/run.sh
```

## 原理

每个网址都会生成一个很小的 `.app` 启动入口，统一放在 `~/Applications/网页快开/` 下，比如 `Gmail.app`、`腾讯云.app`。Spotlight 会把这些入口当作普通应用来搜，名字完全匹配时排在最前面。

- 每个入口用 `osacompile` 编译，内容只有一句 `open location "<网址>"`，以后台方式运行（`LSUIElement`），不会在 Dock 里闪一下。
- 图标会自动抓取：先找网站的 `apple-touch-icon` 和 `<link rel=icon>`，找不到再用 `/favicon.ico`，选像素最大的一张，放进 macOS 风格的白色圆角方块里。网站图标太小（小于 64px）时，改用「网站主色 + 名称首字」生成文字图标。
- 关键词（含自动拼音）写在入口 `Info.plist` 的 `CFBundleAlternateNames` 里，Spotlight 会把它收进 `kMDItemAlternateNames`，和应用名一样按前缀匹配。系统自带应用也是这么做的，比如搜 `iCal` 能找到「日历」。入口名称不用改。
- 生成入口时会去掉 `CFBundleIconName`。这一步不能省：留着它，系统会去找 `Assets.car` 里的默认图标，自定义图标就显示不出来。

## 管理器

「网页快开管理.app」是一个 SwiftUI 小应用，可以：

- 添加、编辑、删除网址，改名后会自动替换旧入口
- 自动获取网站图标，也可以选本地图片，或者使用文字图标
- 拖动排序，或者直接点开网址
- 设置搜索关键词；中文名称自动支持拼音首字母和全拼

数据保存在 `~/Library/Application Support/网页快开/`：`links.json` 存网址列表，`icons/` 存渲染好的图标。

## 编译安装

只需要 Xcode Command Line Tools，不用装完整的 Xcode。

```bash
./build.sh
```

脚本会编译生成 `~/Applications/网页快开/网页快开管理.app`。

> 只装了 Command Line Tools 时，SwiftUI 的 `@State` 宏插件用不了，所以代码里的界面状态全部放在 `ObservableObject` 模型里，没有用 `@State`。
>
> `build.sh` 默认编译 Apple Silicon（arm64）版本，最低支持 macOS 14。

## 命令行

```bash
M=~/Applications/网页快开/网页快开管理.app/Contents/MacOS/WebLinkManager

# 添加或更新一个网址，自动抓取图标
"$M" --import "Gmail" "https://mail.google.com/"

# 直接使用一张做好的 1024px 图标
"$M" --import "腾讯云" "https://console.cloud.tencent.com/" /path/to/icon.png

# 提供一张备选原图，和网站图标比较后取更清晰的那张
"$M" --import "Jenkins" "http://jenkins.example.com" src:/path/to/logo.png

# 添加时指定关键词（-k，多个用空格或逗号分隔）
"$M" --import "腾讯云" "https://console.cloud.tencent.com/" -k "tx 腾讯"

# 只修改已有网址的关键词，不重新生成入口；传空字符串表示清空
"$M" --keywords "腾讯云" "tx 腾讯"

# 给所有已有入口补写拼音和关键词（从旧版本升级后执行一次）
"$M" --sync-keywords
```

## 检查更新

管理器启动 15 秒后和之后每 12 小时，向 `https://prompt2app.dev/apps/weblink-launcher/latest.json` 发一个普通 GET 请求，不带任何设备标识或参数。有新版本时可以选择下载、跳过此版本或稍后提醒。

## 常见问题

- **Spotlight 第一项不是入口**：多半是剪贴板记录或同名文件排在了前面。用 `↓` 选中入口回车，用过几次后 Spotlight 就会把它排到第一。
- **关键词搜不到**：Spotlight 重新索引需要几秒钟。也可以执行 `mdimport ~/Applications/网页快开/*.app` 手动刷新。
- **图标没有更新**：这是系统图标缓存，稍等一会儿，或者执行 `killall Dock`。

## 更新日志

### v1.1.2
- 新增：应用菜单「反馈问题…」，可直接把问题和建议发给我们（只有点击提交时才会发送）
- 优化：产品名统一为「WebLink 网页快开」
- 修复：反馈窗口的问题描述框不再出现横向滚动条；系统版本显示修正

### v1.1.1
- 新增：新版本提醒。启动 15 秒后和每 12 小时检查一次官网，有新版本时管理器顶部提示，可下载、跳过此版本或稍后
- 新增：应用菜单「检查更新…」

### v1.1.0
- 新增：中文名称默认支持拼音首字母和全拼搜索，比如输入 `txy` 就能打开「腾讯云」
- 新增：可以给网址设置自定义搜索关键词，编辑窗口新增「关键词」输入框
- 新增：命令行支持 `--import … -k "关键词"`、`--keywords`、`--sync-keywords`
- 打开管理器时，自动给已有入口补写拼音和关键词

### v1.0.0
- 第一版：Spotlight 快速打开常用网址、自动抓取网站图标、图形化管理器、命令行批量导入
