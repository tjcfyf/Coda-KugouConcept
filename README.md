# Coda 酷狗概念版独立插件源

为 iOS 15 版 Coda 制作的独立酷狗概念版插件源。和标准「酷狗音乐」插件（来源 id `kugou`）完全分开：本插件来源 id 为 `kugou-lite`，不读取旧酷狗登录数据、不共用设备或账号缓存，可单独安装、单独登录酷狗概念版账号。

## 插件源地址（在 Coda「设置 → 插件 → 插件源 → 添加插件源」填写）

GitHub 直链（主）：

```
https://raw.githubusercontent.com/tjcfyf/Coda-KugouConcept/main/index.json
```

jsDelivr 镜像（备用，若 CDN 已缓存）：

```
https://cdn.jsdelivr.net/gh/tjcfyf/Coda-KugouConcept@main/index.json
```

## 当前内容

- **酷狗概念版**（`kugou-lite`，版本 1.0.9）
  - 使用酷狗概念版 App 身份（`appid=3116`、`clientver=11440`、概念版 RSA/AES 与接口签名）发请求
  - 扫码登录：二维码落在 `https://h5.kugou.com/apps/loginQRCode/html/index.html?appid=3116&qrcode=...`，用**酷狗概念版 App** 扫码确认
  - 手机短信登录：概念版 `/v7/send_mobile_code` 与 `/v7/login_by_verifycode` 流程
  - 独立登录态：secret 槽位 `session` / `device` 归属本插件，不与 `kugou` 插件共享；无 `legacy` 承接
  - 功能：搜索、歌曲/歌手/专辑/歌单、标准至母带播放（取决于概念版会员权限）、歌词、评论、首页推荐、每日推荐、私人漫游、排行榜、歌单广场、新碟与热门歌手、个人歌单库、收藏/喜欢、云盘、播放历史与听歌排行、播放上报
  - **音质档位与评论回复修复（1.0.9）**：兼容混合搜索接口嵌套的 `HQ/SQ/Res` 哈希，恢复无损、Hi-Res、全景声与蝰蛇母带等档位；音质选项不再逐个请求播放地址，避免超时只剩标准音质。新增酷狗评论回复接口 `hot_replylist`，支持在 Coda 评论页展开查看楼中回复并加载更多，同时修正评论发布时间、点赞数和回复数解析。
  - **日志级别修正（1.0.8）**：普通请求/成功取链日志改为 `info`，不再在运行日志的插件分类里显示为 `[插件][警告]`；只有取链或授权真实失败时才输出警告。
  - **播放授权票据修复（1.0.7）**：播放前从 `/v1/user_verify` 获取并缓存账号 `auth` 票据（作为 `/v1/authorization` 的 `authorization` 参数与 Cookie 携带），旧票据失败自动刷新一次，切换账号时清空缓存；`/tracker/v5/url` 只携带 `key` 与授权票据，不再发送无效 `signature`，消除 `auth ticket unavailable: errcode=35002` 警告。
  - **播放取链修复（1.0.2）**：登录后优先通过概念版 `/v1/authorization` 获取授权并走 `/tracker/v5/url` 取链；旧 `/v5/url` 补齐登录 Cookie 与请求头；每个返回地址先读取前 4KB 检查真实音频容器，过滤返回错误页/加密试听等不可播放地址并自动回退到其他音质或旧接口。
  - **会员状态兼容 tvip/wvip（1.0.6）**：概念版每日听歌领取的会员权益可能记录在 `tvip` 或 `wvip` 条目中，1.0.6 将这些有效条目也识别为概念版 VIP，并同时验证登录态与公开 userid 的 v2 响应；非会员时输出字段摘要便于排查。
  - **会员状态与到期时间修复（1.0.5）**：优先调用概念版 v2 直连批量会员接口 `/v2/batch_union_vipinfo`，按 userid 公开查询 `data.busi_vip` 业务会员并读取 `paid_vip_expire_time` / `vip_end_time`，不再依赖登录态；保留 `/kugouvip/v1/batch_union_vipinfo` 与旧 `/v1/get_union_vip` 作为兜底，修复设置页酷狗概念版仍显示“非会员”且看不到到期时间的问题。
  - **会员状态接口补充（1.0.4）**：改用概念版 `/kugouvip/v1/batch_union_vipinfo` 批量会员结构接口，同时兼容旧 `/v1/get_union_vip` 联合会员接口；同时解析 `busi_vip_list` 与 `main_vip_list`、付费到期时间 `paid_vip_expire_time`，把会员类型、到期时间返回给主应用显示。
  - **播放与 VIP 修复（1.0.3）**：`/tracker/v5/url` 改为请求非 OGG 音源；校验仅接受 `mp3/m4a/flac/aac/wav`，概念版返回的 OGG 会被拒绝并继续尝试旧接口等候选；播放取链前先尝试领取当日 VIP 并把会员状态缓存给取链使用；新增 `kugou-lite audio:`、`kugou-lite vip:` 诊断日志，会进入 Coda 主运行日志。
  - **听歌自动领每日 VIP**：登录概念版账号后，每次歌曲开始播放约 1 秒自动检查当日领取记录并调用概念版听歌领 VIP 接口（`/youth/v1/recharge/receive_vip_listen_song`，`source_id=90139`），每次成功都会领取当日 1 天免费 VIP；领取成功、今日已领或已领过（131001）会按账号和北京时间日期缓存，同一天不再重复请求。若领取请求异常超时，会先查月度领取记录确认，避免重复提交。账号未登录时不触发，标准酷狗账号与本插件完全无关。

## 开发验证

本仓库插件由 `src/kugou-lite/` 打包生成，`plugins/kugou-lite.codaplugin` 是带 `plugin.json` 与 `index.js` 的 ZIP 包；`index.json` 中的 `sha256` 必须与插件包一致。

协议与实现参考：`GJY1026/coda-plugins` 的酷狗插件（AGPL-3.0）、`MakcRe/KuGouMusicApi` 的概念版（`platform=lite`）登录/接口实现（MIT）。

## 目录结构

```
.
├── index.json
├── plugins/
│   └── kugou-lite.codaplugin
└── src/
    └── kugou-lite/
        ├── plugin.json
        └── index.js
```
