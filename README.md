# donors · 捐赠者配置仓库

## 这个仓库是干嘛的

本仓库用于存放 APP 在线读取的**捐赠者配置（JSON）**和对应的**头像图片**。
APP 启动后直接从本仓库拉取 `donors.json`，再按里面的相对路径加载头像，
无需把名单和图片打包进安装包；后续增删捐赠者只需要更新本仓库，APP 下次拉取即可生效。

## 目录结构

```
donors.json          # 捐赠者名单配置（APP 读取的主文件）
avatars/             # 头像图片目录
├── 1.webp
├── 2.webp
└── 3.webp
```

## donors.json 字段说明

| 字段 | 类型 | 说明 |
|------|------|------|
| `version` | string | 配置版本号 |
| `updatedAt` | string | 最近更新日期（YYYY-MM-DD） |
| `donors` | array | 捐赠者列表，顺序即展示顺序 |
| `donors[].id` | number | 序号 |
| `donors[].name` | string | 昵称 / 名字 |
| `donors[].qq` | string | QQ 号（用字符串，避免前导零丢失） |
| `donors[].avatar` | string | 头像相对路径，相对于 `donors.json` 所在目录 |

## APP 拉取地址

JSON 配置：

- 官方 raw：`https://raw.githubusercontent.com/ATEXWONB/donors/main/donors.json`
- jsDelivr CDN（国内网络更稳）：`https://cdn.jsdelivr.net/gh/ATEXWONB/donors@main/donors.json`

头像：在 JSON 的 `avatar` 相对路径前拼接上面的基地址即可，例如：

`https://cdn.jsdelivr.net/gh/ATEXWONB/donors@main/avatars/1.webp`

## 如何新增一位捐赠者

1. 把头像图片放到 `avatars/` 目录，命名为下一个序号（如 `4.webp`）；
2. 在 `donors.json` 的 `donors` 数组末尾追加一项：

```json
{
  "id": 4,
  "name": "昵称",
  "qq": "123456789",
  "avatar": "avatars/4.webp"
}
```

3. 更新 `updatedAt` 日期，提交推送即可。