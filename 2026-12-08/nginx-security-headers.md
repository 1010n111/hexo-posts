---
title: Nginx 安全响应头配置：四个基础头，一份能用的模板，和三个会翻车的坑
date: '2026-12-08 17:15:00'
categories:
  - 技术笔记
tags:
  - Nginx
  - Web 安全
  - HTTP
  - 响应头
  - CSP
author: ww
abbrlink: dbf5a5ee
permalink: posts/nginx-security-headers/
---

响应头安全这块有个奇怪的现象：加几行配置的成本几乎为零，但真去配的人不多；而配了的人里，又有一半在某个下午把自己站点搞白屏了。

原因不在"不知道这几个头叫什么"，而在于不知道每个头具体拦什么、什么时候生效、以及哪些配置是不可逆的。下面把四类基础头拆开讲清原理，给一份能直接放进 `server {}` 的模板，再点出三个最常见的翻车方式。

## 一、四个基础头，各管一件事

### X-Content-Type-Options：别让浏览器猜类型

只有一个有效值 `nosniff`。它在 [MDN 的说明](https://developer.mozilla.org/en-US/docs/Web/HTTP/Reference/Headers/X-Content-Type-Options)里分两种情况，值得分开看：

- 对 `script`、`style` 这类请求，如果服务器返回的 MIME 类型不对（脚本不是 JS 类型、样式不是 `text/css`），浏览器直接拦掉这个响应；
- 对其他响应，浏览器不再靠内容猜类型，而是完全按 `Content-Type` 走。所以服务器返回 `text/plain` 的 HTML 片段，就不会被当成网页渲染。

第二点才是防 XSS 的关键场景：用户上传一段内容是 HTML 的文件，服务器老实告诉你这是 `text/plain`，浏览器就不会自作聪明把它执行了。第一点则解释了为什么加了 `nosniff` 之后某些老站点脚本突然不加载——它们的 `Content-Type` 本来就配错了，只是以前靠嗅探蒙混过关。

### X-Frame-Options：能不能被 iframe 套

防点击劫持的老方案，值只有两个有用的：`DENY` 谁都不能嵌，`SAMEORIGIN` 同源可嵌。`ALLOW-FROM` 已经废弃，现代浏览器遇到会[直接忽略整个头](https://developer.mozilla.org/en-US/docs/Web/HTTP/Reference/Headers/X-Frame-Options)，所以别指望它做白名单。

两个容易被忽略的点：写在 `<meta http-equiv>` 里完全无效，只认 HTTP 响应头；另外它正在被 CSP 的 `frame-ancestors` 取代，后者能写来源白名单，能力更强。两个都发不会冲突，老浏览器认前者，新浏览器认后者。

### Referrer-Policy：少漏一点 URL

控制跳转和加载资源时 `Referer` 带多少信息。常见值里，`strict-origin-when-cross-origin` 是折中方案——跨站只带域名不带路径，降级到 HTTP 时干脆不带；`no-referrer` 最严但会打断某些依赖来源判断的统计和防盗链。

真正需要它的是带敏感参数的页面：把 token、手机号、内部路径写在 query 里的人，一旦页面里有第三方图片或链接，这些参数就顺着 `Referer` 出去了。

### Content-Security-Policy：声明式白名单

CSP 是这些头里唯一算"策略引擎"的：声明脚本、样式、图片、iframe、字体、连接请求各自允许从哪来，浏览器强制执行，因此能挡掉大部分 XSS 和内容注入。它还有个只观察不拦截的版本 `Content-Security-Policy-Report-Only`，配上报端点后可以先跑一段时间看会拦掉什么。

写法上有个明确的进化方向：早期靠域名白名单，现在推荐 nonce 或 hash——每次请求给合法脚本发一个随机 nonce，其余内联脚本一律不执行。原因是域名白名单在存在 JSONP 或用户可控上传目录的站点上可以被绕过。CSP 的完整指令集和示例见 [MDN 的 CSP 指南](https://developer.mozilla.org/en-US/docs/Web/HTTP/Guides/CSP)。

## 二、其他值得知道的头

除了上面四个，还有一批头按需上：

| 头 | 作用 | 什么时候该加 |
| --- | --- | --- |
| `Strict-Transport-Security` | 让浏览器以后只走 HTTPS | 全站 HTTPS 稳定之后 |
| `Permissions-Policy` | 关掉摄像头/麦克风/定位/自动播放等能力 | 后台系统基本都该关 |
| `Cross-Origin-Opener-Policy` / `Embedder-Policy` / `Resource-Policy` | 跨源隔离，挡 XS-Leaks | 需要 `SharedArrayBuffer` 或处理敏感数据时 |
| `Cache-Control: no-store` | 敏感页面不进缓存 | 登录页、后台首页、带个人信息的接口 |
| `Clear-Site-Data` | 让浏览器清掉本站 Cookie 和存储 | 登出流程 |
| `Reporting-Endpoints` | 声明 CSP 等违规报告的上报地址 | 打算收集违规日志时 |

反过来,有两个头现在应该主动删掉：

`X-XSS-Protection` 已经被 [MDN 标为废弃](https://developer.mozilla.org/en-US/docs/Web/HTTP/Reference/Headers/X-XSS-Protection)，而且不是"没用"这么简单——它自带的 XSS 过滤器在某些页面结构下会**引入** XSS 风险。现代浏览器早就移除了对应实现，留着只是让扫描器少报一条。

`X-Powered-By` 不是安全头，但暴露技术栈指纹，能删就删。

## 三、一份能用的 Nginx 模板

放进 `server {}` 块：

```nginx
add_header X-Content-Type-Options nosniff always;
add_header X-Frame-Options SAMEORIGIN always;
add_header Referrer-Policy strict-origin-when-cross-origin always;
add_header Content-Security-Policy "default-src 'self'; script-src 'self'; style-src 'self'; img-src 'self' data:; font-src 'self'; connect-src 'self'; frame-src 'none'; object-src 'none'; base-uri 'self';" always;

add_header Strict-Transport-Security "max-age=31536000; includeSubDomains" always;
add_header Permissions-Policy "geolocation=(), microphone=(), camera=(), autoplay=(), payment=()" always;

add_header Cross-Origin-Opener-Policy same-origin always;
add_header Cross-Origin-Embedder-Policy require-corp always;
add_header Cross-Origin-Resource-Policy same-origin always;

# X-XSS-Protection 不要加
server_tokens off;
```

每一行都要能解释清楚为什么在，模板才有意义。几个关键点：

**`always` 不是可选项。** 按 [nginx 官方文档](https://nginx.org/en/docs/http/ngx_http_headers_module.html)，`add_header` 默认只在 200、201、204、206、301、302、303、304、307、308 这些状态码上加头，4xx、5xx 一律不加。而错误页恰恰是最容易被拿来塞内容的场景。带 `always`（1.7.5 起支持）才是"所有响应都带"。

**CSP 这一行是保守模板，不是终点。** 用 CDN、第三方统计、内嵌脚本、字体服务的站点照抄会白屏。正确做法是先用 `Content-Security-Policy-Report-Only` 挂一周，把报出来的源逐个补进白名单，再切成强制执行。

**COOP/COEP/CORP 三件套不是默认该开的。** `Cross-Origin-Embedder-Policy: require-corp` 要求所有嵌入资源显式声明允许跨源加载，跨域图片、第三方脚本、外链 iframe 会成片挂掉。它的价值是让页面进入跨源隔离状态，从而能用 `SharedArrayBuffer` 这类能力（[MDN 对 COOP 的说明](https://developer.mozilla.org/en-US/docs/Web/HTTP/Reference/Headers/Cross-Origin-Opener-Policy)里给了完整判定表）。纯内容站点没必要开。

## 四、三个会翻车的坑

**坑一：HSTS 是单向门。** 加上 `max-age=31536000` 之后，浏览器会在一年内只走 HTTPS 且不允许用户点"继续访问"。如果证书过期、子域名没配好，用户看到的是无法跳过的错误页，你也没法让他们先忍一年。想进 `preload` 列表还更严格——`max-age` 至少一年、必须带 `includeSubDomains`，提交后从 Chrome 移除要等版本更新（[hstspreload.org](https://hstspreload.org/)）。所以顺序应该是：证书稳定 → 短 `max-age` 试水 → 逐步加长 → 最后才考虑 preload。

这也解释了为什么 `includeSubDomains` 要慎用：一旦主域发了这个头，所有子域都得有有效 HTTPS，包括那些你已经忘了的测试子域。

**坑二：nginx 的 `add_header` 继承规则。** 这个坑的隐蔽性在于它不报错：子级（比如某个 `location`）只要写了一条 `add_header`，父级的 `add_header` 就**全部不再继承**。于是你在 `server` 层配好的一整套安全头，在某个加了缓存头的 `location` 里集体消失，扫描器一测全红。nginx 1.29.3 起可以用 `add_header_inherit merge` 改成追加模式，但更稳的做法是把安全头写进一个 `include` 片段，每个需要定制头的 `location` 都显式引用它。

**坑三：把 CORS 当安全头。** `Access-Control-Allow-Origin: *` 管的是"允许谁读这个响应"，不是"谁能访问这个接口"，它挡不住任何直接请求。真正的前端到后端边界靠的是鉴权、CSRF token 和 `SameSite` Cookie。安全头做的是纵深防御的一层，不是替代方案。

## 五、验收方式

配完别只信眼睛。命令行 `curl -I https://your.site/` 看裸响应，再用 `curl -I https://your.site/不存在的路径` 确认错误页也带上了头——这一步正是检验 `always` 和继承坑的地方。想更系统一点，可以用 [OWASP 的 Secure Headers Project](https://owasp.org/projects/secure-headers-project/) 提供的清单和校验工具对照，它对每个头都给了推荐值和实现说明。

安全头属于"配好之后基本不用再动"的那类东西，但前提是配的那一刻真的知道了每条为什么在。照抄模板而不理解，最可能的结局是某个下午花两小时排查一个本可以用 `Report-Only` 提前发现的白屏。

## 参考

- [X-Content-Type-Options - MDN](https://developer.mozilla.org/en-US/docs/Web/HTTP/Reference/Headers/X-Content-Type-Options)
- [X-Frame-Options - MDN](https://developer.mozilla.org/en-US/docs/Web/HTTP/Reference/Headers/X-Frame-Options)
- [X-XSS-Protection - MDN](https://developer.mozilla.org/en-US/docs/Web/HTTP/Reference/Headers/X-XSS-Protection)
- [Strict-Transport-Security - MDN](https://developer.mozilla.org/en-US/docs/Web/HTTP/Reference/Headers/Strict-Transport-Security)
- [Cross-Origin-Opener-Policy - MDN](https://developer.mozilla.org/en-US/docs/Web/HTTP/Reference/Headers/Cross-Origin-Opener-Policy)
- [Content Security Policy (CSP) 指南 - MDN](https://developer.mozilla.org/en-US/docs/Web/HTTP/Guides/CSP)
- [ngx_http_headers_module（add_header / add_header_inherit）- nginx](https://nginx.org/en/docs/http/ngx_http_headers_module.html)
- [OWASP Secure Headers Project](https://owasp.org/projects/secure-headers-project/)
- [HSTS Preload Service](https://hstspreload.org/)
