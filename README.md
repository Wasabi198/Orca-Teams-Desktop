# Orca Teams Desktop

**按项目管理 Orca 的 Bot、群聊和工作区。** 在项目之间共享同一个助手，为不同项目分别指定秘书，或从岗位模板创建团队。

An unofficial Windows customization for Orca 1.4.310. Organize bots and group chats by project, share assistants across projects, and assign project coordinators. Build locally from your own installation.

[MIT 许可](LICENSE) · [上游与版权](NOTICE.md) · [验证范围](docs/verification.md) · [离线导入](docs/import-bots.md)

## 快速开始

首个公开预览版基于 Orca Teams 0.1.5，附带离线 Bot 导入工具。仅支持 Windows x64 上经过校验的 [Orca 1.4.310](https://github.com/stablyai/orca/releases/tag/v1.4.310)。仓库不含 Orca 安装包、账号资料或已创建的 Bot。

1. 安装官方桌面端、Git、Python 3.12 和 Node.js 22。确认 Orca 安装目录为 `%LOCALAPPDATA%\Programs\orca`，构建盘至少预留 1.2 GiB。使用 Codex Bot 时还需在本机安装 Codex 并登录。
2. 保存工作并退出 Orca，在 Windows PowerShell 中依次运行以下命令。检查失败时请先核对原版版本和安装路径。

```powershell
git clone https://github.com/Wasabi198/Orca-Teams-Desktop.git
Set-Location Orca-Teams-Desktop
python -B scripts/build.py --check
python -B scripts/build.py
.\Start-Test.cmd --check
.\Start-Test.cmd
```

3. 首次试用建议使用独立测试入口。在 Orca 内启用 Bots 后，点击「项目与团队」右侧的加号添加项目。要沿用原有团队，请先退出测试版，备份资料，再按照下节绑定。

> **兼容性提醒**　构建工具依赖指定版本内部接口。上游版本或文件指纹变化时会中止。试用时请使用非敏感项目，尤其在导入前核对所有技能文件及权限。

## 日常入口

| 入口 | 资料 | 侧栏 |
| --- | --- | --- |
| [Start-Teams.cmd](Start-Teams.cmd) | 已绑定团队 | 定制项目分类 |
| [Start-Official.cmd](Start-Official.cmd) | 同一套团队 | 官方原生 |
| [Start-Test.cmd](Start-Test.cmd) | 独立的 .local/profile | 定制项目分类 |

切换前请先保存工作，并从托盘退出正在使用的 Orca。两个日常入口直接读取同一套本地资料，切换时不用复制。官方版不展示定制侧栏的分类。直接双击安装的官方程序或系统原有快捷方式仍使用其默认配置。其他目录中已有的项目和聊天保持独立，不会自动合并。测试入口仅隔离 Orca 资料，Git 和系统账号环境可能沿用电脑设置。

新安装请用 UTF-8 将现有团队根目录的 Windows 绝对路径单独写入 `.local/shared-profile.txt`，不要加引号。该目录应已包含 `profile/bots`、`home/.orca`、`Roaming`、`Local` 和 `temp`。本机绑定保存在 Git 之外。找不到对应目录时日常启动停止，避免误开新的空资料。仅需试用时可直接运行 Start-Test.cmd。启动器使用 Windows 自带的 PowerShell 5.1。

在各入口之后加 `--check` 可核对资料路径摘要和启动条件，不打开窗口。两个日常入口的 data 值应相同，测试入口应不同。摘要只用于核对路径。退出码 33 表示桌面占用或其他启动正在进行，34 表示旧定制版未退出，35 表示资料绑定缺失或目录不完整。

启动器会先查找 PATH 中可用的 codex.exe，找不到时从当前用户已安装的 Codex 桌面包解析 CLI 路径，随进程传给 Orca。无需另装一份 CLI，不改系统 PATH。检查模式显示命令是否可发现，实际登录和会话状态需进入 Orca 验证。

## 定制侧栏

项目列表沿用 Orca 的 Bot 头像和群成员拼图。头像跟随原生名单更新，公共助手和跨项目共享行沿用同一来源。秘书职责另显示在名字旁。

1. 打开 Bots 功能。用「项目与团队」旁的加号添加 Orca 项目。右上方「原生」可切回原有侧栏，需要时再切回「项目视图」。
2. 项目右侧点「···」，选择「批量归类已有团队」。先输入团队名前缀，再勾选筛选结果。选择批量移入，或保留原归属并共享。群聊作为独立的一项，可与成员一起勾选。
3. 拖到项目标题可改变分类，按住 Ctrl 拖动保留原归属。右键成员可多选项目。共享成员会显示在两个项目和公共助手下。所有引用打开同一份聊天。重命名仅影响本机显示。
4. 从项目菜单选择「从模板建组」。默认包含 11 岗。每行用竖线分隔岗位和职责，改名保存可建立自定义模板。预览名单，核对项目与前缀，再确认建组。只在匹配的本机项目上创建 Codex Bot，可选建立群聊和安装岗位技能。重名会中止。遇到中断，保留同一项目、前缀和岗位重新执行，程序会核对本机记录，跳过可确认的既有成员。
5. 在项目菜单指定项目秘书。点顶部「总秘书」可指定本机 Bot 或新建一个。汇总只读取当前侧栏状态。给总秘书的草稿含各项目计数，给项目秘书的草稿只含对应项目和亲自输入的需求。打开前请保存原有草稿。由使用者在原生聊天里发送。

分类或共享不变更 Orca 的项目权限、群聊成员、磁盘目录或长期记忆。需要独立记忆时请分别创建成员。侧栏分类、模板、创建回执和折叠状态保存在当前客户端本地。分组数据不会同步到 GitHub。跨设备同步和无人值守派单没有启用。

## 离线导入已审核的 Bot

维护人员可用 [离线导入脚本](scripts/import_bots.py) 把已整理的 Codex 资料添加到已绑定的本地文件夹项目。适用范围、清单格式和回退步骤见[导入说明](docs/import-bots.md)。请先退出 Orca。脚本不接受整份用户配置或未经筛选的压缩包。

## 构建与回归测试

本机需已安装 Windows 版 Orca 1.4.310、Python 3.12、Node 22 和系统自带的 Windows PowerShell 5.1。测试需要 Chrome 或 Edge。请保留至少 1.2 GiB 空间用于生成副本，日常使用和构建其他大型工程需另留余量。

```powershell
python -B scripts/build.py --check
python -B scripts/build.py
.\Start-Test.cmd --check
python -B test/launcher.py
python -B test/import_bots.py
powershell.exe -NoProfile -File test/desktop-guard.ps1
node --test test/core.test.mjs test/skills.test.mjs
python -B test/screen.py
python -B test/renderer.py
python -B test/desktop.py
```

[组装脚本](scripts/build.py)读取本机安装和三个渲染模块的 SHA-256 指纹，将运行文件部署到本地 .local/desktop-v015，在副本内扩展渲染层并同步生成 ASAR 文件清单和分块哈希。存在旧副本时，校验一致的静态文件在两版之间用 NTFS 硬链接共享，不能就地编辑这些文件。独立保存三个有改动的包文件，旧版仍可保留。不会覆盖原版，不包含自动升级配置。此版本依赖指定构建的内部接口。上游改变后应重新确认入口、项目绑定、文件接口和权限并复测。不要在桌面副本运行中重新组装。

如需临时指定其他团队，请先保存工作、备份资料并完全退出两版 Orca。可以在明确指定资料根路径后运行 `.\Start-Teams.cmd --existing "<资料根目录>"`。此选项要求已有 profile、home/.orca、Roaming、Local 和 temp，使用原有资料，应用可能写入正常使用状态。独立试用不需要这个选项。

## 贡献与隐私

欢迎提交复现步骤、修复和测试。请注明 Windows 架构、Orca 版本和启动入口，并用虚构项目复现问题。提交前检查暂存区，避免分享资料库、个人路径、密钥、聊天、技能内容或未脱敏的日志。请勿提交 `.local` 下的产物。此仓库没有自动上传本地资料的同步任务。

原版和定制版共用资料时，对同一团队进行的实际修改会保留。回退到官方界面前请退出定制版，再通过官方共用入口打开。使用独立测试资料可以避免改动正式团队。
