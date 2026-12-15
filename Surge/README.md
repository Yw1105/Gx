# Surge 专用

放 Surge 能直接用的模块（.sgmodule）。

## 网易云音乐去广告

- 文件：`wyy.sgmodule`
- 来源：由 Yu9191 的 Stash 版 `wyy.stoverride` 转换（https://github.com/Yu9191/NeteasemusicAd），脚本仍引用原作者仓库的 `wyyad.js`，原作者更新脚本会自动生效。
- 导入：Surge → 模块 → 安装新模块，粘贴 raw 链接：
  `https://raw.githubusercontent.com/Yw1105/Gx/main/Surge/wyy.sgmodule`
- 注意：需要开启 MITM 并信任证书，模块里的 hostname 会自动追加。

## Hey高德地图！

- 文件：`amappure.sgmodule`
- 来源：Hey-sayiwanna 的高德地图去广告模块（https://github.com/Hey-sayiwanna/Surge-Modules），经 https://son.zhiaon.top/ 索引找到，脚本仍引用原作者仓库的 `AmapPure.v6.js`。
- 功能：支持高德地图 17.06.0，去除开屏及各类弹窗广告，精简首页、打车页和我的页面；导航、打车等正常功能不动。
- 导入：`https://raw.githubusercontent.com/Yw1105/Gx/main/Surge/amappure.sgmodule`
- 注意：需要开启 MITM 并信任证书。
