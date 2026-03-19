# 离线资源目录（Offline Assets）

此目录用于存放**运行脚本时可能需要的离线资源**，以便在**无网络环境**下也能正常执行。

## 当前包含

- `cursor_hook.js`: Cursor 外置 Hook 文件（供 `scripts/run/cursor_win_id_modifier.ps1` 优先从本地加载）

## 用法

- 直接使用本仓库在离线机器运行脚本即可（脚本会自动优先从 `scripts/offline/` 查找）。
- 或通过环境变量指定离线目录：

```powershell
$env:CURSOR_OFFLINE_DIR="E:\path\to\scripts\offline"
$env:CURSOR_OFFLINE="1"
```

