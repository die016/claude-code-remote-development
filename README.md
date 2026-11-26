# Claude Code 远程开发三条路线怎么选：官方 Remote Control 有哪些硬门槛？自建服务器要什么配置？SixtyNet 全套餐价格（附对比表）

Claude Code 远程开发现在有三条路。官方 Remote Control 把本地会话延伸到手机、浏览器或另一台电脑，执行仍留在你自己的机器上；cc-remote 这类工具把模型放到远端、文件和命令留在本机，中间用一条 ssh 串起来；云端会话由 Anthropic 在自己的基础设施上运行，终端只负责发消息和收结果。

多数人先试官方 Remote Control，订阅里已经包含，不用额外买机器。但它有三类配置直接不支持：用 API 密钥计费的、走 Amazon Bedrock / Google Cloud Agent Platform / Microsoft Foundry 的、把 `ANTHROPIC_BASE_URL` 指向 LLM gateway 或代理的。这些团队想要远程，只能自己准备一台常驻服务器，把 Claude Code 装上去。

SixtyNet 在这里的作用就是那台服务器。它是一家 VPS 商家，官网在售的套餐集中在洛杉矶和尔湾，配置从 2 核 2G 到 16 核 16G，年缴价 $200 起。跑 cc-remote 那种“模型在远端、工具在本机”的结构，2 核 2G 够用；要把仓库、构建和测试整体搬到服务器上，再按项目体量往上加。

> **选购速览**
> 只做 Claude Code 远程开发、代码和命令仍在本机跑：LAX-STARTER，2 核 2G / 40G NVMe / 5TB 流量，年缴 **$200**（原价 $240）。够跑一个常驻的 `claude` 进程和几条 ssh 会话。
> 要把开发环境整体放上去：LAX-MICRO，4 核 4G / 80G / 10TB，**$400/年**。
> 仓库大、依赖多：LAX-Storage-500G，4 核 4G，硬盘 300G + 200G RAID10，同样 **$400/年**。
> 👉 [查看 SixtyNet 当前套餐与年缴价](https://sixtynet.net/aff.php?aff=39)

## SixtyNet 全部套餐对比

下面 12 个套餐是官网价格页当前展示的全部在售配置。价格是年缴价，括号里是划线原价，年缴比原价省 13% 到 17%。

| 套餐 | CPU / 内存 / 硬盘 | 流量与网络 | 年缴价（原价） | 购买 |
| --- | --- | --- | --- | --- |
| LAX-STARTER | 2 核 / 2G / 40G NVMe | 5TB，2G 带宽，DDoS 保护 | **$200**（$240） | [ 选择此套餐](https://sixtynet.net/aff.php?aff=39) |
| LAX-MICRO | 4 核 / 4G / 80G NVMe | 10TB，4G 带宽，DDoS 保护 | **$400**（$480） | [ 选择此套餐](https://sixtynet.net/aff.php?aff=39) |
| LAX-MEDIUM | 8 核 / 8G / 160G NVMe | 20TB，10G 带宽，DDoS 保护 | **$800**（$960） | [ 选择此套餐](https://sixtynet.net/aff.php?aff=39) |
| LAX-LARGE | 8 核 / 16G / 320G NVMe | 40TB，10G 带宽，DDoS 保护 | **$1,600**（$1,920） | [ 选择此套餐](https://sixtynet.net/aff.php?aff=39) |
| LAX-Storage-500G | 4 核 / 4G / 300G + 200G RAID10 | 10TB，10G 带宽，DDoS 保护 | **$400**（$480） | [ 选择此套餐](https://sixtynet.net/aff.php?aff=39) |
| Residential-STARTER | 2 核 / 2G / 40G NVMe | 5TB，2G 带宽，住宅 IP | **$260**（$300） | [ 选择此套餐](https://sixtynet.net/aff.php?aff=39) |
| Residential-MICRO | 4 核 / 4G / 80G NVMe | 10TB，4G 带宽，住宅 IP | **$460**（$540） | [ 选择此套餐](https://sixtynet.net/aff.php?aff=39) |
| Residential-MEDIUM | 8 核 / 8G / 160G NVMe | 20TB，10G 带宽，住宅 IP | **$860**（$1,020） | [ 选择此套餐](https://sixtynet.net/aff.php?aff=39) |
| Residential-LARGE | 16 核 / 16G / 320G NVMe | 40TB，10G 带宽，住宅 IP | **$1,660**（$1,980） | [ 选择此套餐](https://sixtynet.net/aff.php?aff=39) |
| IRVINE-PRO-STARTER | 2 核 / 2G / 40G NVMe | 5TB，2G 带宽，AS9929，住宅 IP | **$350**（$420） | [ 选择此套餐](https://sixtynet.net/aff.php?aff=39) |
| IRVINE-PRO-MICRO | 4 核 / 4G / 80G NVMe | 10TB，4G 带宽，AS9929，住宅 IP | **$550**（$660） | [ 选择此套餐](https://sixtynet.net/aff.php?aff=39) |
| Los Angeles China Unicom-Premium | 页面未标注 CPU / 内存 / 硬盘 | 100M 基础网络，3X 突发，95 计费，AS9929 | **$2,500**（$3,000） | [ 选择此套餐](https://sixtynet.net/aff.php?aff=39) |

官网价格页还列了一档 8 核 8G、700G + 300G RAID10、15TB 流量的存储型配置，页面上没有标出套餐名和价格，需要的话以官网页面为准。

三条和远程开发直接相关的限制写在产品说明里：Residential 全系不开放 80 和 443 端口；IRVINE-PRO 拒绝所有外部探测和扫描，只有加入白名单或做端口转发的设备才能访问，退款也只退到网站余额；LAX-Storage-500G 和 LAX-MICRO 同价，区别全在硬盘上。

## 先搞清楚你要的是哪种远程

三条路线最实际的区别是代码在哪台机器上跑。

| 路线 | 代码和命令在哪执行 | 模型与会话在哪 | 前提 | 适合谁 |
| --- | --- | --- | --- | --- |
| 官方 Remote Control | 你的本机 | 模型走 Anthropic API，会话记录存 Anthropic 服务器 | Pro / Max / Ultra / Team / Enterprise 订阅，claude.ai 登录 | 想从手机或另一台电脑接着用同一个本地会话 |
| cc-remote + 自建服务器 | 你的本机 | 模型、system prompt、会话在服务器 | 一台能免密 ssh 的服务器，上面有已登录的 `claude` | 用 API 网关、Bedrock，或要把模型调用固定在某个环境 |
| 直接在服务器上跑 `claude` | 服务器 | 服务器 | 同上，服务器还要装好开发环境 | 想让仓库和构建都待在同一台固定机器上 |
| 云端会话 | Anthropic 管理的基础设施 | 云端 | claude.ai 订阅 | 临时起一个长任务 |

官方路线的门槛要逐条看：

- 订阅范围是 Pro、Max、Ultra、Team、Enterprise，**不支持 API 密钥**。Team 和 Enterprise 要 Owner 先在 Claude Code 管理员设置里打开 Remote Control 开关。
- 企业用自定义角色管权限时，角色必须同时授予 cloud sessions 和 Claude Code remote control 两项权限，缺一项启动就报 `Remote Control is disabled by your organization's policy`。
- Amazon Bedrock、Google Cloud 的 Agent Platform、Microsoft Foundry 三种接入都不可用。
- `ANTHROPIC_BASE_URL` 指向 `api.anthropic.com` 以外的主机不可用，得先取消这个变量。
- 通过企业 Claude apps gateway 登录不可用。
- 设了 `CLAUDE_CODE_DISABLE_NONESSENTIAL_TRAFFIC` 或 `CLAUDE_CODE_DISABLE_FEATURE_FLAGS` 就不可用，不管写在 shell 里还是 `settings.json` 的 `env` 块里，都要取消。只设 `DISABLE_TELEMETRY` 或 `DO_NOT_TRACK` 仍可用，但如果组织要求 Trusted Devices，需要 Claude Code v2.1.283 或更高，Desktop 应用要 v2.1.304 或更高。

头两条筛掉没订阅的人，后三条筛掉自建模型接入的团队。后三条没有绕法，只能换路线。

cc-remote 的分工是这样的：本机跑 Read、Write、Edit、NotebookEdit、Bash（Windows 上是 PowerShell）、Glob、Grep，加上 ACP 客户端带来的 MCP 服务器、本地 Claude Code 配置里的 MCP、你的 `CLAUDE.md`、git status 和环境；服务器跑模型调用、system prompt、会话，以及 web search、subagents、skills 和服务器自己的设置与 MCP。**服务器上只需要 `claude`，本机完全不用装。**

## 官方 Remote Control 的几个容易踩的点

**会话记录存在 Anthropic 服务器上。** 本地会话只发出站 HTTPS，不在你机器上开入站端口，执行和文件系统访问也留在本机，但消息、Claude 的回复和工具活动会存到 Anthropic 服务器，用来做多设备同步和断线重连。启用了零数据保留（ZDR）或应用了 HIPAA 配置的组织根本没法开启 Remote Control。对这两类组织，自建是唯一可行的路。

如果你的团队正好卡在这条上，👉 [自建一台常驻服务器更省事，SixtyNet 的 LAX-STARTER 年缴 $200](https://sixtynet.net/aff.php?aff=39)。

**设备要注册，18 小时后要生物识别。** 每个用来做 Remote Control 的浏览器、手机或桌面应用都注册自己的凭证；登录超过 18 小时，下一次交互会出现一次 Face ID、Touch ID、Windows Hello 或通行密钥提示。没注册的设备看不到也控制不了会话，那台设备上的普通 Claude 聊天不受影响。终端侧在登录 CLI 时自动拿到凭证，没有单独的注册步骤。

**自动连接没法靠仓库配置打开。** `remoteControlAtStartup` 要设在 `~/.claude/settings.json` 或托管设置里。`.claude/settings.json`、`.claude/settings.local.json` 这类项目或本地设置只认 `false`，会忽略 `true`，所以签进仓库的文件替所有人开不了这个功能。开启之后每个交互式 Claude Code 进程各注册一个远程会话，想单进程多并发得用服务器模式。

**并发默认 32，`same-dir` 会撞。** `--capacity` 默认 32 个并发会话。`--spawn same-dir` 下所有会话共用一个工作目录，改同一个文件会冲突；`--spawn worktree` 给每个按需创建的会话单独开一个 git worktree，需要 git 仓库或 `WorktreeCreate` hook；`--spawn session` 只服务一个会话，启动后不能再改。

**版本门槛是分散的。** `--continue` 和 `--session-id` 要 v2.1.200+，`--chrome` / `--no-chrome` 要 v2.1.273+，`--debug` 要 v2.1.282+，`--settings <file>` 要 v2.1.321+；`--sandbox` / `--no-sandbox` 在 v2.1.300 里已经移除，传进去会直接报错退出。升级时对着你要用的那个功能查，别当成一个统一的“最新版”。

## 自建一台远程开发机要满足什么

cc-remote 的前置条件不多，缺一条就跑不起来：

- `ssh devbox` 能免密登录，用密钥，端口、用户和跳板机写进 `~/.ssh/config`
- 服务器上的 `claude` 已登录，Claude Code 2.1.248 或更高，POSIX 登录 shell
- 本机装 Bun 用来编译，编出来的二进制没有依赖，macOS、Linux、Windows 都能跑，Windows 需要 Win10 起自带的 OpenSSH 客户端
- 服务器上除了 `claude` 不装别的东西

四条限制在项目文档里写得很直白：

- 项目的 `.claude/` 目录（commands、skills、agents、settings）不会发到服务器，服务器自己的用户级设置、skills 和 MCP 仍然生效
- 文件 checkpoint 和 rewind 记录在服务器上，看不到你本地的改动
- 从客户端桥接的 MCP 服务器只暴露工具，不含 resources 和 prompts
- LSP、Monitor 和 worktree 工具被关闭

权限行为会直接影响干活节奏。Read、Glob、Grep 从不询问；“Accept edits” 批准会话目录内的 Write、Edit、NotebookEdit；Bash 弹权限时给的是命令前缀，比如 `npm test:*`，而不是整个 Bash。含 `;`、`&`、`|`、重定向、`$(…)`、反引号或换行的命令永远不会自动批准。跑测试、起服务这类长命令会频繁弹窗，得有人在客户端上点。

断线这块，cc-remote 默认让所有会话共用一条 ssh 连接（ControlMaster，保持 10 分钟），每个连接带 `ServerAliveInterval=15` 和 `ServerAliveCountMax=3`，链路死掉大约一分钟就失败，不会一直挂着。官方 Remote Control 的处理方式不一样，笔记本休眠或网络断开后，机器恢复在线会自动重连。

## SixtyNet 这些套餐怎么挑

Claude Code 本身不吃多少 CPU。cc-remote 的结构里，服务器侧跑的是 `claude` 进程、会话和 web search，文件读写与 shell 命令都在你自己的机器上执行，2 核 2G 的 LAX-STARTER 跑一个常驻进程绰绰有余，$200/年。

要往上加的情况有三种。

**把整个开发环境搬到服务器上。** 仓库 clone 在服务器、构建和测试也在服务器跑，CPU 和内存就跟着项目走了。Node 项目用 4 核 4G 的 LAX-MICRO（$400/年）比较稳，同时开几个服务和编译器就上到 8 核 8G 的 LAX-MEDIUM（$800/年）。

**要存储。** LAX-Storage-500G 是 4 核 4G，硬盘 300G + 200G RAID10，流量 10TB，价格和 LAX-MICRO 一样是 $400/年。仓库大、依赖多、还要留构建产物，多出来的 400G 比多两个核有用。

**线路和 IP 类型。** Residential 和 IRVINE-PRO 两个系列给的是住宅 IP，价格因此高出一截：Residential-STARTER 2 核 2G 要 $260/年，IRVINE-PRO-STARTER 要 $350/年。做远程开发用不上住宅 IP 的属性，这部分钱等于白花。这两个系列还有两条实际影响：

- Residential 全系不开放 80 和 443 端口。ssh 走 22，不受影响；但你没法在服务器上起一个 dev server 给外部预览。
- IRVINE-PRO 拒绝所有外部探测和扫描，访问受限，除非你配好白名单或做端口转发，退款也只退到网站余额。买之前先确认自己进得去。

做 Claude Code 远程开发，LAX 系列是更合理的选择：价格低一档，带 DDoS 保护，端口没有住宅 IP 那套限制。Unicom-Premium 那档 $2,500/年，给的是 AS9929 线路、免费 BGP session、100M 基础网络和 95 计费，面向要接国内联通精品线路的场景，一台跑 Claude Code 的开发机用不到这些。

👉 [用年缴方案开通 LAX-STARTER](https://sixtynet.net/aff.php?aff=39)

## 常见问题

### 官方 Remote Control 支持 API 密钥吗？

不支持。只在 Pro、Max、Ultra、Team、Enterprise 订阅里可用，必须走 claude.ai 登录。用 API 密钥计费的团队只能选自建或云端会话。

### 能用 Amazon Bedrock 或 Google Cloud 吗？

不能。Bedrock、Google Cloud 的 Agent Platform、Microsoft Foundry 三种配置下 Remote Control 都不可用；把 `ANTHROPIC_BASE_URL` 指向 LLM gateway 或代理时同样不可用。

### 自建的服务器上要装什么？

按 cc-remote 的文档，只需要一个已登录的 `claude`，Claude Code 2.1.248 或更高，POSIX 登录 shell。文件读写、shell 命令、MCP 服务器都在你自己的机器上跑，服务器不装别的东西。

### 断线了会怎样？

cc-remote 默认所有会话共用一条 ssh 连接，死链大约一分钟失败，不会无限挂起；官方 Remote Control 在机器恢复在线后自动重连。

### 多个会话会互相干扰吗？

官方 Remote Control 的 `--spawn same-dir` 下多会话共用当前目录，改同一个文件会冲突；换成 `--spawn worktree` 后每个会话有独立的 git worktree，需要 git 仓库或 `WorktreeCreate` hook。`--capacity` 默认 32 个并发会话。

## 按你的情况选一条路

只用官方订阅、能走 claude.ai 登录、代码就在本机 → 直接用 Remote Control，不用买机器。

用 API 密钥或自定义网关、走 Bedrock 这类接入，或者要把执行环境固定在一台服务器上 → 自建。SixtyNet 的 LAX 系列按项目体量选：代码在本机跑就 LAX-STARTER，整套环境上服务器就 LAX-MICRO 起步，存储吃紧换 LAX-Storage-500G。

只是临时起一个长任务、不想管机器 → 云端会话。

下单前确认两件事。一是计费周期，价格页上的 $200 是**年缴价**，一次付清，不是月付；括号里的原价和 13% 到 17% 的折扣都按年缴计算。二是套餐的端口和访问限制能不能对得上你的用法，Residential 系列不开 80/443，IRVINE-PRO 要先配白名单才能连。

👉 [查看 SixtyNet 全部套餐与当前年缴价](https://sixtynet.net/aff.php?aff=39)
