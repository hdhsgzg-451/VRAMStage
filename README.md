# VRAMStage · 显存调度器

> 看清楚每块显卡、每个进程各占了多少显存；要腾地方的时候，一键让出，再一键拿回来。
> Windows 10/11，单文件 exe，免安装，不写注册表。

**English version: [VRAMStage-EN](https://github.com/hdhsgzg-451/VRAMStage-EN) — same exe, English UI and English manual.**

---

## 它是什么

一个看显存、管显存的小工具，专为「跑本地大模型 / 画图 / 游戏，显存总差那么一点」的场景写。

- **整卡显存**：总量 / 已用 / 可用 / 占用率 / 温度，每秒刷新一次，可切换看哪块卡。
- **每个进程的显存**：数据取自 Windows 性能计数器 `GPU Process Memory`，所以图形程序也能读到真实数字，不依赖 nvidia-smi。
- **让出显存**：单个进程或一次全部。优先调程序自己的卸载接口（比如 llama.cpp 的 `/models/unload`），没有接口才结束进程，结束前一定问一次。
- **一键恢复**：每次让出都会写一条 `.cmd` 恢复命令（含原始命令行与工作目录），点「恢复上次」就按原样拉起来。
- **清场**：开始干活前把浏览器、聊天软件这些占显存的先关掉；白名单与系统关键进程不动。
- **自定义列表**：把常用进程分组（如「AI 工具」「游戏」），不用每次都翻进程表。
- **自动优化 / 显卡分配**：把该走核显的丢给核显，把独显留给模型；写的是 Windows 自己的按程序图形首选项，重启后仍有效。
- **中英双语**：同一个 exe，设置里选「语言」即可切换，命令行输出也跟着变。

## 它不做什么（先说清楚）

Windows 上**不存在**「把显存里的数据整体搬到硬盘、再原样搬回去」这种东西：CUDA 没有这个接口，NVIDIA 也不给普通进程显存快照。所以这里的「暂存」是：

- **让出** = 让程序自己卸载模型，或者结束进程；
- **恢复** = 重新加载（实测 5～15 秒），不是位级还原。

任何声称能做到位级还原的工具，你要么遇到了驱动厂商的内部接口，要么遇到了营销。

## 快速开始

1. 下载 [release/VRAMStage.exe](release/VRAMStage.exe)，双击。免安装。
2. 顶部看「可用」还剩多少；中间进程表按显存排序，找出大户。
3. 选中它 → 右侧「释放选中」→ 确认。可用显存涨上来就好了。
4. 想拿回来 → 「恢复上次」。

完整图解教程：[VRAMStage 使用教程.pdf](VRAMStage%20使用教程.pdf)（35 页，17 张实机截图）。
纯文本说明：[使用说明.txt](使用说明.txt)（含命令行参数、四份 ini 的每一项、常见问题）。

## 命令行

```
VRAMStage.exe --list                列出进程与显存
VRAMStage.exe --plan                只算显存优化计划，不动手
VRAMStage.exe --release <pid>       让出指定进程
VRAMStage.exe --restore             恢复最近一次让出
VRAMStage.exe --sweep               清场（关掉非必要程序）
```

共 16 个参数，全部见 [使用说明.txt](使用说明.txt) 第 13 章。

## 从源码编译

不需要 Visual Studio，不需要 .NET SDK —— 只用 Windows 自带的 .NET Framework 4.x 编译器：

```bat
Build.cmd
```

等价于：

```
csc.exe /target:winexe /platform:anycpu /optimize+ /win32icon:app.ico ^
  /out:VRAMStage.exe /r:System.dll /r:System.Core.dll ^
  /r:System.Windows.Forms.dll /r:System.Drawing.dll /r:System.Management.dll ^
  VRAMStage.cs Lang.cs LangTable.cs
```

代码是 **C# 5** 写法（不用字符串插值、不用 `?.`），因为要能直接喂给系统自带的 csc.exe。

| 文件 | 作用 |
|---|---|
| `VRAMStage.cs` | 全部界面与逻辑（约 7600 行，单文件） |
| `Lang.cs` | 语言运行时：`Lang.T("中文")` / `Lang.F("…{0}…", x)` |
| `LangTable.cs` | 663 条中英对照表（由脚本生成，别手改） |
| `app.ico` | 图标 |

## 语言

- 界面右下「设置」→「语言：」选 中文 / English，或菜单「视图 → 界面语言」。
- 选择后程序会问一次要不要立刻重启；语言写进 `config.ini` 的 `lang=`，不重启下次打开也是新语言。
- 缺翻译时回落到中文原文，不会显示空白或键名。

## 运行时会生成哪些文件

都在 exe 同目录，删掉不影响使用（会重新生成）：

```
config.ini      设置          groups.ini     自定义列表
pins.ini        显卡分配      whitelist.ini  清场白名单
logs\           日志          staging\       恢复命令（.cmd）与记录
```

## 已知限制

- 温度 / 占用率只有 NVIDIA（走 nvidia-smi）有；AMD、Intel 走 DXGI，只能读到显存。
- MessageBox 的按钮文字（确定 / 取消）跟系统语言走，程序改不了。
- 首次刷新偏慢（2～5 秒），慢在这台机器的性能计数器上，之后每秒一次很快。
- 只支持 Windows 10/11 64 位。

## 许可

MIT，见 [LICENSE](LICENSE)。

彩蛋与出处见 [彩蛋说明.txt](彩蛋说明.txt)。
