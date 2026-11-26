# tg2dc-bridge

将 Telegram 频道的新消息单向转发到 Discord Webhook 的 Python 工具。使用 Telethon 用户会话读取 Telegram，通过 aiohttp 发送 Discord 消息；每次运行完成一轮同步后退出，由 GitHub Actions 定时触发。

本文依据 [主程序](src/main.py)、[会话生成器](src/session_generator.py)、[配置](config.json)和 [Actions 工作流](.github/workflows/sync.yml)编写。

## 功能与边界

- 按频道保存消息 ID 游标，按从旧到新的顺序同步新增消息；支持多个来源逐个处理。
- 合并 Telegram 相册成员的正文，尝试读取锚点前后各 12 个消息 ID，补齐可能跨越游标的相册。
- 保留正文、隐藏链接和 Telegram 原文入口；无正文时可使用网页预览信息，再无内容则发送明确提示。
- 长正文拆分为多条消息，程序将每条文本限制在 1900 字符；附件仅随第一段发送。
- 默认单文件上限 8 MiB、每组附件合计上限 20 MiB，最多上传 10 个附件。下载失败、超限或受保护的附件会跳过并附上说明。
- Discord 拒绝带附件请求并返回 400 或 413 时，重试该段纯文本；429、服务端错误和网络异常有有限重试。
- 禁用 Discord 自动提及解析，避免正文中的提及触发通知。

不提供 Discord → Telegram 反向同步、历史全量导入、编辑/删除同步、常驻监听服务或管理界面。代码未实现测试套件、Docker 部署文件或通用历史补发命令。

## 同步流程

```text
GitHub Actions 定时 / 手动运行，或本地启动
  → 读取 config.json 与 data/state.json
  → 使用 Telegram StringSession 连接并检查授权
  → 逐个处理启用的来源
      → 读取环境变量中的 Discord Webhook
      → 解析 Telegram 频道，取得频道 ID
      → 首次建立游标，或读取游标之后的新消息
      → 相册分组与补齐 → 提取正文 → 下载合规附件
      → 分段发送 Discord → 保存该组消息游标
  → 保存状态并退出
  → Actions 提交、推送更新后的状态文件
```

单个来源失败后仍会处理其他来源，最后以失败状态结束。每组所有正文分段发送完成后才推进游标。状态通过临时文件替换写入，但远端发送与本地状态不是事务：中途失败或状态未成功持久化时，下次运行可能重复发送。

### 首次运行与现有状态

普通频道没有游标时，只记录当前最新消息 ID，不发送已有历史消息；下一次运行才同步新增内容。空频道初始化为 0。

仓库已包含实际运行后的 `data/state.json`，克隆或 Fork 会继承这些游标。新部署前应核对状态，避免误以为一定从零初始化。状态以 Telegram 频道 ID 为键，而不是以 Webhook 为键；同一频道配置多个目标会共享游标，不能据此实现可靠的一对多转发。

### 特定频道的一次性历史补发

主程序包含针对 `furryboringnews` 的固定修复逻辑，不是可配置的通用功能：

1. 当来源解析为该用户名且标记不存在或为假时，查找匹配 `Archive Number: 99` 的历史正文。
2. 先尝试三个搜索词，每次最多检查 150 条；未命中再检查最近 250 条。
3. 找到后补齐相册并发送，写入 `completed_replays.archive99_caption_replay_20261119_v1 = true`，同时将游标推进到当时频道最新消息，结束该来源本轮同步。
4. 找不到目标或目标没有可提取正文时失败，不发送无关帖子。

现有状态已记录补发完成。删除整个状态文件会清除此标记，可能再次触发补发，并跳过目标到当前最新消息之间的其他历史内容。

## 前置条件

- Python 3.12（仓库 Actions 使用的版本）与 pip。
- 能访问 Telegram 和 Discord 的网络环境。
- Telegram 用户账号，以及该账号可访问的目标频道。
- Telegram API ID、API Hash，可在 [Telegram 应用管理页面](https://my.telegram.org)申请。
- Discord 目标频道的 Webhook URL，以及创建或管理该 Webhook 的权限。
- 使用 Actions 时，需要允许工作流运行及向仓库写入状态文件。

依赖范围见 [requirements.txt](requirements.txt)：`Telethon>=1.40,<2.0`、`aiohttp>=3.10,<4.0`。使用用户会话，不需要 Telegram Bot Token 或 Discord Bot Token。

## 安装与生成会话

从仓库根目录执行：

```bash
git clone https://github.com/simontian2000/tg2dc-bridge.git
cd tg2dc-bridge
python -m venv .venv
```

激活虚拟环境：

```bash
# Linux / macOS
source .venv/bin/activate
```

```powershell
# Windows PowerShell
.\.venv\Scripts\Activate.ps1
```

安装依赖并生成会话：

```bash
python -m pip install -r requirements.txt
python -m src.session_generator
```

按提示输入 API ID、API Hash、带国家代码的手机号、验证码，以及启用两步验证时的密码。将输出的 SESSION 字符串保存为 `TELEGRAM_SESSION`。仅在可信的本地终端生成；不要将终端输出公开。

## 配置

### 环境变量 / GitHub Actions Secrets

| 名称 | 用途 |
| --- | --- |
| `TELEGRAM_API_ID` | Telegram API ID，必须可转换为整数 |
| `TELEGRAM_API_HASH` | Telegram API Hash |
| `TELEGRAM_SESSION` | 会话生成器输出的 StringSession |
| `DISCORD_WEBHOOK_CHIGUA` | 当前示例来源所用的 Discord Webhook URL |

Webhook 变量名由每个来源的 `webhook_secret` 指定，并非固定只能使用上述名称。值必须以 `https://discord.com/api/webhooks/` 开头，否则代码会拒绝。程序直接读取环境变量，**不会自动加载 `.env` 文件**。

### config.json

仓库当前配置：

```json
{
  "poll": {
    "max_messages_per_channel": 100,
    "initial_sync_last_n": 0,
    "max_file_mb": 8,
    "max_album_total_mb": 20
  },
  "sources": [
    {
      "name": "吃瓜bot",
      "telegram": "https://t.me/furryboringnews",
      "webhook_secret": "DISCORD_WEBHOOK_CHIGUA",
      "enabled": true
    }
  ]
}
```

| 字段 | 默认值 / 要求 | 实际行为 |
| --- | --- | --- |
| `poll.max_messages_per_channel` | 100 | 每轮每频道读取的新消息数量，至少为 1；相册补齐可能额外读取消息 |
| `poll.initial_sync_last_n` | 示例为 0 | **当前代码未读取，修改不会启用历史同步** |
| `poll.max_file_mb` | 8 | 单附件大小上限，按 1024² 字节换算 |
| `poll.max_album_total_mb` | 20 | 一组消息实际上传附件的总大小上限 |
| `sources` | 无则为空 | 来源数组；没有启用来源时直接退出 |
| `sources[].name` | 默认使用 telegram 字段 | Discord 显示名称和正文标题；建议保持简短 |
| `sources[].telegram` | 必填字符串 | 频道用户名、带 @ 的用户名、公开 t.me 链接或数字形式的引用 |
| `sources[].webhook_secret` | 必填 | 存放 Webhook URL 的环境变量名称 |
| `sources[].enabled` | true | 是否启用该来源，使用 JSON 布尔值 |

公开链接支持 `https://t.me/channel` 和 `https://t.me/s/channel` 的频道名提取。邀请链接不是受支持的配置入口；以 `+` 开头的邀请链接会被拒绝。数字引用虽会保留，但最终能否解析取决于 Telethon 会话，不能视为任意私有频道支持。

增加来源时，在 `sources` 中增加对象，并设置其对应环境变量。对于 Actions，**仅增加 Secret 不够**，还必须在工作流同步步骤的 `env` 下显式映射，例如：

```yaml
DISCORD_WEBHOOK_SECOND: ${{ secrets.DISCORD_WEBHOOK_SECOND }}
```

## 部署与运行

### GitHub Actions

1. 在自己的仓库中启用 Actions，核对 `config.json` 和继承的状态文件。
2. 在仓库的 Actions Secrets 中保存上述三个 Telegram 凭据和来源需要的 Webhook。
3. 核对 [.github/workflows/sync.yml](.github/workflows/sync.yml) 中的环境变量映射。
4. 确保工作流具有 `contents: write` 权限，且分支规则允许工作流推送状态。
5. 在 Actions 中选择 **Telegram to Discord Sync** 并手动运行，检查日志及目标频道。

工作流仅有定时与手动触发，没有 push 触发。定时表达式为 `2-59/5 * * * *`，即 UTC 每小时第 2、7、12……57 分钟安排一次运行；这不是实时转发保证。运行环境为 Ubuntu、Python 3.12，单次超时 15 分钟。

并发组为 `tg2dc-sync`，`cancel-in-progress: false`。保存状态步骤使用 `if: always()`，会尝试把状态提交为 `Update Telegram sync state [skip ci]` 并推送。同步步骤失败时仍可能已经成功转发部分频道，因此应同时检查同步日志与状态保存结果。

### 本地或服务器

将凭据安全地注入进程环境后，在仓库根目录运行：

```bash
python -m src.main
```

例如 Bash 可通过交互输入设置变量，避免把真实值写进命令历史：

```bash
read -r -p "Telegram API ID: " TELEGRAM_API_ID
read -r -s -p "Telegram API Hash: " TELEGRAM_API_HASH; echo
read -r -s -p "Telegram Session: " TELEGRAM_SESSION; echo
read -r -s -p "Discord Webhook: " DISCORD_WEBHOOK_CHIGUA; echo
export TELEGRAM_API_ID TELEGRAM_API_HASH TELEGRAM_SESSION DISCORD_WEBHOOK_CHIGUA
python -m src.main
```

这是单次同步命令。服务器持续运行需要自行安排 cron 或其他调度器，并防止任务重叠。保留可写的 `data/` 目录及状态文件；本地运行只保存文件，不会自动执行 Git 提交。不要让本地和 Actions 同时管理同一组来源及状态。

## 日常维护与排错

日志中的 `[BASELINE]` 表示建立首次游标，`[OK]` 表示没有新消息，`[ALBUM]` 表示相册重建信息，`[SENT]` 表示该组发送完成，`[WARN]` 与 `[ERROR]` 用于诊断。

| 现象 | 检查与处理 |
| --- | --- |
| 首次运行没有消息 | 普通频道首次只建立游标；发送新的 Telegram 消息后再次运行 |
| 缺少环境变量或 API ID 转换失败 | 检查变量拼写、Secrets 和工作流 env 映射，API ID 应为数字 |
| `Telegram session not authorized` | 在可信终端重新生成会话并更新 Secret |
| `Missing or invalid Discord webhook Secret` | 检查来源指定的变量是否存在、是否映射、URL 前缀是否符合要求 |
| 频道解析或访问失败 | 使用正确的公开用户名，确认登录账号具有访问权限，并检查网络 |
| 没有附件但有正文 | 检查保护标记、大小限制及下载日志；400/413 会触发纯文本回退 |
| 429 或网络失败 | 程序最多尝试 5 次，429 按响应等待且单次等待限制在 1–60 秒；持续失败需检查网络与目标服务 |
| 重复发送 | 检查上次是否部分发送后失败、状态是否丢失、Actions 的 git push 是否成功 |
| 消息积压 | 每轮默认最多读取 100 条新消息，后续运行继续；适当调整上限并注意 15 分钟工作流超时 |
| 状态提交被拒绝 | 检查仓库写权限、分支规则与远端更新冲突；先核对最新状态再恢复，避免覆盖游标 |
| Archive 99 补发失败 | 查看固定修复逻辑及状态标记；不要把删除状态当作一般修复方法 |

备份状态后再调整游标。降低游标可能重复发送历史内容，提高游标会跳过内容。代码不会自动修复损坏的 JSON；配置或状态格式错误需要人工修正。

## 安全注意事项

- `TELEGRAM_SESSION` 是敏感登录凭据，Webhook URL 也包含发送权限。不要放入 README、配置、提交、截图或公开日志。
- 泄露 Telegram 会话时，应在 Telegram 中撤销相关登录会话并重新生成；泄露 Webhook 时应删除或重建它，再更新 Secret。
- `.gitignore` 排除了 `.env`、会话文件和状态路径，但已跟踪文件不会因此停止跟踪。Actions 还会强制暂存状态；状态中的频道 ID、游标及补发标记会随仓库公开。
- 仅转发有权复制的内容，并考虑源频道与目标频道的受众差异。代码只针对消息的 `noforwards` 标记跳过附件，不能将其视为完整的内容权限控制。
- 附件先写入临时目录，再读入内存发送；总上传上限不等于严格的下载或内存使用上限。未知大小的文件可能下载后才被检查。
- Discord 自动提及解析已关闭，但正文仍是用户提供的内容；不要把转发内容当作可信指令。
- 依赖采用版本范围而非锁文件；升级后应以受控来源验证发送行为。

## 项目结构

```text
.github/workflows/sync.yml  定时执行与状态回写
src/main.py                消息读取、分组、转发及游标管理
src/session_generator.py   交互式生成 Telegram 用户会话
config.json                来源及附件/轮询参数
data/state.json            持久化游标与一次性补发标记
requirements.txt           Python 依赖范围
```

当前仓库未提供 LICENSE 文件；使用与再分发前请向维护者确认授权条款。
