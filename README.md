# 马自达控车 · 阿特兹版（更新分发仓库）

本仓库只放版本信息，用于 App 内「设置 → 应用信息 → 检查更新」。
源码不在本仓库。

## 当前版本

以根目录 `update.json` 为准，它始终指向最新版本。

| 项目 | 位置 |
|---|---|
| 版本信息 | `update.json` |
| 历史版本 | 本仓库 Releases 页 |

## update.json 格式

```json
{
  "versionName": "x.y.z",
  "versionCode": 0,
  "publishedAt": "YYYY-MM-DD",
  "size": 0,
  "md5": "安装包 MD5",
  "apk": "安装包下载地址",
  "notes": "更新说明，支持 \n 换行"
}
```

App 读取顺序：直连 raw → gh-proxy → jsdelivr → ghproxy，任一成功即停止；
全部失败才提示「检查更新失败」。
