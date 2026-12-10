# 马自达控车 · 阿特兹版（更新分发仓库）

本仓库**只放版本信息和安装包**，源码不在这里。

App 内「设置 → 应用信息 → 检查更新」就是读本仓库根目录的 `update.json`，
比对版本号后提示下载。装了这个 App 的任何人都能检测到新版本。

## 当前版本

| 项目 | 值 |
|---|---|
| 版本 | v1.0.17 |
| 安装包 | [mazda-carkit-v1.0.17.apk](../../releases/download/v1.0.17/mazda-carkit-v1.0.17.apk) |
| 发行页 | [Releases](../../releases) |

## 下载加速（国内）

直连 GitHub 经常失败，在地址前加加速域名即可：

```
https://ghfast.top/https://github.com/gslncxyzmp4/mazda-carkit-release/releases/download/v1.0.17/mazda-carkit-v1.0.17.apk
```

可替换的加速域名（实测可用）：

- `https://ghfast.top/`
- `https://gh-proxy.com/`
- `https://ghproxy.net/`

用法：`加速域名 + 完整的 GitHub 链接`。

## update.json 格式

```json
{
  "versionName": "1.0.18",
  "versionCode": 78,
  "publishedAt": "2026-12-10",
  "size": 37650000,
  "apk": "https://github.com/gslncxyzmp4/mazda-carkit-release/releases/download/v1.0.18/mazda-carkit-v1.0.18.apk",
  "notes": "更新说明，支持 \n 换行"
}
```

App 读取顺序：直连 raw → gh-proxy.com → jsdelivr → ghproxy.net，
任一成功即停止；全部失败才提示「检查更新失败」。
