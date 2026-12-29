# VPS BBR 一键网络优化脚本

版本：`v26.12.29`

调整 Linux VPS 的 TCP 参数，在内核支持时启用 BBR。脚本也会检查和调整 Swap。

## 使用

需要 Bash、`curl` 和 **root** 权限。请在独立目录中运行，避免同时运行其他修改 Swap 或 sysctl 的脚本。

**执行下方命令会直接修改系统，不再询问。** 请先备份 sysctl 配置和 `/etc/fstab`，记录当前 Swap 布局。

- **Swap**：总量与目标不同时，可能停用所有现有 Swap（含分区），改用 `/swapfile` 并更新 `/etc/fstab`。
- **sysctl**：写入 `/etc/sysctl.d/99-network-optimization.conf`。其他配置文件中的同名参数会先备份再注释。

```bash
curl -fsSLo network-optimization.sh https://raw.githubusercontent.com/yahuisme/network-optimization/main/script.sh && bash network-optimization.sh
```

重复运行时，若配置仅生成时间不同、没有同名冲突且运行值符合目标，脚本不会重写、备份或重新加载 sysctl 配置。

## 恢复与卸载

**恢复和卸载都不会撤销 Swap 调整，也不会恢复其他文件中被注释的参数。** 在下载脚本的目录中执行：

| 操作 | 命令 | 结果 |
| --- | --- | --- |
| 查看帮助 | `bash network-optimization.sh --help` | 列出可用参数 |
| 恢复 | `bash network-optimization.sh restore` | 恢复、加载并核验最近一次脚本配置备份 |
| 卸载 | `bash network-optimization.sh uninstall` | 仅删除脚本配置，当前运行参数不变 |

恢复失败时，请保留脚本提示的备份，先核对错误再处理。

[隔离测试说明](tests/README.md)
