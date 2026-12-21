---
title: Web 前端
description: Web 前端开发资源、框架、CSS、浏览器 API 与工程化工具。
---

<div align="center">
  <h1>Awesome-Web-Front-End-List</h1>

  <p>:heart: 收藏列表 - :+1: 很棒的 Web 前端基本技术 JavaScript、CSS、HTML 相关框架、库、工具等。</p>
  <p><i>Favorites list - Great basic web front-end technologies JavaScript, CSS, HTML related frameworks, libraries, tools, etc.</i></p>
</div>

<br />

（Recommend）推荐看看 W3C（World Wide Web Consortium，万维网联盟） 官方网站， :point_right: <https://www.w3.org/>

## 目录

*Resource navigation list.*

- [技术标准规范（Technical Standard Specification）](#技术标准规范)
- [技术参考文档（Technical Reference Document）](#技术参考文档)
- [HTML](#html)
  - [代码风格规范（Code Style Specifications）](#html-代码风格规范)
  - [在线资源（Online Resources）](#html-在线资源)
  - [工具库（Library）](#html-工具库)
- [CSS](#css)
  - [代码风格规范（Code Style Specifications）](#css-代码风格规范)
  - [在线资源（Online Resources）](#css-在线资源)
  - [工具库（Library）](#css-工具库)
- [JavaScript](#javascript)
  - [代码风格规范（Code Style Specifications）](#js-代码风格规范)
  - [在线资源（Online Resources）](#js-在线资源)
  - [工具库（Library）](#js-工具库)
- [TypeScript](#typescript)
- [构建工具（Build Tools）](./awesome-dev-nodejs.md#构建工具)
- [UI 资源（UI Resources）](#ui-资源)
  - [字体图标（Font Icon）](#字体图标)
  - [UI 设计系统（UI Design System）](#ui-设计系统)
  - [UI 组件（UI Component）](#ui-组件)
    - [组件库（Component Library）](#组件库)
    - [独立组件（Independent Components）](#独立组件)
  - [UI 模板（UI Template）](#ui-模板)
- [数据可视化（Data Visualization）](./awesome-dev-data-visualization.md#javascript)
- [开发框架（Framework）](#开发框架)
- [应用状态管理（Application State Management）](#应用状态管理)
- [渐进式 Web 应用（Progressive Web Apps）](#pwa)
- [WebAssembly](awesome-dev-web-webassembly.md)
- [深入探索（Explore In Depth）](#深入探索)
- [更多（More）](#更多)
  - [CDN](#cdn)
  - [在线工具（Online Tools）](#在线工具)
  - [文章（Article）](#文章)
  - [其它（Others）](#其它)

## 技术标准规范

*Technical standard specification.*

- [W3C](https://www.w3.org/) - 万维网联盟创建于 1994 年，是 Web 技术领域最具权威和影响力的国际中立性技术标准机构。
- [WHATWG community](https://whatwg.org/) - 网络超文本应用技术工作组（WHATWG）维护的一些规范性文档。
- [Promises/A+ Specification](https://promisesaplus.com/)

*More others 👉 [Awesome-Development-Technical-Standard-Specifications](awesome-dev-specifications.md)*

[`Go Top ↑`](#awesome-web-front-end-list)

## 技术参考文档

*Official and unofficial technical reference documents.*

- 标准实现状态（Standard implementation status）
  - 官方（Official） 
    - [Chrome Blink status](https://www.chromestatus.com/) - Google Chrome 的 Blink 引擎功能特性的官方实现和标准化的开发状态查询列表，**官方网站**。
    - [Firefox status](https://platform-status.mozilla.org/) - Firefox 的 Web 平台功能的官方实现和标准化路线图查询列表，**官方网站**。
    - [Webkit](https://webkit.org/) - Webkit 浏览器引擎的官方网站，可查询其功能特性的实现和标准化状态，**官方网站**。
  - 社区（Community）
    - [Can I use](https://caniuse.com/) - 可以查询特定 Web API（H5、CSS3）在各个浏览器平台的实现和标准化状态，**非官方网站**。
    - [Web Platform Status](https://webstatus.dev/)
    - [Can I email](https://www.caniemail.com/) - 可以查询特定 Web API（H5、CSS3）在各个邮件客户端平台的实现和标准化状态，**非官方网站**。
    - [compatibility table](https://kangax.github.io/compat-table/) - 可以查询 ECMAScript API 在各平台实现的状态，**非官方网站**。
    - [OpenPWA 兼容性表](https://openpwa.net/zh/compatibility/) - 按能力逐项列出 PWA 相关 Web API 在各浏览器的支持情况，中英双语，**非官方网站**。
    - [web-platform-tests](https://wpt.fyi/)
    - Dataset
      - [browser-compat-data](https://github.com/mdn/browser-compat-data/) - MDN 网站上的 Web 技术兼容性数据。
      - [web-features](https://github.com/web-platform-dx/web-features) 

- 开发文档（Dev docs）
  - [MDN Developer Document](https://developer.mozilla.org/en-US/) - MDN Web Docs 网站提供开放网络（Open Web）技术有关的信息，包括用于网站和渐进式网络应用的 HTML、CSS 和 API，是提供给 Web 开发者最好的学习资料和技术文档，**可作为官方标准参阅学习**。
  - [Chrome Developers](https://developer.chrome.com/) - Chrome 开发者中心，**Chrome 官方站点**。
  - [Google Developers for Web](https://developers.google.com/web) - 谷歌开发者中心，Web 站点，众多工具和资源。
    - [web.dev](https://web.dev/) - Web 关键概念学习、实践。
  - [The Front-End Checklist](https://frontendchecklist.io/) - 前端清单，前端知识点及其最佳实践。

- 路线图（Roadmap）
  - [Frontend Developer Roadmap](https://roadmap.sh/frontend) - 前端开发技术路线图。

- 备忘单与代码片段（Cheatsheet & Code Snippets）
  - [this vs that](https://thisthat.dev/) - 类似概念区分理解。

[`Go Top ↑`](#awesome-web-front-end-list)

## HTML

> [W3C HTML 官方规范标准（W3C HTML Official Specification Standard）](https://www.w3.org/html/)

### HTML 代码风格规范

*Code Style Specifications.*

- [Google HTML Style Guide](https://google.github.io/styleguide/htmlcssguide.html#HTML)
- [@mdo's Code Guide HTML](https://codeguide.co/#html)

### HTML 在线资源

*HTML related online tools and documents, etc.*

- [HTML Reference](https://htmlreference.io/) - HTML 指南。
- [HTML DOM](https://htmldom.dev/) - 有用的 HTML 代码片段。
- [Entity Code](https://entitycode.com/) - 快速的实体代码索引查询。

### HTML 工具库

*HTML tool library, dealing with compatibility issues, etc.*

- [HTML Boilerplates](https://htmlboilerplates.com/) - HTML 文件模板。
- [HTML5 Boilerplate](https://html5boilerplate.com/) - HTML5 文件模板。

[`Go Top ↑`](#awesome-web-front-end-list)

## CSS

> [W3C CSS 官方规范标准（W3C CSS Official Specification Standard）](https://www.w3.org/Style/CSS/)

- [*css-modules*](https://github.com/css-modules/css-modules) - *CSS 模块。（ :warning: 没有被标准化）*

### CSS 代码风格规范

*Code Style Specifications.*

- CSS 代码风格（CSS Code Style）
  - [Google CSS Style Guide](https://google.github.io/styleguide/htmlcssguide.html#CSS)
  - [Airbnb CSS / Sass Styleguide](https://github.com/airbnb/css)
  - [@mdo's Code Guide CSS](https://codeguide.co/#css)

- CSS 类命名规则（CSS class naming rules）
  - [CSS BEM](https://en.bem.info/)
  - [OOCSS](https://github.com/stubbornella/oocss/wiki)
  - [SMACSS](http://smacss.com/)
  - [Atomic CSS](https://acss.io/)
  - [SUIT CSS](https://suitcss.github.io/)

### CSS 在线资源

*CSS related online tools and documents, etc.*

- 文档（Documentation）
  - [cssdb](https://cssdb.org/) - CSS 新特性列表。
  - [CSS Triggers](https://csstriggers.com/) - 一些改变会导致重绘、重布局的 CSS 属性。
    - [What forces layout / reflow](https://gist.github.com/paulirish/5d52fb081b3570c81e3a) - 一些会导致重绘、重布局的 DOM 操作。
  - [CSS Reference](https://cssreference.io/) - CSS 视觉指南，通过示例直观的学习 css。

- 工具（Tools）
  - [CSS Layout](https://csslayout.io/) - 流行的 CSS 布局方案参考。
  - 动画（Animation）
    - [Animista](https://animista.net/) - 在线生成 CSS 动画样式代码。
    - [easings.co](https://easings.co/) - 测试 CSS 动画函数效果。
  - [Keyframes](https://keyframes.app/) - CSS 效果预览小工具集合。
  - [enjoyCSS](https://enjoycss.com/) - 便捷的组件样式设计输出在线工具。
  - CSS 渐变（Gradient）
    - [Gradient Magic](https://www.gradientmagic.com/) - 渐变设计，CSS 渐变画廊。
    - [Conic.css](https://conic.style/) - CSS 渐变。
  - 毛玻璃效果（Frosted Glass Effect）
    - [Glassmorphism CSS Generator](https://glassmorphism.com/) - 毛玻璃效果。
    - [Glassmorphism CSS Generator](https://ui.glass/generator/) - 毛玻璃效果。
  - [Animated Backgrounds](https://animatedbackgrounds.me/) - CSS 动画背景。
  - [My Device](https://www.mydevice.io/) - 测量当前设备相关的 CSS 值，例如视区宽度等等。
  - [bienvenida al laboratorio](https://ryanve.com/lab/) - 一些 CSS 特性相关的用例。
  - [Scrollbar.app](https://scrollbar.app/) - 调试自定义滚动条样式。

- 其它（Others）
  - [CSS Script](https://www.cssscript.com/) - 设计现代 Web 的 CSS 脚本。
  - [cursor-effects](https://tholman.com/cursor-effects/) - 一些鼠标光标效果。
 
### CSS 工具库

*CSS tool library, dealing with compatibility issues, etc.*

- CSS 重置（CSS Reset）
  - [Normalize.css](http://necolas.github.io/normalize.css/) - 现代化的 Reset CSS 工具库，统一浏览器默认样式。（ :warning: 不再更新）
  - [@csstools/normalize.css](https://csstools.github.io/normalize.css/)
  - [modern-normalize](https://github.com/sindresorhus/modern-normalize)
  - [sanitize.css](https://csstools.github.io/sanitize.css/)
  - [ress](https://ress-css.surge.sh/)

- Utility-first CSS
  - [Tailwind CSS](https://tailwindcss.com/) - 可定制设计的低级 CSS 框架，不提供组件样式，仅提供预设的工具类，来进行组合创建样式。
    - [Tailwind CSS Cheat Sheet](https://nerdcave.com/tailwind-cheat-sheet)
    - [Hypercolor](https://hypercolor.dev/) - 渐变色集合。
    - [Tailwind Components](https://tailwindcomponents.com/) - 使用 TailwindCSS 构建的组件，社区支持。
    - [daisyUI](https://daisyui.com/) - 使用 TailwindCSS 构建的组件，支持多种主题配色。
    - [headlessUI](https://headlessui.dev/) - 一组完全无样式、可访问的组件，与 TailwindCSS 集成使用，**TailwindCSS 官方发布**。
    - [Twind.style](https://twind.style/) - 将 Tailwind 与 CSS-in-JS 相结合。
  - [UnoCSS](https://uno.antfu.me/)
  - [Windi CSS](https://windicss.org/)

- 实用工具（Utils）
  - [Masonry](https://masonry.desandro.com/) - `grid` 布局工具。
  - [clsx](https://github.com/lukeed/clsx) - 非常轻量的 CSS 类名拼接工具。
  - [polished](https://polished.js.org/) - CSS 样式辅助工具。
  - [Font Face Observer](https://github.com/bramstein/fontfaceobserver) - 使用 `@font-face` 加载第三方字体可用检测。
  - [finder](https://github.com/antonmedv/finder) - CSS 选择器生成。

- 交互效果
  - [Hover.css](http://ianlunn.github.io/Hover/) - 添加鼠标悬停动画效果。（ :warning: 不再更新）
  - [Imagehover.css](http://imagehover.io/) - 添加鼠标悬停，图片动画效果。（ :warning: 不再更新）
  - [CSShake](https://elrumordelaluz.github.io/csshake/) - 抖动效果。

- 加载器（Loading / Spinners）
  - [Whirl](https://whirl.netlify.app/) - CSS Loading 动画。
  - [loadership](https://www.loadership.com/)

[`Go Top ↑`](#awesome-web-front-end-list)

## JavaScript

> [ECMAScript 官方规范标准（ECMAScript Official Specification Standard）](https://www.ecma-international.org/publications/standards/Ecma-262.htm)

*（Recommend）推荐一个其它的收藏库，:point_right: <https://github.com/sorrycc/awesome-javascript>*

- [TC39 ECMAScript proposals](https://github.com/tc39/proposals) - TC39 对 ECMAScript 标准制定提案的记录。
- [OpenJS Foundation](https://openjsf.org/) - 开源 JS 基金会，由 Node 基金会和 JS 基金会合并而成。

### JS 代码风格规范

*Code Style Specifications.*

- [JavaScript Standard Style](https://standardjs.com/) - 支持 JSX 等语法，社区维护。
- [Airbnb JavaScript Style Guide](https://airbnb.io/javascript/) - 支持 React 技术栈，**Airbnb 公司发布**。
- [Google JavaScript Style Guide](https://google.github.io/styleguide/jsguide.html) - 仅支持原生 JavaScript，**Google 公司发布**。
- [xo](https://github.com/xojs/xo)
- [Principles of Writing Consistent, Idiomatic JavaScript](https://github.com/rwaldron/idiomatic.js)
- [clean-code-javascript](https://github.com/ryanmcdermott/clean-code-javascript) - 如何编写干净简洁的 JavaScript 代码。

### JS 在线资源

*JavaScript related online tools.*

- 关键概念（Key concepts）
  - [DOM Events](https://domevents.dev/) - DOM 事件运行机制的可视化。
  - [SJSJ](http://jargon.js.org/) - JavaScript 术语介绍。
  - [Modern JS Cheatsheet](https://mbeaudru.github.io/modern-js-cheatsheet/) - 现代 JavaScript 概念要点。[👉 中文翻译](https://zh.javascript.info/)
  - [What the f\*ck JavaScript?](https://github.com/denysdovhan/wtfjs) - JavaScript 中有趣且易错的要点。
  - [33 js concepts](https://github.com/leonardomso/33-js-concepts) - 包含了丰富的 JavaScript 相关的知识概念，学习资源。

- 技巧（Skills）
  - [Tips, Tricks, Best Practices](https://getfrontend.tips/) - 前端技巧和最佳实践。
  - [Favorite JavaScript Utilities](https://1loc.dev/) - JavaScript 编程技巧，一行代码。
  - [Vanilla JavaScript Toolkit](https://vanillajstoolkit.com/) - 原生 JS 代码片段集合。
  - [JS The Right Way](http://jstherightway.org/) - 一些 JavaScript 最佳实践。

- 工具集（Toolset）
  - [JavaScripting](https://www.javascripting.com/) - JavaScript 库、插件、框架资源。
  - [Javascript.FUN](https://www.javascript.fun/) - 在线网站，JavaScript 开发资源集合。
  - [best of js](https://bestofjs.org/)

- 其它（Other）
  - [ECMAScript 6 — New Features: Overview & Comparison](http://es6-features.org/) - ES6 新特性与旧代码差异对比。
  - [The Modern JavaScript Tutorial](https://javascript.info/) - 现代 JavaScript 教程。
  - [Learn Vanilla JavaScript](https://github.com/snipcart/learn-vanilla-js) - 原生 JS 学习资源。
  - [JSchallenger](https://www.jschallenger.com/) - 在线 JavaScript 编程训练。

### JS 工具库

*JavaScript tool libraries (browser-side), such as file manipulation, Canvas drawing, HTTP requests, etc.*

*see also 👉  [Node.JS-工具库](./awesome-dev-nodejs.md#工具库)*

- 实用工具（Utils）

- 文档对象模型（DOM）
  - [jQuery](https://jquery.com/) - 前几年非常流行的 DOM 操作工具库，处理了兼容性的细节问题。
    - [*You might not need jQuery*](http://youmightnotneedjquery.com/)
    - [Zepto.js](https://zeptojs.com/) - 兼容 jQuery API 的轻量级工具库，适合移动端使用。（ :warning: 不再更新）
    - [cash-dom](https://github.com/fabiospampinato/cash) - 轻量级 DOM 工具库，可作为 jQuery 的替代，但仅支持现代浏览器。
    - [Umbrella JS](https://umbrellajs.com/) - 可替代 jQuery 的轻量级工具库。
    - [Bliss.js](https://blissfuljs.com/index.html) - 基于原生 API 的轻量级工具库。
  - Lazy load
    - [Lozad.js](https://github.com/ApoorvSaxena/lozad.js) - 轻量、高性能图片懒加载工具，使用了 [Intersection Observer API](https://developer.mozilla.org/en-US/docs/Web/API/Intersection_Observer_API)。
    - [unlazy](https://unlazy.byjohann.dev/)
    - [imagesloaded](https://github.com/desandro/imagesloaded) - 检测图片何时加载完成。
    - [infinite-scroll](https://infinite-scroll.com/) - 无限滚动。
  - [clipboard.js](https://clipboardjs.com/) - 现代的粘贴板工具库。
  - [share-url](https://nigelotoole.github.io/share-url/) - 现代的链接分享。
  - [Tether](http://tether.io/) - 元素跟踪定位工具。
    - [popper.js](https://popper.js.org/) - 元素定位工具。
  - [Quicklink](https://getquick.link/) - 预请求视区内的资源，加快页面加载速度。
  - Dom operation
    - [fastdom](https://github.com/wilsonpage/fastdom) - 批处理 DOM 操作。
    - [morphdom](https://github.com/patrick-steele-idem/morphdom) - 以优化的方式更新 DOM。
  - Canvas
    - [print.js](https://printjs.crabbly.com/) - 网页打印工具。
    - [DOM to Image](https://github.com/tsayen/dom-to-image/) - 利用 HTML5 Canvas 生成 DOM 节点的快照图片。
      - [html2canvas](https://html2canvas.hertzen.com)
      - [rasterizeHTML.js](http://cburgmer.github.io/rasterizeHTML.js/)
      - [html-to-image](https://github.com/bubkoo/html-to-image)
      - [SnapDOM](https://zumerlab.github.io/snapdom/)
    - [signature_pad](https://szimek.github.io/signature_pad/) - 手写签名。
    - [atrament](https://github.com/jakubfiala/atrament) - 手绘。
  - [satori](https://github.com/vercel/satori) - 将 HTML 和 CSS 转换为 SVG。
  - [linkifyjs](https://github.com/Hypercontext/linkifyjs) - 处理文本中的链接、邮箱地址等，将其转为相应的 HTML 标签。

- 事件（Event）
  - BOM / Browser
    - [history](https://github.com/remix-run/history) - 管理页面路由。
    - [screenfull.js](https://github.com/sindresorhus/screenfull) - 跨浏览器的 `Fullscreen API`。
  - Mobile Event / Gestures
    - [Hammer.js](http://hammerjs.github.io/) - 支持移动端触摸事件，以及手势操作、多点触控。（ :warning: 不再维护）
    - [zingtouch](https://zingchart.github.io/zingtouch/) - （ :warning: 不再维护）
    - [interact.js](https://interactjs.io/)
    - [@use-gesture/vanilla](https://use-gesture.netlify.app/) - 轻量级。
    - [panzoom](https://github.com/anvaka/panzoom) - 平移缩放。
  - Keyboard Event
    - [Mousetrap](https://github.com/ccampbell/mousetrap) - 处理键盘事件。
    - [Hotkeys](https://wangchujiang.com/hotkeys/) - 处理键盘事件。
    - [Hotkey](https://github.com/github/hotkey) - 处理键盘事件。
  - [Selecto.js](https://github.com/daybrush/selecto) - 拖动选择元素，支持鼠标和触摸事件。
  - [Swapy](https://swapy.tahazsh.com/) - 使布局支持拖动交换。

- Cookie
  - [js-cookie](https://github.com/js-cookie/js-cookie) - 轻量的 Cookie 处理工具库。
  - [universal-cookie](https://github.com/reactivestack/cookies/tree/master/packages/universal-cookie)

- 搜索（Search）
  - [lunr.js](https://lunrjs.com/) - （ :warning: 不再更新）
  - [fuzzy](https://github.com/mattyork/fuzzy) - （ :warning: 不再更新）
  - [Stork](https://stork-search.net/)
  - [Orama Search](https://oramasearch.com/)
  - [Fuse.js](https://fusejs.io/) - 支持多字段搜索、加权搜索、以及高度可定制的模糊匹配算法。
  - [fuzzysort](https://github.com/farzher/fuzzysort) - 模糊搜索并排序。
  - [FlexSearch](https://github.com/nextapps-de/flexsearch)
  - [search-index](https://github.com/fergiemcdowall/search-index)
  - [MiniSearch](https://lucaong.github.io/minisearch/)
  - [pagefind](https://pagefind.app/) - 页面搜索工具。
  - [uFuzzy](https://github.com/leeoniya/uFuzzy) - 轻量、高效的模糊搜索。
  - [match-sorter](https://github.com/kentcdodds/match-sorter) - 

- 客户端数据库（Client Database）
  - [localForage](https://github.com/localForage/localForage) - 离线存储，对 IndexedDB、WebSQL、localStorage 的封装。
  - [SQL.js](https://sql.js.org/)
  - [LokiJS](https://github.com/techfort/LokiJS) - 文档型内存数据库。
  - [lowdb](https://github.com/typicode/lowdb) - 本地 JSON 数据库。
  - [Dexie](https://dexie.org/) - 对 IndexedDB API 的轻量级封装。

- 多线程（Web Worker）
  - [Comlink](https://github.com/GoogleChromeLabs/comlink) - 使 `Web Worker` 的使用更加简单、方便，**Chrome 实验室发布**。
  - [web-worker](https://github.com/developit/web-worker) - 跨平台的 `Web Worker` 实现， 支持 Node.js 与 Web 浏览器环境。

- 文件（File）
  - utils
    - [FileSaver.js](https://github.com/eligrey/FileSaver.js/) - Web 浏览器客户端文件保存 api 实现。
    - [StreamSaver.js](https://github.com/jimmywarting/StreamSaver.js) - Web 浏览器客户端异步保存文件 api 实现，解决了 FileSaver 的大小限制问题。
  - image
    - [Jimp](https://jimp-dev.github.io/jimp/) - 图片操作库。
    - [Pica](http://nodeca.github.io/pica/demo/) - 图片质量调整。
    - [merge-images](https://github.com/lukechilds/merge-images) - 图片拼接合并。
    - [blurify](https://github.com/JustClear/blurify) - 图片模糊化。
    - [Compressor.js](https://fengyuanchen.github.io/compressorjs/) - 图片压缩。
    - [Lena.js](https://fellipe.com/demos/lena-js/) - 图片滤镜。
    - [image-js](https://github.com/image-js/image-js) - 图片数据科学处理。
  - audio / video
    - [howler.js](https://howlerjs.com/) - 强大的音频处理工具库，支持所有的编解码器，跨浏览器支持。
    - [Mediabunny](https://github.com/Vanilagy/mediabunny)
  - svg
    - [Trianglify](https://github.com/qrohlf/trianglify) - 通过算法生成三角网 SCG 背景图。( :point_right: <https://trianglify.io/>)

- 套接字（Socket / TCP）
  - [socket.io-client](https://socket.io/) - 优秀的实时通信客户端框架。
  - [sockjs-client](https://github.com/sockjs/sockjs-client) - 实时工具库，支持多种语言实现的后端。

- WebRTC
  - [PeerJS](https://peerjs.com/) - 对 `WebRTC` API 的简单抽象。

- 其它（Other）
  - [HyperFormula](https://handsontable.github.io/hyperformula/) - 计算引擎，商业产品 Handsontable 团队维护。

[`Go Top ↑`](#awesome-web-front-end-list)

## TypeScript

> [TypeScript 官网](https://www.typescriptlang.org/) - JavaScript 超集，强类型语言。

- [TypeScript Performance Tips](https://github.com/microsoft/TypeScript/wiki/Performance) - TypeScript 性能优化，**官方**。
- [typescript-cheatsheet](https://rmolinamir.github.io/typescript-cheatsheet/) - TypeScript 备忘单。
- [TypeScript Deep Dive](https://basarat.gitbook.io/typescript/) - 深入理解 TypeScript 相关概念知识。
- [type-challenges](https://github.com/type-challenges/type-challenges)
  
- 工具（Tools）
  - [TypeScriptToLua](https://typescripttolua.github.io/) - 用 TypeScript 编写 Lua。
  - [type-fest](https://github.com/sindresorhus/type-fest) - 包含一系列工具类型的库。
  - [api-extractor](https://api-extractor.com/) - 帮助更好的管理 TypeScript 编写的包。
  - [ts-reset](https://github.com/total-typescript/ts-reset) - 增强内置类型。
  - [tsdiagram](https://tsdiagram.com/) - 可视化类型定义。
  - [tsc-alias](https://github.com/justkey007/tsc-alias) - 支持为生成的 js 文件添加扩展名。

[`Go Top ↑`](#awesome-web-front-end-list)

## UI 资源

*UI resources.*

[21st.dev](https://21st.dev/) - 为设计师提供的 npm 平台。

### 字体图标

[*👉 设计工具 - 字体图标*](./awesome-design.md#字体图标)

### UI 设计系统

*Some open source, shared UI design kits.*

- [Primer](https://primer.style/) - GitHub 设计，包含组件库、图标等资源，**GitHub 官方发布**。
- [Material Design](https://material.io/) - Material 设计，包含组件库、图标等资源，**Google 公司发布**。
- [Fluent UI](https://developer.microsoft.com/en-us/fluentui) - Fluent UI，包含组件库、图标等资源，**Microsoft 公司发布**。
- [Carbon](https://www.carbondesignsystem.com/) - Carbon 设计，包含组件库、图标、数据可视化工具等资源，**IBM 公司发布**。
- [Spectrum](https://spectrum.adobe.com/) - Spectrum 设计，包含组件库、图标、字体等资源，**Adobe 公司发布**。
- [Ant Design](https://ant.design/) - Ant 设计，包含组件库、图标、数据可视化工具等资源，**阿里巴巴公司发布**。
- [TOAST UI](https://ui.toast.com/) - 包含日历、编辑器、网格组件，以及图表库，**NHN 公司发布**。

### UI 组件

*UI Component*

*[Open UI](https://open-ui.org/)*

[Bit](https://bit.dev/)，共享组件发布平台。

#### 组件库

*UI component library, providing a set of components with consistent design style.*

##### Bootstrap

- [Bootstrap](https://getbootstrap.com/) - 最流行的 CSS UI 框架，**Twitter 公司发布**。
- [Bootswatch](https://bootswatch.com/) - 开源免费的 Bootstrap 主题集合，**非官方**。
- [MDB](https://mdbootstrap.com/) - 基于 Bootstrap 实现 Material Design 的 UI 组件库，**非官方**。

##### Material Design

- [Material Design Lite](https://getmdl.io/) - 基于 Material Design 的轻量级 CSS UI 框架，**Google 官方发布**。（ :warning: 不再更新）
- [Material Components Web](https://material.io/develop/) - 基于 Material Design 的 Web 组件库，**Google 官方实现**。
- [Materialize](https://materializecss.com/) - 最流行的实现了 Google Material Design 的 CSS UI 框架。

#### Animation Components

- [Magic UI](https://github.com/magicuidesign/magicui) - 动画组件。
- [Spark UI](https://spark-ui.dev/) - 动画组件。
- [Aceternity UI](https://ui.aceternity.com/)
- [Animate UI](https://animate-ui.com/)

#### AI Chat

- [LangUI](https://www.langui.dev/)

##### 其它（Others）

- [shadcn/ui](https://ui.shadcn.com/)
  - [tweakcn.com](https://tweakcn.com/) - 设计 shadcn/ui 主题。
- [UIkit](https://getuikit.com/) - 轻量级的现代化前端模块化 CSS 框架。
- [Framework7](https://framework7.io/) - 跨平台 UI 库，支持 Android/ios/Desktop 平台，且主题样式设计适配相应平台。
  - [Tailwind Mobile](https://tailwind-mobile.com/)
- [Onsen UI](http://s.onsen.io/) - 跨平台 UI 库，支持 Android/ios 平台，且主题样式设计适配相应平台。
- [Metro 4](https://metroui.org.ua/)
- [Bulma](https://bulma.io/)
- [Office UI Fabric Core](https://developer.microsoft.com/en-us/fabric) - Office 风格的 UI 库，**Microsoft 公司发布**。
- [carbon-components](https://www.carbondesignsystem.com/get-started/develop/vanilla) - Carbon 设计风格，**IBM 公司发布**。
- [Spectrum CSS](https://opensource.adobe.com/spectrum-css/) - Spectrum 设计，**Adobe 公司发布**。
- [Pure.CSS](https://purecss.io/) - 一组小的，响应式的 CSS 模块。
- [Pico.css](https://picocss.com/) - 极小的针对语义化 HTML 的 CSS 框架。
- [Layui](https://www.layui.com/) - 适合后端开发使用。
- [Semantic UI](https://semantic-ui.com) - 很受欢迎的组件库。（ :warning: 不再更新）
- [Skeleton](http://getskeleton.com/) - 简单的响应式 CSS 框架。（ :warning: 不再更新）
- [egjs](https://naver.github.io/egjs/) - 提供多个可用的独立组件。
- [Theme UI](https://theme-ui.com/) - 设计图框架。
- [WebTUI](https://webtui.ironclad.sh/) - 命令行终端风格。

#### 独立组件

*Independent UI components, only providing component modules that implement an interactive function.*

- 表单组件（Form）
  - [Cleave.js](https://nosir.github.io/cleave.js/) - 格式化输入框。
  - [imask.js](https://imask.js.org/)
  - [tagify](https://yaireo.github.io/tagify/) - 标签输入框。
  - [flatpickr](https://flatpickr.js.org/) - 时间日期选择器。
  - [layDate](https://layuion.com/docs/modules/laydate.html) - 时间日期选择器。
  - [Choices.js](https://choices-js.github.io/Choices/) - 轻量的，可配置的输入框和选择器。
  - [PicMo](https://picmojs.com/) - Emoji 表情选择器。

- 轮播（Carousel）
  - [Swiper](https://swiperjs.com/)
  - [slick-carousel](https://kenwheeler.github.io/slick/) - 功能丰富的轮播组件。（ :warning: 不再更新）
  - [Glider.js](https://nickpiscitelli.github.io/Glider.js/) - 轻量级滑动组件。
  - [Flickity](https://flickity.metafizzy.co/)
  - [lory.js](http://loryjs.github.io/lory/) - 轻量级滑动组件。（ :warning: 不再更新）
  - [keen-slider](https://keen-slider.io/) - 轻量级滑动组件。
  - [Siema](https://pawelgrzybek.github.io/siema/) - 无任何依赖的轻量级轮播组件。（ :warning: 不再维护）
  - [Flicking](https://naver.github.io/egjs-flicking/)
  - [splide.js](https://splidejs.com/) - 轻量的轮播组件。

- Lightbox
  - [GLightbox](https://github.com/biati-digital/glightbox)
  - [spotlight](https://nextapps-de.github.io/spotlight/)
  - [lightGallery](https://www.lightgalleryjs.com/)
  - [Parvus](https://github.com/deoostfrees/Parvus)

- 模态框（Modal box）
  - [SweetAlert](https://sweetalert.js.org/) - 浏览器 Alert 弹框的替代，更漂亮美观。（ :warning: 不再更新）
  - [SweetAlert2](https://sweetalert2.github.io/) - SweetAlert 的继承者。
  - [Noty](https://ned.im/noty/) - 浏览器 Alert 弹框的替代，提供动画效果。（ :warning: 不再更新）

- 图片浏览（Image Browse）
  - [Viewer.js](https://fengyuanchen.github.io/viewerjs/) - 图片列表预览。
  - [Image Compare Viewer](https://image-compare-viewer.netlify.app/) - 图片对比预览。
  - [Cropper.js](https://fengyuanchen.github.io/cropperjs/) - 图片裁剪。
  - [Medium Zoom](https://medium-zoom.francoischalifour.com/) - 图片缩放预览。

- 表格（Table）
  - [Grid.js](https://gridjs.io/) - 高级表格插件。
  - [Frappe Datatable](https://frappe.io/datatable)
  - [RevoGrid](https://revolist.github.io/revogrid/)
  - [Cheetah-Grid](https://future-architect.github.io/cheetah-grid/)
  - [Glide Data Grid](https://grid.glideapps.com/) - 快速的高性能的网格组件。

- H5 媒体（Audio & Video）
  - [hls.js](https://github.com/video-dev/hls.js) - `HLS` 协议支持。
  - [video.js](https://videojs.com/) - 兼容大部分视频格式的视频播放器。
  - [MediaElement.js](http://www.mediaelementjs.com/) - 非常漂亮的视、音频播放器。
  - [Plyr](https://plyr.io/) - 很棒的视、音频播放器。
  - [clappr](http://clappr.io/) - 视频播放器。
  - [APlayer](https://aplayer.js.org/) - 非常漂亮的音乐播放器。
  - [DPlayer](http://dplayer.js.org/) - 视频播放器。
  - [Vime](https://vimejs.com/) - 视频播放器。
  - [Artplayer](https://artplayer.org/) - 全功能 H5 播放器。
  - [moovie](https://mooviejs.com/) - 转为电影播放的播放器。
  - [wavesurfer.js](https://wavesurfer-js.org/) - 音频可视化。
  - [shaka-player](https://github.com/google/shaka-player) - 视频播放器。

- 文件上传（File Upload）
  - [FilePond](https://pqina.nl/filepond/) - 文件上传。
  - [DropzoneJS](https://www.dropzonejs.com/) - 文件上传组件，支持拖放文件、图片预览功能。

- 拖拽布局（Drag Layout）
  - [Muuri](https://muuri.dev/) - 支持拖放布局、过滤动画等。（ :warning: 不再维护）
  - [Packery](https://packery.metafizzy.co/)
  - [gridstack.js](https://gridstackjs.com/)
  - [DragSelect](https://dragselect.com/) - 拖放布局，拖拽框选。
  - [plain-draggable](https://anseki.github.io/plain-draggable/)
  - [draggable](https://shopify.github.io/draggable/)
  - [DFlex](https://github.com/dflex-js/dflex)

- 列表与网格（List & Grid）
  - [List.js](https://listjs.com/) - 为列表提供过滤、排序等功能。
  - [Dragula](https://bevacqua.github.io/dragula/) - 支持拖放排序的列表组件。（ :warning: 不再维护）
  - [SortableJS](https://sortablejs.github.io/Sortable/) - 支持拖放排序的列表组件，支持 React.js、Vue.js 等。
  - [InfiniteGrid](https://naver.github.io/egjs-infinitegrid/) - 无限网格布局。
  - [Masonry](https://github.com/desandro/masonry) - 堆砌、瀑布流布局。

- 过滤器（Filter）
  - [Isotope](https://isotope.metafizzy.co/) - 列表过滤动画。
  - [FilterizR](https://yiotis.net/filterizr/) - 过滤搜索动画。

- 用户引导（User guided tours）
  - [Driver.js](https://kamranahmed.info/driver.js/)
  - [Shepherd](https://shepherdjs.dev/)
  - [intro.js](https://introjs.com/) - **商业收费**。

- 编辑器（Editor）
  - [ProseMirror](https://prosemirror.net/) - 用来构建富文本编辑器的工具包。
  - [TOAST UI Editor](https://ui.toast.com/tui-editor/) - 所见即所得编辑器。
  - [slate](https://www.slatejs.org/)
    - [Platejs](https://platejs.org/)
  - [Quill](https://quilljs.com/)
  - [Editor.js](https://editorjs.io/)
  - [CodeMirror](https://codemirror.net/) - 代码编辑器。
  - [Ace Editor](https://ace.c9.io/) - 代码编辑器。
  - [Monaco Editor](https://microsoft.github.io/monaco-editor/) - 代码编辑器，VSCode 底层编辑器。
  - [Lexical](https://lexical.dev/)
  - [Trix](https://trix-editor.org/) - 富文本编辑器。
  - [BlockNote](https://www.blocknotejs.org/) - 基于块的富文本编辑器。
  - [overtype](https://github.com/panphora/overtype)

- 窗口布局（Window layout）
  - [WinBox](https://nextapps-de.github.io/winbox/) - 窗口组件。
  - [golden-layout](http://golden-layout.com/) - 多窗口布局管理。
  - [split.js](https://split.js.org/) - 可拆分调整大小的窗口布局。

- HTML 邮件（HTML Email）
  - [mjml](https://mjml.io/)

- 控制器面板（Controller Panel）
  - [Tweakpane](https://cocopon.github.io/tweakpane/)
  - [lil-gui](https://lil-gui.georgealways.com/)
  - [dat.gui](https://github.com/dataarts/dat.gui)

- 其它（Others）
  - [NProgress](https://ricostacruz.com/nprogress/) - 页面顶部进度条，加载指示器。
    - [PACE](https://codebyzach.github.io/pace/) - 页面加载指示器。
  - [TOAST UI Calendar](https://github.com/nhn/tui.calendar) - 强大的日历日程组件。
    - [FullCalendar](https://fullcalendar.io/) - 日历日程组件。
  - [fullPage](https://alvarotrigo.com/fullPage/) - 全屏滚动页面，**商业许可**。
  - [mailgo](https://mailgo.dev/) - 邮件和电话系统行为。
  - [PulltoRefresh](https://www.boxfactura.com/pulltorefresh.js/) - 下拉刷新。
  - [Holder.js](http://holderjs.com/) - 图像占位符。
  - [simple-drawing-board.js](https://github.com/leader22/simple-drawing-board.js) - 简单画板。
  - [simple-keyboard](https://virtual-keyboard.js.org/) - 虚拟键盘。
  - [Tippy.js](https://atomiks.github.io/tippyjs/) - 工具提示组件。
  - [Smooth Scrollbar](https://idiotwu.github.io/smooth-scrollbar/) - 自定义滚动条，替代原生滚动事件。
    - [OverlayScrollbars](https://github.com/KingSora/OverlayScrollbars) - 自定义滚动条。
    - [BetterScroll](https://better-scroll.github.io/docs/en-US/)
  - [sharer.js](https://ellisonleao.github.io/sharer.js/) - 创建社交网站分享按钮。
  - [ninja-keys](https://github.com/ssleptsov/ninja-keys) - 为页面添加键盘快捷键导航功能界面。
  - [Atropos](https://atroposjs.com/) - 轻量的用于创建 3D 悬停视差效果的组件。
  - [Barba.js](https://barba.js.org/) - 在页面之间创建平滑的过渡动画。

### UI 模板

*UI template.*

- [tabler](https://tabler.io/) - **开源免费**的可视化管理页面模板。

[`Go Top ↑`](#awesome-web-front-end-list)

## 开发框架

*Web front-end development framework (library).*

- virtual DOM
  - [React.js](https://reactjs.org/) -  数据驱动的视图库，Facebook 公司发布。
    - [*Awesome-React.js*](./awesome-dev-web-reactjs.md)
    - [htm](https://github.com/developit/htm) - 直接在浏览器中编写 React 组件。
  - [Vue.js](https://vuejs.org/)
  - [Hyperapp](https://hyperapp.dev/) - 轻量的，纯函数式，声明式开发框架。
  - [Snabbdom](https://github.com/snabbdom/snabbdom) - 基于虚拟 DOM 机制，模块化、高性能开发框架。
  - [mithril.js](https://mithril.js.org/)
  - [blockdom](https://github.com/ged-odoo/blockdom)

- MVC
  - [Backbone.js](https://backbonejs.org/) - 为 Web 应用开发引入 MVC 模型概念。

- MVVM
  - [Knockout.js](https://knockoutjs.com/) - （ :warning: 不再更新）

- [Angular.js](https://angularjs.org/) - 一个比较重型的功能齐全的前端开发框架，Google 公司发布。（ :warning: 不再更新）
  - [Angular](https://angular.io/) - Angular.js 的继承者，支持全平台开发。

- [Ember.js](https://emberjs.com/) - 基于 Glimmer 引擎的 Web 全栈框架。
  - [Glimmer.js](https://glimmerjs.com/) - DOM 渲染引擎。

- [Svelte](https://svelte.dev/) - 更轻量的前端 UI 库。
  - [Sapper](https://sapper.svelte.dev/) - 基于 Svelte 的 Web App 开发框架。

- [Web Components](https://developer.mozilla.org/en-US/docs/Web/Web_Components)
  - [LitElement](https://lit-element.polymer-project.org/) - 用于创建 Web 组件的基类工具库。
  - [Hybrids](https://hybrids.js.org/) - 用于创建 Web 组件的 UI 库。
  - [Riot.js](https://riot.js.org/) - 基于组件的 UI 库。
  - [stencil.js](https://stenciljs.com/)

- [Marko](https://markojs.com/) - 声明式、响应式开发框架，流式渲染。
- [Inferno](https://infernojs.org/) - 类 React API 的 UI 库。
- [Solid](https://www.solidjs.com/) - 纯粹的反应式框架，基于 React 的理念，底层实现不再使用虚拟 DOM。
- [Alpine.js](https://alpinejs.dev/) - 轻量的 JavaScript 框架。
- [Aurelia](https://aurelia.io/)
- [Astro](https://astro.build/)
- [htmx](https://htmx.org/) - 轻量级属性指令驱动 Web 开发。

- Web 浏览器扩展（Web Browser Extension）
  - [WXT](https://wxt.dev/)

[`Go Top ↑`](#awesome-web-front-end-list)

## 应用状态管理

*Application state management tool for modern web application development.*

（Recommend）Redux 生态技术，:point_right: <https://github.com/markerikson/redux-ecosystem-links>

- [Redux](https://redux.js.org/)
  - [Redux Thunk](https://github.com/reduxjs/redux-thunk) - 中间件，提供异步支持，**官方发布**。
  - [Redux-Saga](https://redux-saga.js.org/) - 提供异步支持，比 Redux Thunk 功能更丰富，易于测试。
  - [Reselect](https://github.com/reduxjs/reselect) - 状态缓存，提高性能，**官方发布**。
  - [Redux-Persist](https://github.com/rt2zz/redux-persist) - 状态持久化。
  - [Redux Logger](https://github.com/LogRocket/redux-logger) - 中间件，调试工具，追踪状态变更日志。
  - [Redux DevTools](https://github.com/reduxjs/redux-devtools) - Chrome 插件，调试工具，追踪状态变更日志，重放、快照等功能。
  - [Redux Toolkit](https://redux-toolkit.js.org/) - 集成大部分第三方库、预配置的工具套件，使 Redux 更易于使用，**官方发布**。
  - [Rematch](https://rematch.github.io/rematch/) - 对 Redux 进行了封装，提供更简单、更易理解、更容易使用的 API。
- [MobX](https://mobx.js.org/)
- [Flux](https://facebook.github.io/flux/) - 应用状态管理，**Facebook 公司发布**。（ :warning: 不再积极更新）
- [xstate](https://github.com/statelyai/xstate) - 基于状态机模型。

- Tools
  - [Immutable.js](https://immutable-js.github.io/immutable-js/) - 不可变数据。
  - [Immer](https://immerjs.github.io/immer/) - 不可变数据。
  - [Mutative](https://mutative.js.org/) - 比 Immer 性能更高。

[`Go Top ↑`](#awesome-web-front-end-list)

## PWA

*[Progressive web apps](https://developer.mozilla.org/en-US/docs/Web/Progressive_web_apps).*

- [*PWA Inside*](https://pwainside.com/) - *PWA 应用资源和商店。*
- [Progressive Web Apps](https://web.dev/progressive-web-apps/) - PWA 应用相关文章。
- [Add a web app manifest](https://web.dev/add-manifest/) - PWA 应用 `manifest.webmanifest` 文件中建议的字段。
- [What PWA Can Do Today](https://whatpwacando.today/) - 在线测试 PWA 应用可以调用的 Web API。
- [OpenPWA](https://openpwa.net/zh/) - 渐进式 Web 应用技术参考站：兼容性表、各平台（iOS Safari 等）安装与推送行为说明、开发指南，中英双语。
- [Progressier](https://progressier.com/) - 轻松创建 PWA。
- [WorkBox](https://developers.google.com/web/tools/workbox/) - Google 专门为构建 PWA （Progressive Web App，渐进式 Web 应用）提供的一套开发工具，支持多个平台，并提供了方便的 webpack 插件。

[`Go Top ↑`](#awesome-web-front-end-list)

## 深入探索

*Explore the principles behind the technology, the underlying architecture, etc.*

### JS 引擎/运行时

*Javascript Engine/Runtime.*

- 核心库（Core Library）
  - [SpiderMonkey](https://developer.mozilla.org/en-US/docs/Mozilla/Projects/SpiderMonkey) - Firefox 浏览器 JS 引擎，**Mozilla 开发**。
  - [QuickJS](https://bellard.org/quickjs/)
  - [JavaScriptCore](http://trac.webkit.org/wiki/JavaScriptCore)
  - [Hermes](https://hermesengine.dev/) - 为 React Native 准备的 JS 引擎，**Facebook 开发**。

- 实现分析（Implementation Analysis）
  - [Tasks, microtasks, queues and schedules](https://jakearchibald.com/2015/tasks-microtasks-queues-and-schedules/) - JS 中的任务、微任务、队列和调度过程。
    - [JavaScript Visualizer 9000](https://www.jsv9000.app/) - 可视化脚本执行，任务队列，微任务队列，UI 更新的过程。
    - [Shared Event-loop for Same-Origin Windows](https://hassansin.github.io/shared-event-loop-among-same-origin-windows) - 同源窗口可能会共享事件循环。
  - [JavaScript Event Loop vs Node JS Event Loop](https://blog.insiderattack.net/javascript-event-loop-vs-node-js-event-loop-aea2b1b85f5c) - 浏览器中的 JS 事件循环。
  - [ES modules: A cartoon deep-dive](https://hacks.mozilla.org/2018/03/es-modules-a-cartoon-deep-dive/) - ES module 的实现分析。
    - [import-maps](https://github.com/WICG/import-maps) - `importmap` 规范。

### 抽象语法树

*Abstract syntax tree.*

- [Read JavaScript Source Code, Using an AST](https://www.digitalocean.com/community/tutorials/js-traversing-ast) - 文章，通过 AST 了解 JavaScript 源码。
- [AST Explorer](https://astexplorer.net/) - 在线预览 JavaScript 代码片段的 AST。
- [ts-ast-viewer](https://ts-ast-viewer.com/) - 语法抽象树查看器。

### 性能分析

*Performance analysis.*

- 概念（Concept）
  - [Web Vitals](https://web.dev/vitals/) - Web 性能指标，Google 提出，并提供 npm 工具包。
  - [Front-End Performance Checklist 2021](https://www.smashingmagazine.com/2021/01/front-end-performance-2021-free-pdf-checklist/) - 前端性能检查清单。

- 工具（Tools）
  - [Perfume.js](https://zizzamia.github.io/perfume/) - 性能监控工具。
  - [stats.js](http://mrdoob.github.io/stats.js/) - 性能监控调试面板。
  - [fpsmeter](https://github.com/darsain/fpsmeter) - FPS 监视器。

- 其它（Others）
  - [Maybe you don't need Rust and WASM to speed up your JS](https://mrale.ph/blog/2018/02/03/maybe-you-dont-need-rust-to-speed-up-your-js.html)

### 应用架构

*Application architecture patterns.*

- [Jamstack](https://jamstack.org/) - 一种构建现代 Web 应用或网页的架构模式。
- [Theoretical foundations for server-side rendering and static-rendering](https://htmlpreview.github.io/?https://github.com/lbke/ssr-theory/blob/main/readme.html)

### 其它

*something more in-depth.*

- [What does 100% mean in CSS](https://wattenberger.com/blog/css-percents) - CSS 中 `100%` 的含义。
- [The complete guide to CSS media queries](https://polypane.app/blog/the-complete-guide-to-css-media-queries/)
- [Web Applications 101](https://www.robinwieruch.de/web-applications/)
- [The Super Tiny Compiler](https://github.com/jamiebuilds/the-super-tiny-compiler) - 了解一些编译原理。
- [Client-side Rendering](https://github.com/theninthsky/client-side-rendering) - 客户端渲染案例研究。

[`Go Top ↑`](#awesome-web-front-end-list)

## 更多

*More useful related resources.*

### CDN

*Content distribution network, static resource hosting.*

- Global
  - [jsDelivr](https://www.jsdelivr.com/)
  - [UNPKG](https://unpkg.com/)
  - [cdnjs](https://cdnjs.com/)
  - [Google Hosted Libraries](https://developers.google.com/speed/libraries/)
  - **ES Module** 格式
    - [ESM](https://esm.sh/)
    - [Skypack](https://www.skypack.dev/)
    - [jspm](https://jspm.org/)

- China
  - [BootCDN](https://www.bootcdn.cn/) - Bootstrap 中文网维护，cdnjs 的国内同步源。
  - [75CDN](https://cdn.baomitu.com) - 奇虎 360 前端团队奇舞团维护。
  - [Staticfile CDN](https://staticfile.org/) - 七牛云与掘金维护。
  - [loli.net](https://css.loli.net/) - cdnjs 的国内同步源。

### 在线工具

*Some online resources, such as CDN, image compression tools, online IDE, etc.*

- Web 安全（Web Security）
  - [SRI Hash Generator](https://www.srihash.org/) - [SRI](https://www.w3.org/TR/SRI/) 的 hash 生成。

- Web 优化（Web Optimization）
  - [Lighthouse](https://developers.google.com/web/tools/lighthouse/) - Google 提供的一个网站优化检测分析工具，已被集成在 Chrome 开发工具中，也可以作为 Chrome 扩展或者命令行工具使用，**Google 官方提供**。
  - [PageSpeed Insights](https://developers.google.com/speed/pagespeed/insights/) - Google 提供的在线网站性能检测工具，提供优化建议和技巧，**Google 官方提供**。
  - [Mobile Friendly](https://search.google.com/test/mobile-friendly) - 测试网页是否移动端友好。
  - [webhint](https://webhint.io/) - 类似 Lighthouse，**OpenJS 基金会**项目。
  - [Waterfaller](https://waterfaller.dev/) - 用来分析站点网络请求并提供优化建议的工具。
  - [Yellow Lab  Tools](https://yellowlab.tools/) - 站点分析优化工具。
  - [Varvy SEO tool](https://varvys.com/) - 一个在线网站 SEO、性能检测工具，提供优化建议和技巧。
  - [What Web Can Do](https://whatwebcando.today/) - 可以检测当前设备所支持的 Web API，主要检测硬件设备传感器等，**非官方网站**。

- 其它（Others）
  - [bit](https://bit.dev/) - 构建可重用组件的协作平台。
  - [Prettier Playground](https://prettier.io/playground/) - Prettier 代码格式化工具的在线版本。

### 其它

*Other unclassified resources.*

- [JavaScript Open Source Award](https://osawards.com/javascript/) - JavaScript 开源项目奖，**非官方**。
- [You Don't Need](https://github.com/you-dont-need) - 随着语言规范的更新，一些第三方工具库可以不再使用，用原生 JS 来实现。

[`Go Top ↑`](#awesome-web-front-end-list)
