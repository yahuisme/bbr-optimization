# VPS BBR 一键网络优化脚本

版本：`v26.12.31`

按内存大小调整 Swap 和 TCP 参数，内核支持时启用 BBR。适用于 Linux VPS，需 **root** 权限、Bash 和 `curl`。

## 应用优化

**执行后立即修改系统，不再询问。** 请先备份 sysctl 配置和 `/etc/fstab`，记录当前 Swap 布局。在独立目录执行，勿与其他调整 Swap 或 sysctl 的脚本同时运行。

- **Swap**：总量与目标不符时，脚本可能停用全部现有 Swap（含分区），改用 `/swapfile` 并更新 `/etc/fstab`。
- **sysctl**：脚本将支持的参数写入 `/etc/sysctl.d/99-network-optimization.conf`。其他文件中的同名参数即使值相同，也会先备份原文件再注释。

```bash
curl -fsSLo network-optimization.sh https://raw.githubusercontent.com/yahuisme/network-optimization/main/script.sh && bash network-optimization.sh
```

完成后核对输出中的拥塞控制和队列算法。配置和运行值均符合目标且没有同名冲突时，重复运行会跳过 sysctl 写入和加载。

## 恢复与卸载

**以下操作均不撤销 Swap 调整，也不会恢复其他文件中被注释的参数。** 在下载目录执行：

| 操作 | 命令 | 作用 |
| --- | --- | --- |
| 恢复 | `bash network-optimization.sh restore` | 恢复本脚本的最近一份配置备份，加载并核验运行值 |
| 卸载 | `bash network-optimization.sh uninstall` | 仅删除本脚本的配置文件，当前运行值不变 |

查看帮助：`bash network-optimization.sh --help`。恢复失败时，请保留提示中的备份并先排查错误。

[隔离测试说明](tests/README.md)
