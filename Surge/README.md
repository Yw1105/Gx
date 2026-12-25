# Surge 专用

放 Surge 能直接用的模块和脚本，分两个文件夹：

- `modules/`：模块文件（.sgmodule），Surge 导入用这里的 raw 链接
- `scripts/`：脚本文件（.js），模块引用或备用副本

## 网易云音乐去广告

- 模块：`modules/wyy.sgmodule`
- 脚本：`scripts/wyyad.js`
- 来源：由 Yu9191 的 Stash 版 `wyy.stoverride` 转换。原作者仓库已于 2026-12-15 前后删除（账号 404），脚本 `wyyad.js`（2026-11-25 构建版）已从 jsDelivr 缓存抢救并存放在 `scripts/`，模块引用本仓库脚本，不再依赖原作者。
- 导入：Surge → 模块 → 安装新模块，粘贴 raw 链接：
  `https://raw.githubusercontent.com/Yw1105/Gx/main/Surge/modules/wyy.sgmodule`
- 注意：需要开启 MITM 并信任证书，模块里的 hostname 会自动追加。侧边栏去广告入口可能不出现，可用设置页 https://music.163.com/wyy-settings 。

## Hey高德地图！

- 模块：`modules/amappure.sgmodule`
- 脚本备用副本：`scripts/AmapPure.v6.js`
- 来源：Hey-sayiwanna 的高德地图去广告模块（https://github.com/Hey-sayiwanna/Surge-Modules），经 https://son.zhiaon.top/ 索引找到，模块目前仍引用原作者仓库的 `AmapPure.v6.js` 自动更新。
- 功能：支持高德地图 17.06.0，去除开屏及各类弹窗广告，精简首页、打车页和我的页面；导航、打车等正常功能不动。
- 导入：`https://raw.githubusercontent.com/Yw1105/Gx/main/Surge/modules/amappure.sgmodule`
- 注意：需要开启 MITM 并信任证书。
- 备用副本已于 2026-12-15 备份（防原作者删号，如网易云 Yu9191 事件）；每周检查顺带刷新备用副本，原作者仓库消失时把模块脚本引用切换到本仓库 `scripts/AmapPure.v6.js`。

## 芒果TV去广告

- 模块：`modules/mgtv.sgmodule`
- 脚本：`scripts/mgtvad.js`
- 来源：Yu9191 的芒果TV去广告（原仓库 MgtvAd 已于 2026-12-15 前后删除，账号 404）。脚本（2026-11-30 构建版，测试芒果TV iOS 9.4.8）从 jsDelivr 缓存抢救，模块按脚本自带的接口规律重建，引用本仓库脚本。
- 功能：去开屏、页面、播放器广告，屏蔽运营弹窗和推广入口；「我的」页最下面有「去广告设置」开关。会员 ticket 可在设置里填写，留空不修改，脚本没内置会员账号。
- 导入：`https://raw.githubusercontent.com/Yw1105/Gx/main/Surge/modules/mgtv.sgmodule`
- 注意：需要开启 MITM 并信任证书。

## Hey拼多多！

- 模块：`modules/PDDPure.sgmodule`
- 脚本：`scripts/PDDPure.v13.js`（本仓库托管，设置页图标已内嵌）
- 来源：Hey-sayiwanna 的拼多多去广告模块 v16（https://github.com/Hey-sayiwanna/Surge-Modules），支持拼多多 8.34.0，2026-12-21 起模块与脚本全部切到本仓库托管，版本冻结在审查过的 v13，原作者更新不再自动进入手机；每周检查上游，审查干净后同步到本仓库，再由用户在 Surge 更新模块。
- 功能：去除开屏广告及各类弹窗广告，精简首页、商品页和个人中心；开关在拼多多「个人中心 → 服务区最后一个 → 去广告设置」。
- 导入：`https://raw.githubusercontent.com/Yw1105/Gx/main/Surge/modules/PDDPure.sgmodule`
- 注意：需要开启 MITM 并信任证书。脚本已审查：无第三方外发，设置存本地。

## GoodNotes / Notability 内购解锁（Goodbility）
- 模块：`modules/goodbility.sgmodule`
- 脚本：`scripts/goodbility.vip.js`、`scripts/deleteHeader.js`
- 来源：ddgksf2013 的 goodbility.vip.js，原地址已失效，脚本取自公开镜像 `zhhshss/goodbility-shadowrocket`，已备份到本仓库。
- 功能：解锁 GoodNotes、Notability 内购会员。
- 导入：`https://raw.githubusercontent.com/Yw1105/Gx/main/Surge/modules/goodbility.sgmodule`
- 注意：需要开启 MITM 并信任证书；恢复购买即可解锁。

## HeyYouTube双语字幕！

- 模块：`modules/youtube-dualsub.sgmodule`
- 脚本备用副本：`scripts/player-autocc.v45.js`、`scripts/force_translate_request.js`、`scripts/Translate.response.youtube-fix-v51-en.bundle.js`、`scripts/Translate.response.youtube-fix-v51-cjk.bundle.js`、`scripts/Translate.response.youtube-fix-v51-other.bundle.js`
- 来源：Hey-sayiwanna 的 YouTube 双语字幕模块 v51（https://github.com/Hey-sayiwanna/YouTube-Bilingual-Subtitles-Surge，2026-12-10 更新），2026-12-18 审查后托管。模块目前仍引用原作者仓库脚本自动更新（字幕翻译脚本经 jsDelivr CDN）。
- 与原版唯一区别：「去广告联动」参数默认值由 auto 改为 off，纯字幕运行，不远程拉 Maasea 的去广告脚本执行；需要联动时在模块参数里改回 auto/on。
- 功能：YouTube 起播自动开启原声字幕轨，原文在上、简体中文在下；翻译引擎 auto（谷歌优先，被限流自动切微软，两者不可用时用 YouTube 官方机翻兜底），字幕文本会发往谷歌/微软翻译接口。参数在 Surge 模块详情里改（去广告联动 / 翻译引擎 / 翻译出口策略）。
- 导入：`https://raw.githubusercontent.com/Yw1105/Gx/main/Surge/modules/youtube-dualsub.sgmodule`
- 注意：需要开启 MITM 并信任证书、屏蔽 QUIC；导入前先删掉旧的 DualSubs YouTube 模块避免重复执行；完全退出 YouTube 后重新打开，在字幕菜单选原语言字幕。备用副本防原作者删号，原作者仓库消失时把模块脚本引用切换到本仓库 `scripts/` 下对应文件。

## 微信公众号去广告

- 模块：`modules/wechat.sgmodule`
- 来源：Zeaphyou 版（https://github.com/Zeaphyou/Surge，2026-12-09 更新，原文件 `Modules/WeChat.sgmodule`：https://raw.githubusercontent.com/Zeaphyou/Surge/Main/Modules/WeChat.sgmodule）与 QingRex/LoonKissSurge RuCu6 版（https://raw.githubusercontent.com/QingRex/LoonKissSurge/refs/heads/main/Surge/%E5%BE%AE%E4%BF%A1%E5%85%AC%E4%BC%97%E5%8F%B7%E5%8E%BB%E5%B9%BF%E5%91%8A.sgmodule）两版融合，接口参考 fmz200/wool_scripts。2026-12-18 融合重写后备份到本仓库，本地文件名改为小写 `wechat.sgmodule`。
- 功能：Rule 段整域 REJECT 广告域名 `wxs.qq.com`（域名级拦截，省一次解密）；Map Local 两条本地返回空 JSON——一条合并拦文章广告/监控/信息流/相关推荐/相关搜索词（`getappmsgad|jsmonitor|masonryfeed|relatedarticle|relatedsearchword`，精确边界防误拦同前缀接口），一条单独拦商品推广 `cps_product_info`（仅带 `action` 参数时匹配，不误伤正常商品页）。纯 Surge 本地规则，无远程脚本、无外部请求，不用盯原作者脚本还在不在；模块文件本身不会自动同步上游更新。
- 导入：`https://raw.githubusercontent.com/Yw1105/Gx/main/Surge/modules/wechat.sgmodule`
- 注意：需要启用 Rewrite 和 MITM 并信任证书，hostname 自动追加 `mp.weixin.qq.com`；作用范围仅限公众号文章。

## 贴吧 Lite（贴吧去广告）

- 模块：`modules/tieba.sgmodule`
- 脚本备用副本：`scripts/tieba-proto.js`、`scripts/tieba-settings.js`
- 来源：nekosayax 的贴吧 Lite（https://github.com/nekosayax/TiebaLite，2026-12-20 由 Codeberg neko.hub 迁入新仓库并升级，原致谢 app2smile、ZenmoFeiShi），审查后同步到本仓库。模块仍引用原作者 GitHub 的 proto.js 与 settings.js 脚本；审查确认模块与脚本只处理贴吧自己的域名（tiebac.baidu.com、c.tieba.baidu.com、tieba.baidu.com），设置保存在本地，无第三方外发。
- 功能：移除开屏、信息流与帖内广告，精简首页、搜索、进吧、吧内与我的页面，去除顶栏活动入口，隐藏顶栏有料与直播，屏蔽推荐页视频帖。18 个开关默认全部开启（隐藏），可在贴吧「我的」页面顶部「贴吧 Lite」入口里设置，应用内保存的结果优先于模块参数。
- 导入：`https://raw.githubusercontent.com/Yw1105/Gx/main/Surge/modules/tieba.sgmodule`
- 注意：需要开启 MITM 并信任证书，hostname 自动追加贴吧三个域名。备用副本每周检查刷新，原作者仓库消失时把模块脚本引用切换到本仓库 `scripts/tieba-proto.js` 与 `scripts/tieba-settings.js`。2026-12-21 每周检查已同步上游更新（搜索发现页净化、我的页推广/常用功能过滤改按类型匹配、proto 去掉内置 TextDecoder 垫片）。

## 去开屏广告完整版 startupads

- 模块：`modules/startupads.sgmodule`
- 脚本备用副本：`scripts/startupads/`（共 29 个）
- 来源：ddgksf2013（墨鱼）StartUpAds.conf（原链接现跳转首页），经 Walvez/surge-startup-ads 完整转换。2026-12-22 先精简为常用 App 版，用户同日改定「还是全部放过来」，2026-12-23 换成完整版：504 条规则、437 个 MITM 域名，另含高德开屏补充规则。
- 脚本审查：29 个脚本无第三方外发（123pan 的 $httpClient 为环境兼容层，请求发往 App 自身）；模块仍引用原作者脚本自动更新，备用副本在 `scripts/startupads/`。
- 导入：`https://raw.githubusercontent.com/Yw1105/Gx/main/Surge/modules/startupads.sgmodule`
- 注意：需要开启 MITM 并信任证书。MITM 范围含银行、证券、基金域名，相关 App 联网/登录异常时先停用本模块排查；与贴吧、拼多多、高德等已有模块有重叠。

## Telegram 跳转 Turrit turrit

- 模块：`modules/turrit.sgmodule`
- 来源：Squarelan/Proxy-Configuration `Surge/Turrit.sgmodule`（2026-12-19 版），2026-12-25 审查后备份。2 条 URL Rewrite + MITM `t.me`，无脚本。
- 作用：`t.me/用户名` 与机器人链接自动跳转第三方 Telegram 客户端 Turrit 打开；邀请、消息、支付、分享等特殊路径放行。与 Swiftgram 跳转模块二选一。
- 导入：`https://raw.githubusercontent.com/Yw1105/Gx/main/Surge/modules/turrit.sgmodule`

## 菜鸟去广告 cainiao

- 模块：`modules/cainiao.sgmodule`
- 脚本备用副本：`scripts/cainiao.js`
- 来源：xingjiu29/Cainiao（杏九），2026-12-26 审查后备份。覆盖菜鸟 App 及微信/支付宝小程序：开屏、信息流、弹窗、营销图标等净化；MITM 含菜鸟、淘宝 guide-acs 与支付宝 mobilegw 域名，脚本位置可见支付宝小程序请求，审查未发现 $httpClient/fetch 第三方外发（脚本为混淆打包）。模块仍引用原作者脚本自动更新。
- 导入：`https://raw.githubusercontent.com/Yw1105/Gx/main/Surge/modules/cainiao.sgmodule`
