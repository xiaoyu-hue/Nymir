# 第三方组件开源许可证清单

> 本文件依据 Nymir v1.9.0 的 `package-lock.json` 与实际安装依赖（`node_modules/*/package.json`）自动生成，生成日期：2026-11-28。
>
> **本清单如实记录各第三方组件的许可证与版权信息，不构成法律意见。**

## 1. 声明

Nymir 项目源码采用 [AGPL-3.0](./LICENSE) 授权，文档采用 [CC BY-NC-SA 4.0](./LICENSE-DOCS) 授权。**项目所使用的第三方开源组件，均保留其原有的开源许可证与版权声明，不因本项目的授权方式而改变。**

这些组件各自的版权归其原作者或权利人所有，使用、修改与分发须遵守其各自的许可证条款。本清单的目的是如实披露这些信息，方便使用者核查。

## 2. 概览

- 依赖包总数（去重后）：**570**
- 运行时依赖：**88**（其中 Nymir 直接声明 9 个，其余为传递依赖）
- 开发/构建依赖：**482**（其中 Nymir 直接声明 17 个）
- 可选依赖：**0**
- 存疑项（缺失或非标准许可证）：**0**

### 2.1 许可证分布（全部依赖）

| 许可证 | 数量 |
|---|---|
| [MIT](https://spdx.org/licenses/MIT) | 494 |
| [ISC](https://spdx.org/licenses/ISC) | 24 |
| [Apache-2.0](https://spdx.org/licenses/Apache-2.0) | 14 |
| [MPL-2.0](https://spdx.org/licenses/MPL-2.0) | 12 |
| [BlueOak-1.0.0](https://spdx.org/licenses/BlueOak-1.0.0) | 7 |
| [BSD-3-Clause](https://spdx.org/licenses/BSD-3-Clause) | 7 |
| [BSD-2-Clause](https://spdx.org/licenses/BSD-2-Clause) | 6 |
| [MIT-0](https://spdx.org/licenses/MIT-0) | 2 |
| [CC-BY-4.0](https://spdx.org/licenses/CC-BY-4.0) | 1 |
| [CC0-1.0](https://spdx.org/licenses/CC0-1.0) | 1 |
| [0BSD](https://spdx.org/licenses/0BSD) | 1 |
| (MIT OR CC0-1.0) | 1 |

### 2.2 许可证分布（运行时依赖）

| 许可证 | 数量 |
|---|---|
| [MIT](https://spdx.org/licenses/MIT) | 73 |
| [ISC](https://spdx.org/licenses/ISC) | 12 |
| [BSD-3-Clause](https://spdx.org/licenses/BSD-3-Clause) | 1 |
| [Apache-2.0](https://spdx.org/licenses/Apache-2.0) | 1 |
| [0BSD](https://spdx.org/licenses/0BSD) | 1 |

## 3. 运行时依赖（88 项）

随应用一同分发、在用户浏览器中实际运行的依赖。

| 组件 | 版本 | 许可证 | 类别 | 来源 |
|---|---|---|---|---|
| [@babel/runtime](https://github.com/babel/babel) | 7.29.7 | [MIT](https://spdx.org/licenses/MIT) | 传递依赖 | node_modules/@babel/runtime |
| [@noble/secp256k1](https://github.com/paulmillr/noble-secp256k1) | 3.2.0 | [MIT](https://spdx.org/licenses/MIT) | 传递依赖 | node_modules/@noble/secp256k1 |
| @trystero-p2p/core | 0.25.4 | [MIT](https://spdx.org/licenses/MIT) | 传递依赖 | node_modules/@trystero-p2p/core |
| @trystero-p2p/mqtt | 0.25.4 | [MIT](https://spdx.org/licenses/MIT) | 直接依赖 | node_modules/@trystero-p2p/mqtt |
| @trystero-p2p/nostr | 0.25.4 | [MIT](https://spdx.org/licenses/MIT) | 直接依赖 | node_modules/@trystero-p2p/nostr |
| @trystero-p2p/torrent | 0.25.4 | [MIT](https://spdx.org/licenses/MIT) | 直接依赖 | node_modules/@trystero-p2p/torrent |
| [@types/node](https://github.com/DefinitelyTyped/DefinitelyTyped) | 24.13.3 | [MIT](https://spdx.org/licenses/MIT) | 直接依赖(开发) | node_modules/@types/node |
| [@types/react](https://github.com/DefinitelyTyped/DefinitelyTyped) | 19.2.18 | [MIT](https://spdx.org/licenses/MIT) | 直接依赖(开发) | node_modules/@types/react |
| [@types/readable-stream](https://github.com/DefinitelyTyped/DefinitelyTyped) | 4.0.24 | [MIT](https://spdx.org/licenses/MIT) | 传递依赖 | node_modules/@types/readable-stream |
| [@types/ws](https://github.com/DefinitelyTyped/DefinitelyTyped) | 8.18.1 | [MIT](https://spdx.org/licenses/MIT) | 传递依赖 | node_modules/@types/ws |
| [abort-controller](https://github.com/mysticatea/abort-controller) | 3.0.0 | [MIT](https://spdx.org/licenses/MIT) | 传递依赖 | node_modules/abort-controller |
| [ansi-regex](chalk/ansi-regex) | 5.0.1 | [MIT](https://spdx.org/licenses/MIT) | 传递依赖 | node_modules/ansi-regex |
| [ansi-styles](chalk/ansi-styles) | 4.3.0 | [MIT](https://spdx.org/licenses/MIT) | 传递依赖 | node_modules/wrap-ansi/node_modules/ansi-styles |
| [base64-js](https://github.com/beatgammit/base64-js) | 1.5.1 | [MIT](https://spdx.org/licenses/MIT) | 传递依赖 | node_modules/base64-js |
| [bl](https://github.com/rvagg/bl) | 6.1.6 | [MIT](https://spdx.org/licenses/MIT) | 传递依赖 | node_modules/bl |
| [broker-factory](https://github.com/chrisguttandin/broker-factory) | 3.1.15 | [MIT](https://spdx.org/licenses/MIT) | 传递依赖 | node_modules/broker-factory |
| [buffer](https://github.com/feross/buffer) | 6.0.3 | [MIT](https://spdx.org/licenses/MIT) | 传递依赖 | node_modules/buffer |
| [buffer-from](LinusU/buffer-from) | 1.1.2 | [MIT](https://spdx.org/licenses/MIT) | 传递依赖 | node_modules/buffer-from |
| [camelcase](sindresorhus/camelcase) | 5.3.1 | [MIT](https://spdx.org/licenses/MIT) | 传递依赖 | node_modules/camelcase |
| [cliui](http://github.com/yargs/cliui) | 6.0.0 | [ISC](https://spdx.org/licenses/ISC) | 传递依赖 | node_modules/cliui |
| [color-convert](Qix-/color-convert) | 2.0.1 | [MIT](https://spdx.org/licenses/MIT) | 传递依赖 | node_modules/color-convert |
| [color-name](https://github.com/colorjs/color-name) | 1.1.4 | [MIT](https://spdx.org/licenses/MIT) | 传递依赖 | node_modules/color-name |
| [commist](https://github.com/mcollina/commist) | 3.2.0 | [MIT](https://spdx.org/licenses/MIT) | 传递依赖 | node_modules/commist |
| [concat-stream](http://github.com/maxogden/concat-stream) | 2.0.0 | [MIT](https://spdx.org/licenses/MIT) | 传递依赖 | node_modules/concat-stream |
| [csstype](https://github.com/frenic/csstype) | 3.2.3 | [MIT](https://spdx.org/licenses/MIT) | 传递依赖 | node_modules/csstype |
| [debug](https://github.com/debug-js/debug) | 4.4.3 | [MIT](https://spdx.org/licenses/MIT) | 传递依赖 | node_modules/debug |
| [decamelize](sindresorhus/decamelize) | 1.2.0 | [MIT](https://spdx.org/licenses/MIT) | 传递依赖 | node_modules/decamelize |
| [dijkstrajs](https://github.com/tcort/dijkstrajs) | 1.0.3 | [MIT](https://spdx.org/licenses/MIT) | 传递依赖 | node_modules/dijkstrajs |
| [emoji-regex](https://github.com/mathiasbynens/emoji-regex) | 8.0.0 | [MIT](https://spdx.org/licenses/MIT) | 传递依赖 | node_modules/emoji-regex |
| [event-target-shim](https://github.com/mysticatea/event-target-shim) | 5.0.1 | [MIT](https://spdx.org/licenses/MIT) | 传递依赖 | node_modules/event-target-shim |
| [events](https://github.com/Gozala/events) | 3.3.0 | [MIT](https://spdx.org/licenses/MIT) | 传递依赖 | node_modules/events |
| [fast-unique-numbers](https://github.com/chrisguttandin/fast-unique-numbers) | 9.0.27 | [MIT](https://spdx.org/licenses/MIT) | 传递依赖 | node_modules/fast-unique-numbers |
| [find-up](sindresorhus/find-up) | 4.1.0 | [MIT](https://spdx.org/licenses/MIT) | 传递依赖 | node_modules/find-up |
| [get-caller-file](https://github.com/stefanpenner/get-caller-file) | 2.0.5 | [ISC](https://spdx.org/licenses/ISC) | 传递依赖 | node_modules/get-caller-file |
| [help-me](https://github.com/mcollina/help-me) | 5.0.0 | [MIT](https://spdx.org/licenses/MIT) | 传递依赖 | node_modules/help-me |
| [idb](https://github.com/jakearchibald/idb) | 8.0.3 | [ISC](https://spdx.org/licenses/ISC) | 直接依赖 | node_modules/idb |
| [ieee754](https://github.com/feross/ieee754) | 1.2.1 | [BSD-3-Clause](https://spdx.org/licenses/BSD-3-Clause) | 传递依赖 | node_modules/ieee754 |
| [inherits](https://github.com/isaacs/inherits) | 2.0.4 | [ISC](https://spdx.org/licenses/ISC) | 传递依赖 | node_modules/inherits |
| [ip-address](https://github.com/beaugunderson/ip-address) | 10.7.5 | [MIT](https://spdx.org/licenses/MIT) | 传递依赖 | node_modules/ip-address |
| [is-fullwidth-code-point](sindresorhus/is-fullwidth-code-point) | 3.0.0 | [MIT](https://spdx.org/licenses/MIT) | 传递依赖 | node_modules/is-fullwidth-code-point |
| [js-sdsl](https://github.com/js-sdsl/js-sdsl) | 4.3.0 | [MIT](https://spdx.org/licenses/MIT) | 传递依赖 | node_modules/js-sdsl |
| [jsqr](https://github.com/cozmo/jsQR) | 1.4.0 | [Apache-2.0](https://spdx.org/licenses/Apache-2.0) | 直接依赖 | node_modules/jsqr |
| [locate-path](sindresorhus/locate-path) | 5.0.0 | [MIT](https://spdx.org/licenses/MIT) | 传递依赖 | node_modules/locate-path |
| [lru-cache](https://github.com/isaacs/node-lru-cache) | 10.4.3 | [ISC](https://spdx.org/licenses/ISC) | 传递依赖 | node_modules/lru-cache |
| [lucide-react](https://github.com/lucide-icons/lucide) | 1.61.0 | [ISC](https://spdx.org/licenses/ISC) | 直接依赖 | node_modules/lucide-react |
| [minimist](https://github.com/minimistjs/minimist) | 1.2.8 | [MIT](https://spdx.org/licenses/MIT) | 传递依赖 | node_modules/minimist |
| [mqtt](https://github.com/mqttjs/MQTT.js) | 5.15.2 | [MIT](https://spdx.org/licenses/MIT) | 传递依赖 | node_modules/mqtt |
| [mqtt-packet](https://github.com/mqttjs/mqtt-packet) | 9.0.2 | [MIT](https://spdx.org/licenses/MIT) | 传递依赖 | node_modules/mqtt-packet |
| [ms](vercel/ms) | 2.1.3 | [MIT](https://spdx.org/licenses/MIT) | 传递依赖 | node_modules/ms |
| [number-allocator](https://github.com/redboltz/number-allocator) | 1.0.14 | [MIT](https://spdx.org/licenses/MIT) | 传递依赖 | node_modules/number-allocator |
| [p-limit](sindresorhus/p-limit) | 2.3.0 | [MIT](https://spdx.org/licenses/MIT) | 传递依赖 | node_modules/p-limit |
| [p-locate](sindresorhus/p-locate) | 4.1.0 | [MIT](https://spdx.org/licenses/MIT) | 传递依赖 | node_modules/p-locate |
| [p-try](sindresorhus/p-try) | 2.2.0 | [MIT](https://spdx.org/licenses/MIT) | 传递依赖 | node_modules/p-try |
| [path-exists](sindresorhus/path-exists) | 4.0.0 | [MIT](https://spdx.org/licenses/MIT) | 传递依赖 | node_modules/path-exists |
| [pngjs](https://github.com/lukeapage/pngjs) | 5.0.0 | [MIT](https://spdx.org/licenses/MIT) | 传递依赖 | node_modules/pngjs |
| [process](https://github.com/shtylman/node-process) | 0.11.10 | [MIT](https://spdx.org/licenses/MIT) | 传递依赖 | node_modules/process |
| [process-nextick-args](https://github.com/calvinmetcalf/process-nextick-args) | 2.0.1 | [MIT](https://spdx.org/licenses/MIT) | 传递依赖 | node_modules/process-nextick-args |
| [qrcode](https://github.com/soldair/node-qrcode) | 1.5.4 | [MIT](https://spdx.org/licenses/MIT) | 直接依赖 | node_modules/qrcode |
| [react](https://github.com/react/react) | 19.2.8 | [MIT](https://spdx.org/licenses/MIT) | 直接依赖 | node_modules/react |
| [react-dom](https://github.com/react/react) | 19.2.8 | [MIT](https://spdx.org/licenses/MIT) | 直接依赖 | node_modules/react-dom |
| [readable-stream](https://github.com/nodejs/readable-stream) | 3.6.2 | [MIT](https://spdx.org/licenses/MIT) | 传递依赖 | node_modules/concat-stream/node_modules/readable-stream |
| [readable-stream](https://github.com/nodejs/readable-stream) | 4.7.0 | [MIT](https://spdx.org/licenses/MIT) | 传递依赖 | node_modules/readable-stream |
| [require-directory](https://github.com/troygoode/node-require-directory) | 2.1.1 | [MIT](https://spdx.org/licenses/MIT) | 传递依赖 | node_modules/require-directory |
| [require-main-filename](https://github.com/yargs/require-main-filename) | 2.0.0 | [ISC](https://spdx.org/licenses/ISC) | 传递依赖 | node_modules/require-main-filename |
| [rfdc](https://github.com/davidmarkclements/rfdc) | 1.4.1 | [MIT](https://spdx.org/licenses/MIT) | 传递依赖 | node_modules/rfdc |
| [safe-buffer](https://github.com/feross/safe-buffer) | 5.2.1 | [MIT](https://spdx.org/licenses/MIT) | 传递依赖 | node_modules/safe-buffer |
| [scheduler](https://github.com/facebook/react) | 0.27.0 | [MIT](https://spdx.org/licenses/MIT) | 传递依赖 | node_modules/scheduler |
| [set-blocking](https://github.com/yargs/set-blocking) | 2.0.0 | [ISC](https://spdx.org/licenses/ISC) | 传递依赖 | node_modules/set-blocking |
| [smart-buffer](https://github.com/JoshGlazebrook/smart-buffer) | 4.2.0 | [MIT](https://spdx.org/licenses/MIT) | 传递依赖 | node_modules/smart-buffer |
| [socks](https://github.com/JoshGlazebrook/socks) | 2.8.10 | [MIT](https://spdx.org/licenses/MIT) | 传递依赖 | node_modules/socks |
| [split2](https://github.com/mcollina/split2) | 4.2.0 | [ISC](https://spdx.org/licenses/ISC) | 传递依赖 | node_modules/split2 |
| [string_decoder](https://github.com/nodejs/string_decoder) | 1.3.0 | [MIT](https://spdx.org/licenses/MIT) | 传递依赖 | node_modules/string_decoder |
| [string-width](sindresorhus/string-width) | 4.2.3 | [MIT](https://spdx.org/licenses/MIT) | 传递依赖 | node_modules/string-width |
| [strip-ansi](chalk/strip-ansi) | 6.0.1 | [MIT](https://spdx.org/licenses/MIT) | 传递依赖 | node_modules/strip-ansi |
| [tslib](https://github.com/Microsoft/tslib) | 2.8.1 | [0BSD](https://spdx.org/licenses/0BSD) | 传递依赖 | node_modules/tslib |
| [typedarray](https://github.com/substack/typedarray) | 0.0.6 | [MIT](https://spdx.org/licenses/MIT) | 传递依赖 | node_modules/typedarray |
| [undici-types](https://github.com/nodejs/undici) | 7.18.2 | [MIT](https://spdx.org/licenses/MIT) | 传递依赖 | node_modules/undici-types |
| [util-deprecate](https://github.com/TooTallNate/util-deprecate) | 1.0.2 | [MIT](https://spdx.org/licenses/MIT) | 传递依赖 | node_modules/util-deprecate |
| [which-module](https://github.com/nexdrew/which-module) | 2.0.1 | [ISC](https://spdx.org/licenses/ISC) | 传递依赖 | node_modules/which-module |
| [worker-factory](https://github.com/chrisguttandin/worker-factory) | 7.0.50 | [MIT](https://spdx.org/licenses/MIT) | 传递依赖 | node_modules/worker-factory |
| [worker-timers](https://github.com/chrisguttandin/worker-timers) | 8.0.34 | [MIT](https://spdx.org/licenses/MIT) | 传递依赖 | node_modules/worker-timers |
| [worker-timers-broker](https://github.com/chrisguttandin/worker-timers-broker) | 8.0.18 | [MIT](https://spdx.org/licenses/MIT) | 传递依赖 | node_modules/worker-timers-broker |
| [worker-timers-worker](https://github.com/chrisguttandin/worker-timers-worker) | 9.0.15 | [MIT](https://spdx.org/licenses/MIT) | 传递依赖 | node_modules/worker-timers-worker |
| [wrap-ansi](chalk/wrap-ansi) | 6.2.0 | [MIT](https://spdx.org/licenses/MIT) | 传递依赖 | node_modules/wrap-ansi |
| [ws](https://github.com/websockets/ws) | 8.21.3 | [MIT](https://spdx.org/licenses/MIT) | 传递依赖 | node_modules/ws |
| [y18n](https://github.com/yargs/y18n) | 4.0.3 | [ISC](https://spdx.org/licenses/ISC) | 传递依赖 | node_modules/y18n |
| [yargs](https://github.com/yargs/yargs) | 15.4.1 | [MIT](https://spdx.org/licenses/MIT) | 传递依赖 | node_modules/yargs |
| [yargs-parser](https://github.com/yargs/yargs-parser) | 18.1.3 | [ISC](https://spdx.org/licenses/ISC) | 传递依赖 | node_modules/yargs-parser |


## 4. 开发/构建依赖（482 项）

仅用于开发、测试、构建与安全扫描，**不进入用户最终产物**。

| 组件 | 版本 | 许可证 | 类别 | 来源 |
|---|---|---|---|---|
| [@adobe/css-tools](https://github.com/adobe/css-tools) | 4.5.0 | [MIT](https://spdx.org/licenses/MIT) | 传递依赖 | node_modules/@adobe/css-tools |
| [@apideck/better-ajv-errors](https://github.com/apideck-libraries/better-ajv-errors) | 0.3.7 | [MIT](https://spdx.org/licenses/MIT) | 传递依赖 | node_modules/@apideck/better-ajv-errors |
| [@asamuzakjp/css-color](https://github.com/asamuzaK/cssColor) | 6.0.7 | [MIT](https://spdx.org/licenses/MIT) | 传递依赖 | node_modules/@asamuzakjp/css-color |
| [@asamuzakjp/dom-selector](https://github.com/asamuzaK/domSelector) | 8.3.2 | [MIT](https://spdx.org/licenses/MIT) | 传递依赖 | node_modules/@asamuzakjp/dom-selector |
| [@babel/code-frame](https://github.com/babel/babel) | 7.29.7 | [MIT](https://spdx.org/licenses/MIT) | 传递依赖 | node_modules/@babel/code-frame |
| [@babel/compat-data](https://github.com/babel/babel) | 7.29.7 | [MIT](https://spdx.org/licenses/MIT) | 传递依赖 | node_modules/@babel/compat-data |
| [@babel/core](https://github.com/babel/babel) | 7.29.7 | [MIT](https://spdx.org/licenses/MIT) | 传递依赖 | node_modules/@babel/core |
| [@babel/generator](https://github.com/babel/babel) | 7.29.8 | [MIT](https://spdx.org/licenses/MIT) | 传递依赖 | node_modules/@babel/generator |
| [@babel/helper-annotate-as-pure](https://github.com/babel/babel) | 7.29.7 | [MIT](https://spdx.org/licenses/MIT) | 传递依赖 | node_modules/@babel/helper-annotate-as-pure |
| [@babel/helper-compilation-targets](https://github.com/babel/babel) | 7.29.7 | [MIT](https://spdx.org/licenses/MIT) | 传递依赖 | node_modules/@babel/helper-compilation-targets |
| [@babel/helper-create-class-features-plugin](https://github.com/babel/babel) | 7.29.7 | [MIT](https://spdx.org/licenses/MIT) | 传递依赖 | node_modules/@babel/helper-create-class-features-plugin |
| [@babel/helper-create-regexp-features-plugin](https://github.com/babel/babel) | 7.29.7 | [MIT](https://spdx.org/licenses/MIT) | 传递依赖 | node_modules/@babel/helper-create-regexp-features-plugin |
| [@babel/helper-define-polyfill-provider](https://github.com/babel/babel-polyfills) | 0.6.8 | [MIT](https://spdx.org/licenses/MIT) | 传递依赖 | node_modules/@babel/helper-define-polyfill-provider |
| [@babel/helper-globals](https://github.com/babel/babel) | 7.29.7 | [MIT](https://spdx.org/licenses/MIT) | 传递依赖 | node_modules/@babel/helper-globals |
| [@babel/helper-member-expression-to-functions](https://github.com/babel/babel) | 7.29.7 | [MIT](https://spdx.org/licenses/MIT) | 传递依赖 | node_modules/@babel/helper-member-expression-to-functions |
| [@babel/helper-module-imports](https://github.com/babel/babel) | 7.29.7 | [MIT](https://spdx.org/licenses/MIT) | 传递依赖 | node_modules/@babel/helper-module-imports |
| [@babel/helper-module-transforms](https://github.com/babel/babel) | 7.29.7 | [MIT](https://spdx.org/licenses/MIT) | 传递依赖 | node_modules/@babel/helper-module-transforms |
| [@babel/helper-optimise-call-expression](https://github.com/babel/babel) | 7.29.7 | [MIT](https://spdx.org/licenses/MIT) | 传递依赖 | node_modules/@babel/helper-optimise-call-expression |
| [@babel/helper-plugin-utils](https://github.com/babel/babel) | 7.29.7 | [MIT](https://spdx.org/licenses/MIT) | 传递依赖 | node_modules/@babel/helper-plugin-utils |
| [@babel/helper-remap-async-to-generator](https://github.com/babel/babel) | 7.29.7 | [MIT](https://spdx.org/licenses/MIT) | 传递依赖 | node_modules/@babel/helper-remap-async-to-generator |
| [@babel/helper-replace-supers](https://github.com/babel/babel) | 7.29.7 | [MIT](https://spdx.org/licenses/MIT) | 传递依赖 | node_modules/@babel/helper-replace-supers |
| [@babel/helper-skip-transparent-expression-wrappers](https://github.com/babel/babel) | 7.29.7 | [MIT](https://spdx.org/licenses/MIT) | 传递依赖 | node_modules/@babel/helper-skip-transparent-expression-wrappers |
| [@babel/helper-string-parser](https://github.com/babel/babel) | 7.29.7 | [MIT](https://spdx.org/licenses/MIT) | 传递依赖 | node_modules/@babel/helper-string-parser |
| [@babel/helper-validator-identifier](https://github.com/babel/babel) | 7.29.7 | [MIT](https://spdx.org/licenses/MIT) | 传递依赖 | node_modules/@babel/helper-validator-identifier |
| [@babel/helper-validator-option](https://github.com/babel/babel) | 7.29.7 | [MIT](https://spdx.org/licenses/MIT) | 传递依赖 | node_modules/@babel/helper-validator-option |
| [@babel/helper-wrap-function](https://github.com/babel/babel) | 7.29.7 | [MIT](https://spdx.org/licenses/MIT) | 传递依赖 | node_modules/@babel/helper-wrap-function |
| [@babel/helpers](https://github.com/babel/babel) | 7.29.7 | [MIT](https://spdx.org/licenses/MIT) | 传递依赖 | node_modules/@babel/helpers |
| [@babel/parser](https://github.com/babel/babel) | 7.29.8 | [MIT](https://spdx.org/licenses/MIT) | 传递依赖 | node_modules/@babel/parser |
| [@babel/plugin-bugfix-firefox-class-in-computed-class-key](https://github.com/babel/babel) | 7.29.7 | [MIT](https://spdx.org/licenses/MIT) | 传递依赖 | node_modules/@babel/plugin-bugfix-firefox-class-in-computed-class-key |
| [@babel/plugin-bugfix-safari-class-field-initializer-scope](https://github.com/babel/babel) | 7.29.7 | [MIT](https://spdx.org/licenses/MIT) | 传递依赖 | node_modules/@babel/plugin-bugfix-safari-class-field-initializer-scope |
| [@babel/plugin-bugfix-safari-id-destructuring-collision-in-function-expression](https://github.com/babel/babel) | 7.29.7 | [MIT](https://spdx.org/licenses/MIT) | 传递依赖 | node_modules/@babel/plugin-bugfix-safari-id-destructuring-collision-in-function-expression |
| [@babel/plugin-bugfix-safari-rest-destructuring-rhs-array](https://github.com/babel/babel) | 7.29.7 | [MIT](https://spdx.org/licenses/MIT) | 传递依赖 | node_modules/@babel/plugin-bugfix-safari-rest-destructuring-rhs-array |
| [@babel/plugin-bugfix-v8-spread-parameters-in-optional-chaining](https://github.com/babel/babel) | 7.29.7 | [MIT](https://spdx.org/licenses/MIT) | 传递依赖 | node_modules/@babel/plugin-bugfix-v8-spread-parameters-in-optional-chaining |
| [@babel/plugin-bugfix-v8-static-class-fields-redefine-readonly](https://github.com/babel/babel) | 7.29.7 | [MIT](https://spdx.org/licenses/MIT) | 传递依赖 | node_modules/@babel/plugin-bugfix-v8-static-class-fields-redefine-readonly |
| [@babel/plugin-proposal-private-property-in-object](https://github.com/babel/babel-plugin-proposal-private-property-in-object) | 7.21.0-placeholder-for-preset-env.2 | [MIT](https://spdx.org/licenses/MIT) | 传递依赖 | node_modules/@babel/plugin-proposal-private-property-in-object |
| [@babel/plugin-syntax-import-assertions](https://github.com/babel/babel) | 7.29.7 | [MIT](https://spdx.org/licenses/MIT) | 传递依赖 | node_modules/@babel/plugin-syntax-import-assertions |
| [@babel/plugin-syntax-import-attributes](https://github.com/babel/babel) | 7.29.7 | [MIT](https://spdx.org/licenses/MIT) | 传递依赖 | node_modules/@babel/plugin-syntax-import-attributes |
| [@babel/plugin-syntax-unicode-sets-regex](https://github.com/babel/babel) | 7.18.6 | [MIT](https://spdx.org/licenses/MIT) | 传递依赖 | node_modules/@babel/plugin-syntax-unicode-sets-regex |
| [@babel/plugin-transform-arrow-functions](https://github.com/babel/babel) | 7.29.7 | [MIT](https://spdx.org/licenses/MIT) | 传递依赖 | node_modules/@babel/plugin-transform-arrow-functions |
| [@babel/plugin-transform-async-generator-functions](https://github.com/babel/babel) | 7.29.7 | [MIT](https://spdx.org/licenses/MIT) | 传递依赖 | node_modules/@babel/plugin-transform-async-generator-functions |
| [@babel/plugin-transform-async-to-generator](https://github.com/babel/babel) | 7.29.7 | [MIT](https://spdx.org/licenses/MIT) | 传递依赖 | node_modules/@babel/plugin-transform-async-to-generator |
| [@babel/plugin-transform-block-scoped-functions](https://github.com/babel/babel) | 7.29.7 | [MIT](https://spdx.org/licenses/MIT) | 传递依赖 | node_modules/@babel/plugin-transform-block-scoped-functions |
| [@babel/plugin-transform-block-scoping](https://github.com/babel/babel) | 7.29.7 | [MIT](https://spdx.org/licenses/MIT) | 传递依赖 | node_modules/@babel/plugin-transform-block-scoping |
| [@babel/plugin-transform-class-properties](https://github.com/babel/babel) | 7.29.7 | [MIT](https://spdx.org/licenses/MIT) | 传递依赖 | node_modules/@babel/plugin-transform-class-properties |
| [@babel/plugin-transform-class-static-block](https://github.com/babel/babel) | 7.29.7 | [MIT](https://spdx.org/licenses/MIT) | 传递依赖 | node_modules/@babel/plugin-transform-class-static-block |
| [@babel/plugin-transform-classes](https://github.com/babel/babel) | 7.29.7 | [MIT](https://spdx.org/licenses/MIT) | 传递依赖 | node_modules/@babel/plugin-transform-classes |
| [@babel/plugin-transform-computed-properties](https://github.com/babel/babel) | 7.29.7 | [MIT](https://spdx.org/licenses/MIT) | 传递依赖 | node_modules/@babel/plugin-transform-computed-properties |
| [@babel/plugin-transform-destructuring](https://github.com/babel/babel) | 7.29.7 | [MIT](https://spdx.org/licenses/MIT) | 传递依赖 | node_modules/@babel/plugin-transform-destructuring |
| [@babel/plugin-transform-dotall-regex](https://github.com/babel/babel) | 7.29.7 | [MIT](https://spdx.org/licenses/MIT) | 传递依赖 | node_modules/@babel/plugin-transform-dotall-regex |
| [@babel/plugin-transform-duplicate-keys](https://github.com/babel/babel) | 7.29.7 | [MIT](https://spdx.org/licenses/MIT) | 传递依赖 | node_modules/@babel/plugin-transform-duplicate-keys |
| [@babel/plugin-transform-duplicate-named-capturing-groups-regex](https://github.com/babel/babel) | 7.29.7 | [MIT](https://spdx.org/licenses/MIT) | 传递依赖 | node_modules/@babel/plugin-transform-duplicate-named-capturing-groups-regex |
| [@babel/plugin-transform-dynamic-import](https://github.com/babel/babel) | 7.29.7 | [MIT](https://spdx.org/licenses/MIT) | 传递依赖 | node_modules/@babel/plugin-transform-dynamic-import |
| [@babel/plugin-transform-explicit-resource-management](https://github.com/babel/babel) | 7.29.7 | [MIT](https://spdx.org/licenses/MIT) | 传递依赖 | node_modules/@babel/plugin-transform-explicit-resource-management |
| [@babel/plugin-transform-exponentiation-operator](https://github.com/babel/babel) | 7.29.7 | [MIT](https://spdx.org/licenses/MIT) | 传递依赖 | node_modules/@babel/plugin-transform-exponentiation-operator |
| [@babel/plugin-transform-export-namespace-from](https://github.com/babel/babel) | 7.29.7 | [MIT](https://spdx.org/licenses/MIT) | 传递依赖 | node_modules/@babel/plugin-transform-export-namespace-from |
| [@babel/plugin-transform-for-of](https://github.com/babel/babel) | 7.29.7 | [MIT](https://spdx.org/licenses/MIT) | 传递依赖 | node_modules/@babel/plugin-transform-for-of |
| [@babel/plugin-transform-function-name](https://github.com/babel/babel) | 7.29.7 | [MIT](https://spdx.org/licenses/MIT) | 传递依赖 | node_modules/@babel/plugin-transform-function-name |
| [@babel/plugin-transform-json-strings](https://github.com/babel/babel) | 7.29.7 | [MIT](https://spdx.org/licenses/MIT) | 传递依赖 | node_modules/@babel/plugin-transform-json-strings |
| [@babel/plugin-transform-literals](https://github.com/babel/babel) | 7.29.7 | [MIT](https://spdx.org/licenses/MIT) | 传递依赖 | node_modules/@babel/plugin-transform-literals |
| [@babel/plugin-transform-logical-assignment-operators](https://github.com/babel/babel) | 7.29.7 | [MIT](https://spdx.org/licenses/MIT) | 传递依赖 | node_modules/@babel/plugin-transform-logical-assignment-operators |
| [@babel/plugin-transform-member-expression-literals](https://github.com/babel/babel) | 7.29.7 | [MIT](https://spdx.org/licenses/MIT) | 传递依赖 | node_modules/@babel/plugin-transform-member-expression-literals |
| [@babel/plugin-transform-modules-amd](https://github.com/babel/babel) | 7.29.7 | [MIT](https://spdx.org/licenses/MIT) | 传递依赖 | node_modules/@babel/plugin-transform-modules-amd |
| [@babel/plugin-transform-modules-commonjs](https://github.com/babel/babel) | 7.29.7 | [MIT](https://spdx.org/licenses/MIT) | 传递依赖 | node_modules/@babel/plugin-transform-modules-commonjs |
| [@babel/plugin-transform-modules-systemjs](https://github.com/babel/babel) | 7.29.8 | [MIT](https://spdx.org/licenses/MIT) | 传递依赖 | node_modules/@babel/plugin-transform-modules-systemjs |
| [@babel/plugin-transform-modules-umd](https://github.com/babel/babel) | 7.29.7 | [MIT](https://spdx.org/licenses/MIT) | 传递依赖 | node_modules/@babel/plugin-transform-modules-umd |
| [@babel/plugin-transform-named-capturing-groups-regex](https://github.com/babel/babel) | 7.29.7 | [MIT](https://spdx.org/licenses/MIT) | 传递依赖 | node_modules/@babel/plugin-transform-named-capturing-groups-regex |
| [@babel/plugin-transform-new-target](https://github.com/babel/babel) | 7.29.7 | [MIT](https://spdx.org/licenses/MIT) | 传递依赖 | node_modules/@babel/plugin-transform-new-target |
| [@babel/plugin-transform-nullish-coalescing-operator](https://github.com/babel/babel) | 7.29.7 | [MIT](https://spdx.org/licenses/MIT) | 传递依赖 | node_modules/@babel/plugin-transform-nullish-coalescing-operator |
| [@babel/plugin-transform-numeric-separator](https://github.com/babel/babel) | 7.29.7 | [MIT](https://spdx.org/licenses/MIT) | 传递依赖 | node_modules/@babel/plugin-transform-numeric-separator |
| [@babel/plugin-transform-object-rest-spread](https://github.com/babel/babel) | 7.29.7 | [MIT](https://spdx.org/licenses/MIT) | 传递依赖 | node_modules/@babel/plugin-transform-object-rest-spread |
| [@babel/plugin-transform-object-super](https://github.com/babel/babel) | 7.29.7 | [MIT](https://spdx.org/licenses/MIT) | 传递依赖 | node_modules/@babel/plugin-transform-object-super |
| [@babel/plugin-transform-optional-catch-binding](https://github.com/babel/babel) | 7.29.7 | [MIT](https://spdx.org/licenses/MIT) | 传递依赖 | node_modules/@babel/plugin-transform-optional-catch-binding |
| [@babel/plugin-transform-optional-chaining](https://github.com/babel/babel) | 7.29.7 | [MIT](https://spdx.org/licenses/MIT) | 传递依赖 | node_modules/@babel/plugin-transform-optional-chaining |
| [@babel/plugin-transform-parameters](https://github.com/babel/babel) | 7.29.7 | [MIT](https://spdx.org/licenses/MIT) | 传递依赖 | node_modules/@babel/plugin-transform-parameters |
| [@babel/plugin-transform-private-methods](https://github.com/babel/babel) | 7.29.7 | [MIT](https://spdx.org/licenses/MIT) | 传递依赖 | node_modules/@babel/plugin-transform-private-methods |
| [@babel/plugin-transform-private-property-in-object](https://github.com/babel/babel) | 7.29.7 | [MIT](https://spdx.org/licenses/MIT) | 传递依赖 | node_modules/@babel/plugin-transform-private-property-in-object |
| [@babel/plugin-transform-property-literals](https://github.com/babel/babel) | 7.29.7 | [MIT](https://spdx.org/licenses/MIT) | 传递依赖 | node_modules/@babel/plugin-transform-property-literals |
| [@babel/plugin-transform-regenerator](https://github.com/babel/babel) | 7.29.8 | [MIT](https://spdx.org/licenses/MIT) | 传递依赖 | node_modules/@babel/plugin-transform-regenerator |
| [@babel/plugin-transform-regexp-modifiers](https://github.com/babel/babel) | 7.29.7 | [MIT](https://spdx.org/licenses/MIT) | 传递依赖 | node_modules/@babel/plugin-transform-regexp-modifiers |
| [@babel/plugin-transform-reserved-words](https://github.com/babel/babel) | 7.29.7 | [MIT](https://spdx.org/licenses/MIT) | 传递依赖 | node_modules/@babel/plugin-transform-reserved-words |
| [@babel/plugin-transform-shorthand-properties](https://github.com/babel/babel) | 7.29.7 | [MIT](https://spdx.org/licenses/MIT) | 传递依赖 | node_modules/@babel/plugin-transform-shorthand-properties |
| [@babel/plugin-transform-spread](https://github.com/babel/babel) | 7.29.8 | [MIT](https://spdx.org/licenses/MIT) | 传递依赖 | node_modules/@babel/plugin-transform-spread |
| [@babel/plugin-transform-sticky-regex](https://github.com/babel/babel) | 7.29.7 | [MIT](https://spdx.org/licenses/MIT) | 传递依赖 | node_modules/@babel/plugin-transform-sticky-regex |
| [@babel/plugin-transform-template-literals](https://github.com/babel/babel) | 7.29.7 | [MIT](https://spdx.org/licenses/MIT) | 传递依赖 | node_modules/@babel/plugin-transform-template-literals |
| [@babel/plugin-transform-typeof-symbol](https://github.com/babel/babel) | 7.29.7 | [MIT](https://spdx.org/licenses/MIT) | 传递依赖 | node_modules/@babel/plugin-transform-typeof-symbol |
| [@babel/plugin-transform-unicode-escapes](https://github.com/babel/babel) | 7.29.7 | [MIT](https://spdx.org/licenses/MIT) | 传递依赖 | node_modules/@babel/plugin-transform-unicode-escapes |
| [@babel/plugin-transform-unicode-property-regex](https://github.com/babel/babel) | 7.29.7 | [MIT](https://spdx.org/licenses/MIT) | 传递依赖 | node_modules/@babel/plugin-transform-unicode-property-regex |
| [@babel/plugin-transform-unicode-regex](https://github.com/babel/babel) | 7.29.7 | [MIT](https://spdx.org/licenses/MIT) | 传递依赖 | node_modules/@babel/plugin-transform-unicode-regex |
| [@babel/plugin-transform-unicode-sets-regex](https://github.com/babel/babel) | 7.29.7 | [MIT](https://spdx.org/licenses/MIT) | 传递依赖 | node_modules/@babel/plugin-transform-unicode-sets-regex |
| [@babel/preset-env](https://github.com/babel/babel) | 7.29.7 | [MIT](https://spdx.org/licenses/MIT) | 传递依赖 | node_modules/@babel/preset-env |
| [@babel/preset-modules](https://github.com/babel/preset-modules) | 0.1.6-no-external-plugins | [MIT](https://spdx.org/licenses/MIT) | 传递依赖 | node_modules/@babel/preset-modules |
| [@babel/template](https://github.com/babel/babel) | 7.29.7 | [MIT](https://spdx.org/licenses/MIT) | 传递依赖 | node_modules/@babel/template |
| [@babel/traverse](https://github.com/babel/babel) | 7.29.8 | [MIT](https://spdx.org/licenses/MIT) | 传递依赖 | node_modules/@babel/traverse |
| [@babel/types](https://github.com/babel/babel) | 7.29.8 | [MIT](https://spdx.org/licenses/MIT) | 传递依赖 | node_modules/@babel/types |
| [@bcoe/v8-coverage](https://github.com/bcoe/v8-coverage) | 1.0.2 | [MIT](https://spdx.org/licenses/MIT) | 传递依赖 | node_modules/@bcoe/v8-coverage |
| [@bramus/specificity](https://github.com/bramus/specificity) | 2.4.2 | [MIT](https://spdx.org/licenses/MIT) | 传递依赖 | node_modules/@bramus/specificity |
| [@csstools/color-helpers](https://github.com/csstools/postcss-plugins) | 6.1.1 | [MIT-0](https://spdx.org/licenses/MIT-0) | 传递依赖 | node_modules/@csstools/color-helpers |
| [@csstools/css-calc](https://github.com/csstools/postcss-plugins) | 3.3.0 | [MIT](https://spdx.org/licenses/MIT) | 传递依赖 | node_modules/@csstools/css-calc |
| [@csstools/css-color-parser](https://github.com/csstools/postcss-plugins) | 4.2.2 | [MIT](https://spdx.org/licenses/MIT) | 传递依赖 | node_modules/@csstools/css-color-parser |
| [@csstools/css-parser-algorithms](https://github.com/csstools/postcss-plugins) | 4.0.0 | [MIT](https://spdx.org/licenses/MIT) | 传递依赖 | node_modules/@csstools/css-parser-algorithms |
| [@csstools/css-syntax-patches-for-csstree](https://github.com/csstools/postcss-plugins) | 1.1.12 | [MIT-0](https://spdx.org/licenses/MIT-0) | 传递依赖 | node_modules/@csstools/css-syntax-patches-for-csstree |
| [@csstools/css-tokenizer](https://github.com/csstools/postcss-plugins) | 4.0.0 | [MIT](https://spdx.org/licenses/MIT) | 传递依赖 | node_modules/@csstools/css-tokenizer |
| [@exodus/bytes](https://github.com/ExodusOSS/bytes) | 1.15.1 | [MIT](https://spdx.org/licenses/MIT) | 传递依赖 | node_modules/@exodus/bytes |
| @isaacs/nonrecursive-glob-match | 1.1.0 | [BlueOak-1.0.0](https://spdx.org/licenses/BlueOak-1.0.0) | 传递依赖 | node_modules/@isaacs/nonrecursive-glob-match |
| [@jridgewell/gen-mapping](https://github.com/jridgewell/sourcemaps) | 0.3.13 | [MIT](https://spdx.org/licenses/MIT) | 传递依赖 | node_modules/@jridgewell/gen-mapping |
| [@jridgewell/remapping](https://github.com/jridgewell/sourcemaps) | 2.3.5 | [MIT](https://spdx.org/licenses/MIT) | 传递依赖 | node_modules/@jridgewell/remapping |
| [@jridgewell/resolve-uri](https://github.com/jridgewell/resolve-uri) | 3.1.2 | [MIT](https://spdx.org/licenses/MIT) | 传递依赖 | node_modules/@jridgewell/resolve-uri |
| [@jridgewell/source-map](https://github.com/jridgewell/sourcemaps) | 0.3.11 | [MIT](https://spdx.org/licenses/MIT) | 传递依赖 | node_modules/@jridgewell/source-map |
| [@jridgewell/sourcemap-codec](https://github.com/jridgewell/sourcemaps) | 1.6.0 | [MIT](https://spdx.org/licenses/MIT) | 传递依赖 | node_modules/@jridgewell/sourcemap-codec |
| [@jridgewell/trace-mapping](https://github.com/jridgewell/sourcemaps) | 0.3.31 | [MIT](https://spdx.org/licenses/MIT) | 传递依赖 | node_modules/@jridgewell/trace-mapping |
| @napi-rs/lzma-linux-x64-gnu | 1.5.1 | [MIT](https://spdx.org/licenses/MIT) | 传递依赖 | node_modules/@napi-rs/lzma-linux-x64-gnu |
| [@oxc-project/types](https://github.com/oxc-project/oxc) | 0.155.0 | [MIT](https://spdx.org/licenses/MIT) | 传递依赖 | node_modules/@oxc-project/types |
| @oxlint/binding-android-arm-eabi | 1.81.0 | [MIT](https://spdx.org/licenses/MIT) | 传递依赖 | node_modules/@oxlint/binding-android-arm-eabi |
| @oxlint/binding-android-arm64 | 1.81.0 | [MIT](https://spdx.org/licenses/MIT) | 传递依赖 | node_modules/@oxlint/binding-android-arm64 |
| @oxlint/binding-darwin-arm64 | 1.81.0 | [MIT](https://spdx.org/licenses/MIT) | 传递依赖 | node_modules/@oxlint/binding-darwin-arm64 |
| @oxlint/binding-darwin-x64 | 1.81.0 | [MIT](https://spdx.org/licenses/MIT) | 传递依赖 | node_modules/@oxlint/binding-darwin-x64 |
| @oxlint/binding-freebsd-x64 | 1.81.0 | [MIT](https://spdx.org/licenses/MIT) | 传递依赖 | node_modules/@oxlint/binding-freebsd-x64 |
| @oxlint/binding-linux-arm-gnueabihf | 1.81.0 | [MIT](https://spdx.org/licenses/MIT) | 传递依赖 | node_modules/@oxlint/binding-linux-arm-gnueabihf |
| @oxlint/binding-linux-arm-musleabihf | 1.81.0 | [MIT](https://spdx.org/licenses/MIT) | 传递依赖 | node_modules/@oxlint/binding-linux-arm-musleabihf |
| @oxlint/binding-linux-arm64-gnu | 1.81.0 | [MIT](https://spdx.org/licenses/MIT) | 传递依赖 | node_modules/@oxlint/binding-linux-arm64-gnu |
| @oxlint/binding-linux-arm64-musl | 1.81.0 | [MIT](https://spdx.org/licenses/MIT) | 传递依赖 | node_modules/@oxlint/binding-linux-arm64-musl |
| @oxlint/binding-linux-ppc64-gnu | 1.81.0 | [MIT](https://spdx.org/licenses/MIT) | 传递依赖 | node_modules/@oxlint/binding-linux-ppc64-gnu |
| @oxlint/binding-linux-riscv64-gnu | 1.81.0 | [MIT](https://spdx.org/licenses/MIT) | 传递依赖 | node_modules/@oxlint/binding-linux-riscv64-gnu |
| @oxlint/binding-linux-riscv64-musl | 1.81.0 | [MIT](https://spdx.org/licenses/MIT) | 传递依赖 | node_modules/@oxlint/binding-linux-riscv64-musl |
| @oxlint/binding-linux-s390x-gnu | 1.81.0 | [MIT](https://spdx.org/licenses/MIT) | 传递依赖 | node_modules/@oxlint/binding-linux-s390x-gnu |
| [@oxlint/binding-linux-x64-gnu](https://github.com/oxc-project/oxc) | 1.81.0 | [MIT](https://spdx.org/licenses/MIT) | 传递依赖 | node_modules/@oxlint/binding-linux-x64-gnu |
| [@oxlint/binding-linux-x64-musl](https://github.com/oxc-project/oxc) | 1.81.0 | [MIT](https://spdx.org/licenses/MIT) | 传递依赖 | node_modules/@oxlint/binding-linux-x64-musl |
| @oxlint/binding-openharmony-arm64 | 1.81.0 | [MIT](https://spdx.org/licenses/MIT) | 传递依赖 | node_modules/@oxlint/binding-openharmony-arm64 |
| @oxlint/binding-win32-arm64-msvc | 1.81.0 | [MIT](https://spdx.org/licenses/MIT) | 传递依赖 | node_modules/@oxlint/binding-win32-arm64-msvc |
| @oxlint/binding-win32-ia32-msvc | 1.81.0 | [MIT](https://spdx.org/licenses/MIT) | 传递依赖 | node_modules/@oxlint/binding-win32-ia32-msvc |
| @oxlint/binding-win32-x64-msvc | 1.81.0 | [MIT](https://spdx.org/licenses/MIT) | 传递依赖 | node_modules/@oxlint/binding-win32-x64-msvc |
| [@playwright/test](https://github.com/microsoft/playwright) | 1.63.0 | [Apache-2.0](https://spdx.org/licenses/Apache-2.0) | 直接依赖(开发) | node_modules/@playwright/test |
| @rolldown/binding-android-arm-eabi | 1.2.15 | [MIT](https://spdx.org/licenses/MIT) | 传递依赖 | node_modules/@rolldown/binding-android-arm-eabi |
| @rolldown/binding-android-arm64 | 1.2.15 | [MIT](https://spdx.org/licenses/MIT) | 传递依赖 | node_modules/@rolldown/binding-android-arm64 |
| @rolldown/binding-darwin-arm64 | 1.2.15 | [MIT](https://spdx.org/licenses/MIT) | 传递依赖 | node_modules/@rolldown/binding-darwin-arm64 |
| @rolldown/binding-darwin-x64 | 1.2.15 | [MIT](https://spdx.org/licenses/MIT) | 传递依赖 | node_modules/@rolldown/binding-darwin-x64 |
| @rolldown/binding-freebsd-x64 | 1.2.15 | [MIT](https://spdx.org/licenses/MIT) | 传递依赖 | node_modules/@rolldown/binding-freebsd-x64 |
| @rolldown/binding-linux-arm-gnueabihf | 1.2.15 | [MIT](https://spdx.org/licenses/MIT) | 传递依赖 | node_modules/@rolldown/binding-linux-arm-gnueabihf |
| @rolldown/binding-linux-arm64-gnu | 1.2.15 | [MIT](https://spdx.org/licenses/MIT) | 传递依赖 | node_modules/@rolldown/binding-linux-arm64-gnu |
| @rolldown/binding-linux-arm64-musl | 1.2.15 | [MIT](https://spdx.org/licenses/MIT) | 传递依赖 | node_modules/@rolldown/binding-linux-arm64-musl |
| @rolldown/binding-linux-ppc64-gnu | 1.2.15 | [MIT](https://spdx.org/licenses/MIT) | 传递依赖 | node_modules/@rolldown/binding-linux-ppc64-gnu |
| @rolldown/binding-linux-s390x-gnu | 1.2.15 | [MIT](https://spdx.org/licenses/MIT) | 传递依赖 | node_modules/@rolldown/binding-linux-s390x-gnu |
| [@rolldown/binding-linux-x64-gnu](https://github.com/rolldown/rolldown) | 1.2.15 | [MIT](https://spdx.org/licenses/MIT) | 传递依赖 | node_modules/@rolldown/binding-linux-x64-gnu |
| [@rolldown/binding-linux-x64-musl](https://github.com/rolldown/rolldown) | 1.2.15 | [MIT](https://spdx.org/licenses/MIT) | 传递依赖 | node_modules/@rolldown/binding-linux-x64-musl |
| @rolldown/binding-openharmony-arm64 | 1.2.15 | [MIT](https://spdx.org/licenses/MIT) | 传递依赖 | node_modules/@rolldown/binding-openharmony-arm64 |
| @rolldown/binding-win32-arm64-msvc | 1.2.15 | [MIT](https://spdx.org/licenses/MIT) | 传递依赖 | node_modules/@rolldown/binding-win32-arm64-msvc |
| @rolldown/binding-win32-x64-msvc | 1.2.15 | [MIT](https://spdx.org/licenses/MIT) | 传递依赖 | node_modules/@rolldown/binding-win32-x64-msvc |
| [@rolldown/pluginutils](https://github.com/rolldown/plugins) | 1.0.1 | [MIT](https://spdx.org/licenses/MIT) | 传递依赖 | node_modules/@rolldown/pluginutils |
| [@rollup/plugin-babel](rollup/plugins) | 6.1.0 | [MIT](https://spdx.org/licenses/MIT) | 传递依赖 | node_modules/@rollup/plugin-babel |
| [@rollup/plugin-node-resolve](rollup/plugins) | 16.0.3 | [MIT](https://spdx.org/licenses/MIT) | 传递依赖 | node_modules/@rollup/plugin-node-resolve |
| [@rollup/plugin-replace](rollup/plugins) | 6.0.3 | [MIT](https://spdx.org/licenses/MIT) | 传递依赖 | node_modules/@rollup/plugin-replace |
| [@rollup/plugin-terser](rollup/plugins) | 1.2.0 | [MIT](https://spdx.org/licenses/MIT) | 传递依赖 | node_modules/@rollup/plugin-terser |
| [@rollup/pluginutils](rollup/plugins) | 5.4.0 | [MIT](https://spdx.org/licenses/MIT) | 传递依赖 | node_modules/@rollup/pluginutils |
| @rollup/rollup-android-arm-eabi | 4.63.1 | [MIT](https://spdx.org/licenses/MIT) | 传递依赖 | node_modules/@rollup/rollup-android-arm-eabi |
| @rollup/rollup-android-arm64 | 4.63.1 | [MIT](https://spdx.org/licenses/MIT) | 传递依赖 | node_modules/@rollup/rollup-android-arm64 |
| @rollup/rollup-darwin-arm64 | 4.63.1 | [MIT](https://spdx.org/licenses/MIT) | 传递依赖 | node_modules/@rollup/rollup-darwin-arm64 |
| @rollup/rollup-darwin-x64 | 4.63.1 | [MIT](https://spdx.org/licenses/MIT) | 传递依赖 | node_modules/@rollup/rollup-darwin-x64 |
| @rollup/rollup-freebsd-arm64 | 4.63.1 | [MIT](https://spdx.org/licenses/MIT) | 传递依赖 | node_modules/@rollup/rollup-freebsd-arm64 |
| @rollup/rollup-freebsd-x64 | 4.63.1 | [MIT](https://spdx.org/licenses/MIT) | 传递依赖 | node_modules/@rollup/rollup-freebsd-x64 |
| @rollup/rollup-linux-arm-gnueabihf | 4.63.1 | [MIT](https://spdx.org/licenses/MIT) | 传递依赖 | node_modules/@rollup/rollup-linux-arm-gnueabihf |
| @rollup/rollup-linux-arm-musleabihf | 4.63.1 | [MIT](https://spdx.org/licenses/MIT) | 传递依赖 | node_modules/@rollup/rollup-linux-arm-musleabihf |
| @rollup/rollup-linux-arm64-gnu | 4.63.1 | [MIT](https://spdx.org/licenses/MIT) | 传递依赖 | node_modules/@rollup/rollup-linux-arm64-gnu |
| @rollup/rollup-linux-arm64-musl | 4.63.1 | [MIT](https://spdx.org/licenses/MIT) | 传递依赖 | node_modules/@rollup/rollup-linux-arm64-musl |
| @rollup/rollup-linux-loong64-gnu | 4.63.1 | [MIT](https://spdx.org/licenses/MIT) | 传递依赖 | node_modules/@rollup/rollup-linux-loong64-gnu |
| @rollup/rollup-linux-loong64-musl | 4.63.1 | [MIT](https://spdx.org/licenses/MIT) | 传递依赖 | node_modules/@rollup/rollup-linux-loong64-musl |
| @rollup/rollup-linux-ppc64-gnu | 4.63.1 | [MIT](https://spdx.org/licenses/MIT) | 传递依赖 | node_modules/@rollup/rollup-linux-ppc64-gnu |
| @rollup/rollup-linux-ppc64-musl | 4.63.1 | [MIT](https://spdx.org/licenses/MIT) | 传递依赖 | node_modules/@rollup/rollup-linux-ppc64-musl |
| @rollup/rollup-linux-riscv64-gnu | 4.63.1 | [MIT](https://spdx.org/licenses/MIT) | 传递依赖 | node_modules/@rollup/rollup-linux-riscv64-gnu |
| @rollup/rollup-linux-riscv64-musl | 4.63.1 | [MIT](https://spdx.org/licenses/MIT) | 传递依赖 | node_modules/@rollup/rollup-linux-riscv64-musl |
| @rollup/rollup-linux-s390x-gnu | 4.63.1 | [MIT](https://spdx.org/licenses/MIT) | 传递依赖 | node_modules/@rollup/rollup-linux-s390x-gnu |
| [@rollup/rollup-linux-x64-gnu](https://github.com/rollup/rollup) | 4.63.1 | [MIT](https://spdx.org/licenses/MIT) | 传递依赖 | node_modules/@rollup/rollup-linux-x64-gnu |
| [@rollup/rollup-linux-x64-musl](https://github.com/rollup/rollup) | 4.63.1 | [MIT](https://spdx.org/licenses/MIT) | 传递依赖 | node_modules/@rollup/rollup-linux-x64-musl |
| @rollup/rollup-openbsd-x64 | 4.63.1 | [MIT](https://spdx.org/licenses/MIT) | 传递依赖 | node_modules/@rollup/rollup-openbsd-x64 |
| @rollup/rollup-openharmony-arm64 | 4.63.1 | [MIT](https://spdx.org/licenses/MIT) | 传递依赖 | node_modules/@rollup/rollup-openharmony-arm64 |
| @rollup/rollup-win32-arm64-msvc | 4.63.1 | [MIT](https://spdx.org/licenses/MIT) | 传递依赖 | node_modules/@rollup/rollup-win32-arm64-msvc |
| @rollup/rollup-win32-ia32-msvc | 4.63.1 | [MIT](https://spdx.org/licenses/MIT) | 传递依赖 | node_modules/@rollup/rollup-win32-ia32-msvc |
| @rollup/rollup-win32-x64-gnu | 4.63.1 | [MIT](https://spdx.org/licenses/MIT) | 传递依赖 | node_modules/@rollup/rollup-win32-x64-gnu |
| @rollup/rollup-win32-x64-msvc | 4.63.1 | [MIT](https://spdx.org/licenses/MIT) | 传递依赖 | node_modules/@rollup/rollup-win32-x64-msvc |
| [@testing-library/dom](https://github.com/testing-library/dom-testing-library) | 10.4.1 | [MIT](https://spdx.org/licenses/MIT) | 传递依赖 | node_modules/@testing-library/dom |
| [@testing-library/jest-dom](https://github.com/testing-library/jest-dom) | 7.0.1 | [MIT](https://spdx.org/licenses/MIT) | 直接依赖(开发) | node_modules/@testing-library/jest-dom |
| [@testing-library/react](https://github.com/testing-library/react-testing-library) | 16.3.3 | [MIT](https://spdx.org/licenses/MIT) | 直接依赖(开发) | node_modules/@testing-library/react |
| [@trickfilm400/rollup-plugin-off-main-thread](https://github.com/Trickfilm400/rollup-plugin-off-main-thread) | 3.0.0-pre1 | [Apache-2.0](https://spdx.org/licenses/Apache-2.0) | 传递依赖 | node_modules/@trickfilm400/rollup-plugin-off-main-thread |
| [@types/aria-query](https://github.com/DefinitelyTyped/DefinitelyTyped) | 5.0.4 | [MIT](https://spdx.org/licenses/MIT) | 传递依赖 | node_modules/@types/aria-query |
| [@types/chai](https://github.com/DefinitelyTyped/DefinitelyTyped) | 5.2.3 | [MIT](https://spdx.org/licenses/MIT) | 传递依赖 | node_modules/@types/chai |
| [@types/deep-eql](https://github.com/DefinitelyTyped/DefinitelyTyped) | 4.0.2 | [MIT](https://spdx.org/licenses/MIT) | 传递依赖 | node_modules/@types/deep-eql |
| [@types/estree](https://github.com/DefinitelyTyped/DefinitelyTyped) | 1.0.9 | [MIT](https://spdx.org/licenses/MIT) | 传递依赖 | node_modules/@types/estree |
| [@types/qrcode](https://github.com/DefinitelyTyped/DefinitelyTyped) | 1.5.6 | [MIT](https://spdx.org/licenses/MIT) | 直接依赖(开发) | node_modules/@types/qrcode |
| [@types/react-dom](https://github.com/DefinitelyTyped/DefinitelyTyped) | 19.2.7 | [MIT](https://spdx.org/licenses/MIT) | 直接依赖(开发) | node_modules/@types/react-dom |
| [@types/resolve](https://github.com/DefinitelyTyped/DefinitelyTyped) | 1.20.2 | [MIT](https://spdx.org/licenses/MIT) | 传递依赖 | node_modules/@types/resolve |
| [@types/trusted-types](https://github.com/DefinitelyTyped/DefinitelyTyped) | 2.0.7 | [MIT](https://spdx.org/licenses/MIT) | 传递依赖 | node_modules/@types/trusted-types |
| [@vitejs/plugin-react](https://github.com/vitejs/vite-plugin-react) | 6.1.1 | [MIT](https://spdx.org/licenses/MIT) | 直接依赖(开发) | node_modules/@vitejs/plugin-react |
| [@vitest/coverage-v8](https://github.com/vitest-dev/vitest) | 5.0.5 | [MIT](https://spdx.org/licenses/MIT) | 直接依赖(开发) | node_modules/@vitest/coverage-v8 |
| [@vitest/istanbul-lib-coverage](https://github.com/vitest-dev/istanbuljs) | 1.0.2 | [MIT](https://spdx.org/licenses/MIT) | 传递依赖 | node_modules/@vitest/istanbul-lib-coverage |
| [@vitest/istanbul-lib-report](https://github.com/vitest-dev/istanbuljs) | 1.0.2 | [MIT](https://spdx.org/licenses/MIT) | 传递依赖 | node_modules/@vitest/istanbul-lib-report |
| [@vitest/mocker](https://github.com/vitest-dev/vitest) | 5.0.5 | [MIT](https://spdx.org/licenses/MIT) | 传递依赖 | node_modules/@vitest/mocker |
| [@vitest/spy](https://github.com/vitest-dev/vitest) | 5.0.5 | [MIT](https://spdx.org/licenses/MIT) | 传递依赖 | node_modules/@vitest/spy |
| [acorn](https://github.com/acornjs/acorn) | 8.18.0 | [MIT](https://spdx.org/licenses/MIT) | 传递依赖 | node_modules/acorn |
| [ajv](ajv-validator/ajv) | 8.20.0 | [MIT](https://spdx.org/licenses/MIT) | 传递依赖 | node_modules/ajv |
| [ansi-styles](chalk/ansi-styles) | 5.2.0 | [MIT](https://spdx.org/licenses/MIT) | 传递依赖 | node_modules/ansi-styles |
| [aria-query](https://github.com/A11yance/aria-query) | 5.3.0 | [Apache-2.0](https://spdx.org/licenses/Apache-2.0) | 传递依赖 | node_modules/aria-query |
| [array-buffer-byte-length](https://github.com/inspect-js/array-buffer-byte-length) | 1.0.2 | [MIT](https://spdx.org/licenses/MIT) | 传递依赖 | node_modules/array-buffer-byte-length |
| [arraybuffer.prototype.slice](https://github.com/es-shims/ArrayBuffer.prototype.slice) | 1.0.4 | [MIT](https://spdx.org/licenses/MIT) | 传递依赖 | node_modules/arraybuffer.prototype.slice |
| [assertion-error](https://github.com/chaijs/assertion-error) | 2.0.1 | [MIT](https://spdx.org/licenses/MIT) | 传递依赖 | node_modules/assertion-error |
| [ast-v8-to-istanbul](https://github.com/AriPerkkio/ast-v8-to-istanbul) | 1.0.7 | [MIT](https://spdx.org/licenses/MIT) | 传递依赖 | node_modules/ast-v8-to-istanbul |
| [async](https://github.com/caolan/async) | 3.2.6 | [MIT](https://spdx.org/licenses/MIT) | 传递依赖 | node_modules/async |
| [async-function](https://github.com/ljharb/async-function) | 1.2.0 | [MIT](https://spdx.org/licenses/MIT) | 传递依赖 | node_modules/async-function |
| [at-least-node](https://github.com/RyanZim/at-least-node) | 1.2.0 | [ISC](https://spdx.org/licenses/ISC) | 传递依赖 | node_modules/at-least-node |
| [available-typed-arrays](https://github.com/inspect-js/available-typed-arrays) | 1.0.7 | [MIT](https://spdx.org/licenses/MIT) | 传递依赖 | node_modules/available-typed-arrays |
| [babel-plugin-polyfill-corejs2](https://github.com/babel/babel-polyfills) | 0.4.17 | [MIT](https://spdx.org/licenses/MIT) | 传递依赖 | node_modules/babel-plugin-polyfill-corejs2 |
| [babel-plugin-polyfill-corejs3](https://github.com/babel/babel-polyfills) | 0.14.2 | [MIT](https://spdx.org/licenses/MIT) | 传递依赖 | node_modules/babel-plugin-polyfill-corejs3 |
| [babel-plugin-polyfill-regenerator](https://github.com/babel/babel-polyfills) | 0.6.8 | [MIT](https://spdx.org/licenses/MIT) | 传递依赖 | node_modules/babel-plugin-polyfill-regenerator |
| [balanced-match](https://github.com/juliangruber/balanced-match) | 4.0.4 | [MIT](https://spdx.org/licenses/MIT) | 传递依赖 | node_modules/balanced-match |
| [balanced-match](https://github.com/juliangruber/balanced-match) | 1.0.2 | [MIT](https://spdx.org/licenses/MIT) | 传递依赖 | node_modules/filelist/node_modules/balanced-match |
| [baseline-browser-mapping](https://github.com/web-platform-dx/baseline-browser-mapping) | 2.11.21 | [Apache-2.0](https://spdx.org/licenses/Apache-2.0) | 传递依赖 | node_modules/baseline-browser-mapping |
| [bidi-js](https://github.com/lojjic/bidi-js) | 1.1.0 | [MIT](https://spdx.org/licenses/MIT) | 传递依赖 | node_modules/bidi-js |
| [brace-expansion](https://github.com/juliangruber/brace-expansion) | 5.1.0 | [MIT](https://spdx.org/licenses/MIT) | 传递依赖 | node_modules/brace-expansion |
| [brace-expansion](https://github.com/juliangruber/brace-expansion) | 2.1.7 | [MIT](https://spdx.org/licenses/MIT) | 传递依赖 | node_modules/filelist/node_modules/brace-expansion |
| [browserslist](browserslist/browserslist) | 4.28.8 | [MIT](https://spdx.org/licenses/MIT) | 传递依赖 | node_modules/browserslist |
| [call-bind](https://github.com/ljharb/call-bind) | 1.0.9 | [MIT](https://spdx.org/licenses/MIT) | 传递依赖 | node_modules/call-bind |
| [call-bind-apply-helpers](https://github.com/ljharb/call-bind-apply-helpers) | 1.0.2 | [MIT](https://spdx.org/licenses/MIT) | 传递依赖 | node_modules/call-bind-apply-helpers |
| [call-bound](https://github.com/ljharb/call-bound) | 1.0.4 | [MIT](https://spdx.org/licenses/MIT) | 传递依赖 | node_modules/call-bound |
| [caniuse-lite](browserslist/caniuse-lite) | 1.0.30001810 | [CC-BY-4.0](https://spdx.org/licenses/CC-BY-4.0) | 传递依赖 | node_modules/caniuse-lite |
| [chai](https://github.com/chaijs/chai) | 6.3.0 | [MIT](https://spdx.org/licenses/MIT) | 传递依赖 | node_modules/chai |
| [commander](https://github.com/tj/commander.js) | 2.20.3 | [MIT](https://spdx.org/licenses/MIT) | 传递依赖 | node_modules/commander |
| [common-tags](https://github.com/zspecza/common-tags) | 1.8.2 | [MIT](https://spdx.org/licenses/MIT) | 传递依赖 | node_modules/common-tags |
| [convert-source-map](https://github.com/thlorenz/convert-source-map) | 2.0.0 | [MIT](https://spdx.org/licenses/MIT) | 传递依赖 | node_modules/convert-source-map |
| [core-js-compat](https://github.com/zloirock/core-js) | 3.50.0 | [MIT](https://spdx.org/licenses/MIT) | 传递依赖 | node_modules/core-js-compat |
| [crypto-random-string](sindresorhus/crypto-random-string) | 2.0.0 | [MIT](https://spdx.org/licenses/MIT) | 传递依赖 | node_modules/crypto-random-string |
| [css-tree](csstree/csstree) | 3.2.1 | [MIT](https://spdx.org/licenses/MIT) | 传递依赖 | node_modules/css-tree |
| [css.escape](https://github.com/mathiasbynens/CSS.escape) | 1.5.1 | [MIT](https://spdx.org/licenses/MIT) | 传递依赖 | node_modules/css.escape |
| [data-urls](https://github.com/jsdom/data-urls) | 7.0.0 | [MIT](https://spdx.org/licenses/MIT) | 传递依赖 | node_modules/data-urls |
| [data-view-buffer](https://github.com/inspect-js/data-view-buffer) | 1.0.2 | [MIT](https://spdx.org/licenses/MIT) | 传递依赖 | node_modules/data-view-buffer |
| [data-view-byte-length](https://github.com/inspect-js/data-view-byte-length) | 1.0.2 | [MIT](https://spdx.org/licenses/MIT) | 传递依赖 | node_modules/data-view-byte-length |
| [data-view-byte-offset](https://github.com/inspect-js/data-view-byte-offset) | 1.0.1 | [MIT](https://spdx.org/licenses/MIT) | 传递依赖 | node_modules/data-view-byte-offset |
| [decimal.js](https://github.com/MikeMcl/decimal.js) | 10.6.0 | [MIT](https://spdx.org/licenses/MIT) | 传递依赖 | node_modules/decimal.js |
| [deepmerge](https://github.com/TehShrike/deepmerge) | 4.3.1 | [MIT](https://spdx.org/licenses/MIT) | 传递依赖 | node_modules/deepmerge |
| [define-data-property](https://github.com/ljharb/define-data-property) | 1.1.4 | [MIT](https://spdx.org/licenses/MIT) | 传递依赖 | node_modules/define-data-property |
| [define-properties](https://github.com/ljharb/define-properties) | 1.2.1 | [MIT](https://spdx.org/licenses/MIT) | 传递依赖 | node_modules/define-properties |
| [dequal](lukeed/dequal) | 2.0.3 | [MIT](https://spdx.org/licenses/MIT) | 传递依赖 | node_modules/dequal |
| [detect-libc](https://github.com/lovell/detect-libc) | 2.1.2 | [Apache-2.0](https://spdx.org/licenses/Apache-2.0) | 传递依赖 | node_modules/detect-libc |
| [dom-accessibility-api](https://github.com/eps1lon/dom-accessibility-api) | 0.6.3 | [MIT](https://spdx.org/licenses/MIT) | 传递依赖 | node_modules/@testing-library/jest-dom/node_modules/dom-accessibility-api |
| [dom-accessibility-api](https://github.com/eps1lon/dom-accessibility-api) | 0.5.16 | [MIT](https://spdx.org/licenses/MIT) | 传递依赖 | node_modules/dom-accessibility-api |
| [dunder-proto](https://github.com/es-shims/dunder-proto) | 1.0.1 | [MIT](https://spdx.org/licenses/MIT) | 传递依赖 | node_modules/dunder-proto |
| [ejs](https://github.com/mde/ejs) | 3.1.10 | [Apache-2.0](https://spdx.org/licenses/Apache-2.0) | 传递依赖 | node_modules/ejs |
| [electron-to-chromium](https://github.com/Kilian/electron-to-chromium) | 1.5.422 | [ISC](https://spdx.org/licenses/ISC) | 传递依赖 | node_modules/electron-to-chromium |
| [entities](https://github.com/fb55/entities) | 8.0.0 | [BSD-2-Clause](https://spdx.org/licenses/BSD-2-Clause) | 传递依赖 | node_modules/entities |
| [es-abstract](https://github.com/ljharb/es-abstract) | 1.24.2 | [MIT](https://spdx.org/licenses/MIT) | 传递依赖 | node_modules/es-abstract |
| [es-abstract-get](https://github.com/ljharb/es-abstract-get) | 1.2.0 | [MIT](https://spdx.org/licenses/MIT) | 传递依赖 | node_modules/es-abstract-get |
| [es-define-property](https://github.com/ljharb/es-define-property) | 1.0.1 | [MIT](https://spdx.org/licenses/MIT) | 传递依赖 | node_modules/es-define-property |
| [es-errors](https://github.com/ljharb/es-errors) | 1.3.0 | [MIT](https://spdx.org/licenses/MIT) | 传递依赖 | node_modules/es-errors |
| [es-module-lexer](https://github.com/guybedford/es-module-lexer) | 2.3.2 | [MIT](https://spdx.org/licenses/MIT) | 传递依赖 | node_modules/es-module-lexer |
| [es-object-atoms](https://github.com/ljharb/es-object-atoms) | 1.1.2 | [MIT](https://spdx.org/licenses/MIT) | 传递依赖 | node_modules/es-object-atoms |
| [es-set-tostringtag](https://github.com/es-shims/es-set-tostringtag) | 2.1.0 | [MIT](https://spdx.org/licenses/MIT) | 传递依赖 | node_modules/es-set-tostringtag |
| [es-to-primitive](https://github.com/ljharb/es-to-primitive) | 1.3.4 | [MIT](https://spdx.org/licenses/MIT) | 传递依赖 | node_modules/es-to-primitive |
| [escalade](lukeed/escalade) | 3.2.0 | [MIT](https://spdx.org/licenses/MIT) | 传递依赖 | node_modules/escalade |
| [estree-walker](https://github.com/Rich-Harris/estree-walker) | 3.0.3 | [MIT](https://spdx.org/licenses/MIT) | 传递依赖 | node_modules/@vitest/mocker/node_modules/estree-walker |
| [estree-walker](https://github.com/Rich-Harris/estree-walker) | 2.0.2 | [MIT](https://spdx.org/licenses/MIT) | 传递依赖 | node_modules/estree-walker |
| [esutils](http://github.com/estools/esutils) | 2.0.3 | [BSD-2-Clause](https://spdx.org/licenses/BSD-2-Clause) | 传递依赖 | node_modules/esutils |
| [eta](github:bgub/eta) | 4.6.0 | [MIT](https://spdx.org/licenses/MIT) | 传递依赖 | node_modules/eta |
| [expect-type](https://github.com/mmkal/expect-type) | 1.4.0 | [Apache-2.0](https://spdx.org/licenses/Apache-2.0) | 传递依赖 | node_modules/expect-type |
| [fast-deep-equal](https://github.com/epoberezkin/fast-deep-equal) | 3.1.3 | [MIT](https://spdx.org/licenses/MIT) | 传递依赖 | node_modules/fast-deep-equal |
| [fast-json-stable-stringify](https://github.com/epoberezkin/fast-json-stable-stringify) | 2.1.0 | [MIT](https://spdx.org/licenses/MIT) | 传递依赖 | node_modules/fast-json-stable-stringify |
| [fast-uri](https://github.com/fastify/fast-uri) | 3.1.9 | [BSD-3-Clause](https://spdx.org/licenses/BSD-3-Clause) | 传递依赖 | node_modules/fast-uri |
| [fdir](https://github.com/thecodrr/fdir) | 6.5.0 | [MIT](https://spdx.org/licenses/MIT) | 传递依赖 | node_modules/fdir |
| [filelist](https://github.com/mde/filelist) | 1.0.6 | [Apache-2.0](https://spdx.org/licenses/Apache-2.0) | 传递依赖 | node_modules/filelist |
| [for-each](https://github.com/Raynos/for-each) | 0.3.5 | [MIT](https://spdx.org/licenses/MIT) | 传递依赖 | node_modules/for-each |
| [fs-extra](https://github.com/jprichardson/node-fs-extra) | 9.1.0 | [MIT](https://spdx.org/licenses/MIT) | 传递依赖 | node_modules/fs-extra |
| fsevents | 2.3.3 | [MIT](https://spdx.org/licenses/MIT) | 传递依赖 | node_modules/fsevents |
| [function-bind](https://github.com/Raynos/function-bind) | 1.1.2 | [MIT](https://spdx.org/licenses/MIT) | 传递依赖 | node_modules/function-bind |
| [function.prototype.name](https://github.com/es-shims/Function.prototype.name) | 1.2.0 | [MIT](https://spdx.org/licenses/MIT) | 传递依赖 | node_modules/function.prototype.name |
| [functions-have-names](https://github.com/inspect-js/functions-have-names) | 1.2.3 | [MIT](https://spdx.org/licenses/MIT) | 传递依赖 | node_modules/functions-have-names |
| [generator-function](https://github.com/TimothyGu/generator-function) | 2.0.1 | [MIT](https://spdx.org/licenses/MIT) | 传递依赖 | node_modules/generator-function |
| [gensync](https://github.com/loganfsmyth/gensync) | 1.0.0-beta.2 | [MIT](https://spdx.org/licenses/MIT) | 传递依赖 | node_modules/gensync |
| [get-intrinsic](https://github.com/ljharb/get-intrinsic) | 1.3.0 | [MIT](https://spdx.org/licenses/MIT) | 传递依赖 | node_modules/get-intrinsic |
| [get-own-enumerable-property-symbols](https://github.com/mightyiam/get-own-enumerable-property-symbols) | 3.0.2 | [ISC](https://spdx.org/licenses/ISC) | 传递依赖 | node_modules/get-own-enumerable-property-symbols |
| [get-proto](https://github.com/ljharb/get-proto) | 1.0.1 | [MIT](https://spdx.org/licenses/MIT) | 传递依赖 | node_modules/get-proto |
| [get-symbol-description](https://github.com/inspect-js/get-symbol-description) | 1.1.0 | [MIT](https://spdx.org/licenses/MIT) | 传递依赖 | node_modules/get-symbol-description |
| [glob](https://github.com/isaacs/node-glob) | 14.0.6 | [BlueOak-1.0.0](https://spdx.org/licenses/BlueOak-1.0.0) | 传递依赖 | node_modules/glob |
| [globalthis](https://github.com/ljharb/System.global) | 1.0.4 | [MIT](https://spdx.org/licenses/MIT) | 传递依赖 | node_modules/globalthis |
| [gopd](https://github.com/ljharb/gopd) | 1.2.0 | [MIT](https://spdx.org/licenses/MIT) | 传递依赖 | node_modules/gopd |
| [graceful-fs](https://github.com/isaacs/node-graceful-fs) | 4.2.11 | [ISC](https://spdx.org/licenses/ISC) | 传递依赖 | node_modules/graceful-fs |
| [has-bigints](https://github.com/ljharb/has-bigints) | 1.1.0 | [MIT](https://spdx.org/licenses/MIT) | 传递依赖 | node_modules/has-bigints |
| [has-property-descriptors](https://github.com/inspect-js/has-property-descriptors) | 1.0.2 | [MIT](https://spdx.org/licenses/MIT) | 传递依赖 | node_modules/has-property-descriptors |
| [has-proto](https://github.com/inspect-js/has-proto) | 1.2.0 | [MIT](https://spdx.org/licenses/MIT) | 传递依赖 | node_modules/has-proto |
| [has-symbols](https://github.com/inspect-js/has-symbols) | 1.1.0 | [MIT](https://spdx.org/licenses/MIT) | 传递依赖 | node_modules/has-symbols |
| [has-tostringtag](https://github.com/inspect-js/has-tostringtag) | 1.0.2 | [MIT](https://spdx.org/licenses/MIT) | 传递依赖 | node_modules/has-tostringtag |
| [hasown](https://github.com/inspect-js/hasOwn) | 2.0.4 | [MIT](https://spdx.org/licenses/MIT) | 传递依赖 | node_modules/hasown |
| [html-encoding-sniffer](https://github.com/jsdom/html-encoding-sniffer) | 6.0.0 | [MIT](https://spdx.org/licenses/MIT) | 传递依赖 | node_modules/html-encoding-sniffer |
| [husky](https://github.com/typicode/husky) | 9.1.7 | [MIT](https://spdx.org/licenses/MIT) | 直接依赖(开发) | node_modules/husky |
| [idb](https://github.com/jakearchibald/idb) | 7.1.1 | [ISC](https://spdx.org/licenses/ISC) | 直接依赖 | node_modules/workbox-background-sync/node_modules/idb |
| [indent-string](sindresorhus/indent-string) | 4.0.0 | [MIT](https://spdx.org/licenses/MIT) | 传递依赖 | node_modules/indent-string |
| [internal-slot](https://github.com/ljharb/internal-slot) | 1.1.0 | [MIT](https://spdx.org/licenses/MIT) | 传递依赖 | node_modules/internal-slot |
| [is-array-buffer](https://github.com/inspect-js/is-array-buffer) | 3.0.5 | [MIT](https://spdx.org/licenses/MIT) | 传递依赖 | node_modules/is-array-buffer |
| [is-async-function](https://github.com/inspect-js/is-async-function) | 2.1.1 | [MIT](https://spdx.org/licenses/MIT) | 传递依赖 | node_modules/is-async-function |
| [is-bigint](https://github.com/inspect-js/is-bigint) | 1.1.0 | [MIT](https://spdx.org/licenses/MIT) | 传递依赖 | node_modules/is-bigint |
| [is-boolean-object](https://github.com/inspect-js/is-boolean-object) | 1.2.2 | [MIT](https://spdx.org/licenses/MIT) | 传递依赖 | node_modules/is-boolean-object |
| [is-callable](https://github.com/inspect-js/is-callable) | 1.2.7 | [MIT](https://spdx.org/licenses/MIT) | 传递依赖 | node_modules/is-callable |
| [is-core-module](https://github.com/inspect-js/is-core-module) | 2.16.2 | [MIT](https://spdx.org/licenses/MIT) | 传递依赖 | node_modules/is-core-module |
| [is-data-view](https://github.com/inspect-js/is-data-view) | 1.0.2 | [MIT](https://spdx.org/licenses/MIT) | 传递依赖 | node_modules/is-data-view |
| [is-date-object](https://github.com/inspect-js/is-date-object) | 1.1.0 | [MIT](https://spdx.org/licenses/MIT) | 传递依赖 | node_modules/is-date-object |
| [is-document.all](https://github.com/inspect-js/is-document.all) | 1.2.0 | [MIT](https://spdx.org/licenses/MIT) | 传递依赖 | node_modules/is-document.all |
| [is-finalizationregistry](https://github.com/inspect-js/is-finalizationregistry) | 1.1.1 | [MIT](https://spdx.org/licenses/MIT) | 传递依赖 | node_modules/is-finalizationregistry |
| [is-generator-function](https://github.com/inspect-js/is-generator-function) | 1.1.2 | [MIT](https://spdx.org/licenses/MIT) | 传递依赖 | node_modules/is-generator-function |
| [is-map](https://github.com/inspect-js/is-map) | 2.0.3 | [MIT](https://spdx.org/licenses/MIT) | 传递依赖 | node_modules/is-map |
| [is-module](component/is-module) | 1.2.0 | [MIT](https://spdx.org/licenses/MIT) | 传递依赖 | node_modules/is-module |
| [is-negative-zero](https://github.com/inspect-js/is-negative-zero) | 2.0.3 | [MIT](https://spdx.org/licenses/MIT) | 传递依赖 | node_modules/is-negative-zero |
| [is-number-object](https://github.com/inspect-js/is-number-object) | 1.1.1 | [MIT](https://spdx.org/licenses/MIT) | 传递依赖 | node_modules/is-number-object |
| [is-obj](sindresorhus/is-obj) | 1.0.1 | [MIT](https://spdx.org/licenses/MIT) | 传递依赖 | node_modules/is-obj |
| [is-potential-custom-element-name](https://github.com/mathiasbynens/is-potential-custom-element-name) | 1.0.1 | [MIT](https://spdx.org/licenses/MIT) | 传递依赖 | node_modules/is-potential-custom-element-name |
| [is-regex](https://github.com/inspect-js/is-regex) | 1.2.1 | [MIT](https://spdx.org/licenses/MIT) | 传递依赖 | node_modules/is-regex |
| [is-regexp](sindresorhus/is-regexp) | 1.2.0 | [MIT](https://spdx.org/licenses/MIT) | 传递依赖 | node_modules/is-regexp |
| [is-set](https://github.com/inspect-js/is-set) | 2.0.3 | [MIT](https://spdx.org/licenses/MIT) | 传递依赖 | node_modules/is-set |
| [is-shared-array-buffer](https://github.com/inspect-js/is-shared-array-buffer) | 1.0.4 | [MIT](https://spdx.org/licenses/MIT) | 传递依赖 | node_modules/is-shared-array-buffer |
| [is-stream](sindresorhus/is-stream) | 2.0.1 | [MIT](https://spdx.org/licenses/MIT) | 传递依赖 | node_modules/is-stream |
| [is-string](https://github.com/inspect-js/is-string) | 1.1.1 | [MIT](https://spdx.org/licenses/MIT) | 传递依赖 | node_modules/is-string |
| [is-symbol](https://github.com/inspect-js/is-symbol) | 1.1.1 | [MIT](https://spdx.org/licenses/MIT) | 传递依赖 | node_modules/is-symbol |
| [is-typed-array](https://github.com/inspect-js/is-typed-array) | 1.1.15 | [MIT](https://spdx.org/licenses/MIT) | 传递依赖 | node_modules/is-typed-array |
| [is-weakmap](https://github.com/inspect-js/is-weakmap) | 2.0.2 | [MIT](https://spdx.org/licenses/MIT) | 传递依赖 | node_modules/is-weakmap |
| [is-weakref](https://github.com/inspect-js/is-weakref) | 1.1.1 | [MIT](https://spdx.org/licenses/MIT) | 传递依赖 | node_modules/is-weakref |
| [is-weakset](https://github.com/inspect-js/is-weakset) | 2.0.4 | [MIT](https://spdx.org/licenses/MIT) | 传递依赖 | node_modules/is-weakset |
| [isarray](https://github.com/juliangruber/isarray) | 2.0.5 | [MIT](https://spdx.org/licenses/MIT) | 传递依赖 | node_modules/isarray |
| [jake](https://github.com/jakejs/jake) | 10.9.4 | [Apache-2.0](https://spdx.org/licenses/Apache-2.0) | 传递依赖 | node_modules/jake |
| [js-tokens](lydell/js-tokens) | 10.0.0 | [MIT](https://spdx.org/licenses/MIT) | 传递依赖 | node_modules/ast-v8-to-istanbul/node_modules/js-tokens |
| [js-tokens](lydell/js-tokens) | 4.0.0 | [MIT](https://spdx.org/licenses/MIT) | 传递依赖 | node_modules/js-tokens |
| [jsdom](https://github.com/jsdom/jsdom) | 30.0.1 | [MIT](https://spdx.org/licenses/MIT) | 直接依赖(开发) | node_modules/jsdom |
| [jsesc](https://github.com/mathiasbynens/jsesc) | 3.1.0 | [MIT](https://spdx.org/licenses/MIT) | 传递依赖 | node_modules/jsesc |
| [json-schema-traverse](https://github.com/epoberezkin/json-schema-traverse) | 1.2.0 | [MIT](https://spdx.org/licenses/MIT) | 传递依赖 | node_modules/json-schema-traverse |
| [json5](https://github.com/json5/json5) | 2.2.3 | [MIT](https://spdx.org/licenses/MIT) | 传递依赖 | node_modules/json5 |
| [jsonfile](https://github.com/jprichardson/node-jsonfile) | 6.2.1 | [MIT](https://spdx.org/licenses/MIT) | 传递依赖 | node_modules/jsonfile |
| [jsonpointer](https://github.com/janl/node-jsonpointer) | 5.0.1 | [MIT](https://spdx.org/licenses/MIT) | 传递依赖 | node_modules/jsonpointer |
| [leven](sindresorhus/leven) | 3.1.0 | [MIT](https://spdx.org/licenses/MIT) | 传递依赖 | node_modules/leven |
| [lightningcss](https://github.com/parcel-bundler/lightningcss) | 1.33.0 | [MPL-2.0](https://spdx.org/licenses/MPL-2.0) | 传递依赖 | node_modules/lightningcss |
| lightningcss-android-arm64 | 1.33.0 | [MPL-2.0](https://spdx.org/licenses/MPL-2.0) | 传递依赖 | node_modules/lightningcss-android-arm64 |
| lightningcss-darwin-arm64 | 1.33.0 | [MPL-2.0](https://spdx.org/licenses/MPL-2.0) | 传递依赖 | node_modules/lightningcss-darwin-arm64 |
| lightningcss-darwin-x64 | 1.33.0 | [MPL-2.0](https://spdx.org/licenses/MPL-2.0) | 传递依赖 | node_modules/lightningcss-darwin-x64 |
| lightningcss-freebsd-x64 | 1.33.0 | [MPL-2.0](https://spdx.org/licenses/MPL-2.0) | 传递依赖 | node_modules/lightningcss-freebsd-x64 |
| lightningcss-linux-arm-gnueabihf | 1.33.0 | [MPL-2.0](https://spdx.org/licenses/MPL-2.0) | 传递依赖 | node_modules/lightningcss-linux-arm-gnueabihf |
| lightningcss-linux-arm64-gnu | 1.33.0 | [MPL-2.0](https://spdx.org/licenses/MPL-2.0) | 传递依赖 | node_modules/lightningcss-linux-arm64-gnu |
| lightningcss-linux-arm64-musl | 1.33.0 | [MPL-2.0](https://spdx.org/licenses/MPL-2.0) | 传递依赖 | node_modules/lightningcss-linux-arm64-musl |
| [lightningcss-linux-x64-gnu](https://github.com/parcel-bundler/lightningcss) | 1.33.0 | [MPL-2.0](https://spdx.org/licenses/MPL-2.0) | 传递依赖 | node_modules/lightningcss-linux-x64-gnu |
| [lightningcss-linux-x64-musl](https://github.com/parcel-bundler/lightningcss) | 1.33.0 | [MPL-2.0](https://spdx.org/licenses/MPL-2.0) | 传递依赖 | node_modules/lightningcss-linux-x64-musl |
| lightningcss-win32-arm64-msvc | 1.33.0 | [MPL-2.0](https://spdx.org/licenses/MPL-2.0) | 传递依赖 | node_modules/lightningcss-win32-arm64-msvc |
| lightningcss-win32-x64-msvc | 1.33.0 | [MPL-2.0](https://spdx.org/licenses/MPL-2.0) | 传递依赖 | node_modules/lightningcss-win32-x64-msvc |
| [lint-staged](https://github.com/lint-staged/lint-staged) | 17.5.1 | [MIT](https://spdx.org/licenses/MIT) | 直接依赖(开发) | node_modules/lint-staged |
| [lodash.debounce](lodash/lodash) | 4.0.8 | [MIT](https://spdx.org/licenses/MIT) | 传递依赖 | node_modules/lodash.debounce |
| [lru-cache](https://github.com/isaacs/node-lru-cache) | 11.5.2 | [BlueOak-1.0.0](https://spdx.org/licenses/BlueOak-1.0.0) | 传递依赖 | node_modules/@asamuzakjp/css-color/node_modules/lru-cache |
| [lru-cache](https://github.com/isaacs/node-lru-cache) | 5.1.1 | [ISC](https://spdx.org/licenses/ISC) | 传递依赖 | node_modules/@babel/helper-compilation-targets/node_modules/lru-cache |
| [lru-cache](https://github.com/isaacs/node-lru-cache) | 11.5.3 | [BlueOak-1.0.0](https://spdx.org/licenses/BlueOak-1.0.0) | 传递依赖 | node_modules/path-scurry/node_modules/lru-cache |
| [lz-string](https://github.com/pieroxy/lz-string) | 1.5.0 | [MIT](https://spdx.org/licenses/MIT) | 传递依赖 | node_modules/lz-string |
| [magic-string](https://github.com/Rich-Harris/magic-string) | 1.4.4 | [MIT](https://spdx.org/licenses/MIT) | 传递依赖 | node_modules/@vitest/mocker/node_modules/magic-string |
| [magic-string](https://github.com/Rich-Harris/magic-string) | 0.30.21 | [MIT](https://spdx.org/licenses/MIT) | 传递依赖 | node_modules/magic-string |
| [magicast](unjs/magicast) | 0.5.5 | [MIT](https://spdx.org/licenses/MIT) | 传递依赖 | node_modules/magicast |
| [math-intrinsics](https://github.com/es-shims/math-intrinsics) | 1.1.0 | [MIT](https://spdx.org/licenses/MIT) | 传递依赖 | node_modules/math-intrinsics |
| [mdn-data](https://github.com/mdn/data) | 2.27.1 | [CC0-1.0](https://spdx.org/licenses/CC0-1.0) | 传递依赖 | node_modules/mdn-data |
| [min-indent](https://github.com/thejameskyle/min-indent) | 1.0.1 | [MIT](https://spdx.org/licenses/MIT) | 传递依赖 | node_modules/min-indent |
| [minimatch](https://github.com/isaacs/minimatch) | 5.1.9 | [ISC](https://spdx.org/licenses/ISC) | 传递依赖 | node_modules/filelist/node_modules/minimatch |
| [minimatch](https://github.com/isaacs/minimatch) | 11.0.9 | [BlueOak-1.0.0](https://spdx.org/licenses/BlueOak-1.0.0) | 传递依赖 | node_modules/minimatch |
| [minipass](https://github.com/isaacs/minipass) | 7.1.3 | [BlueOak-1.0.0](https://spdx.org/licenses/BlueOak-1.0.0) | 传递依赖 | node_modules/minipass |
| [nanoid](ai/nanoid) | 3.3.20 | [MIT](https://spdx.org/licenses/MIT) | 传递依赖 | node_modules/nanoid |
| [node-releases](https://github.com/chicoxyzzy/node-releases) | 2.0.54 | [MIT](https://spdx.org/licenses/MIT) | 传递依赖 | node_modules/node-releases |
| [object-inspect](https://github.com/inspect-js/object-inspect) | 1.13.4 | [MIT](https://spdx.org/licenses/MIT) | 传递依赖 | node_modules/object-inspect |
| [object-keys](https://github.com/ljharb/object-keys) | 1.1.1 | [MIT](https://spdx.org/licenses/MIT) | 传递依赖 | node_modules/object-keys |
| [object.assign](https://github.com/ljharb/object.assign) | 4.1.7 | [MIT](https://spdx.org/licenses/MIT) | 传递依赖 | node_modules/object.assign |
| [obug](https://github.com/sxzz/obug) | 3.0.0 | [MIT](https://spdx.org/licenses/MIT) | 传递依赖 | node_modules/obug |
| [own-keys](https://github.com/ljharb/own-keys) | 1.0.2 | [MIT](https://spdx.org/licenses/MIT) | 传递依赖 | node_modules/own-keys |
| [oxlint](https://github.com/oxc-project/oxc) | 1.81.0 | [MIT](https://spdx.org/licenses/MIT) | 直接依赖(开发) | node_modules/oxlint |
| [parse5](https://github.com/inikulin/parse5) | 8.0.1 | [MIT](https://spdx.org/licenses/MIT) | 传递依赖 | node_modules/parse5 |
| [path-parse](https://github.com/jbgutierrez/path-parse) | 1.0.7 | [MIT](https://spdx.org/licenses/MIT) | 传递依赖 | node_modules/path-parse |
| [path-scurry](https://github.com/isaacs/path-scurry) | 3.0.0 | [BlueOak-1.0.0](https://spdx.org/licenses/BlueOak-1.0.0) | 传递依赖 | node_modules/path-scurry |
| [picocolors](alexeyraspopov/picocolors) | 1.1.1 | [ISC](https://spdx.org/licenses/ISC) | 传递依赖 | node_modules/picocolors |
| [picomatch](micromatch/picomatch) | 4.0.7 | [MIT](https://spdx.org/licenses/MIT) | 传递依赖 | node_modules/picomatch |
| [playwright](https://github.com/microsoft/playwright) | 1.63.0 | [Apache-2.0](https://spdx.org/licenses/Apache-2.0) | 传递依赖 | node_modules/playwright |
| [playwright-core](https://github.com/microsoft/playwright) | 1.63.0 | [Apache-2.0](https://spdx.org/licenses/Apache-2.0) | 传递依赖 | node_modules/playwright-core |
| [possible-typed-array-names](https://github.com/ljharb/possible-typed-array-names) | 1.1.0 | [MIT](https://spdx.org/licenses/MIT) | 传递依赖 | node_modules/possible-typed-array-names |
| [postcss](postcss/postcss) | 8.5.31 | [MIT](https://spdx.org/licenses/MIT) | 传递依赖 | node_modules/postcss |
| [pretty-bytes](sindresorhus/pretty-bytes) | 6.1.1 | [MIT](https://spdx.org/licenses/MIT) | 传递依赖 | node_modules/pretty-bytes |
| [pretty-bytes](sindresorhus/pretty-bytes) | 5.6.0 | [MIT](https://spdx.org/licenses/MIT) | 传递依赖 | node_modules/workbox-build/node_modules/pretty-bytes |
| [pretty-format](https://github.com/facebook/jest) | 27.5.1 | [MIT](https://spdx.org/licenses/MIT) | 传递依赖 | node_modules/pretty-format |
| [punycode](https://github.com/mathiasbynens/punycode.js) | 2.3.1 | [MIT](https://spdx.org/licenses/MIT) | 传递依赖 | node_modules/punycode |
| [react-is](https://github.com/facebook/react) | 17.0.2 | [MIT](https://spdx.org/licenses/MIT) | 传递依赖 | node_modules/react-is |
| [redent](sindresorhus/redent) | 3.0.0 | [MIT](https://spdx.org/licenses/MIT) | 传递依赖 | node_modules/redent |
| [reflect.getprototypeof](https://github.com/es-shims/Reflect.getPrototypeOf) | 1.0.10 | [MIT](https://spdx.org/licenses/MIT) | 传递依赖 | node_modules/reflect.getprototypeof |
| [regenerate](https://github.com/mathiasbynens/regenerate) | 1.4.2 | [MIT](https://spdx.org/licenses/MIT) | 传递依赖 | node_modules/regenerate |
| [regenerate-unicode-properties](https://github.com/mathiasbynens/regenerate-unicode-properties) | 10.2.2 | [MIT](https://spdx.org/licenses/MIT) | 传递依赖 | node_modules/regenerate-unicode-properties |
| [regexp.prototype.flags](https://github.com/es-shims/RegExp.prototype.flags) | 1.5.4 | [MIT](https://spdx.org/licenses/MIT) | 传递依赖 | node_modules/regexp.prototype.flags |
| [regexpu-core](https://github.com/mathiasbynens/regexpu-core) | 6.4.0 | [MIT](https://spdx.org/licenses/MIT) | 传递依赖 | node_modules/regexpu-core |
| [regjsgen](https://github.com/bnjmnt4n/regjsgen) | 0.8.0 | [MIT](https://spdx.org/licenses/MIT) | 传递依赖 | node_modules/regjsgen |
| [regjsparser](https://github.com/jviereck/regjsparser) | 0.13.2 | [BSD-2-Clause](https://spdx.org/licenses/BSD-2-Clause) | 传递依赖 | node_modules/regjsparser |
| [require-from-string](floatdrop/require-from-string) | 2.0.2 | [MIT](https://spdx.org/licenses/MIT) | 传递依赖 | node_modules/require-from-string |
| [resolve](ssh://github.com/browserify/resolve) | 1.22.12 | [MIT](https://spdx.org/licenses/MIT) | 传递依赖 | node_modules/resolve |
| [rolldown](https://github.com/rolldown/rolldown) | 1.2.15 | [MIT](https://spdx.org/licenses/MIT) | 传递依赖 | node_modules/rolldown |
| [rollup](https://github.com/rollup/rollup) | 4.63.1 | [MIT](https://spdx.org/licenses/MIT) | 传递依赖 | node_modules/rollup |
| [safe-array-concat](https://github.com/ljharb/safe-array-concat) | 1.1.4 | [MIT](https://spdx.org/licenses/MIT) | 传递依赖 | node_modules/safe-array-concat |
| [safe-push-apply](https://github.com/ljharb/safe-push-apply) | 1.2.0 | [MIT](https://spdx.org/licenses/MIT) | 传递依赖 | node_modules/safe-push-apply |
| [safe-regex-test](https://github.com/ljharb/safe-regex-test) | 1.1.0 | [MIT](https://spdx.org/licenses/MIT) | 传递依赖 | node_modules/safe-regex-test |
| [saxes](https://github.com/lddubeau/saxes) | 6.0.0 | [ISC](https://spdx.org/licenses/ISC) | 传递依赖 | node_modules/saxes |
| [semver](https://github.com/npm/node-semver) | 6.3.1 | [ISC](https://spdx.org/licenses/ISC) | 传递依赖 | node_modules/semver |
| [serialize-javascript](https://github.com/yahoo/serialize-javascript) | 7.1.4 | [BSD-3-Clause](https://spdx.org/licenses/BSD-3-Clause) | 传递依赖 | node_modules/serialize-javascript |
| [set-function-length](https://github.com/ljharb/set-function-length) | 1.2.2 | [MIT](https://spdx.org/licenses/MIT) | 传递依赖 | node_modules/set-function-length |
| [set-function-name](https://github.com/ljharb/set-function-name) | 2.0.2 | [MIT](https://spdx.org/licenses/MIT) | 传递依赖 | node_modules/set-function-name |
| [set-proto](https://github.com/ljharb/set-proto) | 1.2.0 | [MIT](https://spdx.org/licenses/MIT) | 传递依赖 | node_modules/set-proto |
| [side-channel](https://github.com/ljharb/side-channel) | 1.1.1 | [MIT](https://spdx.org/licenses/MIT) | 传递依赖 | node_modules/side-channel |
| [side-channel-list](https://github.com/ljharb/side-channel-list) | 1.0.1 | [MIT](https://spdx.org/licenses/MIT) | 传递依赖 | node_modules/side-channel-list |
| [side-channel-map](https://github.com/ljharb/side-channel-map) | 1.0.1 | [MIT](https://spdx.org/licenses/MIT) | 传递依赖 | node_modules/side-channel-map |
| [side-channel-weakmap](https://github.com/ljharb/side-channel-weakmap) | 1.0.2 | [MIT](https://spdx.org/licenses/MIT) | 传递依赖 | node_modules/side-channel-weakmap |
| [smob](https://github.com/Tada5hi/smob) | 1.6.2 | [MIT](https://spdx.org/licenses/MIT) | 传递依赖 | node_modules/smob |
| [source-map](https://github.com/mozilla/source-map) | 0.8.0 | [BSD-3-Clause](https://spdx.org/licenses/BSD-3-Clause) | 传递依赖 | node_modules/source-map |
| [source-map](http://github.com/mozilla/source-map) | 0.6.1 | [BSD-3-Clause](https://spdx.org/licenses/BSD-3-Clause) | 传递依赖 | node_modules/source-map-support/node_modules/source-map |
| [source-map-js](7rulnik/source-map-js) | 1.2.2 | [BSD-3-Clause](https://spdx.org/licenses/BSD-3-Clause) | 传递依赖 | node_modules/source-map-js |
| [source-map-support](https://github.com/evanw/node-source-map-support) | 0.5.21 | [MIT](https://spdx.org/licenses/MIT) | 传递依赖 | node_modules/source-map-support |
| [std-env](unjs/std-env) | 4.3.0 | [MIT](https://spdx.org/licenses/MIT) | 传递依赖 | node_modules/std-env |
| [stop-iteration-iterator](https://github.com/ljharb/stop-iteration-iterator) | 1.1.0 | [MIT](https://spdx.org/licenses/MIT) | 传递依赖 | node_modules/stop-iteration-iterator |
| [string-argv](https://github.com/mccormicka/string-argv) | 0.3.2 | [MIT](https://spdx.org/licenses/MIT) | 传递依赖 | node_modules/string-argv |
| [string.prototype.matchall](https://github.com/es-shims/String.prototype.matchAll) | 4.1.0 | [MIT](https://spdx.org/licenses/MIT) | 传递依赖 | node_modules/string.prototype.matchall |
| [string.prototype.trim](https://github.com/es-shims/String.prototype.trim) | 1.2.11 | [MIT](https://spdx.org/licenses/MIT) | 传递依赖 | node_modules/string.prototype.trim |
| [string.prototype.trimend](https://github.com/es-shims/String.prototype.trimEnd) | 1.0.10 | [MIT](https://spdx.org/licenses/MIT) | 传递依赖 | node_modules/string.prototype.trimend |
| [string.prototype.trimstart](https://github.com/es-shims/String.prototype.trimStart) | 1.0.8 | [MIT](https://spdx.org/licenses/MIT) | 传递依赖 | node_modules/string.prototype.trimstart |
| [stringify-object](yeoman/stringify-object) | 3.3.0 | [BSD-2-Clause](https://spdx.org/licenses/BSD-2-Clause) | 传递依赖 | node_modules/stringify-object |
| [strip-comments](jonschlinkert/strip-comments) | 2.0.1 | [MIT](https://spdx.org/licenses/MIT) | 传递依赖 | node_modules/strip-comments |
| [strip-indent](sindresorhus/strip-indent) | 3.0.0 | [MIT](https://spdx.org/licenses/MIT) | 传递依赖 | node_modules/strip-indent |
| [supports-preserve-symlinks-flag](https://github.com/inspect-js/node-supports-preserve-symlinks-flag) | 1.2.0 | [MIT](https://spdx.org/licenses/MIT) | 传递依赖 | node_modules/supports-preserve-symlinks-flag |
| [symbol-tree](https://github.com/jsdom/js-symbol-tree) | 3.2.4 | [MIT](https://spdx.org/licenses/MIT) | 传递依赖 | node_modules/symbol-tree |
| [temp-dir](sindresorhus/temp-dir) | 2.0.0 | [MIT](https://spdx.org/licenses/MIT) | 传递依赖 | node_modules/temp-dir |
| [tempy](sindresorhus/tempy) | 0.6.0 | [MIT](https://spdx.org/licenses/MIT) | 传递依赖 | node_modules/tempy |
| [terser](https://github.com/terser/terser) | 5.51.2 | [BSD-2-Clause](https://spdx.org/licenses/BSD-2-Clause) | 传递依赖 | node_modules/terser |
| [tinybench](tinylibs/tinybench) | 6.2.2 | [MIT](https://spdx.org/licenses/MIT) | 传递依赖 | node_modules/tinybench |
| [tinyexec](https://github.com/tinylibs/tinyexec) | 1.3.1 | [MIT](https://spdx.org/licenses/MIT) | 传递依赖 | node_modules/tinyexec |
| [tinyglobby](https://github.com/SuperchupuDev/tinyglobby) | 0.2.17 | [MIT](https://spdx.org/licenses/MIT) | 传递依赖 | node_modules/tinyglobby |
| [tinyrainbow](https://github.com/tinylibs/tinyrainbow) | 3.2.0 | [MIT](https://spdx.org/licenses/MIT) | 传递依赖 | node_modules/tinyrainbow |
| [tldts](https://github.com/remusao/tldts) | 7.4.11 | [MIT](https://spdx.org/licenses/MIT) | 传递依赖 | node_modules/tldts |
| [tldts-core](https://github.com/remusao/tldts) | 7.4.11 | [MIT](https://spdx.org/licenses/MIT) | 传递依赖 | node_modules/tldts-core |
| [tough-cookie](https://github.com/salesforce/tough-cookie) | 6.0.2 | [BSD-3-Clause](https://spdx.org/licenses/BSD-3-Clause) | 传递依赖 | node_modules/tough-cookie |
| [tr46](https://github.com/jsdom/tr46) | 6.0.0 | [MIT](https://spdx.org/licenses/MIT) | 传递依赖 | node_modules/tr46 |
| [type-fest](sindresorhus/type-fest) | 0.16.0 | (MIT OR CC0-1.0) | 传递依赖 | node_modules/type-fest |
| [typed-array-buffer](https://github.com/inspect-js/typed-array-buffer) | 1.0.3 | [MIT](https://spdx.org/licenses/MIT) | 传递依赖 | node_modules/typed-array-buffer |
| [typed-array-byte-length](https://github.com/inspect-js/typed-array-byte-length) | 1.0.3 | [MIT](https://spdx.org/licenses/MIT) | 传递依赖 | node_modules/typed-array-byte-length |
| [typed-array-byte-offset](https://github.com/inspect-js/typed-array-byte-offset) | 1.0.4 | [MIT](https://spdx.org/licenses/MIT) | 传递依赖 | node_modules/typed-array-byte-offset |
| [typed-array-length](https://github.com/inspect-js/typed-array-length) | 1.0.8 | [MIT](https://spdx.org/licenses/MIT) | 传递依赖 | node_modules/typed-array-length |
| [typescript](https://github.com/microsoft/TypeScript) | 6.0.3 | [Apache-2.0](https://spdx.org/licenses/Apache-2.0) | 直接依赖(开发) | node_modules/typescript |
| [unbox-primitive](https://github.com/ljharb/unbox-primitive) | 1.1.0 | [MIT](https://spdx.org/licenses/MIT) | 传递依赖 | node_modules/unbox-primitive |
| [undici](https://github.com/nodejs/undici) | 8.12.3 | [MIT](https://spdx.org/licenses/MIT) | 传递依赖 | node_modules/undici |
| [unicode-canonical-property-names-ecmascript](https://github.com/mathiasbynens/unicode-canonical-property-names-ecmascript) | 2.0.1 | [MIT](https://spdx.org/licenses/MIT) | 传递依赖 | node_modules/unicode-canonical-property-names-ecmascript |
| [unicode-match-property-ecmascript](https://github.com/mathiasbynens/unicode-match-property-ecmascript) | 2.0.0 | [MIT](https://spdx.org/licenses/MIT) | 传递依赖 | node_modules/unicode-match-property-ecmascript |
| [unicode-match-property-value-ecmascript](https://github.com/mathiasbynens/unicode-match-property-value-ecmascript) | 2.2.1 | [MIT](https://spdx.org/licenses/MIT) | 传递依赖 | node_modules/unicode-match-property-value-ecmascript |
| [unicode-property-aliases-ecmascript](https://github.com/mathiasbynens/unicode-property-aliases-ecmascript) | 2.2.0 | [MIT](https://spdx.org/licenses/MIT) | 传递依赖 | node_modules/unicode-property-aliases-ecmascript |
| [unique-string](sindresorhus/unique-string) | 2.0.0 | [MIT](https://spdx.org/licenses/MIT) | 传递依赖 | node_modules/unique-string |
| [universalify](https://github.com/RyanZim/universalify) | 2.0.1 | [MIT](https://spdx.org/licenses/MIT) | 传递依赖 | node_modules/universalify |
| [upath](https://github.com/anodynos/upath) | 1.2.0 | [MIT](https://spdx.org/licenses/MIT) | 传递依赖 | node_modules/upath |
| [update-browserslist-db](browserslist/update-db) | 1.3.2 | [MIT](https://spdx.org/licenses/MIT) | 传递依赖 | node_modules/update-browserslist-db |
| [vite](https://github.com/vitejs/vite) | 8.3.5 | [MIT](https://spdx.org/licenses/MIT) | 直接依赖(开发) | node_modules/vite |
| [vite-plugin-pwa](https://github.com/vite-pwa/vite-plugin-pwa) | 1.3.0 | [MIT](https://spdx.org/licenses/MIT) | 直接依赖(开发) | node_modules/vite-plugin-pwa |
| [vitest](https://github.com/vitest-dev/vitest) | 5.0.5 | [MIT](https://spdx.org/licenses/MIT) | 直接依赖(开发) | node_modules/vitest |
| [w3c-xmlserializer](jsdom/w3c-xmlserializer) | 5.0.0 | [MIT](https://spdx.org/licenses/MIT) | 传递依赖 | node_modules/w3c-xmlserializer |
| [webidl-conversions](https://github.com/jsdom/webidl-conversions) | 8.0.1 | [BSD-2-Clause](https://spdx.org/licenses/BSD-2-Clause) | 传递依赖 | node_modules/webidl-conversions |
| [whatwg-mimetype](jsdom/whatwg-mimetype) | 5.0.0 | [MIT](https://spdx.org/licenses/MIT) | 传递依赖 | node_modules/whatwg-mimetype |
| [whatwg-url](https://github.com/jsdom/whatwg-url) | 16.0.1 | [MIT](https://spdx.org/licenses/MIT) | 传递依赖 | node_modules/data-urls/node_modules/whatwg-url |
| [whatwg-url](https://github.com/jsdom/whatwg-url) | 17.1.0 | [MIT](https://spdx.org/licenses/MIT) | 传递依赖 | node_modules/whatwg-url |
| [which-boxed-primitive](https://github.com/inspect-js/which-boxed-primitive) | 1.1.1 | [MIT](https://spdx.org/licenses/MIT) | 传递依赖 | node_modules/which-boxed-primitive |
| [which-builtin-type](https://github.com/inspect-js/which-builtin-type) | 1.2.1 | [MIT](https://spdx.org/licenses/MIT) | 传递依赖 | node_modules/which-builtin-type |
| [which-collection](https://github.com/inspect-js/which-collection) | 1.0.2 | [MIT](https://spdx.org/licenses/MIT) | 传递依赖 | node_modules/which-collection |
| [which-typed-array](https://github.com/inspect-js/which-typed-array) | 1.1.22 | [MIT](https://spdx.org/licenses/MIT) | 传递依赖 | node_modules/which-typed-array |
| [why-is-node-running](https://github.com/mafintosh/why-is-node-running) | 3.2.1 | [MIT](https://spdx.org/licenses/MIT) | 传递依赖 | node_modules/why-is-node-running |
| [workbox-background-sync](https://github.com/googlechrome/workbox) | 7.4.1 | [MIT](https://spdx.org/licenses/MIT) | 传递依赖 | node_modules/workbox-background-sync |
| [workbox-broadcast-update](https://github.com/googlechrome/workbox) | 7.4.1 | [MIT](https://spdx.org/licenses/MIT) | 传递依赖 | node_modules/workbox-broadcast-update |
| [workbox-build](https://github.com/googlechrome/workbox) | 7.4.1 | [MIT](https://spdx.org/licenses/MIT) | 传递依赖 | node_modules/workbox-build |
| [workbox-cacheable-response](https://github.com/googlechrome/workbox) | 7.4.1 | [MIT](https://spdx.org/licenses/MIT) | 传递依赖 | node_modules/workbox-cacheable-response |
| [workbox-core](https://github.com/googlechrome/workbox) | 7.4.1 | [MIT](https://spdx.org/licenses/MIT) | 传递依赖 | node_modules/workbox-core |
| [workbox-expiration](https://github.com/googlechrome/workbox) | 7.4.1 | [MIT](https://spdx.org/licenses/MIT) | 传递依赖 | node_modules/workbox-expiration |
| [workbox-google-analytics](https://github.com/googlechrome/workbox) | 7.4.1 | [MIT](https://spdx.org/licenses/MIT) | 传递依赖 | node_modules/workbox-google-analytics |
| [workbox-navigation-preload](https://github.com/googlechrome/workbox) | 7.4.1 | [MIT](https://spdx.org/licenses/MIT) | 传递依赖 | node_modules/workbox-navigation-preload |
| [workbox-precaching](https://github.com/googlechrome/workbox) | 7.4.1 | [MIT](https://spdx.org/licenses/MIT) | 传递依赖 | node_modules/workbox-precaching |
| [workbox-range-requests](https://github.com/googlechrome/workbox) | 7.4.1 | [MIT](https://spdx.org/licenses/MIT) | 传递依赖 | node_modules/workbox-range-requests |
| [workbox-recipes](https://github.com/googlechrome/workbox) | 7.4.1 | [MIT](https://spdx.org/licenses/MIT) | 传递依赖 | node_modules/workbox-recipes |
| [workbox-routing](https://github.com/googlechrome/workbox) | 7.4.1 | [MIT](https://spdx.org/licenses/MIT) | 传递依赖 | node_modules/workbox-routing |
| [workbox-strategies](https://github.com/googlechrome/workbox) | 7.4.1 | [MIT](https://spdx.org/licenses/MIT) | 传递依赖 | node_modules/workbox-strategies |
| [workbox-streams](https://github.com/googlechrome/workbox) | 7.4.1 | [MIT](https://spdx.org/licenses/MIT) | 传递依赖 | node_modules/workbox-streams |
| [workbox-sw](https://github.com/googlechrome/workbox) | 7.4.1 | [MIT](https://spdx.org/licenses/MIT) | 传递依赖 | node_modules/workbox-sw |
| [workbox-window](https://github.com/googlechrome/workbox) | 7.4.1 | [MIT](https://spdx.org/licenses/MIT) | 传递依赖 | node_modules/workbox-window |
| [xml-name-validator](jsdom/xml-name-validator) | 5.0.0 | [Apache-2.0](https://spdx.org/licenses/Apache-2.0) | 传递依赖 | node_modules/xml-name-validator |
| [xmlchars](https://github.com/lddubeau/xmlchars) | 2.2.0 | [MIT](https://spdx.org/licenses/MIT) | 传递依赖 | node_modules/xmlchars |
| [yallist](https://github.com/isaacs/yallist) | 3.1.1 | [ISC](https://spdx.org/licenses/ISC) | 传递依赖 | node_modules/yallist |
| [yaml](github:eemeli/yaml) | 2.9.0 | [ISC](https://spdx.org/licenses/ISC) | 传递依赖 | node_modules/yaml |


## 5. 需特别说明的许可证

以下许可证并非最常见的 MIT/ISC，此处说明其性质与在本项目中的使用范围。**下述描述为事实性说明，不构成法律结论。**

| 许可证 | 性质 | 在本项目中的范围 | 涉及组件 |
|---|---|---|---|
| MPL-2.0 | Mozilla Public License 2.0，文件级弱 copyleft | 仅开发依赖（lightningcss 及其平台包），不进入用户产物 | lightningcss, lightningcss-android-arm64, lightningcss-darwin-arm64, lightningcss-darwin-x64, lightningcss-freebsd-x64, lightningcss-linux-arm-gnueabihf, lightningcss-linux-arm64-gnu, lightningcss-linux-arm64-musl, lightningcss-linux-x64-gnu, lightningcss-linux-x64-musl, lightningcss-win32-arm64-msvc, lightningcss-win32-x64-msvc |
| CC-BY-4.0 | 署名许可 | 仅开发依赖（caniuse-lite 数据），不进入用户产物 | caniuse-lite |
| CC0-1.0 | 公有领域贡献 | 仅开发依赖（mdn-data 数据） | mdn-data |
| BlueOak-1.0.0 | Blue Oak 模型许可 | 仅开发依赖（glob 及其工具链） | lru-cache, @isaacs/nonrecursive-glob-match, glob, minimatch, minipass, path-scurry |
| MIT-0 | MIT 无署名要求变体 | 仅开发依赖 | @csstools/color-helpers, @csstools/css-syntax-patches-for-csstree |
| 0BSD | BSD 零条款变体 | 运行时依赖（tslib） | tslib |
| (MIT OR CC0-1.0) | 双许可，任选其一 | 仅开发依赖 | type-fest |

> **关于 AGPL-3.0 与上述许可证的兼容性**：MPL-2.0 等弱 copyleft 组件仅作为构建工具使用，其源码不并入分发产物。若你需要对此做法律层面的确认，请咨询专业法律人士。

## 6. 存疑项

无。全部依赖均有明确的 SPDX 许可证标识。

## 7. 生成方式与维护

本清单由以下步骤生成，依赖变化后可复现：

1. 以 `package-lock.json` 的依赖树为唯一来源；
2. 读取每个包自身 `package.json` 的 `license` 字段；
3. 缺失时回退到 lock 文件元数据；许可证为对象时取其 `type` 字段；
4. 按运行时/开发/可选分组，按名称排序，同名同版本去重；
5. 应用内「开源致谢」页的数据源为 `src/thirdParty.ts`，仅列直接运行时依赖，与本清单口径一致。

许可证 SPDX 标识的说明链接指向 [SPDX License List](https://spdx.org/licenses/)；各组件的完整许可证文本以其官方仓库或发布包内附带的 LICENSE 文件为准。
