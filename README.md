# Codex CLI 简体中文汉化版（Windows x64）

给习惯用中文的 Windows 用户：在 PowerShell 里运行 `codex`，用简体中文查看终端菜单、设置与操作提示。这是基于 [OpenAI Codex CLI](https://github.com/openai/codex) 官方源码构建的社区汉化版，**不是 OpenAI 官方发行版，也不适用于 Codex 桌面应用**。

[下载与版本说明](https://github.com/youshiyinian/codex/releases) · [构建记录](https://github.com/youshiyinian/codex/actions/workflows/build-zh.yml)

## 汉化范围

- 翻译终端界面的常用菜单、设置说明和提示，包括 Fast Mode 与 Daybreak 的部分界面文案。
- 保留 `/help`、`/diff` 等命令的原用法。汉化范围是 CLI 界面，不改变模型回复的语言设置。
- 上游更新后，改过的英文文案可能暂时无法匹配，仍会显示英文。每个 Release 都会说明未匹配条数，并附上 `apply-report.txt`，方便查看具体条目。

## 安装

需要 **Windows x64、PowerShell 7 和带 npm 的 Node.js**。先退出正在运行的 Codex，再打开 PowerShell 7。

下载并查看项目的 [安装脚本](scripts/codex-update.ps1)，确认后在脚本所在目录运行：

```powershell
.\codex-update.ps1
```

脚本会通过 npm 安装与汉化包匹配的官方 `@openai/codex`，备份同版本的官方 `codex.exe`，再替换为汉化版。Release 提供 SHA256 时，脚本会校验下载的 ZIP。安装还会向 PowerShell 配置写入 `codex-update` 命令；如果 `codex` 指向别的安装，脚本会尝试把 npm 的全局命令目录移到用户 PATH 前面。

安装完成后，**重新打开 PowerShell 7**，运行 `codex --version` 确认版本，再运行 `codex` 查看界面。如果启动的仍是英文版，可用 `Get-Command codex -All` 检查实际运行的是哪一份。

## 更新与恢复英文版

```powershell
codex-update            # 安装最新发布的汉化版
codex-update -Force     # 即使版本相同也重新安装
codex-update -Restore   # 从备份恢复官方英文版；没有备份时通过 npm 重装官方包
```

如果手动用 npm 更新了官方包，界面可能变回英文。重新运行 `codex-update` 即可安装当前已发布的汉化版；它不一定与上游最新版本同步。

## 发布节奏与贡献翻译

[GitHub Actions](.github/workflows/build-zh.yml) 配置为每 6 小时检查一次官方正式版，发现尚未发布的版本时才构建 Windows 版。定时任务可能延迟，是否可用请以 [Releases](https://github.com/youshiyinian/codex/releases) 为准。

`zh-cn` 分支维护汉化工具和 [翻译表](i18n/zh-CN/)，构建时才拉取对应版本的官方源码。要本地试译，把下面的示例标签换成目标 Release 标注的官方标签：

```bash
git clone --depth 1 --branch rust-v0.177.3 https://github.com/openai/codex.git upstream
python i18n/apply.py upstream
```

遇到漏译或措辞不自然，可以在有明确英文原文时更新对应的翻译表；[反馈问题](https://github.com/youshiyinian/codex/issues)时附上 `codex --version`、所在界面和英文原文，便于定位。
