fork from: https://github.com/mozilla/arewefastyet/tree/master/benchmarks/v8-v7


## update

```bash
npm run build

npm run update

npm run update:doc
```

webui: https://ahaoboy.github.io/js-engine-benchmark/


## Engine & Runtime (35/43)

| name | lang | repo | score | platform | description |
| --- | --- | --- | --- | --- | --- |
| lumen | <img src="https://cdn.jsdelivr.net/gh/devicons/devicon/icons/rust/rust-original.svg" width="20" style="vertical-align: middle;"/> | [lumen](https://github.com/lucid-softworks/lumen) | 105987<br>12.5M<br>8459/M | ✅unix<br>✅macArm<br>✅windows | A from-scratch JavaScript engine in Rust — std only, zero deps, 100% test262 (53,376/53,376) |
| v8 | <img src="https://cdn.jsdelivr.net/gh/devicons/devicon/icons/cplusplus/cplusplus-original.svg" width="20" style="vertical-align: middle;"/> | [v8.dev](https://v8.dev)<br><br>[v8-build](https://github.com/ahaoboy/v8-build) | 57586<br>72.8M<br>790/M | ✅unix<br>✅macArm<br>✅windows | V8 is Google’s open source high-performance JavaScript and WebAssembly engine |
| JavaScriptCore | <img src="https://cdn.jsdelivr.net/gh/devicons/devicon/icons/cplusplus/cplusplus-original.svg" width="20" style="vertical-align: middle;"/> | [JavaScriptCore](https://github.com/WebKit/webkit/tree/main/Source/JavaScriptCore)<br><br>[jsc-build](https://github.com/ahaoboy/jsc-build) | 55821<br>88.5M<br>630/M | ✅unix<br>✅macArm<br>✅windows | JavaScriptCore is the built-in JavaScript engine for WebKit, which implements ECMAScript as in ECMA-262 specification |
| bun | <img src="https://cdn.jsdelivr.net/gh/devicons/devicon/icons/rust/rust-original.svg" width="20" style="vertical-align: middle;"/> | [bun](https://github.com/oven-sh/bun)<br><br>[setup-bun](https://github.com/oven-sh/setup-bun) | 53982<br>155.8M<br>346/M | ✅unix<br>✅macArm<br>✅windows | Incredibly fast JavaScript runtime, bundler, test runner, and package manager – all in one |
| deno | <img src="https://cdn.jsdelivr.net/gh/devicons/devicon/icons/rust/rust-original.svg" width="20" style="vertical-align: middle;"/> | [deno](https://github.com/denoland/deno)<br><br>[setup-deno](https://github.com/denoland/setup-deno) | 51569<br>97.7M<br>527/M | ✅unix<br>✅macArm<br>✅windows | A modern runtime for JavaScript and TypeScript |
| node | <img src="https://cdn.jsdelivr.net/gh/devicons/devicon/icons/cplusplus/cplusplus-original.svg" width="20" style="vertical-align: middle;"/> | [node](https://github.com/nodejs/node)<br><br>[setup-node](https://github.com/actions/setup-node) | 51475<br>126M<br>408/M | ✅unix<br>✅macArm<br>✅windows | Node.js JavaScript runtime |
| lo | <img src="https://cdn.jsdelivr.net/gh/devicons/devicon/icons/cplusplus/cplusplus-original.svg" width="20" style="vertical-align: middle;"/> | [lo](https://github.com/just-js/lo)<br><br>[lo-build](https://github.com/ahaoboy/lo-build) | 50698<br>52.7M<br>961/M | ✅unix<br>✅macArm<br>✅windows | it's JavaScript Jim, but not as we know it |
| bare | <img src="https://cdn.jsdelivr.net/gh/devicons/devicon/icons/c/c-original.svg" width="20" style="vertical-align: middle;"/> | [bare](https://github.com/holepunchto/bare)<br><br>[bare-build](https://github.com/ahaoboy/bare-build) | 49126<br>51.2M<br>958/M | ✅unix<br>✅macArm<br>✅windows | Small and modular JavaScript runtime for desktop and mobile |
| spidermonkey | <img src="https://cdn.jsdelivr.net/gh/devicons/devicon/icons/cplusplus/cplusplus-original.svg" width="20" style="vertical-align: middle;"/> | [spidermonkey.dev](https://spidermonkey.dev)<br><br>[spidermonkey-build](https://github.com/ahaoboy/spidermonkey-build) | 24262<br>46.9M<br>516/M | ✅unix<br>✅macArm<br>✅windows | SpiderMonkey is Mozilla’s JavaScript and WebAssembly Engine, used in Firefox |
| mozjs | <img src="https://cdn.jsdelivr.net/gh/devicons/devicon/icons/rust/rust-original.svg" width="20" style="vertical-align: middle;"/> | [mozjs](https://github.com/servo/mozjs)<br><br>[mozjs-cli](https://github.com/ahaoboy/mozjs-cli) | 21591<br>39.1M<br>552/M | ✅unix<br>✅macArm<br>❌windows | Rust bindings to SpiderMonkey |
| spiderfire | <img src="https://cdn.jsdelivr.net/gh/devicons/devicon/icons/rust/rust-original.svg" width="20" style="vertical-align: middle;"/> | [spiderfire](https://github.com/Redfire75369/spiderfire)<br><br>[spiderfire-build](https://github.com/ahaoboy/spiderfire-build) | 21092<br>50.6M<br>416/M | ✅unix<br>✅macArm<br>✅windows | JavaScript Runtime built with Mozilla's SpiderMonkey Engine |
| ladybird | <img src="https://cdn.jsdelivr.net/gh/devicons/devicon/icons/cplusplus/cplusplus-original.svg" width="20" style="vertical-align: middle;"/> | [ladybird](https://github.com/LadybirdBrowser/ladybird)<br><br>[ladybird-js-build](https://github.com/ahaoboy/ladybird-js-build) | 19739<br>55.3M<br>356/M | ✅unix<br>✅macArm<br>❌windows | Truly independent web browser |
| graaljs | <img src="https://cdn.jsdelivr.net/gh/devicons/devicon/icons/cplusplus/cplusplus-original.svg" width="20" style="vertical-align: middle;"/> | [graaljs](https://github.com/oracle/graaljs) | 12957<br>184.4M<br>70/M | ✅unix<br>✅macArm<br>✅windows | A ECMAScript 2023 compliant JavaScript implementation built on GraalVM. With polyglot language interoperability support. Running Node.js applications! |
| jjs | <img src="https://cdn.jsdelivr.net/gh/devicons/devicon/icons/java/java-original.svg" width="20" style="vertical-align: middle;"/> | [nashorn](https://github.com/openjdk/nashorn) | 4089<br>0<br>0/M | ✅unix<br>✅macArm<br>❌windows | Nashorn engine is an open source implementation of the ECMAScript Edition 5.1 Language Specification |
| hermes | <img src="https://cdn.jsdelivr.net/gh/devicons/devicon/icons/cplusplus/cplusplus-original.svg" width="20" style="vertical-align: middle;"/> | [hermes](https://github.com/facebook/hermes) | 2005<br>36M<br>55/M | ✅unix<br>✅macArm<br>✅windows | A JavaScript engine optimized for running React Native |
| quickjs | <img src="https://cdn.jsdelivr.net/gh/devicons/devicon/icons/c/c-original.svg" width="20" style="vertical-align: middle;"/> | [quickjs](https://github.com/bellard/quickjs)<br><br>[quickjs-build](https://github.com/ahaoboy/quickjs-build) | 1632<br>5.8M<br>281/M | ✅unix<br>✅macArm<br>✅windows | QuickJS is a small and embeddable Javascript engine. It supports the ES2023 specification including modules, asynchronous generators, proxies and BigInt. |
| llrt | <img src="https://cdn.jsdelivr.net/gh/devicons/devicon/icons/rust/rust-original.svg" width="20" style="vertical-align: middle;"/> | [llrt](https://github.com/awslabs/llrt) | 1258<br>14.1M<br>89/M | ✅unix<br>✅macArm<br>✅windows | LLRT (Low Latency Runtime) is a lightweight JavaScript runtime |
| txiki.js | <img src="https://cdn.jsdelivr.net/gh/devicons/devicon/icons/c/c-original.svg" width="20" style="vertical-align: middle;"/> | [txiki.js](https://github.com/saghul/txiki.js)<br><br>[txiki.js-build](https://github.com/ahaoboy/txiki.js-build) | 1042<br>26.1M<br>39/M | ✅unix<br>✅macArm<br>✅windows | A tiny JavaScript runtime |
| rquickjs | <img src="https://cdn.jsdelivr.net/gh/devicons/devicon/icons/rust/rust-original.svg" width="20" style="vertical-align: middle;"/> | [rquickjs](https://github.com/DelSkayn/rquickjs)<br><br>[rquickjs-cli](https://github.com/ahaoboy/rquickjs-cli) | 963<br>1.5M<br>643/M | ✅unix<br>✅macArm<br>✅windows | High level bindings to the quickjs javascript engine |
| primjs | <img src="https://cdn.jsdelivr.net/gh/devicons/devicon/icons/cplusplus/cplusplus-original.svg" width="20" style="vertical-align: middle;"/> | [primjs](https://github.com/lynx-family/primjs)<br><br>[primjs-build](https://github.com/ahaoboy/primjs-build) | 944<br>6.6M<br>142/M | ✅unix<br>✅macArm<br>❌windows | JavaScript Engine Optimized for Lynx |
| njs | <img src="https://cdn.jsdelivr.net/gh/devicons/devicon/icons/c/c-original.svg" width="20" style="vertical-align: middle;"/> | [njs](https://github.com/nginx/njs)<br><br>[njs-build](https://github.com/ahaoboy/njs-build) | 858<br>14.1M<br>60/M | ✅unix<br>✅macArm<br>❌windows | A subset of JavaScript language to use in nginx |
| quickjs-ng | <img src="https://cdn.jsdelivr.net/gh/devicons/devicon/icons/c/c-original.svg" width="20" style="vertical-align: middle;"/> | [quickjs](https://github.com/quickjs-ng/quickjs) | 813<br>1.9M<br>438/M | ✅unix<br>✅macArm<br>✅windows | QuickJS, the Next Generation: a mighty JavaScript engine |
| ChakraCore | <img src="https://cdn.jsdelivr.net/gh/devicons/devicon/icons/cplusplus/cplusplus-original.svg" width="20" style="vertical-align: middle;"/> | [ChakraCore](https://github.com/chakra-core/ChakraCore)<br><br>[ChakraCore-build](https://github.com/ahaoboy/ChakraCore-build) | 777<br>11.9M<br>65/M | ✅unix<br>❌macArm<br>✅windows | ChakraCore is an open source Javascript engine with a C API |
| duktape | <img src="https://cdn.jsdelivr.net/gh/devicons/devicon/icons/c/c-original.svg" width="20" style="vertical-align: middle;"/> | [duktape](https://github.com/svaarala/duktape)<br><br>[duktape-build](https://github.com/ahaoboy/duktape-build) | 698<br>3.3M<br>208/M | ✅unix<br>✅macArm<br>✅windows | embeddable Javascript engine with a focus on portability and compact footprint |
| quickjs-emscripten | <img src="https://cdn.jsdelivr.net/gh/devicons/devicon/icons/typescript/typescript-original.svg" width="20" style="vertical-align: middle;"/> | [quickjs-emscripten](https://github.com/justjake/quickjs-emscripten)<br><br>[quickjs-emscripten-cli](https://github.com/ahaoboy/quickjs-emscripten-cli) | 663<br>0<br>0/M | ✅unix<br>✅macArm<br>✅windows | Safely execute untrusted Javascript in your Javascript, and execute synchronous code that uses async functions |
| mujs | <img src="https://cdn.jsdelivr.net/gh/devicons/devicon/icons/c/c-original.svg" width="20" style="vertical-align: middle;"/> | [mujs](https://github.com/ccxvii/mujs)<br><br>[mujs-build](https://github.com/ahaoboy/mujs-build) | 511<br>3.4M<br>152/M | ✅unix<br>✅macArm<br>✅windows | An embeddable Javascript interpreter in C |
| mujs-one | <img src="https://cdn.jsdelivr.net/gh/devicons/devicon/icons/rust/rust-original.svg" width="20" style="vertical-align: middle;"/> | [mujs-one](https://github.com/ahaoboy/mujs-one) | 506<br>3.8M<br>131/M | ✅unix<br>❌macArm<br>❌windows | mujs by c2rust |
| kiesel | <img src="https://cdn.jsdelivr.net/gh/devicons/devicon/icons/zig/zig-original.svg" width="20" style="vertical-align: middle;"/> | [kiesel](https://codeberg.org/kiesel-js/kiesel)<br><br>[kiesel-build](https://github.com/ahaoboy/kiesel-build) | 453<br>16.9M<br>26/M | ✅unix<br>✅macArm<br>✅windows | A JavaScript engine written in Zig https://kiesel.dev |
| goja | <img src="https://cdn.jsdelivr.net/gh/devicons/devicon/icons/go/go-original.svg" width="20" style="vertical-align: middle;"/> | [goja](https://github.com/dop251/goja)<br><br>[goja-build](https://github.com/ahaoboy/goja-build) | 355<br>15.6M<br>22/M | ✅unix<br>✅macArm<br>✅windows | ECMAScript/JavaScript engine in pure Go |
| ringo | <img src="https://cdn.jsdelivr.net/gh/devicons/devicon/icons/java/java-original.svg" width="20" style="vertical-align: middle;"/> | [ringojs](https://github.com/ringo/ringojs) | 355<br>0<br>0/M | ✅unix<br>✅macArm<br>❌windows | RingoJS is a JavaScript platform built on the JVM and optimized for server-side applications |
| xst | <img src="https://cdn.jsdelivr.net/gh/devicons/devicon/icons/c/c-original.svg" width="20" style="vertical-align: middle;"/> | [moddable](https://github.com/Moddable-OpenSource/moddable) | 298<br>5M<br>59/M | ✅unix<br>✅macArm<br>❌windows | Tools for developers to create truly open IoT products using standard JavaScript on low cost microcontrollers |
| es5 | <img src="https://cdn.jsdelivr.net/gh/devicons/devicon/icons/rust/rust-original.svg" width="20" style="vertical-align: middle;"/> | [es5](https://github.com/ahaoboy/es5) | 296<br>2.6M<br>115/M | ✅unix<br>✅macArm<br>✅windows | A ES5 JavaScript engine written in Rust |
| bento | <img src="https://cdn.jsdelivr.net/gh/devicons/devicon/icons/go/go-original.svg" width="20" style="vertical-align: middle;"/> | [bento](https://github.com/tamnd/bento) | 288<br>52.4M<br>5/M | ✅unix<br>✅macArm<br>✅windows | A TypeScript runtime built in Go, a Bun alternative. Pure Go with zero cgo, so it ships as one static binary that cross-compiles everywhere |
| boa | <img src="https://cdn.jsdelivr.net/gh/devicons/devicon/icons/rust/rust-original.svg" width="20" style="vertical-align: middle;"/> | [boa](https://github.com/boa-dev/boa) | 266<br>35.4M<br>7/M | ✅unix<br>✅macArm<br>❌windows | Boa is an embeddable and experimental Javascript engine written in Rust. Currently, it has support for some of the language. |
| jint | <img src="https://cdn.jsdelivr.net/gh/devicons/devicon/icons/csharp/csharp-original.svg" width="20" style="vertical-align: middle;"/> | [jint](https://github.com/sebastienros/jint)<br><br>[jint-cli](https://github.com/ahaoboy/jint-cli) | 244<br>74.8M<br>3/M | ✅unix<br>✅macArm<br>✅windows | Javascript Interpreter for .NET |
| JerryScript | <img src="https://cdn.jsdelivr.net/gh/devicons/devicon/icons/c/c-original.svg" width="20" style="vertical-align: middle;"/> | [jerryscript](https://github.com/jerryscript-project/jerryscript)<br><br>[jerryscript-build](https://github.com/ahaoboy/jerryscript-build) | 0<br>3.4M<br>0/M | ❌unix<br>❌macArm<br>❌windows | Ultra-lightweight JavaScript engine for the Internet of Things |
| nova | <img src="https://cdn.jsdelivr.net/gh/devicons/devicon/icons/rust/rust-original.svg" width="20" style="vertical-align: middle;"/> | [nova](https://github.com/trynova/nova) | 0<br>0<br>0/M | ❌unix<br>❌macArm<br>❌windows | Nova is a JavaScript and WebAssembly engine written in Rust |
| engine262 | <img src="https://cdn.jsdelivr.net/gh/devicons/devicon/icons/javascript/javascript-original.svg" width="20" style="vertical-align: middle;"/> | [engine262](https://github.com/engine262/engine262) | 0<br>0<br>0/M | ❌unix<br>❌macArm<br>❌windows | An implementation of ECMA-262 in JavaScript |
| dune | <img src="https://cdn.jsdelivr.net/gh/devicons/devicon/icons/rust/rust-original.svg" width="20" style="vertical-align: middle;"/> | [dune](https://github.com/aalykiot/dune) | 0<br>69.8M<br>0/M | ❌unix<br>❌macArm<br>❌windows | JavascriptA hobby runtime for JavaScript and TypeScript |
| rhino | <img src="https://cdn.jsdelivr.net/gh/devicons/devicon/icons/java/java-original.svg" width="20" style="vertical-align: middle;"/> | [rhino](https://github.com/mozilla/rhino)<br><br>[rhino-cli](https://github.com/ahaoboy/rhino-cli) | 0<br>0<br>0/M | ❌unix<br>❌macArm<br>❌windows | Rhino is an open-source implementation of JavaScript written entirely in Java |
| hako | <img src="https://cdn.jsdelivr.net/gh/devicons/devicon/icons/c/c-original.svg" width="20" style="vertical-align: middle;"/> | [hako](https://github.com/andrewmd5/hako)<br><br>[hako-cli](https://github.com/andrewmd5/hako-cli) | 0<br>0<br>0/M | ❌unix<br>❌macArm<br>❌windows | An embeddable, lightweight, secure, high-performance JavaScript engine |
| paserati | <img src="https://cdn.jsdelivr.net/gh/devicons/devicon/icons/go/go-original.svg" width="20" style="vertical-align: middle;"/> | [paserati](https://github.com/nooga/paserati) | 0<br>0<br>0/M | ❌unix<br>❌macArm<br>❌windows | TypeScript runtime implementation written in Go. **cough** |
| ant | <img src="https://cdn.jsdelivr.net/gh/devicons/devicon/icons/c/c-original.svg" width="20" style="vertical-align: middle;"/> | [ant](https://github.com/theMackabu/ant) | 0<br>11.3K<br>0/M | ❌unix<br>❌macArm<br>✅windows | javascript for 🐜's, a tiny runtime with big ambitions |

## bench
12/24/2026, 12:49:34 AM

### ubuntu
| Engine | lumen | v8 | JavaScriptCore | bun | deno | node | lo | bare | spidermonkey | mozjs | spiderfire | ladybird | graaljs | jjs | hermes | quickjs | llrt | txiki.js | rquickjs | primjs | njs | quickjs-ng | ChakraCore | duktape | quickjs-emscripten | mujs | mujs-one | ringo | xst | JerryScript | kiesel | goja | es5 | bento | boa | jint | dune | ant |
| --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- |
| Version | 0.1.13.0713340 | 16.2.0 |  | 1.5.1 | 2.9.10 | 27.0.0.alpha |  |  | 147.0 |  |  |  | 25.6.5.1 |  | 0.12.0 | 2026.06.04 | 0.10.0.beta | 24.12.0 |  |  | 1.0.3 | 0.19.0 | 1.13.0.0.beta | 2.99.99 |  | 1.3.8 |  | 4.1.0 | 17.9.3 | 3.0.0 | 0.5.0.dev |  | 0.1.1 25424eb |  | 0.22.0 |  | 0.12.1 | ant.[options] [target [target2 [target3] ...]]
Options: 
  .help, .h              print this message and exit
  .projecthelp, .p       print project help information and exit
  .version               print the version information and exit
  .diagnostics           print information that might be helpful to
                         diagnose or report problems and exit
  .quiet, .q             be extra quiet
  .silent, .S            print nothing but task outputs and build failures
  .verbose, .v           be extra verbose
  .debug, .d             print debugging information
  .emacs, .e             produce logging information without adornments
  .lib <path>            specifies a path to search for jars and classes
  .logfile <file>        use given file for log
    .l     <file>                ''
  .logger <classname>    the class which is to perform logging
  .listener <classname>  add an instance of class as a project listener
  .noinput               do not allow interactive input
  .buildfile <file>      use given buildfile
    .file    <file>              ''
    .f       <file>              ''
  .D<property>=<value>   use value for given property
  .keep.going, .k        execute all targets that do not depend
                         on failed target(s)
  .propertyfile <name>   load all properties from file with .D
                         properties taking precedence
  .inputhandler <class>  the class which will handle input requests
  .find <file>           (s)earch for buildfile towards the root of
    .s  <file>           the filesystem and use it
  .nice  number          A niceness value for the main thread:
                         1 (lowest) to 10 (highest); 5 is the default
  .nouserlib             Run ant without using the jar files from
                         ${user.home}/.ant/lib
  .noclasspath           Run ant without using CLASSPATH
  .autoproxy             Java1.5+: use the OS proxy settings
  .main <class>          override Ant's normal entry point |
| Total size | 12.5M | 72.8M | 88.5M | 155.8M | 97.7M | 126M | 52.7M | 51.2M | 46.9M | 39.1M | 50.6M | 55.3M | 184.4M | 0 | 36M | 5.8M | 14.1M | 26.1M | 1.5M | 6.6M | 14.1M | 1.9M | 11.9M | 3.3M | 0 | 3.4M | 3.8M | 0 | 5M | 3.4M | 16.9M | 15.6M | 2.6M | 52.4M | 35.4M | 74.8M | 69.8M | 11.3K |
| Exe size | 9.4M | 944.3K | 34M | 152.8M | 94.5M | 120.2M | 30.7M | 48.1M | 40.8M | 33.2M | 44.7M | 13.7M | 775.5K | 0 | 36M | 2.8M | 14.1M | 4.1M | 1.5M | 831.3K | 2.2M | 1.9M | 8.8M | 370.4K | 0 | 378.8K | 697.7K | 0 | 2M | 454.2K | 16.9M | 15.6M | 2.6M | 52.4M | 32.2M | 69M | 66.6M | 11.3K |
| Dll size | 3.2M | 71.9M | 54.5M | 3M | 3.2M | 5.8M | 22.1M | 3.2M | 6.1M | 5.9M | 5.9M | 41.6M | 183.7M | 0 | 0 | 3M | 0 | 22.1M | 0 | 5.8M | 12M | 0 | 3.2M | 3M | 0 | 3M | 3.2M | 0 | 3M | 3M | 0 | 0 | 0 | 0 | 3.2M | 5.8M | 3.2M | 0 |
| Richards | 126459 | 63427 | 56007 | 59173 | 44664 | 44463 | 46475 | 42814 | 18255 | 17181 | 17676 | 26007 | 45589 | 23197 | 1462 | 1194 | 880 | 919 | 903 | 785 | 681 | 450 | 304 | 405 | 526 | 310 | 321 | 134 | 102 | 372 | 278 | 274 | 210 | 209 | 225 | 142 |  |  |
| DeltaBlue | 125075 | 119561 | 74330 | 63910 | 81464 | 92142 | 100764 | 97802 | 17085 | 16377 | 16325 | 24669 | 33575 | 501 | 1314 | 1098 | 822 | 850 | 803 | 768 | 647 | 495 | 260 | 458 | 522 | 401 | 462 | 258 | 191 | 392 | 234 | 335 | 277 | 235 | 193 | 159 |  |  |
| Crypto | 61003 | 50455 | 61619 | 60276 | 48330 | 48240 | 49903 | 49467 | 25283 | 24953 | 22232 | 24646 | 18873 | 12795 | 1671 | 1145 | 854 | 737 | 762 | 677 | 1032 | 633 | 461 | 1010 | 545 | 239 | 255 | 182 | 411 | 392 | 352 | 167 | 181 | 158 | 212 | 128 |  |  |
| RayTrace | 529832 | 150736 | 146000 | 130312 | 101822 | 94201 | 114402 | 106558 | 37295 | 35632 | 34079 | 37591 | 8255 | 2018 | 2411 | 2359 | 2105 | 1505 | 1254 | 1085 | 813 | 1146 | 657 | 933 | 641 | 665 | 737 | 654 | 613 | 446 | 415 | 344 | 227 | 321 | 340 | 338 |  |  |
| EarleyBoyer | 87477 | 111997 | 83851 | 67410 | 96777 | 93359 | 113237 | 107115 | 51309 | 47812 | 45422 | 27429 | 31218 | 2312 | 4505 | 3064 | 2489 | 2163 | 1671 | 1815 | 1857 | 1632 | 1037 | 836 | 1192 | 772 | 826 | 727 | 374 |  | 555 | 642 | 359 | 474 | 437 | 369 |  |  |
| RegExp | 59883 | 16258 | 19417 | 19274 | 14986 | 15244 | 14986 | 15153 | 11205 | 11444 | 11092 | 2213 | 1935 | 699 | 738 | 445 | 383 | 290 | 283 | 306 | 133 | 355 | 3800 | 191 | 227 | 261 | 244 | 513 | 87 |  | 222 | 290 | 248 | 134 | 58 | 328 |  |  |
| Splay | 115913 | 23513 | 38480 | 41417 | 41683 | 40314 | 21048 | 20692 | 26175 | 12772 | 13179 | 20590 | 1968 | 7652 | 4343 | 4621 | 3468 | 2100 | 1828 | 2161 | 2102 | 2554 | 2410 | 1664 | 1575 | 1828 | 1214 | 994 | 336 |  | 1431 | 999 | 725 | 964 | 669 | 521 |  |  |
| NavierStokes | 51295 | 48972 | 40176 | 45114 | 46208 | 46152 | 45707 | 45764 | 27130 | 27009 | 26982 | 31016 | 28020 | 21073 | 2340 | 2258 | 1461 | 1217 | 1238 | 1182 | 1531 | 799 | 584 | 1205 | 913 | 637 | 630 | 165 | 1145 |  | 1053 | 255 | 385 | 307 | 480 | 203 |  |  |
| Score | 105987 | 57586 | 55821 | 53982 | 51569 | 51475 | 50698 | 49126 | 24262 | 21591 | 21092 | 19739 | 12957 | 4089 | 2005 | 1632 | 1258 | 1042 | 963 | 944 | 858 | 813 | 777 | 698 | 663 | 511 | 506 | 355 | 298 |  | 453 | 355 | 296 | 288 | 266 | 244 |  |  |
| Score/MB | 8459 | 790 | 630 | 346 | 527 | 408 | 961 | 958 | 516 | 552 | 416 | 356 | 70 |  | 55 | 281 | 89 | 39 | 643 | 142 | 60 | 438 | 65 | 208 |  | 152 | 131 |  | 59 |  | 26 | 22 | 115 | 5 | 7 | 3 |  |  |
| Time(s) | 20 | 20 | 20 | 20 | 20 | 20 | 20 | 20 | 20 | 20 | 20 | 21 | 22 | 36 | 29 | 33 | 38 | 43 | 44 | 43 | 55 | 46 | 45 | 53 | 54 | 65 | 63 | 89 | 120 | 26 | 68 | 91 | 93 | 106 | 129 | 116 | 20 |  |
### macos-arm64
| Engine | lo | JavaScriptCore | bare | deno | node | bun | v8 | ladybird | lumen | mozjs | spiderfire | spidermonkey | graaljs | jjs | hermes | primjs | quickjs | quickjs-ng | rquickjs | txiki.js | llrt | njs | duktape | quickjs-emscripten | kiesel | es5 | goja | mujs | boa | xst | JerryScript | jint | dune | ringo | bento | ant |
| --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- |
| Version |  |  |  | 2.9.10 | 27.0.0.alpha | 1.5.1 | 16.2.75 |  | 0.1.13.0713340 |  |  | 147.0 | 25.6.5.1 |  | 0.12.0 |  | 2026.06.04 | 0.19.0 |  | 24.12.0 | 0.10.0.beta | 1.0.3 | 2.99.99 |  | 0.5.0.dev | 0.1.1 25424eb |  | 1.3.8 | 0.22.0 | 17.9.3 | 3.0.0 |  | 0.12.1 | 4.1.0 |  | ant.[options] [target [target2 [target3] ...]]
Options: 
  .help, .h              print this message and exit
  .projecthelp, .p       print project help information and exit
  .version               print the version information and exit
  .diagnostics           print information that might be helpful to
                         diagnose or report problems and exit
  .quiet, .q             be extra quiet
  .silent, .S            print nothing but task outputs and build failures
  .verbose, .v           be extra verbose
  .debug, .d             print debugging information
  .emacs, .e             produce logging information without adornments
  .lib <path>            specifies a path to search for jars and classes
  .logfile <file>        use given file for log
    .l     <file>                ''
  .logger <classname>    the class which is to perform logging
  .listener <classname>  add an instance of class as a project listener
  .noinput               do not allow interactive input
  .buildfile <file>      use given buildfile
    .file    <file>              ''
    .f       <file>              ''
  .D<property>=<value>   use value for given property
  .keep.going, .k        execute all targets that do not depend
                         on failed target(s)
  .propertyfile <name>   load all properties from file with .D
                         properties taking precedence
  .inputhandler <class>  the class which will handle input requests
  .find <file>           (s)earch for buildfile towards the root of
    .s  <file>           the filesystem and use it
  .nice  number          A niceness value for the main thread:
                         1 (lowest) to 10 (highest); 5 is the default
  .nouserlib             Run ant without using the jar files from
                         ${user.home}/.ant/lib
  .noclasspath           Run ant without using CLASSPATH
  .autoproxy             Java1.5+: use the OS proxy settings
  .main <class>          override Ant's normal entry point |
| Total size | 30.1M | 79.2M | 45.7M | 80.1M | 108.2M | 133.9M | 27.8M | 11M | 8M | 29.8M | 40M | 134.9M | 176.1M | 0 | 13.9M | 1.5M | 2M | 1.2M | 1.3M | 3.4M | 13M | 2.1M | 431.4K | 0 | 16.1M | 2M | 15M | 395.5K | 28.6M | 1.5M | 482.8K | 75.4M | 58.5M | 0 | 50.5M | 0.2K |
| Exe size | 30.1M | 737.1K | 45.7M | 80.1M | 108.2M | 133.9M | 27.8M | 11M | 8M | 29.8M | 40M | 67.5M | 91.8K | 0 | 7M | 1.5M | 2M | 1.2M | 1.3M | 3.4M | 13M | 1.6M | 431.4K | 0 | 16.1M | 2M | 15M | 395.5K | 28.6M | 1.5M | 482.8K | 75.4M | 58.5M | 0 | 50.5M | 0.2K |
| Dll size | 0 | 78.5M | 0 | 0 | 0 | 0 | 0 | 0 | 0 | 0 | 0 | 67.5M | 176M | 0 | 7M | 0 | 0 | 0 | 0 | 0 | 0 | 560.6K | 0 | 0 | 0 | 0 | 0 | 0 | 0 | 0 | 0 | 0 | 0 | 0 | 0 | 0 |
| Richards | 38543 | 42998 | 32993 | 43471 | 43559 | 36043 | 38610 | 26515 | 8938 | 11297 | 8564 | 8794 | 29834 | 9200 | 1022 | 1092 | 891 | 904 | 972 | 801 | 677 | 671 | 479 | 533 | 473 | 263 | 327 | 295 | 207 | 73 | 126 | 125 |  | 219 | 115 |  |
| DeltaBlue | 105769 | 57285 | 98225 | 68207 | 74832 | 45569 | 89193 | 33800 | 1490 | 11174 | 9644 | 10843 | 16278 | 844 | 938 | 1190 | 955 | 793 | 991 | 975 | 691 | 645 | 437 | 543 | 383 | 356 | 397 | 432 | 216 | 141 | 159 | 134 |  | 228 | 197 |  |
| Crypto | 59767 | 64804 | 51498 | 34627 | 22740 | 32147 | 24244 | 25526 | 27958 | 16962 | 17916 | 13790 | 28776 | 5450 | 1146 | 1599 | 898 | 855 | 810 | 877 | 536 | 979 | 1105 | 496 | 567 | 206 | 206 | 181 | 280 | 302 | 196 | 113 |  | 137 | 146 |  |
| RayTrace | 94275 | 146592 | 101230 | 68375 | 61567 | 75764 | 81325 | 50615 | 130938 | 31682 | 36481 | 26270 | 960 | 966 | 2078 | 1515 | 1899 | 1632 | 1632 | 1613 | 1293 | 741 | 994 | 685 | 655 | 559 | 450 | 471 | 372 | 467 | 276 | 289 |  | 643 | 261 |  |
| EarleyBoyer | 97717 | 72736 | 93942 | 67501 | 63749 | 39240 | 60078 | 34444 | 45036 | 35486 | 34622 | 32127 | 18975 | 1485 | 4268 | 1474 | 2460 | 1876 | 2115 | 1927 | 1715 | 1574 | 864 | 1053 | 802 | 641 | 710 | 594 | 500 | 330 |  | 345 |  | 611 | 348 |  |
| RegExp | 15895 | 22661 | 15168 | 11456 | 11183 | 12650 | 9292 | 2886 | 66229 | 10042 | 7056 | 6195 | 1494 | 591 | 616 | 263 | 360 | 342 | 268 | 221 | 311 | 143 | 220 | 217 | 237 | 472 | 298 | 269 | 88 | 185 |  | 197 |  | 598 | 104 |  |
| Splay | 29524 | 28065 | 17783 | 27438 | 29638 | 29923 | 17840 | 31358 | 16461 | 16942 | 16168 | 16184 | 1665 | 1573 | 3366 | 4388 | 3745 | 3814 | 2603 | 1927 | 3012 | 1576 | 2420 | 1834 | 905 | 830 | 1133 | 767 | 933 | 328 |  | 514 |  | 981 | 1060 |  |
| NavierStokes | 37396 | 34874 | 34691 | 31461 | 33553 | 30867 | 26511 | 27788 | 19550 | 19787 | 17095 | 14042 | 15403 | 3797 | 1155 | 3733 | 2073 | 2288 | 1261 | 1466 | 1072 | 1387 | 1355 | 872 | 719 | 424 | 335 | 490 | 575 | 902 |  | 161 |  | 151 | 197 |  |
| Score | 50052 | 49786 | 44307 | 38357 | 36622 | 34114 | 34016 | 23723 | 21566 | 17321 | 15675 | 14100 | 7476 | 1956 | 1482 | 1454 | 1333 | 1240 | 1114 | 1036 | 930 | 792 | 784 | 660 | 550 | 429 | 420 | 400 | 320 | 268 |  | 205 |  | 353 | 225 |  |
| Score/MB | 1663 | 628 | 969 | 479 | 338 | 254 | 1223 | 2156 | 2710 | 582 | 391 | 104 | 42 |  | 106 | 965 | 653 | 998 | 842 | 308 | 71 | 374 | 1861 |  | 34 | 209 | 28 | 1035 | 11 | 174 |  | 2 |  |  | 4 |  |
| Time(s) | 20 | 20 | 20 | 20 | 20 | 20 | 20 | 21 | 23 | 20 | 20 | 20 | 24 | 43 | 33 | 39 | 37 | 38 | 43 | 45 | 46 | 65 | 50 | 55 | 59 | 70 | 77 | 77 | 99 | 120 | 40 | 136 | 20 | 105 | 129 |  |
### windows
| Engine | lumen | v8 | JavaScriptCore | deno | node | bun | bare | lo | ChakraCore | spidermonkey | spiderfire | graaljs | ant | quickjs | hermes | quickjs-ng | llrt | rquickjs | txiki.js | duktape | mujs | xst | boa | quickjs-emscripten | kiesel | es5 | goja | jint | dune | bento |
| --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- |
| Version | 0.1.13.0713340 | 16.2.75 |  | 2.9.10 | 27.0.0.alpha | 1.5.1 |  |  | 1.11.24.0 | 147.0 |  | 25.6.5.1 | 18.0.41a64890.0 | 2026.06.04 | 0.12.0 | 0.19.0 | 0.10.0.beta |  | 24.12.0 | 2.7.0 | 1.3.8 |  | 0.22.0 |  | 0.5.0.dev | 0.1.1 25424eb |  |  | 0.12.1 |  |
| Total size | 17.9M | 65.8M | 146M | 127.9M | 114.9M | 163.9M | 67.6M | 51.1M | 15.8M | 55.1M | 81.5M | 190.6M | 51.3M | 10.2M | 142.5M | 6.6M | 47.2M | 9.3M | 43.4M | 8.2M | 8.3M | 6.6M | 52.4M | 0 | 31.4M | 15.7M | 22.9M | 99.6M | 96.3M | 60.2M |
| Exe size | 8.5M | 33M | 634.5K | 96.5M | 98.4M | 156M | 47.1M | 29.6M | 334K | 34.8M | 42.6M | 380.5K | 14.9M | 2.3M | 3M | 1.4M | 15.6M | 1.4M | 4.1M | 329.5K | 400.5K | 1.3M | 33.5M | 0 | 22.9M | 2.4M | 15.7M | 68.8M | 63.1M | 53M |
| Dll size | 9.4M | 32.9M | 145.4M | 31.4M | 16.5M | 7.9M | 20.5M | 21.5M | 15.5M | 20.3M | 38.8M | 190.3M | 36.4M | 8M | 139.5M | 5.3M | 31.5M | 7.9M | 39.3M | 7.9M | 7.9M | 5.3M | 18.9M | 0 | 8.5M | 13.2M | 7.2M | 30.7M | 33.2M | 7.2M |
| Richards | 90161 | 45578 | 39432 | 35076 | 33862 | 36827 | 33798 | 34398 | 23755 | 13761 | 13284 | 36374 | 2582 | 961 | 678 | 492 | 462 | 545 | 434 | 204 | 236 |  |  | 391 | 227 | 154 | 193 | 102 |  | 189 |
| DeltaBlue | 91765 | 94945 | 53556 | 81814 | 73424 | 36695 | 79758 | 77523 | 28861 | 13488 | 12695 | 25198 | 2777 | 838 | 586 | 544 | 425 | 503 | 371 | 247 | 350 |  |  | 398 | 176 | 211 | 235 | 114 |  | 183 |
| Crypto | 40143 | 37682 | 46664 | 40476 | 38495 | 43300 | 38183 | 41406 | 32795 | 19390 | 17422 | 17717 | 8029 | 1013 | 712 | 596 | 389 | 449 | 420 | 309 | 173 |  |  | 412 | 253 | 136 | 117 | 90 |  | 154 |
| RayTrace | 405884 | 114550 | 103006 | 67265 | 72815 | 86431 | 76589 | 77255 | 51281 | 28387 | 25530 | 2501 | 1676 | 1684 | 908 | 1011 | 1054 | 775 | 668 | 444 | 481 |  |  | 459 | 304 | 311 | 231 | 258 |  | 267 |
| EarleyBoyer | 41483 | 84565 | 65495 | 73698 | 74115 | 45119 | 75826 | 81649 | 42437 | 40511 | 35825 | 29687 | 5582 | 2378 | 2143 | 1589 | 1259 | 1052 | 1091 | 526 | 605 |  |  | 895 | 448 | 428 | 459 | 291 |  | 433 |
| RegExp | 43320 | 12080 | 14120 | 10819 | 10476 | 14183 | 10899 | 10567 | 9728 | 9173 | 8373 | 1477 | 3055 | 411 | 404 | 330 | 283 | 173 | 190 | 107 | 199 |  |  | 181 | 163 | 287 | 221 | 266 |  | 101 |
| Splay | 66464 | 20748 | 30134 | 33868 | 32588 | 36752 | 18435 | 12950 | 27544 | 23983 | 13544 | 2049 | 5892 | 4095 | 2345 | 2700 | 2279 | 1369 | 1339 | 1022 | 610 |  |  | 1289 | 1141 | 747 | 814 | 485 |  | 921 |
| NavierStokes | 36730 | 41469 | 39099 | 38765 | 38732 | 39178 | 38359 | 38321 | 35693 | 21728 | 21793 | 12157 | 13733 | 2081 | 1012 | 788 | 1016 | 658 | 726 | 1056 | 422 |  |  | 747 | 778 | 275 | 197 | 146 |  | 288 |
| Score | 70224 | 44866 | 42704 | 41123 | 40207 | 38331 | 38276 | 37181 | 28759 | 19366 | 16896 | 9033 | 4370 | 1356 | 923 | 807 | 713 | 595 | 556 | 378 | 348 |  |  | 510 | 345 | 277 | 259 | 187 |  | 252 |
| Score/MB | 3912 | 681 | 292 | 321 | 349 | 233 | 566 | 727 | 1817 | 351 | 207 | 47 | 85 | 132 | 6 | 121 | 15 | 64 | 12 | 45 | 41 |  |  |  | 10 | 17 | 11 | 1 |  | 4 |
| Time(s) | 20 | 20 | 20 | 20 | 20 | 20 | 20 | 20 | 20 | 20 | 20 | 22 | 22 | 37 | 43 | 48 | 53 | 61 | 62 | 84 | 83 | 131 |  | 63 | 86 | 99 | 120 | 150 | 20 | 118 |
