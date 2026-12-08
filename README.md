# BREACH · 可玩原型

Godot 引擎导出的网页版（Web/HTML5）可玩原型，单文件自包含，浏览器直接运行，无需安装。

## 在线试玩

https://zhumin2.github.io/breach-prototype/

用桌面浏览器（Chrome / Edge / Firefox）打开即可。首次加载需下载约 48MB 资源，请稍候。

## 本地运行

双击 `index.html` 一般为可直接游玩；若浏览器因安全策略拒绝加载，请在本目录起一个本地服务后访问：

```powershell
python -m http.server 8080
# 然后浏览器打开 http://localhost:8080/index.html
```

## 技术说明

- 导出格式：Godot Web 单文件导出（wasm + pck 内嵌于 HTML）
- 构建配置：`threads=false`（单线程），因此**不需要** COOP/COEP 跨域隔离响应头，可直接托管在 GitHub Pages
- 运行要求：HTTPS 或 localhost（Secure Context）+ 支持 WebGL2 的浏览器

## 文件

| 文件 | 说明 |
|---|---|
| `index.html` | 游戏本体（单文件，含引擎与资源） |