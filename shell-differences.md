# Windows 终端对比（CMD / PowerShell / Bash）

## 出身
- **CMD**：Windows 原生，1987 年随 Windows 诞生
- **PowerShell**：Windows 原生，2006 年推出，现代化 Shell
- **Bash**：Linux/Unix 原生，Windows **不自带**，装 Git 时通过 Git Bash（MinGW）获得

## 核心区别

| 特性 | CMD | PowerShell | Bash |
|------|-----|------------|------|
| 语法 | DOS 风格（dir、copy、del） | Verb-Noun 格式（Get-ChildItem） | Unix 风格（ls、cp、rm、grep） |
| 管道 | 传递纯文本 | 传递对象（核心优势） | 传递纯文本 |
| 脚本后缀 | .bat / .cmd | .ps1 | .sh |
| 适用场景 | 简单 Windows 批处理 | Windows 系统管理、自动化 | 跨平台开发、Git 操作、服务器运维 |

## 权限
三者权限**相同**，取决于以什么用户身份运行（管理员 or 普通用户），而不是 Shell 类型。PowerShell 多了执行策略限制（默认禁止运行 .ps1 脚本），那是安全策略，不是权限低。

## 在 Windows 上使用 Bash
- 方式 1：安装 Git 自带 Git Bash（轻量 MinGW 环境）
- 方式 2：安装 WSL（Windows Subsystem for Linux），获得完整 Linux 内核
