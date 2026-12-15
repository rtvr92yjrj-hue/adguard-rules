# adguard-rules

AdGuardHome 合并订阅规则的托管仓库，供 jsDelivr CDN 分发，让手机在外网（4G/5G）也能更新拦截规则。

## 订阅地址

- 主用（gcore 镜像节点，国内快）：
  `https://gcore.jsdelivr.net/gh/rtvr92yjrj-hue/adguard-rules@main/merged_subscriptions.txt`
- 备用（cdn 节点）：
  `https://cdn.jsdelivr.net/gh/rtvr92yjrj-hue/adguard-rules@main/merged_subscriptions.txt`

## 规则内容

`merged_subscriptions.txt` 由路由器（iStoreOS，192.168.2.1）本地合并生成：

- 19 个外部订阅源，去重归一
- 强制拦截区（直播推广、落地页跳转广告等）
- 末尾追加持久自定义规则（红果短视频白名单等）

约 17.7 MB / 71 万行。

## 更新机制

- 每天 04:10：路由器执行 `/usr/share/AdGuardHome/merge_adblock.sh` 重新合并规则
- 每天 04:30：路由器执行 `/usr/share/AdGuardHome/sync_cdn.sh`，用 fine-grained PAT（ Contents: Read and write，仅本仓库）把规则推送到本仓库 `main` 分支，并调用 `purge.jsdelivr.net` 刷新 CDN 缓存
- 客户端订阅更新间隔设为 24 小时即可

## 为什么用 CDN

家宽入站 80/443/8080/8443 被运营商拦截，手机在外网无法直连路由器拉取订阅。jsDelivr 从本仓库分发，走正规证书与 CDN 节点，规避封端口、TLS 兼容、ATS 限制三个问题。

## 注意事项

- jsDelivr 单文件上限 20 MB，当前 17.7 MB 余量不多；规则继续增长需拆分文件或改用 npm 包发布
- token 存放在路由器 `/root/.cdn_token`（chmod 600），仅本仓库权限，泄露可到 GitHub Settings → Developer settings → Personal access tokens 撤销
