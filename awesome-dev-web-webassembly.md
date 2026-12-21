---
title: WebAssembly
description: WebAssembly 学习资源、工具链与示例项目。
---

<div align="center">
  <h1>Awesome-WebAssembly-List</h1>

  <p>:heart: 收藏列表 - :+1: 很棒的 WebAssembly 技术工具等。</p>
  <p><i>Favorites list - Great WebAssembly technical tools, etc.</i></p>
</div>

<br />

## 目录

*Resource navigation list.*

- [技术标准规范（Technical Standard Specification）](#技术标准规范)
- [技术参考文档（Technical Reference Document）](#技术参考文档)
- [构建工具（Build Tool）](#构建工具)
  - [工具链（Tool chain）](#工具链)
  - [编译器（Compiler）](#编译器)
  - [运行时（Runtime）](#运行时)
  - [编辑器（Editor）](#编辑器)
- [工具库（Tool Library）](#工具库)

## 技术标准规范

*Technical Standard Specification.*

- [WebAssembly](https://webassembly.org/) - 新型字节码格式，可将其它语言编译后在 Web 浏览器中运行，**官方网站**。
- [WASI](https://wasi.dev/) - WebAssembly 系统接口标准，致力于在浏览器之外的环境中运行 WebAssembly。
- [Bytecode Alliance](https://bytecodealliance.org/) - 字节码联盟。

[`Go Top ↑`](#awesome-webassembly-list)

## 技术参考文档

_Technical reference document._

- [WebAssembly Guide](https://www.webassembly.guide/webassembly-guide/)

[`Go Top ↑`](#awesome-webassembly-list)

## 构建工具

_Build tools._

### 工具链

*Tool chain.*

- [Emscripten](https://emscripten.org/) - 用于编译为使用 LLVM 构建的 asm.js 和 WebAssembly 的工具链，可在 Web 浏览器中运行 C/C++ 代码。
- [Cheerp](https://www.leaningtech.com/cheerp/) - 与 Emscripten 类似。
- [AssemblyScript](https://www.assemblyscript.org/) - 类似 TypeScript 的可编译为 WASM 的语言。

### 编译器

- [Pyodide](https://pyodide.org/en/stable/index.html#) - Python 到 WebAssembly 的编译器。

### 运行时

*Runtime.*

- [Wasmer](https://wasmer.io/) - 轻量的 WebAssembly 运行时，支持 WASI 和 Emscripten。
- [Wasmtime](https://wasmtime.dev/) - WebAssembly 与 WASI 运行时。
- [Lucet](https://github.com/bytecodealliance/lucet) - 本机 WebAssembly 编译器和运行时。
- [Lunatic](https://lunatic.solutions/) - WebAssembly 运行时。
- [wasm3](https://github.com/wasm3/wasm3)

### 编辑器

- [WebAssembly Studio](https://webassembly.studio/) - 在线的 WebAssembly 编辑器，**Mozilla 发布**。
- [WebAssembly Cloud](https://webassembly.cloud/)

[`Go Top ↑`](#awesome-webassembly-list)

## 工具库

_Tool library._

- [spin](https://github.com/fermyon/spin) - 构建基于 WebAssembly 的微服务框架。
- [extism](https://extism.org/) - 跨语言框架。
- [WebVM](https://github.com/leaningtech/webvm) - 在浏览器中运行 Linux 系统。

- 数据库（Database）
  - [PGlite](https://pglite.dev/) - 在 Web 浏览器中运行 Postgres 数据库。

[`Go Top ↑`](#awesome-webassembly-list)
