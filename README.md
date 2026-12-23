# 无常六爻排盘 · 版本更新信息

App 启动时（每 12 小时最多一次）与「关于 → 检查更新」会探测本仓库的 `version.json`：

```
https://raw.githubusercontent.com/DSMFRP1024/liuyao-update/main/version.json
```

备用地址（raw 访问失败时自动尝试）：

```
https://cdn.jsdelivr.net/gh/DSMFRP1024/liuyao-update@main/version.json
```

## version.json 字段

| 字段 | 说明 |
|---|---|
| `versionName` | 版本名，如 `0.5.5` |
| `versionCode` | 整数版本码；App 用它判断是否有新版（大于本机即提示） |
| `apkFile` | 新版 APK 文件名，如 `liuyao_0.5.5.apk`，弹窗里提示用户点这个文件 |
| `size` | APK 字节数，弹窗显示安装包大小 |
| `md5` | APK 的 MD5，便于核对文件完整性 |
| `downloadUrl` | 下载页地址：飞牛分享【liuyao】`https://share.fnnas.net/s/7450e390023c4d7595` |
| `releaseDate` | 发布日期文本，可留空 |
| `releaseNotes` | 更新说明数组，一行一条，显示在更新弹窗与更新记录里 |
| `force` | `true` 时弹窗不可关闭（只留「立即下载」） |

## 发版流程

1. 构建 `liuyao_X.Y.Z.apk` 并复制到飞牛分享【liuyao】对应目录：`Y:\dev\liuyao\liuyao_X.Y.Z.apk`（飞牛分享页点进去即可看到）。
2. 写更新说明文本（一行一条）到 `update/notes_X.Y.Z.txt`。
3. 运行 `python update/publish_update.py --version-name X.Y.Z --version-code N --apk "Y:/dev/liuyao/liuyao_X.Y.Z.apk" --notes-file update/notes_X.Y.Z.txt`。
   脚本会自动算大小与 MD5、更新本地 `update/version.json` 并推送到本仓库。
4. 手机打开 App →「关于 → 检查更新」即可看到新版本弹窗；点「立即下载」打开飞牛分享页，进入 `liuyao` 文件夹点击 `liuyao_X.Y.Z.apk` 下载安装。用飞牛 App 打开分享链接可把文件转存到 NAS。
