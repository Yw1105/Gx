# Surge 专用

放 Surge 能直接用的模块（.sgmodule）。

## 网易云音乐去广告

- 文件：`wyy.sgmodule`
- 来源：由 Yu9191 的 Stash 版 `wyy.stoverride` 转换（https://github.com/Yu9191/NeteasemusicAd），脚本仍引用原作者仓库的 `wyyad.js`，原作者更新脚本会自动生效。
- 导入：Surge → 模块 → 安装新模块，粘贴 raw 链接：
  `https://raw.githubusercontent.com/Yw1105/Gx/main/Surge/wyy.sgmodule`
- 注意：需要开启 MITM 并信任证书，模块里的 hostname 会自动追加。
