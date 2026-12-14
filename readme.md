# 布灵图床 Picora 插件

适配开源项目 [buling-imgbed](https://github.com/wzs8/buling-imgbed)（Cloudflare Workers + Hono + D1 + R2）的 Picora 上传插件，支持上传、直链拼接与云端删除，无需修改图床后端。

## 使用前提

- Picora **1.1.1 及以上**（用到响应 URL 模板与删除凭证能力）。
- 自行部署布灵图床，获得服务地址，例如 `https://img.example.com`（换成你部署时绑定的 workers.dev 子域或自定义域名）。
- 在该图床里拥有账号（源码中注册接口默认被注释，可通过 Telegram Bot 或直接向 D1 插入用户，视部署而定）。
- 图床后台已配置「自定义 R2 域名」，插件用它拼接图片直链。

## 插件配置

| 字段 | 说明 |
| --- | --- |
| 服务地址 | Workers 或自定义域名地址，用于登录、上传与删除接口 |
| R2 自定义域名 | 图床「自定义 R2 域名」的地址，例如 `https://img.example.com`，直链 = 该地址 + 文件名 |
| 用户名 / 密码 | 图床登录账号 |

## 工作流程

1. 上传前执行 `POST /auth/login` 获取 JWT 并缓存（29 天，提前刷新），过期或 401 时自动重新登录并重试一次。
2. 执行 `POST /image/upload`，multipart 字段 `imgfile`，携带 `Authorization: Bearer <JWT>`。
3. 接口只返回文件名 `data.filename`，插件用 `urlTemplate` 拼成 `${R2 自定义域名}/${文件名}` 作为图片直链。
4. 文件名同时保存为删除凭证；在 Picora 里删除云端图片时，复用登录凭证调用 `DELETE /image/delete`。

## 云端删除

插件声明了删除能力，但 Picora 出于安全默认关闭。需要时在「插件详情」里开启「删除时同步删除云端图片」，之后删除上传记录或单张图片时可同时删除云端文件。删除请求会使用当前配置的账号重新登录（凭证缓存失效时）；账号、密码或域名配置修改后，旧记录将不再匹配，无法再通过插件删除。

## 已知限制

- 图片单张上限 10MB（图床后端限制）。
- 图床后台如果开启了「百度 CDN 前缀」，插件直链仍是 R2 原始地址，不影响访问。
- 仅支持「账号密码」登录方式，图床暂未提供 API Token。

## 打包与安装

```powershell
.\tools\pack.ps1
```

生成 `releases/buling-1.1.0.picora-plugin.zip`，在 Picora 插件页选择本地 ZIP 安装即可。
