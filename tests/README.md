# 隔离维护测试

先审读 `script.sh` 和测试源码。**不要在业务 VPS 上运行测试，也不要直接运行或加载原脚本（包括 `--help`）。** 测试只提取所需函数，将系统路径重定向到私有临时目录，模拟 sysctl、Swap、内核模块和空间分配操作。`findmnt` 仅读取测试用的 fstab。

以下命令依赖维护机的 `/opt/test-tools`。先将 `TMPDIR` 设为私有可写目录的绝对路径并导出，确认所有测试共享同一个受限的 systemd slice（内存上限不超过 4 GiB，禁用 Swap），再从仓库根目录执行：

```bash
/opt/test-tools/bin/run-bounded-test /opt/test-tools/run-in-repo "$PWD" \
  bash -ec '
    bash -n script.sh
    shellcheck script.sh
    python3 -m unittest discover -s tests -v
  '
```

- `test_file_max.py`：最小值语义、目标解析、加载/读回失败及局部恢复；提供共享的函数提取和模拟工具。
- `test_restore.py`：完整备份清单、NUL 路径、三份轮转、恢复成功/失败及证据保留。
- `test_scope.py`：参数/权限入口、系统信息、四档全部 29 键、支持探测和仅加载本脚本的配置文件。
- `test_takeover.py`：同值接管、别名/权限、通配符与无关字节保留、多文件失败恢复、回滚时保留外部改动。
- `test_swap.py`：自动容量、fstab 快路径/短写、替换、优先级/discard、失败恢复。
- `test_signals.py`：真实 INT/TERM 发送到隔离 shell，在模拟写入完成后恢复并保留信号状态。

提取 `manage_backups` 或恢复入口时也要提取 `list_backups`。不要用 `if main` 证明默认入口的 errexit；应在子 Shell 中直接调用入口，且只导出所需函数，避免 heredoc 中的格式内容被 `declare -f` 改写。

以上是私有文件与内核 API 边界模拟，不证明真实 sysctl/Swap 已生效，不覆盖发行版重启顺序、真实内存压力、掉电或 SIGKILL。不得将测试扩展成操作宿主的调优、部署或构建。
