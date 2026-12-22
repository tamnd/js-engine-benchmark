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
| lumen | <img src="https://cdn.jsdelivr.net/gh/devicons/devicon/icons/rust/rust-original.svg" width="20" style="vertical-align: middle;"/> | [lumen](https://github.com/lucid-softworks/lumen) | 106519<br>12.3M<br>8627/M | ✅unix<br>✅macArm<br>✅windows | A from-scratch JavaScript engine in Rust — std only, zero deps, 100% test262 (53,376/53,376) |
| JavaScriptCore | <img src="https://cdn.jsdelivr.net/gh/devicons/devicon/icons/cplusplus/cplusplus-original.svg" width="20" style="vertical-align: middle;"/> | [JavaScriptCore](https://github.com/WebKit/webkit/tree/main/Source/JavaScriptCore)<br><br>[jsc-build](https://github.com/ahaoboy/jsc-build) | 64290<br>88.3M<br>727/M | ✅unix<br>✅macArm<br>✅windows | JavaScriptCore is the built-in JavaScript engine for WebKit, which implements ECMAScript as in ECMA-262 specification |
| v8 | <img src="https://cdn.jsdelivr.net/gh/devicons/devicon/icons/cplusplus/cplusplus-original.svg" width="20" style="vertical-align: middle;"/> | [v8.dev](https://v8.dev)<br><br>[v8-build](https://github.com/ahaoboy/v8-build) | 63111<br>72.7M<br>868/M | ✅unix<br>✅macArm<br>✅windows | V8 is Google’s open source high-performance JavaScript and WebAssembly engine |
| deno | <img src="https://cdn.jsdelivr.net/gh/devicons/devicon/icons/rust/rust-original.svg" width="20" style="vertical-align: middle;"/> | [deno](https://github.com/denoland/deno)<br><br>[setup-deno](https://github.com/denoland/setup-deno) | 60188<br>97.7M<br>616/M | ✅unix<br>✅macArm<br>✅windows | A modern runtime for JavaScript and TypeScript |
| node | <img src="https://cdn.jsdelivr.net/gh/devicons/devicon/icons/cplusplus/cplusplus-original.svg" width="20" style="vertical-align: middle;"/> | [node](https://github.com/nodejs/node)<br><br>[setup-node](https://github.com/actions/setup-node) | 59246<br>126.1M<br>469/M | ✅unix<br>✅macArm<br>✅windows | Node.js JavaScript runtime |
| lo | <img src="https://cdn.jsdelivr.net/gh/devicons/devicon/icons/cplusplus/cplusplus-original.svg" width="20" style="vertical-align: middle;"/> | [lo](https://github.com/just-js/lo)<br><br>[lo-build](https://github.com/ahaoboy/lo-build) | 56999<br>52.7M<br>1080/M | ✅unix<br>✅macArm<br>✅windows | it's JavaScript Jim, but not as we know it |
| bun | <img src="https://cdn.jsdelivr.net/gh/devicons/devicon/icons/rust/rust-original.svg" width="20" style="vertical-align: middle;"/> | [bun](https://github.com/oven-sh/bun)<br><br>[setup-bun](https://github.com/oven-sh/setup-bun) | 56702<br>155.7M<br>364/M | ✅unix<br>✅macArm<br>✅windows | Incredibly fast JavaScript runtime, bundler, test runner, and package manager – all in one |
| bare | <img src="https://cdn.jsdelivr.net/gh/devicons/devicon/icons/c/c-original.svg" width="20" style="vertical-align: middle;"/> | [bare](https://github.com/holepunchto/bare)<br><br>[bare-build](https://github.com/ahaoboy/bare-build) | 55719<br>51.2M<br>1087/M | ✅unix<br>✅macArm<br>✅windows | Small and modular JavaScript runtime for desktop and mobile |
| spidermonkey | <img src="https://cdn.jsdelivr.net/gh/devicons/devicon/icons/cplusplus/cplusplus-original.svg" width="20" style="vertical-align: middle;"/> | [spidermonkey.dev](https://spidermonkey.dev)<br><br>[spidermonkey-build](https://github.com/ahaoboy/spidermonkey-build) | 27421<br>46.9M<br>584/M | ✅unix<br>✅macArm<br>✅windows | SpiderMonkey is Mozilla’s JavaScript and WebAssembly Engine, used in Firefox |
| ladybird | <img src="https://cdn.jsdelivr.net/gh/devicons/devicon/icons/cplusplus/cplusplus-original.svg" width="20" style="vertical-align: middle;"/> | [ladybird](https://github.com/LadybirdBrowser/ladybird)<br><br>[ladybird-js-build](https://github.com/ahaoboy/ladybird-js-build) | 24405<br>55.3M<br>440/M | ✅unix<br>✅macArm<br>❌windows | Truly independent web browser |
| mozjs | <img src="https://cdn.jsdelivr.net/gh/devicons/devicon/icons/rust/rust-original.svg" width="20" style="vertical-align: middle;"/> | [mozjs](https://github.com/servo/mozjs)<br><br>[mozjs-cli](https://github.com/ahaoboy/mozjs-cli) | 23891<br>39.1M<br>610/M | ✅unix<br>✅macArm<br>❌windows | Rust bindings to SpiderMonkey |
| spiderfire | <img src="https://cdn.jsdelivr.net/gh/devicons/devicon/icons/rust/rust-original.svg" width="20" style="vertical-align: middle;"/> | [spiderfire](https://github.com/Redfire75369/spiderfire)<br><br>[spiderfire-build](https://github.com/ahaoboy/spiderfire-build) | 22746<br>50.6M<br>449/M | ✅unix<br>✅macArm<br>✅windows | JavaScript Runtime built with Mozilla's SpiderMonkey Engine |
| graaljs | <img src="https://cdn.jsdelivr.net/gh/devicons/devicon/icons/cplusplus/cplusplus-original.svg" width="20" style="vertical-align: middle;"/> | [graaljs](https://github.com/oracle/graaljs) | 19188<br>184.4M<br>104/M | ✅unix<br>✅macArm<br>✅windows | A ECMAScript 2023 compliant JavaScript implementation built on GraalVM. With polyglot language interoperability support. Running Node.js applications! |
| jjs | <img src="https://cdn.jsdelivr.net/gh/devicons/devicon/icons/java/java-original.svg" width="20" style="vertical-align: middle;"/> | [nashorn](https://github.com/openjdk/nashorn) | 6223<br>0<br>0/M | ✅unix<br>✅macArm<br>❌windows | Nashorn engine is an open source implementation of the ECMAScript Edition 5.1 Language Specification |
| hermes | <img src="https://cdn.jsdelivr.net/gh/devicons/devicon/icons/cplusplus/cplusplus-original.svg" width="20" style="vertical-align: middle;"/> | [hermes](https://github.com/facebook/hermes) | 2531<br>36M<br>70/M | ✅unix<br>✅macArm<br>✅windows | A JavaScript engine optimized for running React Native |
| quickjs | <img src="https://cdn.jsdelivr.net/gh/devicons/devicon/icons/c/c-original.svg" width="20" style="vertical-align: middle;"/> | [quickjs](https://github.com/bellard/quickjs)<br><br>[quickjs-build](https://github.com/ahaoboy/quickjs-build) | 2027<br>5.8M<br>350/M | ✅unix<br>✅macArm<br>✅windows | QuickJS is a small and embeddable Javascript engine. It supports the ES2023 specification including modules, asynchronous generators, proxies and BigInt. |
| quickjs-ng | <img src="https://cdn.jsdelivr.net/gh/devicons/devicon/icons/c/c-original.svg" width="20" style="vertical-align: middle;"/> | [quickjs](https://github.com/quickjs-ng/quickjs) | 1580<br>1.7M<br>951/M | ✅unix<br>✅macArm<br>✅windows | QuickJS, the Next Generation: a mighty JavaScript engine |
| llrt | <img src="https://cdn.jsdelivr.net/gh/devicons/devicon/icons/rust/rust-original.svg" width="20" style="vertical-align: middle;"/> | [llrt](https://github.com/awslabs/llrt) | 1471<br>14.1M<br>104/M | ✅unix<br>✅macArm<br>✅windows | LLRT (Low Latency Runtime) is a lightweight JavaScript runtime |
| txiki.js | <img src="https://cdn.jsdelivr.net/gh/devicons/devicon/icons/c/c-original.svg" width="20" style="vertical-align: middle;"/> | [txiki.js](https://github.com/saghul/txiki.js)<br><br>[txiki.js-build](https://github.com/ahaoboy/txiki.js-build) | 1287<br>26.1M<br>49/M | ✅unix<br>✅macArm<br>✅windows | A tiny JavaScript runtime |
| rquickjs | <img src="https://cdn.jsdelivr.net/gh/devicons/devicon/icons/rust/rust-original.svg" width="20" style="vertical-align: middle;"/> | [rquickjs](https://github.com/DelSkayn/rquickjs)<br><br>[rquickjs-cli](https://github.com/ahaoboy/rquickjs-cli) | 1088<br>1.5M<br>726/M | ✅unix<br>✅macArm<br>✅windows | High level bindings to the quickjs javascript engine |
| primjs | <img src="https://cdn.jsdelivr.net/gh/devicons/devicon/icons/cplusplus/cplusplus-original.svg" width="20" style="vertical-align: middle;"/> | [primjs](https://github.com/lynx-family/primjs)<br><br>[primjs-build](https://github.com/ahaoboy/primjs-build) | 1082<br>6.6M<br>163/M | ✅unix<br>✅macArm<br>❌windows | JavaScript Engine Optimized for Lynx |
| njs | <img src="https://cdn.jsdelivr.net/gh/devicons/devicon/icons/c/c-original.svg" width="20" style="vertical-align: middle;"/> | [njs](https://github.com/nginx/njs)<br><br>[njs-build](https://github.com/ahaoboy/njs-build) | 1082<br>14.1M<br>76/M | ✅unix<br>✅macArm<br>❌windows | A subset of JavaScript language to use in nginx |
| ChakraCore | <img src="https://cdn.jsdelivr.net/gh/devicons/devicon/icons/cplusplus/cplusplus-original.svg" width="20" style="vertical-align: middle;"/> | [ChakraCore](https://github.com/chakra-core/ChakraCore)<br><br>[ChakraCore-build](https://github.com/ahaoboy/ChakraCore-build) | 954<br>11.9M<br>79/M | ✅unix<br>❌macArm<br>✅windows | ChakraCore is an open source Javascript engine with a C API |
| quickjs-emscripten | <img src="https://cdn.jsdelivr.net/gh/devicons/devicon/icons/typescript/typescript-original.svg" width="20" style="vertical-align: middle;"/> | [quickjs-emscripten](https://github.com/justjake/quickjs-emscripten)<br><br>[quickjs-emscripten-cli](https://github.com/ahaoboy/quickjs-emscripten-cli) | 810<br>0<br>0/M | ✅unix<br>✅macArm<br>✅windows | Safely execute untrusted Javascript in your Javascript, and execute synchronous code that uses async functions |
| duktape | <img src="https://cdn.jsdelivr.net/gh/devicons/devicon/icons/c/c-original.svg" width="20" style="vertical-align: middle;"/> | [duktape](https://github.com/svaarala/duktape)<br><br>[duktape-build](https://github.com/ahaoboy/duktape-build) | 761<br>3.3M<br>227/M | ✅unix<br>✅macArm<br>✅windows | embeddable Javascript engine with a focus on portability and compact footprint |
| mujs-one | <img src="https://cdn.jsdelivr.net/gh/devicons/devicon/icons/rust/rust-original.svg" width="20" style="vertical-align: middle;"/> | [mujs-one](https://github.com/ahaoboy/mujs-one) | 596<br>3.8M<br>155/M | ✅unix<br>❌macArm<br>❌windows | mujs by c2rust |
| kiesel | <img src="https://cdn.jsdelivr.net/gh/devicons/devicon/icons/zig/zig-original.svg" width="20" style="vertical-align: middle;"/> | [kiesel](https://codeberg.org/kiesel-js/kiesel)<br><br>[kiesel-build](https://github.com/ahaoboy/kiesel-build) | 537<br>16.9M<br>31/M | ✅unix<br>✅macArm<br>✅windows | A JavaScript engine written in Zig https://kiesel.dev |
| ringo | <img src="https://cdn.jsdelivr.net/gh/devicons/devicon/icons/java/java-original.svg" width="20" style="vertical-align: middle;"/> | [ringojs](https://github.com/ringo/ringojs) | 521<br>0<br>0/M | ✅unix<br>✅macArm<br>❌windows | RingoJS is a JavaScript platform built on the JVM and optimized for server-side applications |
| mujs | <img src="https://cdn.jsdelivr.net/gh/devicons/devicon/icons/c/c-original.svg" width="20" style="vertical-align: middle;"/> | [mujs](https://github.com/ccxvii/mujs)<br><br>[mujs-build](https://github.com/ahaoboy/mujs-build) | 512<br>3.4M<br>152/M | ✅unix<br>✅macArm<br>✅windows | An embeddable Javascript interpreter in C |
| goja | <img src="https://cdn.jsdelivr.net/gh/devicons/devicon/icons/go/go-original.svg" width="20" style="vertical-align: middle;"/> | [goja](https://github.com/dop251/goja)<br><br>[goja-build](https://github.com/ahaoboy/goja-build) | 418<br>15.6M<br>26/M | ✅unix<br>✅macArm<br>✅windows | ECMAScript/JavaScript engine in pure Go |
| bento | <img src="https://cdn.jsdelivr.net/gh/devicons/devicon/icons/go/go-original.svg" width="20" style="vertical-align: middle;"/> | [bento](https://github.com/tamnd/bento) | 398<br>52.4M<br>7/M | ✅unix<br>✅macArm<br>✅windows | A TypeScript runtime built in Go, a Bun alternative. Pure Go with zero cgo, so it ships as one static binary that cross-compiles everywhere |
| es5 | <img src="https://cdn.jsdelivr.net/gh/devicons/devicon/icons/rust/rust-original.svg" width="20" style="vertical-align: middle;"/> | [es5](https://github.com/ahaoboy/es5) | 367<br>2.6M<br>143/M | ✅unix<br>✅macArm<br>✅windows | A ES5 JavaScript engine written in Rust |
| boa | <img src="https://cdn.jsdelivr.net/gh/devicons/devicon/icons/rust/rust-original.svg" width="20" style="vertical-align: middle;"/> | [boa](https://github.com/boa-dev/boa) | 358<br>35.4M<br>10/M | ✅unix<br>✅macArm<br>❌windows | Boa is an embeddable and experimental Javascript engine written in Rust. Currently, it has support for some of the language. |
| xst | <img src="https://cdn.jsdelivr.net/gh/devicons/devicon/icons/c/c-original.svg" width="20" style="vertical-align: middle;"/> | [moddable](https://github.com/Moddable-OpenSource/moddable) | 329<br>5M<br>65/M | ✅unix<br>✅macArm<br>❌windows | Tools for developers to create truly open IoT products using standard JavaScript on low cost microcontrollers |
| jint | <img src="https://cdn.jsdelivr.net/gh/devicons/devicon/icons/csharp/csharp-original.svg" width="20" style="vertical-align: middle;"/> | [jint](https://github.com/sebastienros/jint)<br><br>[jint-cli](https://github.com/ahaoboy/jint-cli) | 279<br>74.8M<br>3/M | ✅unix<br>✅macArm<br>✅windows | Javascript Interpreter for .NET |
| JerryScript | <img src="https://cdn.jsdelivr.net/gh/devicons/devicon/icons/c/c-original.svg" width="20" style="vertical-align: middle;"/> | [jerryscript](https://github.com/jerryscript-project/jerryscript)<br><br>[jerryscript-build](https://github.com/ahaoboy/jerryscript-build) | 0<br>3.4M<br>0/M | ❌unix<br>❌macArm<br>❌windows | Ultra-lightweight JavaScript engine for the Internet of Things |
| nova | <img src="https://cdn.jsdelivr.net/gh/devicons/devicon/icons/rust/rust-original.svg" width="20" style="vertical-align: middle;"/> | [nova](https://github.com/trynova/nova) | 0<br>0<br>0/M | ❌unix<br>❌macArm<br>❌windows | Nova is a JavaScript and WebAssembly engine written in Rust |
| engine262 | <img src="https://cdn.jsdelivr.net/gh/devicons/devicon/icons/javascript/javascript-original.svg" width="20" style="vertical-align: middle;"/> | [engine262](https://github.com/engine262/engine262) | 0<br>0<br>0/M | ❌unix<br>❌macArm<br>❌windows | An implementation of ECMA-262 in JavaScript |
| dune | <img src="https://cdn.jsdelivr.net/gh/devicons/devicon/icons/rust/rust-original.svg" width="20" style="vertical-align: middle;"/> | [dune](https://github.com/aalykiot/dune) | 0<br>69.8M<br>0/M | ❌unix<br>❌macArm<br>❌windows | JavascriptA hobby runtime for JavaScript and TypeScript |
| rhino | <img src="https://cdn.jsdelivr.net/gh/devicons/devicon/icons/java/java-original.svg" width="20" style="vertical-align: middle;"/> | [rhino](https://github.com/mozilla/rhino)<br><br>[rhino-cli](https://github.com/ahaoboy/rhino-cli) | 0<br>0<br>0/M | ❌unix<br>❌macArm<br>❌windows | Rhino is an open-source implementation of JavaScript written entirely in Java |
| hako | <img src="https://cdn.jsdelivr.net/gh/devicons/devicon/icons/c/c-original.svg" width="20" style="vertical-align: middle;"/> | [hako](https://github.com/andrewmd5/hako)<br><br>[hako-cli](https://github.com/andrewmd5/hako-cli) | 0<br>0<br>0/M | ❌unix<br>❌macArm<br>❌windows | An embeddable, lightweight, secure, high-performance JavaScript engine |
| paserati | <img src="https://cdn.jsdelivr.net/gh/devicons/devicon/icons/go/go-original.svg" width="20" style="vertical-align: middle;"/> | [paserati](https://github.com/nooga/paserati) | 0<br>0<br>0/M | ❌unix<br>❌macArm<br>❌windows | TypeScript runtime implementation written in Go. **cough** |
| ant | <img src="https://cdn.jsdelivr.net/gh/devicons/devicon/icons/c/c-original.svg" width="20" style="vertical-align: middle;"/> | [ant](https://github.com/theMackabu/ant) | 0<br>11.3K<br>0/M | ❌unix<br>❌macArm<br>✅windows | javascript for 🐜's, a tiny runtime with big ambitions |

## bench
12/22/2026, 12:43:36 AM

### ubuntu
| Engine | lumen | JavaScriptCore | v8 | deno | node | lo | bun | bare | spidermonkey | ladybird | mozjs | spiderfire | graaljs | jjs | hermes | quickjs | quickjs-ng | llrt | txiki.js | rquickjs | primjs | njs | ChakraCore | quickjs-emscripten | duktape | mujs-one | kiesel | ringo | mujs | goja | bento | boa | xst | JerryScript | jint | dune | ant | es5 |
| --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- |
| Version | 0.1.10.c5b31cb |  | 16.2.0 | 2.9.9 | 27.0.0.alpha |  | 1.5.1 |  | 147.0 |  |  |  | 25.6.5.1 |  | 0.12.0 | 2026.06.04 | 0.18.0 | 0.10.0.beta | 24.12.0 |  |  | 1.0.3 | 1.13.0.0.beta |  | 2.99.99 |  | 0.5.0.dev | 4.1.0 | 1.3.8 |  |  | 0.22.0 | 17.9.3 | 3.0.0 |  | 0.12.1 | ant.[options] [target [target2 [target3] ...]]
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
  .main <class>          override Ant's normal entry point | 0.1.1 25424eb |
| Total size | 12.3M | 88.3M | 72.7M | 97.7M | 126.1M | 52.7M | 155.7M | 51.2M | 46.9M | 55.3M | 39.1M | 50.6M | 184.4M | 0 | 36M | 5.8M | 1.7M | 14.1M | 26.1M | 1.5M | 6.6M | 14.1M | 11.9M | 0 | 3.3M | 3.8M | 16.9M | 0 | 3.4M | 15.6M | 52.4M | 35.4M | 5M | 3.4M | 74.8M | 69.8M | 11.3K | 2.6M |
| Exe size | 9.2M | 33.9M | 940.4K | 94.5M | 120.3M | 30.7M | 152.7M | 48.1M | 40.8M | 13.7M | 33.2M | 44.7M | 775.5K | 0 | 36M | 2.8M | 1.7M | 14.1M | 4.1M | 1.5M | 831.3K | 2.2M | 8.8M | 0 | 370.4K | 697.7K | 16.9M | 0 | 378.8K | 15.6M | 52.4M | 32.2M | 2M | 454.2K | 69M | 66.6M | 11.3K | 2.6M |
| Dll size | 3.2M | 54.5M | 71.7M | 3.2M | 5.8M | 22.1M | 3M | 3.2M | 6.1M | 41.6M | 5.9M | 5.9M | 183.7M | 0 | 0 | 3M | 0 | 0 | 22.1M | 0 | 5.8M | 12M | 3.2M | 0 | 3M | 3.2M | 0 | 0 | 3M | 0 | 0 | 3.2M | 3M | 3M | 5.8M | 3.2M | 0 | 0 |
| Richards | 142362 | 54993 | 57842 | 49582 | 49998 | 50450 | 56448 | 48046 | 18378 | 33064 | 16197 | 16850 | 57592 | 25936 | 1864 | 1447 | 964 | 932 | 1043 | 971 | 754 | 907 | 368 | 634 | 437 | 367 | 337 | 288 | 336 | 322 | 337 | 287 | 95 | 370 | 157 |  |  | 274 |
| DeltaBlue | 142061 | 91778 | 142769 | 117743 | 105749 | 116612 | 78198 | 114973 | 20272 | 32285 | 18857 | 19538 | 38170 | 1353 | 1665 | 1289 | 1039 | 926 | 1003 | 945 | 814 | 836 | 311 | 686 | 470 | 509 | 281 | 340 | 451 | 383 | 351 | 253 | 186 | 383 | 180 |  |  | 351 |
| Crypto | 71790 | 69803 | 54753 | 55771 | 57026 | 55343 | 63554 | 55106 | 27163 | 23596 | 26404 | 21375 | 22529 | 18390 | 2490 | 1767 | 1355 | 1077 | 1067 | 1131 | 940 | 1208 | 611 | 633 | 1295 | 266 | 420 | 243 | 249 | 196 | 244 | 274 | 450 | 388 | 149 |  |  | 216 |
| RayTrace | 204459 | 194025 | 177005 | 120988 | 121580 | 135714 | 143558 | 130312 | 49086 | 50763 | 46942 | 43881 | 21164 | 2494 | 2787 | 2481 | 2113 | 2216 | 1644 | 1331 | 1166 | 966 | 771 | 758 | 932 | 725 | 493 | 888 | 674 | 410 | 413 | 435 | 594 | 432 | 399 |  |  | 335 |
| EarleyBoyer | 118752 | 111157 | 121626 | 109820 | 107620 | 123181 | 76164 | 117018 | 58587 | 38122 | 46945 | 48717 | 57942 | 4300 | 5819 | 3402 | 2877 | 2851 | 2602 | 1918 | 1912 | 2321 | 1236 | 1438 | 872 | 901 | 669 | 920 | 769 | 742 | 667 | 538 | 359 |  | 428 |  |  | 500 |
| RegExp | 66229 | 21842 | 16762 | 15213 | 15274 | 15350 | 18710 | 15077 | 12456 | 2912 | 11784 | 11387 | 3391 | 1319 | 890 | 588 | 419 | 503 | 353 | 240 | 380 | 169 | 4623 | 293 | 193 | 316 | 271 | 718 | 290 | 340 | 149 | 74 | 173 |  | 372 |  |  | 320 |
| Splay | 118936 | 37453 | 24747 | 45773 | 44095 | 23486 | 39743 | 23624 | 26770 | 24713 | 15858 | 13027 | 2189 | 7123 | 4667 | 5093 | 3806 | 3818 | 2532 | 1851 | 2410 | 2838 | 2923 | 1889 | 1750 | 2186 | 1498 | 1408 | 1098 | 1179 | 1175 | 1123 | 341 |  | 581 |  |  | 645 |
| NavierStokes | 59686 | 46949 | 62328 | 57168 | 57134 | 56780 | 46848 | 56187 | 32945 | 35877 | 31959 | 32106 | 40769 | 34622 | 3232 | 3423 | 2956 | 1943 | 1763 | 1666 | 1598 | 1911 | 759 | 1112 | 1540 | 709 | 1300 | 277 | 754 | 317 | 450 | 687 | 1382 |  | 233 |  |  | 459 |
| Score | 106519 | 64290 | 63111 | 60188 | 59246 | 56999 | 56702 | 55719 | 27421 | 24405 | 23891 | 22746 | 19188 | 6223 | 2531 | 2027 | 1580 | 1471 | 1287 | 1088 | 1082 | 1082 | 954 | 810 | 761 | 596 | 537 | 521 | 512 | 418 | 398 | 358 | 329 |  | 279 |  |  | 367 |
| Score/MB | 8627 | 727 | 868 | 616 | 469 | 1080 | 364 | 1087 | 584 | 440 | 610 | 449 | 104 |  | 70 | 350 | 951 | 104 | 49 | 726 | 163 | 76 | 79 |  | 227 | 155 | 31 |  | 152 | 26 | 7 | 10 | 65 |  | 3 |  |  | 143 |
| Time(s) | 20 | 20 | 20 | 20 | 20 | 20 | 20 | 20 | 20 | 20 | 20 | 20 | 21 | 29 | 26 | 29 | 33 | 34 | 37 | 42 | 38 | 47 | 42 | 46 | 51 | 59 | 57 | 66 | 62 | 79 | 82 | 102 | 110 | 26 | 104 | 20 |  | 75 |
### macos-arm64
| Engine | JavaScriptCore | bare | v8 | node | deno | lo | bun | lumen | mozjs | ladybird | spidermonkey | spiderfire | graaljs | jjs | hermes | quickjs | primjs | llrt | quickjs-ng | txiki.js | njs | rquickjs | duktape | quickjs-emscripten | kiesel | es5 | mujs | xst | JerryScript | goja | ringo | boa | jint | dune | bento | ant |
| --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- |
| Version |  |  | 16.2.69 | 27.0.0.alpha | 2.9.9 |  | 1.5.1 | 0.1.10.c5b31cb |  |  | 147.0 |  | 25.6.5.1 |  | 0.12.0 | 2026.06.04 |  | 0.10.0.beta | 0.18.0 | 24.12.0 | 1.0.3 |  | 2.99.99 |  | 0.5.0.dev | 0.1.1 25424eb | 1.3.8 | 17.9.3 | 3.0.0 |  | 4.1.0 | 0.22.0 |  | 0.12.1 |  | ant.[options] [target [target2 [target3] ...]]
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
| Total size | 79.2M | 45.7M | 27.7M | 108.3M | 80.1M | 30.1M | 133.9M | 8.4M | 29.8M | 11M | 134.9M | 40M | 176.1M | 0 | 13.9M | 2M | 1.5M | 13M | 1.2M | 3.4M | 2.1M | 1.3M | 431.4K | 0 | 16.1M | 2M | 395.5K | 1.5M | 482.8K | 15M | 0 | 28.6M | 75.4M | 58.5M | 50.5M | 0.2K |
| Exe size | 737.1K | 45.7M | 27.7M | 108.3M | 80.1M | 30.1M | 133.9M | 8.4M | 29.8M | 11M | 67.5M | 40M | 91.8K | 0 | 7M | 2M | 1.5M | 13M | 1.2M | 3.4M | 1.6M | 1.3M | 431.4K | 0 | 16.1M | 2M | 395.5K | 1.5M | 482.8K | 15M | 0 | 28.6M | 75.4M | 58.5M | 50.5M | 0.2K |
| Dll size | 78.5M | 0 | 0 | 0 | 0 | 0 | 0 | 0 | 0 | 0 | 67.5M | 0 | 176M | 0 | 7M | 0 | 0 | 0 | 0 | 0 | 560.6K | 0 | 0 | 0 | 0 | 0 | 0 | 0 | 0 | 0 | 0 | 0 | 0 | 0 | 0 | 0 |
| Richards | 48830 | 41614 | 42027 | 48558 | 45218 | 33385 | 18911 | 14555 | 13348 | 17884 | 12275 | 13104 | 30310 | 21524 | 872 | 1105 | 1001 | 938 | 1026 | 969 | 754 | 1001 | 314 | 524 | 447 | 240 | 228 | 84 | 197 | 267 | 207 | 210 | 149 |  | 180 |  |
| DeltaBlue | 69212 | 95408 | 119383 | 91058 | 85147 | 82000 | 59473 | 1625 | 16225 | 25290 | 12483 | 15941 | 12424 | 1461 | 947 | 1121 | 1194 | 971 | 928 | 823 | 746 | 1047 | 501 | 574 | 366 | 364 | 401 | 148 | 214 | 310 | 253 | 223 | 166 |  | 193 |  |
| Crypto | 68575 | 61160 | 60998 | 44132 | 47984 | 48840 | 55368 | 31440 | 23762 | 21712 | 20711 | 18737 | 19124 | 12235 | 1084 | 889 | 1698 | 775 | 982 | 979 | 1198 | 855 | 1064 | 489 | 465 | 215 | 181 | 302 | 232 | 186 | 139 | 253 | 134 |  | 129 |  |
| RayTrace | 148516 | 108038 | 146962 | 82361 | 83397 | 92332 | 121062 | 236870 | 47655 | 49382 | 41324 | 23906 | 2566 | 1025 | 2236 | 1605 | 1400 | 2450 | 1828 | 1708 | 1111 | 1522 | 859 | 722 | 486 | 461 | 725 | 484 | 298 | 444 | 721 | 404 | 342 |  | 273 |  |
| EarleyBoyer | 92842 | 102309 | 95996 | 89026 | 80073 | 82807 | 46536 | 38953 | 48416 | 31370 | 39903 | 29268 | 24749 | 1315 | 4339 | 2696 | 1495 | 2859 | 2107 | 2383 | 2652 | 1480 | 1024 | 1270 | 714 | 575 | 712 | 322 |  | 669 | 667 | 487 | 386 |  | 395 |  |
| RegExp | 27457 | 12340 | 15365 | 12286 | 11353 | 11831 | 14078 | 62311 | 11523 | 2841 | 8546 | 10424 | 1416 | 1225 | 650 | 400 | 177 | 390 | 326 | 238 | 192 | 186 | 209 | 211 | 250 | 503 | 242 | 257 |  | 322 | 588 | 72 | 220 |  | 105 |  |
| Splay | 38496 | 29296 | 17855 | 29011 | 28196 | 23119 | 24684 | 17431 | 15467 | 23768 | 19391 | 16572 | 1352 | 4123 | 3663 | 4735 | 4644 | 3989 | 2573 | 2450 | 1950 | 1659 | 2291 | 1824 | 1601 | 843 | 780 | 484 |  | 1279 | 919 | 889 | 537 |  | 896 |  |
| NavierStokes | 35171 | 34622 | 25376 | 34098 | 29443 | 29769 | 20310 | 19589 | 17146 | 24660 | 19472 | 19177 | 17399 | 24117 | 1458 | 2182 | 3657 | 1347 | 2049 | 1834 | 1866 | 1017 | 1377 | 811 | 1134 | 441 | 486 | 1003 |  | 308 | 171 | 472 | 202 |  | 200 |  |
| Score | 57458 | 49066 | 48389 | 45189 | 42972 | 41213 | 35418 | 24862 | 20891 | 19974 | 18986 | 17568 | 7904 | 3982 | 1531 | 1451 | 1375 | 1340 | 1256 | 1166 | 1041 | 944 | 747 | 673 | 575 | 418 | 409 | 304 |  | 394 | 366 | 303 | 238 |  | 234 |  |
| Score/MB | 725 | 1074 | 1749 | 417 | 536 | 1369 | 264 | 2950 | 702 | 1815 | 140 | 439 | 44 |  | 110 | 711 | 913 | 103 | 1051 | 347 | 492 | 713 | 1773 |  | 35 | 204 | 1059 | 197 |  | 26 |  | 10 | 3 |  | 4 |  |
| Time(s) | 20 | 20 | 20 | 20 | 20 | 20 | 20 | 23 | 20 | 20 | 20 | 20 | 24 | 34 | 34 | 36 | 45 | 37 | 38 | 43 | 52 | 49 | 51 | 57 | 59 | 73 | 74 | 110 | 36 | 81 | 95 | 110 | 119 | 20 | 129 |  |
### windows
| Engine | lumen | v8 | deno | node | JavaScriptCore | bare | lo | bun | ChakraCore | spidermonkey | spiderfire | graaljs | ant | quickjs | hermes | quickjs-ng | llrt | rquickjs | txiki.js | duktape | mujs | xst | boa | quickjs-emscripten | kiesel | es5 | goja | jint | dune | bento |
| --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- |
| Version | 0.1.10.c5b31cb | 16.2.69 | 2.9.9 | 27.0.0.alpha |  |  |  | 1.5.1 | 1.11.24.0 | 147.0 |  | 25.6.5.1 | 18.0.41a64890.0 | 2026.06.04 | 0.12.0 | 0.18.0 | 0.10.0.beta |  | 24.12.0 | 2.7.0 | 1.3.8 |  | 0.22.0 |  | 0.5.0.dev | 0.1.1 25424eb |  |  | 0.12.1 |  |
| Total size | 17.9M | 65.8M | 127.9M | 115M | 145.9M | 67.6M | 55.1M | 163.9M | 15.8M | 55.1M | 81.5M | 190.6M | 51.3M | 10.2M | 90M | 6.6M | 47.2M | 9.3M | 42.1M | 8.2M | 8.3M | 6.6M | 52.4M | 0 | 31.4M | 15.7M | 22.9M | 99.6M | 96.3M | 60.2M |
| Exe size | 8.5M | 33M | 96.5M | 98.5M | 634K | 47.1M | 29.6M | 156M | 334K | 34.8M | 42.6M | 380.5K | 14.9M | 2.3M | 3M | 1.3M | 15.6M | 1.4M | 4.1M | 329.5K | 400.5K | 1.3M | 33.5M | 0 | 22.9M | 2.4M | 15.7M | 68.8M | 63.1M | 53M |
| Dll size | 9.4M | 32.9M | 31.4M | 16.5M | 145.2M | 20.5M | 25.5M | 7.9M | 15.5M | 20.3M | 38.8M | 190.3M | 36.4M | 8M | 87M | 5.3M | 31.5M | 7.9M | 38M | 7.9M | 7.9M | 5.3M | 18.9M | 0 | 8.5M | 13.2M | 7.2M | 30.7M | 33.2M | 7.2M |
| Richards | 122812 | 42334 | 45907 | 45794 | 43693 | 44346 | 45829 | 43545 | 28683 | 15498 | 15053 | 51453 | 3424 | 1296 | 978 | 765 | 616 | 686 | 544 | 270 | 301 |  |  | 621 | 323 | 256 | 284 | 146 |  | 279 |
| DeltaBlue | 128408 | 127185 | 99508 | 92413 | 63506 | 104691 | 106966 | 55837 | 36200 | 17078 | 16695 | 32642 | 3587 | 1167 | 800 | 801 | 589 | 630 | 491 | 328 | 423 |  |  | 677 | 237 | 312 | 338 | 157 |  | 267 |
| Crypto | 64284 | 51830 | 51626 | 53786 | 59965 | 54757 | 55145 | 57395 | 40335 | 25386 | 20241 | 21048 | 10728 | 1562 | 1175 | 1068 | 620 | 563 | 565 | 390 | 217 |  |  | 604 | 375 | 192 | 168 | 133 |  | 227 |
| RayTrace | 229841 | 147850 | 105744 | 104634 | 145556 | 99899 | 116770 | 99751 | 67265 | 40141 | 33044 | 7230 | 2291 | 2310 | 1394 | 1448 | 1492 | 1041 | 843 | 576 | 566 |  |  | 662 | 405 | 418 | 320 | 371 |  | 345 |
| EarleyBoyer | 55868 | 115194 | 102612 | 102556 | 87335 | 109421 | 114681 | 49554 | 54137 | 52672 | 46778 | 39937 | 7322 | 3034 | 3216 | 2228 | 1635 | 1344 | 1331 | 648 | 708 |  |  | 1334 | 607 | 602 | 637 | 433 |  | 548 |
| RegExp | 57392 | 14532 | 13183 | 13416 | 16472 | 13416 | 12678 | 16440 | 12497 | 11001 | 10112 | 2073 | 4063 | 607 | 544 | 445 | 397 | 232 | 243 | 128 | 283 |  |  | 262 | 220 | 402 | 300 | 416 |  | 131 |
| Splay | 106003 | 22434 | 32156 | 30918 | 31398 | 21253 | 13349 | 37584 | 26379 | 24162 | 16046 | 2613 | 6430 | 5821 | 3151 | 3855 | 2914 | 1747 | 1666 | 1237 | 1318 |  |  | 1791 | 1391 | 866 | 917 | 544 |  | 1098 |
| NavierStokes | 49467 | 53424 | 46746 | 47737 | 38617 | 49368 | 45810 | 38507 | 45958 | 27640 | 27251 | 32698 | 17589 | 3177 | 1550 | 1293 | 1400 | 837 | 982 | 1482 | 603 |  |  | 989 | 1217 | 417 | 281 | 216 |  | 422 |
| Score | 88946 | 54922 | 51658 | 51353 | 50492 | 50008 | 47976 | 44864 | 35113 | 23841 | 20780 | 14360 | 5634 | 1922 | 1349 | 1213 | 985 | 764 | 714 | 484 | 472 |  |  | 754 | 476 | 392 | 355 | 264 |  | 344 |
| Score/MB | 4974 | 834 | 404 | 446 | 346 | 740 | 871 | 273 | 2218 | 432 | 255 | 75 | 109 | 187 | 14 | 183 | 20 | 82 | 16 | 58 | 56 |  |  |  | 15 | 25 | 15 | 2 |  | 5 |
| Time(s) | 20 | 20 | 20 | 20 | 20 | 20 | 20 | 20 | 20 | 20 | 20 | 21 | 22 | 30 | 34 | 37 | 42 | 52 | 51 | 70 | 67 | 115 |  | 49 | 66 | 75 | 89 | 109 | 20 | 91 |
