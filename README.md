# Tricky Store 目标列表自动同步 v2.0.2

给 [Tricky Store](https://github.com/5ec1cff/TrickyStore) 用的辅助模块。

- 生成内容与「自动更新包名列表」模块对齐：**全部普通用户应用 + 6 个白名单包**
- 装 / 卸载应用后约 1 秒重写，空闲时不轮询

## 生成规则

默认（`PRESERVE_OLD=0`、`KEEP_SUFFIX=0`）：

| 条目 | 是否写入 |
| --- | --- |
| 普通用户应用（`pm list packages -3`） | 全部写入 |
| 白名单系统包（装了才写） | 写入 |
| 旧 `target.txt` 里其它条目 | 不保留 |
| `!` / `?` 后缀 | 不保留 |

默认白名单：

```text
com.google.android.gms
com.google.android.gsf
com.android.vending
com.oplus.deepthinker
com.heytap.speechassist
com.coloros.sceneservice
```

后三个是 OPPO/Realme 系统包，没装就跳过。

## 刷新时机

`inotify` 监视 `/data/app` 的创建 / 删除 / 移入 / 移出。

| 时机 | 说明 |
| --- | --- |
| 开机 | 启动完成后立即刷新一次 |
| 应用变化 | 事件后防抖 0.5 秒再刷新（实测约 0.7 秒写入） |
| 安装较慢时 | 事件先到、`pm` 还没注册新包：自动重试（1 秒起，最长约 10 分钟） |
| 安装提交 | 监听 `/data/system/packages.list` / `packages.xml`，提交后立即补一次 |
| 兜底比对 | 每 30 秒比对一次目录快照 |
| 全量兜底 | 每 `INTERVAL` 秒（默认 600）刷新一次 |

## 资源占用（实测）

| 指标 | 结果 |
| --- | --- |
| 空闲 60 秒 CPU | 0 ms |
| 常驻内存 | 约 0.7 MB |
| 安装/卸载时 | 约 0.7 秒完成一次刷新 |

## 安装

1. 确认已刷入 Tricky Store 并至少启动过一次
2. 在 Magisk（或 KernelSU / APatch）里刷入本模块 zip
3. 重启手机（需要 arm64 设备）

首次生成时会自动备份你原来的 `target.txt`。

## 状态与日志

| 文件 | 内容 |
| --- | --- |
| `/storage/emulated/0/Documents/Tricky Auto/tricky-status.txt` | 最近一次结果、应用数量、版本 |
| `/storage/emulated/0/Documents/Tricky Auto/tricky-auto.log` | 运行日志 |
| `/storage/emulated/0/Documents/Tricky Auto/target-last.txt` | 最近一次生成的列表 |

模块目录：`/data/adb/modules/tricky_store_auto_target/logs/update.log`

## 配置

`/data/adb/modules/tricky_store_auto_target/config.conf`

```sh
WATCH_INTERVAL=3      # 没有 inotify 时的轮询间隔（秒）
INTERVAL=600          # 兜底全量刷新间隔（秒）
INCLUDE_SYSTEM="com.google.android.gms com.google.android.gsf com.android.vending com.oplus.deepthinker com.heytap.speechassist com.coloros.sceneservice"
PRESERVE_OLD=0        # 1 = 保留旧 target.txt 里仍安装的条目
KEEP_SUFFIX=0         # 1 = 保留 ! / ? 后缀
MIN_USER_APPS=3       # 读到的用户应用少于这个数就放弃本次更新
```

排除个别应用：`exclude.conf`，一行一个包名。

## 手动刷新

- 点模块的「操作」按钮
- 或终端执行：

```sh
su -c sh /data/adb/modules/tricky_store_auto_target/action.sh
```

## 卸载

直接删模块即可，不会删除 `/data/adb/tricky_store/target.txt`。

两个「自动更新列表」模块**不能同时用**：都会重写 `target.txt`，谁后写谁生效。

## v2.0.2 修复

- 修复「安装后立即更新不生效、卸载却正常」：安装时 `/data/app` 事件往往早于 `pm` 注册新包，
  现在首次刷新没变化会自动重试，并额外监听 `packages.list` 作为提交完成的补触发。
- 日志里能看到 `首次刷新未见新包，进入重试` 和 `安装/更新事件后 N 秒才在 pm 中出现，已补写列表`。
