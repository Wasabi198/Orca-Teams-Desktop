# Orca Teams Desktop

**v0.2.1-preview**　按项目管理 Orca Bot、群聊和工作区。可以跨项目共享助手、指定项目秘书、通过模板建组，以及离线导入已审核的 Bot。

An independent Windows customization for Orca 1.4.310. This source preview adds project groups, shared assistants, role templates and recent activity times. Build it locally using your own installation.

[下载本版源码](https://github.com/Wasabi198/Orca-Teams-Desktop/archive/refs/tags/v0.2.1-preview.zip) · [MIT 许可](LICENSE) · [上游声明](NOTICE.md) · [验证记录](docs/verification.md) · [离线导入](docs/import-bots.md)

## 选择性继承与单文件包

- 项目「···」→「新建 Bot」→「继承自」。默认「无」，也可选择已有 Bot，再逐项勾选职责、经验、技能、头像、模型或聊天记录。
- 右键成员可直接复制，或导出一个 `.orcateam` 文件。点「新增 Bot」或「新增小组」添加内容。右键本机群聊可直接导出小组包。
- 将文件拖到 Teams 主窗口或指定项目标题，也可点「包」选择文件，核对明细后安装。聊天以只读文字存档提供。**包体未加密**，请先检查脚本、私密信息和旧项目规则。

[操作说明、支持格式与安装限制](docs/team-pack.md)

## 从 0.1.5 升级

- Bot 和群聊显示与原生侧栏一致的最近活动时间。
- 本地编译的 `Start-Teams.exe` 在后台完成启动检查。桌面程序正常显示，启动脚本不再另外打开控制台。
- 系统禁用通知时保留应用内未读标记。改进 OpenCode 命令查找，新增分类诊断和通知分发测试。
- 根目录只生成一个 Teams 启动器。测试、官方对照和检查模式统一通过 `scripts\Start-Teams.cmd` 使用。

升级前退出正在使用的客户端并备份资料。已用 Git 克隆的用户可先检查本地修改，在项目目录运行 `git pull --ff-only`，再按下方步骤重新构建。旧版桌面和本地绑定不随源码下载分发。

## 首次安装与试用

1. 准备 Windows x64、[官方 Orca 1.4.310](https://github.com/stablyai/orca/releases/tag/v1.4.310)、Python 3.12、Node.js 22 和 Windows PowerShell 5.1。官方程序须安装在 `%LOCALAPPDATA%\Programs\orca`。构建盘至少预留 1.2 GiB。使用 Codex 时需要可用的本机 Codex 和登录状态。
2. 保存工作并退出 Orca。可解压本页的源码 ZIP，在解压目录打开 PowerShell，跳过前两行 Git 命令。也可安装 Git 后执行全部命令。

```powershell
git clone https://github.com/Wasabi198/Orca-Teams-Desktop.git
Set-Location Orca-Teams-Desktop
python -B scripts/build.py --check
python -B scripts/build.py
.\scripts\Start-Teams.cmd --test --check
.\scripts\Start-Teams.cmd --test
```

3. 首次试用使用独立的 Orca 测试资料。启用 Bots 后，在「项目与团队」旁点加号添加项目。测试资料与系统账号、Git 环境并非完全隔离，请先用非敏感项目试用。需要使用既有团队时，请退出测试客户端，再按下节绑定。

> 本仓库只发布定制源码、测试和文档。启动器需要本地编译。上游版本或文件指纹变化可能导致构建检查失败，请勿跳过检查。

## 日常入口

在资源管理器中双击 `Start-Teams.exe`。启动器直接打开定制桌面，后台完成环境检查并收集诊断分类。启动失败会显示简短的中文提示。请勿把入口单独移出目录，可为它创建快捷方式。

根目录只提供这一个入口。旧版运行时，请先保存工作并从托盘退出。原有官方安装和独立测试资料保持不变。

新安装请用 UTF-8 将现有团队根目录的 Windows 绝对路径单独写入 `.local/shared-profile.txt`，不要加引号。该目录应已包含 `profile/bots`、`home/.orca`、`Roaming`、`Local` 和 `temp`。本机绑定保存在 Git 之外。找不到对应目录时日常启动停止，避免误开新的空资料。启动器使用 Windows 自带的 PowerShell 5.1。

[诊断脚本](scripts/Start-Teams.cmd) 保存在 scripts 目录。使用 `.\scripts\Start-Teams.cmd --check` 检查绑定和启动条件，EXE 使用 `--check` 时只返回退出码。33 表示桌面占用，34 表示旧定制版未退出，35 表示资料缺失。开发测试可通过脚本参数 `--test` 使用独立测试资料，`--official` 用于与官方程序对照。请勿同时打开共用同一套资料的客户端。

启动器会先查找 PATH 中可用的 codex.exe，找不到时从当前用户已安装的 Codex 桌面包解析 CLI 路径，随进程传给 Orca。无需另装一份 CLI，不改系统 PATH。检查模式显示命令是否可发现，实际登录和会话状态需进入 Orca 验证。

### 无控制台启动与日志

[图形启动器](scripts/QuietLauncher.cs) 以 Windows GUI 子系统运行。它启动隐藏的 PowerShell 执行原有资料校验和进程保护，在客户端运行期间保留一个接收输出的后台进程。只有 Orca 主程序会正常显示。Orca 内部用户主动启动的终端、插件或其他程序自行创建的窗口不受此设置影响。

`.local/logs/` 下的 custom.log 只保留 UTC 时间、启动与退出码，以及网络解析、通知失败等固定诊断类别。同一类别每分钟最多一次，约 256 KiB 时滚动保留一份旧日志。不会把原始输出、聊天内容、账号资料或启动参数写入这些文件。日志目录未纳入 Git。

### Windows 通知与命令检测

定制版启动时通过 Windows 通知接口读取当前用户和应用的授权状态。系统明确禁用时，任务提醒沿用 Orca 的未读记录并跳过系统弹窗。没有修改 Windows 开关。授权状态未知时保留原来的分发路径。Windows 设置有变动后需要重启定制版重新读取。使用 `.\scripts\Start-Teams.cmd --check` 可查看本次检测结果。

如果用户目录下 `.local/bin/opencode.exe` 是内容恰为 `Not Found` 的失败下载，而 `.opencode/bin/opencode.exe` 有 Windows 可执行文件头，启动器会优先选择后者。已有其他可用命令路径时不干预。该检查只处理命令发现，不能代替对来源和签名的验证。修正仅在客户端进程内生效。

## 定制侧栏

成员与群聊行右侧同步显示原生侧栏的相对时间，例如「15小时」。时间随原生行刷新，原生没有时间时留空。该时间表示 Orca 选中的会话活动，未必是最后一条由助手发出的消息。定制侧栏不为此读取聊天记录，也不添加轮询。

项目列表沿用 Orca 的 Bot 头像和群成员拼图。头像跟随原生名单更新，公共助手和跨项目共享行沿用同一来源。秘书职责另显示在名字旁。

1. 打开 Bots 功能。用「项目与团队」旁的加号添加 Orca 项目。右上方「原生」可切回原有侧栏，需要时再切回「项目视图」。
2. 项目右侧点「···」，选择「批量归类已有团队」。先输入团队名前缀，再勾选筛选结果。选择批量移入，或保留原归属并共享。群聊作为独立的一项，可与成员一起勾选。
3. 拖到项目标题可改变分类，按住 Ctrl 拖动保留原归属。右键成员可多选项目。共享成员会显示在两个项目和公共助手下。所有引用打开同一份聊天。重命名仅影响本机显示。
4. 从项目菜单选择「从模板建组」。默认包含 11 岗。每行用竖线分隔岗位和职责，改名保存可建立自定义模板。预览名单，核对项目与前缀，再确认建组。只在匹配的本机项目上创建 Codex Bot，可选建立群聊和安装岗位技能。重名会中止。遇到中断，保留同一项目、前缀和岗位重新执行，程序会核对本机记录，跳过可确认的既有成员。
5. 在项目菜单指定项目秘书。点顶部「总秘书」可指定本机 Bot 或新建一个。汇总只读取当前侧栏状态。给总秘书的草稿含各项目计数，给项目秘书的草稿只含对应项目和亲自输入的需求。打开前请保存原有草稿。由使用者在原生聊天里发送。

分类或共享不变更 Orca 的项目权限、群聊成员、磁盘目录或长期记忆。需要独立记忆时请分别创建成员。侧栏分类、模板、创建回执和折叠状态保存在当前客户端本地。分组数据不会同步到 GitHub。跨设备同步和无人值守派单没有启用。

## 离线导入已审核的 Bot

维护人员可用 [离线导入脚本](scripts/import_bots.py) 把已整理的 Codex 资料添加到已绑定的本地文件夹项目。适用范围、清单格式和回退步骤见[导入说明](docs/import-bots.md)。请先退出 Orca。脚本不接受整份用户配置或未经筛选的压缩包。

## 本地构建与回归测试

图形启动器使用 Windows 64 位 .NET Framework 自带的 csc.exe 本地编译。编译器可用时，完整组装会生成 `Start-Teams.exe`。缺少编译器时，可用诊断脚本启动。已有桌面可单独运行 `python -B scripts/build_quiet.py` 生成入口。

本机需已安装 Windows 版 Orca 1.4.310、Python 3.12、Node 22 和系统自带的 Windows PowerShell 5.1。测试需要 Chrome 或 Edge。请保留至少 1.2 GiB 空间用于生成副本，日常使用和构建其他大型工程需另留余量。

```powershell
python -B scripts/build.py --check
python -B scripts/build.py
.\scripts\Start-Teams.cmd --test --check
python -B test/import_bots.py
python -B test/launcher.py
python -B test/dispatch.py
python -B test/runtime_diagnostics.py
python -B test/quiet.py --electron
node --test test/*.test.mjs
python -B test/screen.py
python -B test/renderer.py
python -B test/desktop.py
```

[组装脚本](scripts/build.py)检查本机安装及渲染和通知模块的 SHA-256 指纹，将运行文件部署到本地 .local/desktop-v021，在副本内扩展渲染层、增加系统通知状态检查，并同步生成 ASAR 文件清单和分块哈希。存在旧副本时，校验一致的静态文件在两版之间用 NTFS 硬链接共享，不能就地编辑这些文件。独立保存四个有改动的包文件，旧版仍可保留。不会覆盖原版，不包含自动升级配置。此版本依赖指定构建的内部接口。上游改变后应重新确认入口、项目绑定、文件接口和权限并复测。不要在桌面副本运行中重新组装。

如需临时指定其他团队，请先保存工作、备份资料并完全退出两版 Orca。可以在明确指定资料根路径后运行 `.\scripts\Start-Teams.cmd --existing "<资料根目录>"`。此选项要求已有 profile、home/.orca、Roaming、Local 和 temp，使用原有资料，应用可能写入正常使用状态。独立试用不需要这个选项。

## 贡献与隐私

欢迎用虚构项目提交复现步骤、修复和测试。请注明 Windows 架构、Orca 版本及使用的入口。提交前检查暂存区，排除账号、个人路径、密钥、聊天、技能资料、运行日志和 `.local` 下的产物。

如需回到官方界面，先退出定制版，再使用 `.\scripts\Start-Teams.cmd --official` 打开已绑定团队。直接启动官方客户端会使用它的默认资料路径。切换界面不会撤销已写入团队资料的更改。
