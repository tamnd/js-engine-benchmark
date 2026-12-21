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
| lumen | <img src="https://cdn.jsdelivr.net/gh/devicons/devicon/icons/rust/rust-original.svg" width="20" style="vertical-align: middle;"/> | [lumen](https://github.com/lucid-softworks/lumen) | 106926<br>16M<br>6702/M | ✅unix<br>✅macArm<br>✅windows | A from-scratch JavaScript engine in Rust — std only, zero deps, 100% test262 (53,376/53,376) |
| v8 | <img src="https://cdn.jsdelivr.net/gh/devicons/devicon/icons/cplusplus/cplusplus-original.svg" width="20" style="vertical-align: middle;"/> | [v8.dev](https://v8.dev)<br><br>[v8-build](https://github.com/ahaoboy/v8-build) | 58073<br>72.7M<br>799/M | ✅unix<br>✅macArm<br>✅windows | V8 is Google’s open source high-performance JavaScript and WebAssembly engine |
| JavaScriptCore | <img src="https://cdn.jsdelivr.net/gh/devicons/devicon/icons/cplusplus/cplusplus-original.svg" width="20" style="vertical-align: middle;"/> | [JavaScriptCore](https://github.com/WebKit/webkit/tree/main/Source/JavaScriptCore)<br><br>[jsc-build](https://github.com/ahaoboy/jsc-build) | 57148<br>88.3M<br>647/M | ✅unix<br>✅macArm<br>✅windows | JavaScriptCore is the built-in JavaScript engine for WebKit, which implements ECMAScript as in ECMA-262 specification |
| bun | <img src="https://cdn.jsdelivr.net/gh/devicons/devicon/icons/rust/rust-original.svg" width="20" style="vertical-align: middle;"/> | [bun](https://github.com/oven-sh/bun)<br><br>[setup-bun](https://github.com/oven-sh/setup-bun) | 53267<br>155.3M<br>343/M | ✅unix<br>✅macArm<br>✅windows | Incredibly fast JavaScript runtime, bundler, test runner, and package manager – all in one |
| deno | <img src="https://cdn.jsdelivr.net/gh/devicons/devicon/icons/rust/rust-original.svg" width="20" style="vertical-align: middle;"/> | [deno](https://github.com/denoland/deno)<br><br>[setup-deno](https://github.com/denoland/setup-deno) | 52170<br>97.7M<br>534/M | ✅unix<br>✅macArm<br>✅windows | A modern runtime for JavaScript and TypeScript |
| node | <img src="https://cdn.jsdelivr.net/gh/devicons/devicon/icons/cplusplus/cplusplus-original.svg" width="20" style="vertical-align: middle;"/> | [node](https://github.com/nodejs/node)<br><br>[setup-node](https://github.com/actions/setup-node) | 50926<br>126.1M<br>403/M | ✅unix<br>✅macArm<br>✅windows | Node.js JavaScript runtime |
| lo | <img src="https://cdn.jsdelivr.net/gh/devicons/devicon/icons/cplusplus/cplusplus-original.svg" width="20" style="vertical-align: middle;"/> | [lo](https://github.com/just-js/lo)<br><br>[lo-build](https://github.com/ahaoboy/lo-build) | 50169<br>52.7M<br>951/M | ✅unix<br>✅macArm<br>✅windows | it's JavaScript Jim, but not as we know it |
| bare | <img src="https://cdn.jsdelivr.net/gh/devicons/devicon/icons/c/c-original.svg" width="20" style="vertical-align: middle;"/> | [bare](https://github.com/holepunchto/bare)<br><br>[bare-build](https://github.com/ahaoboy/bare-build) | 49660<br>51.2M<br>969/M | ✅unix<br>✅macArm<br>✅windows | Small and modular JavaScript runtime for desktop and mobile |
| spidermonkey | <img src="https://cdn.jsdelivr.net/gh/devicons/devicon/icons/cplusplus/cplusplus-original.svg" width="20" style="vertical-align: middle;"/> | [spidermonkey.dev](https://spidermonkey.dev)<br><br>[spidermonkey-build](https://github.com/ahaoboy/spidermonkey-build) | 24344<br>46.9M<br>518/M | ✅unix<br>✅macArm<br>✅windows | SpiderMonkey is Mozilla’s JavaScript and WebAssembly Engine, used in Firefox |
| mozjs | <img src="https://cdn.jsdelivr.net/gh/devicons/devicon/icons/rust/rust-original.svg" width="20" style="vertical-align: middle;"/> | [mozjs](https://github.com/servo/mozjs)<br><br>[mozjs-cli](https://github.com/ahaoboy/mozjs-cli) | 22110<br>39.1M<br>565/M | ✅unix<br>✅macArm<br>❌windows | Rust bindings to SpiderMonkey |
| spiderfire | <img src="https://cdn.jsdelivr.net/gh/devicons/devicon/icons/rust/rust-original.svg" width="20" style="vertical-align: middle;"/> | [spiderfire](https://github.com/Redfire75369/spiderfire)<br><br>[spiderfire-build](https://github.com/ahaoboy/spiderfire-build) | 21119<br>50.6M<br>417/M | ✅unix<br>✅macArm<br>✅windows | JavaScript Runtime built with Mozilla's SpiderMonkey Engine |
| ladybird | <img src="https://cdn.jsdelivr.net/gh/devicons/devicon/icons/cplusplus/cplusplus-original.svg" width="20" style="vertical-align: middle;"/> | [ladybird](https://github.com/LadybirdBrowser/ladybird)<br><br>[ladybird-js-build](https://github.com/ahaoboy/ladybird-js-build) | 20202<br>55.3M<br>365/M | ✅unix<br>✅macArm<br>❌windows | Truly independent web browser |
| graaljs | <img src="https://cdn.jsdelivr.net/gh/devicons/devicon/icons/cplusplus/cplusplus-original.svg" width="20" style="vertical-align: middle;"/> | [graaljs](https://github.com/oracle/graaljs) | 13384<br>184.4M<br>72/M | ✅unix<br>✅macArm<br>✅windows | A ECMAScript 2023 compliant JavaScript implementation built on GraalVM. With polyglot language interoperability support. Running Node.js applications! |
| jjs | <img src="https://cdn.jsdelivr.net/gh/devicons/devicon/icons/java/java-original.svg" width="20" style="vertical-align: middle;"/> | [nashorn](https://github.com/openjdk/nashorn) | 4081<br>0<br>0/M | ✅unix<br>✅macArm<br>❌windows | Nashorn engine is an open source implementation of the ECMAScript Edition 5.1 Language Specification |
| hermes | <img src="https://cdn.jsdelivr.net/gh/devicons/devicon/icons/cplusplus/cplusplus-original.svg" width="20" style="vertical-align: middle;"/> | [hermes](https://github.com/facebook/hermes) | 1919<br>36M<br>53/M | ✅unix<br>✅macArm<br>✅windows | A JavaScript engine optimized for running React Native |
| quickjs | <img src="https://cdn.jsdelivr.net/gh/devicons/devicon/icons/c/c-original.svg" width="20" style="vertical-align: middle;"/> | [quickjs](https://github.com/bellard/quickjs)<br><br>[quickjs-build](https://github.com/ahaoboy/quickjs-build) | 1646<br>5.8M<br>284/M | ✅unix<br>✅macArm<br>✅windows | QuickJS is a small and embeddable Javascript engine. It supports the ES2023 specification including modules, asynchronous generators, proxies and BigInt. |
| quickjs-ng | <img src="https://cdn.jsdelivr.net/gh/devicons/devicon/icons/c/c-original.svg" width="20" style="vertical-align: middle;"/> | [quickjs](https://github.com/quickjs-ng/quickjs) | 1280<br>1.7M<br>770/M | ✅unix<br>✅macArm<br>✅windows | QuickJS, the Next Generation: a mighty JavaScript engine |
| llrt | <img src="https://cdn.jsdelivr.net/gh/devicons/devicon/icons/rust/rust-original.svg" width="20" style="vertical-align: middle;"/> | [llrt](https://github.com/awslabs/llrt) | 1246<br>14.1M<br>88/M | ✅unix<br>✅macArm<br>✅windows | LLRT (Low Latency Runtime) is a lightweight JavaScript runtime |
| txiki.js | <img src="https://cdn.jsdelivr.net/gh/devicons/devicon/icons/c/c-original.svg" width="20" style="vertical-align: middle;"/> | [txiki.js](https://github.com/saghul/txiki.js)<br><br>[txiki.js-build](https://github.com/ahaoboy/txiki.js-build) | 1022<br>26.1M<br>39/M | ✅unix<br>✅macArm<br>✅windows | A tiny JavaScript runtime |
| rquickjs | <img src="https://cdn.jsdelivr.net/gh/devicons/devicon/icons/rust/rust-original.svg" width="20" style="vertical-align: middle;"/> | [rquickjs](https://github.com/DelSkayn/rquickjs)<br><br>[rquickjs-cli](https://github.com/ahaoboy/rquickjs-cli) | 960<br>1.5M<br>641/M | ✅unix<br>✅macArm<br>✅windows | High level bindings to the quickjs javascript engine |
| primjs | <img src="https://cdn.jsdelivr.net/gh/devicons/devicon/icons/cplusplus/cplusplus-original.svg" width="20" style="vertical-align: middle;"/> | [primjs](https://github.com/lynx-family/primjs)<br><br>[primjs-build](https://github.com/ahaoboy/primjs-build) | 911<br>6.6M<br>137/M | ✅unix<br>✅macArm<br>❌windows | JavaScript Engine Optimized for Lynx |
| njs | <img src="https://cdn.jsdelivr.net/gh/devicons/devicon/icons/c/c-original.svg" width="20" style="vertical-align: middle;"/> | [njs](https://github.com/nginx/njs)<br><br>[njs-build](https://github.com/ahaoboy/njs-build) | 858<br>14.1M<br>60/M | ✅unix<br>✅macArm<br>❌windows | A subset of JavaScript language to use in nginx |
| ChakraCore | <img src="https://cdn.jsdelivr.net/gh/devicons/devicon/icons/cplusplus/cplusplus-original.svg" width="20" style="vertical-align: middle;"/> | [ChakraCore](https://github.com/chakra-core/ChakraCore)<br><br>[ChakraCore-build](https://github.com/ahaoboy/ChakraCore-build) | 778<br>11.9M<br>65/M | ✅unix<br>❌macArm<br>✅windows | ChakraCore is an open source Javascript engine with a C API |
| quickjs-emscripten | <img src="https://cdn.jsdelivr.net/gh/devicons/devicon/icons/typescript/typescript-original.svg" width="20" style="vertical-align: middle;"/> | [quickjs-emscripten](https://github.com/justjake/quickjs-emscripten)<br><br>[quickjs-emscripten-cli](https://github.com/ahaoboy/quickjs-emscripten-cli) | 669<br>0<br>0/M | ✅unix<br>✅macArm<br>✅windows | Safely execute untrusted Javascript in your Javascript, and execute synchronous code that uses async functions |
| duktape | <img src="https://cdn.jsdelivr.net/gh/devicons/devicon/icons/c/c-original.svg" width="20" style="vertical-align: middle;"/> | [duktape](https://github.com/svaarala/duktape)<br><br>[duktape-build](https://github.com/ahaoboy/duktape-build) | 655<br>3.3M<br>195/M | ✅unix<br>✅macArm<br>✅windows | embeddable Javascript engine with a focus on portability and compact footprint |
| mujs-one | <img src="https://cdn.jsdelivr.net/gh/devicons/devicon/icons/rust/rust-original.svg" width="20" style="vertical-align: middle;"/> | [mujs-one](https://github.com/ahaoboy/mujs-one) | 500<br>3.8M<br>130/M | ✅unix<br>❌macArm<br>❌windows | mujs by c2rust |
| mujs | <img src="https://cdn.jsdelivr.net/gh/devicons/devicon/icons/c/c-original.svg" width="20" style="vertical-align: middle;"/> | [mujs](https://github.com/ccxvii/mujs)<br><br>[mujs-build](https://github.com/ahaoboy/mujs-build) | 478<br>3.4M<br>142/M | ✅unix<br>✅macArm<br>✅windows | An embeddable Javascript interpreter in C |
| kiesel | <img src="https://cdn.jsdelivr.net/gh/devicons/devicon/icons/zig/zig-original.svg" width="20" style="vertical-align: middle;"/> | [kiesel](https://codeberg.org/kiesel-js/kiesel)<br><br>[kiesel-build](https://github.com/ahaoboy/kiesel-build) | 460<br>16.9M<br>27/M | ✅unix<br>✅macArm<br>✅windows | A JavaScript engine written in Zig https://kiesel.dev |
| goja | <img src="https://cdn.jsdelivr.net/gh/devicons/devicon/icons/go/go-original.svg" width="20" style="vertical-align: middle;"/> | [goja](https://github.com/dop251/goja)<br><br>[goja-build](https://github.com/ahaoboy/goja-build) | 369<br>15.6M<br>23/M | ✅unix<br>✅macArm<br>✅windows | ECMAScript/JavaScript engine in pure Go |
| es5 | <img src="https://cdn.jsdelivr.net/gh/devicons/devicon/icons/rust/rust-original.svg" width="20" style="vertical-align: middle;"/> | [es5](https://github.com/ahaoboy/es5) | 304<br>2.6M<br>118/M | ✅unix<br>✅macArm<br>✅windows | A ES5 JavaScript engine written in Rust |
| xst | <img src="https://cdn.jsdelivr.net/gh/devicons/devicon/icons/c/c-original.svg" width="20" style="vertical-align: middle;"/> | [moddable](https://github.com/Moddable-OpenSource/moddable) | 302<br>5M<br>60/M | ✅unix<br>✅macArm<br>❌windows | Tools for developers to create truly open IoT products using standard JavaScript on low cost microcontrollers |
| bento | <img src="https://cdn.jsdelivr.net/gh/devicons/devicon/icons/go/go-original.svg" width="20" style="vertical-align: middle;"/> | [bento](https://github.com/tamnd/bento) | 294<br>52.4M<br>5/M | ✅unix<br>✅macArm<br>✅windows | A TypeScript runtime built in Go, a Bun alternative. Pure Go with zero cgo, so it ships as one static binary that cross-compiles everywhere |
| boa | <img src="https://cdn.jsdelivr.net/gh/devicons/devicon/icons/rust/rust-original.svg" width="20" style="vertical-align: middle;"/> | [boa](https://github.com/boa-dev/boa) | 272<br>35.4M<br>7/M | ✅unix<br>✅macArm<br>❌windows | Boa is an embeddable and experimental Javascript engine written in Rust. Currently, it has support for some of the language. |
| ringo | <img src="https://cdn.jsdelivr.net/gh/devicons/devicon/icons/java/java-original.svg" width="20" style="vertical-align: middle;"/> | [ringojs](https://github.com/ringo/ringojs) | 268<br>0<br>0/M | ✅unix<br>✅macArm<br>❌windows | RingoJS is a JavaScript platform built on the JVM and optimized for server-side applications |
| jint | <img src="https://cdn.jsdelivr.net/gh/devicons/devicon/icons/csharp/csharp-original.svg" width="20" style="vertical-align: middle;"/> | [jint](https://github.com/sebastienros/jint)<br><br>[jint-cli](https://github.com/ahaoboy/jint-cli) | 229<br>74.8M<br>3/M | ✅unix<br>✅macArm<br>✅windows | Javascript Interpreter for .NET |
| JerryScript | <img src="https://cdn.jsdelivr.net/gh/devicons/devicon/icons/c/c-original.svg" width="20" style="vertical-align: middle;"/> | [jerryscript](https://github.com/jerryscript-project/jerryscript)<br><br>[jerryscript-build](https://github.com/ahaoboy/jerryscript-build) | 0<br>3.4M<br>0/M | ❌unix<br>❌macArm<br>❌windows | Ultra-lightweight JavaScript engine for the Internet of Things |
| nova | <img src="https://cdn.jsdelivr.net/gh/devicons/devicon/icons/rust/rust-original.svg" width="20" style="vertical-align: middle;"/> | [nova](https://github.com/trynova/nova) | 0<br>0<br>0/M | ❌unix<br>❌macArm<br>❌windows | Nova is a JavaScript and WebAssembly engine written in Rust |
| engine262 | <img src="https://cdn.jsdelivr.net/gh/devicons/devicon/icons/javascript/javascript-original.svg" width="20" style="vertical-align: middle;"/> | [engine262](https://github.com/engine262/engine262) | 0<br>0<br>0/M | ❌unix<br>❌macArm<br>❌windows | An implementation of ECMA-262 in JavaScript |
| dune | <img src="https://cdn.jsdelivr.net/gh/devicons/devicon/icons/rust/rust-original.svg" width="20" style="vertical-align: middle;"/> | [dune](https://github.com/aalykiot/dune) | 0<br>69.8M<br>0/M | ❌unix<br>❌macArm<br>❌windows | JavascriptA hobby runtime for JavaScript and TypeScript |
| rhino | <img src="https://cdn.jsdelivr.net/gh/devicons/devicon/icons/java/java-original.svg" width="20" style="vertical-align: middle;"/> | [rhino](https://github.com/mozilla/rhino)<br><br>[rhino-cli](https://github.com/ahaoboy/rhino-cli) | 0<br>0<br>0/M | ❌unix<br>❌macArm<br>❌windows | Rhino is an open-source implementation of JavaScript written entirely in Java |
| hako | <img src="https://cdn.jsdelivr.net/gh/devicons/devicon/icons/c/c-original.svg" width="20" style="vertical-align: middle;"/> | [hako](https://github.com/andrewmd5/hako)<br><br>[hako-cli](https://github.com/andrewmd5/hako-cli) | 0<br>0<br>0/M | ❌unix<br>❌macArm<br>❌windows | An embeddable, lightweight, secure, high-performance JavaScript engine |
| paserati | <img src="https://cdn.jsdelivr.net/gh/devicons/devicon/icons/go/go-original.svg" width="20" style="vertical-align: middle;"/> | [paserati](https://github.com/nooga/paserati) | 0<br>0<br>0/M | ❌unix<br>❌macArm<br>❌windows | TypeScript runtime implementation written in Go. **cough** |
| ant | <img src="https://cdn.jsdelivr.net/gh/devicons/devicon/icons/c/c-original.svg" width="20" style="vertical-align: middle;"/> | [ant](https://github.com/theMackabu/ant) | 0<br>11.3K<br>0/M | ❌unix<br>❌macArm<br>✅windows | javascript for 🐜's, a tiny runtime with big ambitions |

## bench
12/21/2026, 12:45:51 AM

### ubuntu
| Engine | lumen | v8 | JavaScriptCore | bun | deno | node | lo | bare | spidermonkey | mozjs | spiderfire | ladybird | graaljs | jjs | hermes | quickjs | quickjs-ng | llrt | txiki.js | rquickjs | primjs | njs | ChakraCore | quickjs-emscripten | duktape | mujs-one | mujs | xst | JerryScript | kiesel | goja | es5 | bento | boa | jint | dune | ringo | ant |
| --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- |
| Version | 0.1.8.28fc1a3 | 16.2.0 |  | 1.5.1 | 2.9.9 | 27.0.0.alpha |  |  | 147.0 |  |  |  | 25.6.5.1 |  | 0.12.0 | 2026.06.04 | 0.18.0 | 0.10.0.beta | 24.12.0 |  |  | 1.0.3 | 1.13.0.0.beta |  | 2.99.99 |  | 1.3.8 | 17.9.3 | 3.0.0 | 0.5.0.dev |  | 0.1.1 25424eb |  | 0.22.0 |  | 0.12.1 | 4.1.0 | ant.[options] [target [target2 [target3] ...]]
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
| Total size | 16M | 72.7M | 88.3M | 155.3M | 97.7M | 126.1M | 52.7M | 51.2M | 46.9M | 39.1M | 50.6M | 55.3M | 184.4M | 0 | 36M | 5.8M | 1.7M | 14.1M | 26.1M | 1.5M | 6.6M | 14.1M | 11.9M | 0 | 3.3M | 3.8M | 3.4M | 5M | 3.4M | 16.9M | 15.6M | 2.6M | 52.4M | 35.4M | 74.8M | 69.8M | 0 | 11.3K |
| Exe size | 12.8M | 940.4K | 33.9M | 152.3M | 94.5M | 120.3M | 30.7M | 48.1M | 40.8M | 33.2M | 44.7M | 13.7M | 775.5K | 0 | 36M | 2.8M | 1.7M | 14.1M | 4.1M | 1.5M | 831.3K | 2.2M | 8.8M | 0 | 370.4K | 697.7K | 378.8K | 2M | 454.2K | 16.9M | 15.6M | 2.6M | 52.4M | 32.2M | 69M | 66.6M | 0 | 11.3K |
| Dll size | 3.2M | 71.7M | 54.5M | 3M | 3.2M | 5.8M | 22.1M | 3.2M | 6.1M | 5.9M | 5.9M | 41.6M | 183.7M | 0 | 0 | 3M | 0 | 0 | 22.1M | 0 | 5.8M | 12M | 3.2M | 0 | 3M | 3.2M | 3M | 3M | 3M | 0 | 0 | 0 | 0 | 3.2M | 5.8M | 3.2M | 0 | 0 |
| Richards | 128175 | 63215 | 53906 | 57775 | 45589 | 44678 | 46592 | 44308 | 18057 | 17171 | 17439 | 26191 | 45367 | 20461 | 1437 | 1294 | 826 | 883 | 912 | 903 | 756 | 695 | 302 | 526 | 389 | 316 | 306 | 104 | 375 | 293 | 282 | 210 | 206 | 218 | 136 |  | 150 |  |
| DeltaBlue | 129347 | 119568 | 77768 | 68135 | 97636 | 87626 | 99812 | 98179 | 17250 | 16245 | 16172 | 24583 | 30831 | 916 | 1324 | 1105 | 845 | 810 | 856 | 806 | 757 | 642 | 264 | 522 | 458 | 463 | 401 | 190 | 399 | 235 | 337 | 274 | 235 | 191 | 150 |  | 238 |  |
| Crypto | 61844 | 50286 | 61377 | 57621 | 47611 | 47191 | 49714 | 49752 | 24807 | 25032 | 22075 | 24661 | 19611 | 10348 | 1666 | 1136 | 884 | 853 | 695 | 759 | 619 | 1037 | 461 | 539 | 1009 | 255 | 242 | 421 | 388 | 352 | 171 | 178 | 161 | 208 | 112 |  | 152 |  |
| RayTrace | 500307 | 153030 | 156508 | 132236 | 99529 | 99233 | 107742 | 109370 | 38183 | 35706 | 34483 | 37961 | 7770 | 2279 | 2363 | 2352 | 1868 | 2125 | 1475 | 1264 | 1083 | 804 | 648 | 651 | 912 | 742 | 664 | 615 | 466 | 418 | 363 | 250 | 329 | 343 | 316 |  | 337 |  |
| EarleyBoyer | 92912 | 115125 | 83831 | 67772 | 93685 | 93308 | 112241 | 105686 | 51904 | 48276 | 45879 | 27480 | 30727 | 1366 | 4377 | 3086 | 2524 | 2379 | 2150 | 1677 | 1748 | 1883 | 1027 | 1197 | 817 | 837 | 784 | 375 |  | 563 | 673 | 377 | 519 | 439 | 360 |  | 370 |  |
| RegExp | 60216 | 16033 | 20406 | 17620 | 14775 | 14775 | 15410 | 15228 | 11127 | 11183 | 11149 | 2310 | 2560 | 934 | 720 | 449 | 369 | 402 | 281 | 281 | 286 | 134 | 3886 | 229 | 188 | 253 | 266 | 87 |  | 227 | 293 | 259 | 134 | 58 | 331 |  | 495 |  |
| Splay | 116402 | 24504 | 41063 | 40191 | 40721 | 38733 | 20333 | 21237 | 26656 | 15826 | 13320 | 23559 | 1657 | 5892 | 3423 | 4404 | 3644 | 3227 | 1997 | 1783 | 2092 | 2123 | 2437 | 1661 | 1120 | 1078 | 1066 | 359 |  | 1482 | 1108 | 756 | 1001 | 821 | 469 |  | 602 |  |
| NavierStokes | 51147 | 49170 | 40216 | 45024 | 46152 | 46208 | 45810 | 45718 | 27157 | 26807 | 27049 | 30775 | 37063 | 23150 | 2273 | 2312 | 1842 | 1453 | 1234 | 1236 | 1184 | 1477 | 578 | 912 | 1197 | 622 | 623 | 1167 |  | 1052 | 266 | 385 | 313 | 483 | 189 |  | 130 |  |
| Score | 106926 | 58073 | 57148 | 53267 | 52170 | 50926 | 50169 | 49660 | 24344 | 22110 | 21119 | 20202 | 13384 | 4081 | 1919 | 1646 | 1280 | 1246 | 1022 | 960 | 911 | 858 | 778 | 669 | 655 | 500 | 478 | 302 |  | 460 | 369 | 304 | 294 | 272 | 229 |  | 268 |  |
| Score/MB | 6702 | 799 | 647 | 343 | 534 | 403 | 951 | 969 | 518 | 565 | 417 | 365 | 72 |  | 53 | 284 | 770 | 88 | 39 | 641 | 137 | 60 | 65 |  | 195 | 130 | 142 | 60 |  | 27 | 23 | 118 | 5 | 7 | 3 |  |  |  |
| Time(s) | 20 | 20 | 20 | 20 | 20 | 20 | 20 | 20 | 20 | 20 | 20 | 21 | 22 | 33 | 29 | 33 | 37 | 38 | 43 | 44 | 44 | 55 | 46 | 53 | 54 | 65 | 64 | 120 | 26 | 67 | 88 | 92 | 104 | 128 | 121 | 20 | 119 |  |
### macos-arm64
| Engine | v8 | bare | lo | JavaScriptCore | deno | bun | node | lumen | ladybird | spidermonkey | mozjs | spiderfire | graaljs | jjs | quickjs | hermes | primjs | quickjs-ng | llrt | rquickjs | txiki.js | njs | duktape | quickjs-emscripten | kiesel | mujs | goja | boa | xst | JerryScript | jint | dune | es5 | ringo | bento | ant |
| --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- |
| Version | 16.2.69 |  |  |  | 2.9.9 | 1.5.1 | 27.0.0.alpha | 0.1.8.28fc1a3 |  | 147.0 |  |  | 25.6.5.1 |  | 2026.06.04 | 0.12.0 |  | 0.18.0 | 0.10.0.beta |  | 24.12.0 | 1.0.3 | 2.99.99 |  | 0.5.0.dev | 1.3.8 |  | 0.22.0 | 17.9.3 | 3.0.0 |  | 0.12.1 | 0.1.1 25424eb | 4.1.0 |  | ant.[options] [target [target2 [target3] ...]]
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
| Total size | 27.7M | 45.7M | 30.1M | 79.2M | 80.1M | 133.5M | 108.3M | 9.5M | 11M | 134.9M | 29.8M | 40M | 176.1M | 0 | 2M | 13.9M | 1.5M | 1.2M | 13M | 1.3M | 3.4M | 2.1M | 431.4K | 0 | 16.1M | 395.5K | 15M | 28.6M | 1.5M | 482.8K | 75.4M | 58.5M | 2M | 0 | 50.5M | 0.2K |
| Exe size | 27.7M | 45.7M | 30.1M | 737.1K | 80.1M | 133.5M | 108.3M | 9.5M | 11M | 67.5M | 29.8M | 40M | 91.8K | 0 | 2M | 7M | 1.5M | 1.2M | 13M | 1.3M | 3.4M | 1.6M | 431.4K | 0 | 16.1M | 395.5K | 15M | 28.6M | 1.5M | 482.8K | 75.4M | 58.5M | 2M | 0 | 50.5M | 0.2K |
| Dll size | 0 | 0 | 0 | 78.5M | 0 | 0 | 0 | 0 | 0 | 67.5M | 0 | 0 | 176M | 0 | 0 | 7M | 0 | 0 | 0 | 0 | 0 | 560.6K | 0 | 0 | 0 | 0 | 0 | 0 | 0 | 0 | 0 | 0 | 0 | 0 | 0 | 0 |
| Richards | 42285 | 42465 | 38663 | 35736 | 48251 | 36848 | 47245 | 13196 | 26388 | 14474 | 15713 | 12236 | 29361 | 15911 | 1101 | 1056 | 976 | 1010 | 857 | 1003 | 1033 | 668 | 532 | 496 | 463 | 268 | 337 | 233 | 86 | 187 | 126 |  | 259 | 150 | 167 |  |
| DeltaBlue | 118649 | 95970 | 108149 | 49463 | 74436 | 39896 | 72743 | 2089 | 33357 | 17283 | 17726 | 8913 | 15729 | 694 | 1081 | 908 | 1128 | 856 | 914 | 959 | 862 | 732 | 544 | 578 | 346 | 438 | 404 | 250 | 154 | 235 | 148 |  | 337 | 191 | 187 |  |
| Crypto | 55846 | 57797 | 60169 | 48548 | 38302 | 46550 | 48732 | 30588 | 25948 | 24622 | 26328 | 20378 | 28746 | 6995 | 967 | 1149 | 1590 | 669 | 734 | 831 | 937 | 1076 | 1268 | 518 | 517 | 228 | 205 | 309 | 299 | 242 | 116 |  | 207 | 128 | 147 |  |
| RayTrace | 138008 | 108038 | 115660 | 114920 | 72593 | 87541 | 73259 | 221479 | 52487 | 48543 | 48765 | 38885 | 2951 | 903 | 2124 | 2004 | 1436 | 1782 | 2040 | 1385 | 1374 | 968 | 1064 | 770 | 595 | 753 | 451 | 497 | 513 | 306 | 348 |  | 540 | 665 | 289 |  |
| EarleyBoyer | 106770 | 98710 | 96585 | 71040 | 70464 | 48442 | 66677 | 43635 | 34871 | 46284 | 48296 | 44074 | 27267 | 1038 | 2769 | 3989 | 1251 | 2760 | 2265 | 1991 | 2260 | 2381 | 1107 | 1281 | 883 | 852 | 863 | 629 | 334 |  | 376 |  | 733 | 630 | 410 |  |
| RegExp | 14141 | 16060 | 13520 | 13533 | 12845 | 12703 | 10899 | 62129 | 3225 | 11183 | 11637 | 8947 | 1773 | 562 | 432 | 555 | 261 | 361 | 361 | 268 | 246 | 169 | 246 | 223 | 274 | 243 | 340 | 80 | 223 |  | 185 |  | 491 | 573 | 110 |  |
| Splay | 22402 | 28872 | 24245 | 47226 | 34626 | 22948 | 10781 | 16160 | 24390 | 25890 | 18034 | 8907 | 1561 | 1750 | 4319 | 2768 | 4018 | 3570 | 3203 | 2828 | 1986 | 1506 | 1889 | 1701 | 1903 | 1279 | 1391 | 1088 | 292 |  | 565 |  | 984 | 953 | 1018 |  |
| NavierStokes | 37026 | 33848 | 32583 | 37026 | 31367 | 32781 | 17180 | 21116 | 27130 | 18458 | 18992 | 19421 | 21158 | 5463 | 2157 | 1395 | 3764 | 2199 | 1125 | 1293 | 1607 | 1806 | 1475 | 856 | 1288 | 513 | 335 | 542 | 768 |  | 183 |  | 468 | 199 | 236 |  |
| Score | 51361 | 50058 | 48380 | 44920 | 42072 | 35923 | 33669 | 25391 | 23377 | 22836 | 22632 | 16646 | 9431 | 2107 | 1512 | 1444 | 1370 | 1298 | 1168 | 1101 | 1093 | 930 | 859 | 683 | 643 | 478 | 451 | 358 | 276 |  | 220 |  | 448 | 337 | 248 |  |
| Score/MB | 1856 | 1095 | 1607 | 567 | 525 | 269 | 310 | 2667 | 2125 | 169 | 760 | 416 | 53 |  | 741 | 103 | 910 | 1086 | 89 | 832 | 325 | 439 | 2039 |  | 39 | 1237 | 30 | 12 | 179 |  | 2 |  | 219 |  | 4 |  |
| Time(s) | 20 | 20 | 20 | 20 | 20 | 20 | 20 | 23 | 20 | 20 | 20 | 20 | 22 | 39 | 35 | 33 | 43 | 38 | 41 | 43 | 41 | 53 | 47 | 53 | 53 | 68 | 75 | 97 | 109 | 35 | 131 | 20 | 67 | 95 | 120 |  |
### windows
| Engine | lumen | v8 | JavaScriptCore | deno | node | bare | lo | bun | ChakraCore | spidermonkey | spiderfire | graaljs | ant | quickjs | hermes | quickjs-ng | llrt | rquickjs | txiki.js | duktape | mujs | xst | boa | quickjs-emscripten | kiesel | goja | es5 | jint | dune | bento |
| --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- |
| Version | 0.1.8.28fc1a3 | 16.2.69 |  | 2.9.9 | 27.0.0.alpha |  |  | 1.5.1 | 1.11.24.0 | 147.0 |  | 25.6.5.1 | 18.0.41a64890.0 | 2026.06.04 | 0.12.0 | 0.18.0 | 0.10.0.beta |  | 24.12.0 | 2.7.0 | 1.3.8 |  | 0.22.0 |  | 0.5.0.dev |  | 0.1.1 25424eb |  | 0.12.1 |  |
| Total size | 19.1M | 65.8M | 144.4M | 127.8M | 115M | 67.6M | 51.1M | 163.4M | 15.8M | 54M | 81.5M | 190.6M | 51.3M | 10.2M | 116.3M | 6.6M | 47.2M | 9.3M | 42.1M | 8.2M | 8.3M | 6.6M | 52.4M | 0 | 31.4M | 22.9M | 15.7M | 99.6M | 96.3M | 60.2M |
| Exe size | 9.7M | 33M | 629K | 96.4M | 98.5M | 47.1M | 29.6M | 155.5M | 334K | 34.8M | 42.6M | 380.5K | 14.9M | 2.3M | 3M | 1.3M | 15.6M | 1.4M | 4.1M | 329.5K | 400.5K | 1.3M | 33.5M | 0 | 22.9M | 15.7M | 2.4M | 68.8M | 63.1M | 53M |
| Dll size | 9.4M | 32.9M | 143.7M | 31.4M | 16.5M | 20.5M | 21.5M | 7.9M | 15.5M | 19.2M | 38.8M | 190.3M | 36.4M | 8M | 113.2M | 5.3M | 31.5M | 7.9M | 38M | 7.9M | 7.9M | 5.3M | 18.9M | 0 | 8.5M | 7.2M | 13.2M | 30.7M | 33.2M | 7.2M |
| Richards | 126286 | 60490 | 50902 | 46387 | 45229 | 43552 | 46496 | 46510 | 31595 | 17146 | 17633 | 47141 | 3633 | 1287 | 922 | 745 | 561 | 687 | 479 | 287 | 316 |  |  | 519 | 284 | 283 | 219 | 108 |  | 239 |
| DeltaBlue | 127899 | 117108 | 62217 | 94297 | 95732 | 96784 | 100241 | 49112 | 34157 | 17144 | 15967 | 36907 | 3728 | 1101 | 785 | 711 | 525 | 586 | 439 | 342 | 451 |  |  | 518 | 213 | 319 | 278 | 117 |  | 230 |
| Crypto | 58993 | 46338 | 56916 | 46921 | 45558 | 49188 | 49392 | 51263 | 41023 | 24687 | 21761 | 22410 | 10395 | 1365 | 885 | 893 | 538 | 541 | 499 | 381 | 228 |  |  | 545 | 333 | 160 | 187 | 94 |  | 180 |
| RayTrace | 524208 | 150662 | 134678 | 93461 | 97309 | 100787 | 110628 | 116622 | 59273 | 38553 | 32199 | 6834 | 2399 | 2375 | 1327 | 1481 | 1489 | 1027 | 775 | 660 | 638 |  |  | 650 | 375 | 306 | 377 | 279 |  | 343 |
| EarleyBoyer | 55411 | 112526 | 75401 | 96310 | 93679 | 105358 | 111318 | 55953 | 52313 | 51233 | 45616 | 40975 | 7715 | 3201 | 2874 | 2258 | 1679 | 1305 | 1325 | 706 | 713 |  |  | 1203 | 559 | 613 | 510 | 310 |  | 523 |
| RegExp | 54513 | 15653 | 16745 | 14260 | 14001 | 14456 | 13855 | 17764 | 11831 | 11410 | 11012 | 2185 | 4071 | 575 | 493 | 441 | 396 | 224 | 244 | 148 | 257 |  |  | 228 | 196 | 288 | 342 | 330 |  | 131 |
| Splay | 114332 | 22940 | 33311 | 34821 | 35057 | 23176 | 14000 | 41306 | 30144 | 26729 | 14978 | 1650 | 6570 | 4865 | 2643 | 3439 | 2318 | 1450 | 1548 | 860 | 634 |  |  | 1644 | 1350 | 1080 | 696 | 527 |  | 1036 |
| NavierStokes | 51643 | 48874 | 44476 | 45958 | 45912 | 45410 | 45559 | 44372 | 42697 | 27049 | 27076 | 22341 | 16867 | 2799 | 1158 | 1035 | 1220 | 725 | 824 | 1287 | 596 |  |  | 940 | 1123 | 261 | 369 | 150 |  | 346 |
| Score | 98566 | 56068 | 50950 | 50479 | 50230 | 49048 | 47300 | 47258 | 34676 | 24216 | 21160 | 13123 | 5738 | 1810 | 1177 | 1120 | 903 | 715 | 654 | 481 | 441 |  |  | 669 | 434 | 349 | 343 | 201 |  | 309 |
| Score/MB | 5153 | 851 | 352 | 394 | 436 | 725 | 926 | 289 | 2190 | 448 | 259 | 68 | 111 | 177 | 10 | 169 | 19 | 77 | 15 | 58 | 53 |  |  |  | 13 | 15 | 21 | 2 |  | 5 |
| Time(s) | 20 | 20 | 20 | 20 | 20 | 20 | 20 | 20 | 20 | 20 | 20 | 22 | 21 | 30 | 37 | 38 | 44 | 55 | 54 | 66 | 69 | 108 |  | 53 | 70 | 93 | 81 | 141 | 20 | 100 |
