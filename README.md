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
| lumen | <img src="https://cdn.jsdelivr.net/gh/devicons/devicon/icons/rust/rust-original.svg" width="20" style="vertical-align: middle;"/> | [lumen](https://github.com/lucid-softworks/lumen) | 83174<br>12.4M<br>6699/M | ✅unix<br>✅macArm<br>✅windows | A from-scratch JavaScript engine in Rust — std only, zero deps, 100% test262 (53,376/53,376) |
| JavaScriptCore | <img src="https://cdn.jsdelivr.net/gh/devicons/devicon/icons/cplusplus/cplusplus-original.svg" width="20" style="vertical-align: middle;"/> | [JavaScriptCore](https://github.com/WebKit/webkit/tree/main/Source/JavaScriptCore)<br><br>[jsc-build](https://github.com/ahaoboy/jsc-build) | 43186<br>88.3M<br>489/M | ✅unix<br>✅macArm<br>✅windows | JavaScriptCore is the built-in JavaScript engine for WebKit, which implements ECMAScript as in ECMA-262 specification |
| v8 | <img src="https://cdn.jsdelivr.net/gh/devicons/devicon/icons/cplusplus/cplusplus-original.svg" width="20" style="vertical-align: middle;"/> | [v8.dev](https://v8.dev)<br><br>[v8-build](https://github.com/ahaoboy/v8-build) | 41422<br>72.7M<br>569/M | ✅unix<br>✅macArm<br>✅windows | V8 is Google’s open source high-performance JavaScript and WebAssembly engine |
| bun | <img src="https://cdn.jsdelivr.net/gh/devicons/devicon/icons/rust/rust-original.svg" width="20" style="vertical-align: middle;"/> | [bun](https://github.com/oven-sh/bun)<br><br>[setup-bun](https://github.com/oven-sh/setup-bun) | 40206<br>155.7M<br>258/M | ✅unix<br>✅macArm<br>✅windows | Incredibly fast JavaScript runtime, bundler, test runner, and package manager – all in one |
| deno | <img src="https://cdn.jsdelivr.net/gh/devicons/devicon/icons/rust/rust-original.svg" width="20" style="vertical-align: middle;"/> | [deno](https://github.com/denoland/deno)<br><br>[setup-deno](https://github.com/denoland/setup-deno) | 38660<br>97.7M<br>395/M | ✅unix<br>✅macArm<br>✅windows | A modern runtime for JavaScript and TypeScript |
| lo | <img src="https://cdn.jsdelivr.net/gh/devicons/devicon/icons/cplusplus/cplusplus-original.svg" width="20" style="vertical-align: middle;"/> | [lo](https://github.com/just-js/lo)<br><br>[lo-build](https://github.com/ahaoboy/lo-build) | 38048<br>52.7M<br>721/M | ✅unix<br>✅macArm<br>✅windows | it's JavaScript Jim, but not as we know it |
| node | <img src="https://cdn.jsdelivr.net/gh/devicons/devicon/icons/cplusplus/cplusplus-original.svg" width="20" style="vertical-align: middle;"/> | [node](https://github.com/nodejs/node)<br><br>[setup-node](https://github.com/actions/setup-node) | 38029<br>126.1M<br>301/M | ✅unix<br>✅macArm<br>✅windows | Node.js JavaScript runtime |
| bare | <img src="https://cdn.jsdelivr.net/gh/devicons/devicon/icons/c/c-original.svg" width="20" style="vertical-align: middle;"/> | [bare](https://github.com/holepunchto/bare)<br><br>[bare-build](https://github.com/ahaoboy/bare-build) | 37715<br>51.2M<br>736/M | ✅unix<br>✅macArm<br>✅windows | Small and modular JavaScript runtime for desktop and mobile |
| spidermonkey | <img src="https://cdn.jsdelivr.net/gh/devicons/devicon/icons/cplusplus/cplusplus-original.svg" width="20" style="vertical-align: middle;"/> | [spidermonkey.dev](https://spidermonkey.dev)<br><br>[spidermonkey-build](https://github.com/ahaoboy/spidermonkey-build) | 18608<br>46.9M<br>396/M | ✅unix<br>✅macArm<br>✅windows | SpiderMonkey is Mozilla’s JavaScript and WebAssembly Engine, used in Firefox |
| mozjs | <img src="https://cdn.jsdelivr.net/gh/devicons/devicon/icons/rust/rust-original.svg" width="20" style="vertical-align: middle;"/> | [mozjs](https://github.com/servo/mozjs)<br><br>[mozjs-cli](https://github.com/ahaoboy/mozjs-cli) | 16504<br>39.1M<br>421/M | ✅unix<br>✅macArm<br>❌windows | Rust bindings to SpiderMonkey |
| spiderfire | <img src="https://cdn.jsdelivr.net/gh/devicons/devicon/icons/rust/rust-original.svg" width="20" style="vertical-align: middle;"/> | [spiderfire](https://github.com/Redfire75369/spiderfire)<br><br>[spiderfire-build](https://github.com/ahaoboy/spiderfire-build) | 16245<br>50.6M<br>321/M | ✅unix<br>✅macArm<br>✅windows | JavaScript Runtime built with Mozilla's SpiderMonkey Engine |
| ladybird | <img src="https://cdn.jsdelivr.net/gh/devicons/devicon/icons/cplusplus/cplusplus-original.svg" width="20" style="vertical-align: middle;"/> | [ladybird](https://github.com/LadybirdBrowser/ladybird)<br><br>[ladybird-js-build](https://github.com/ahaoboy/ladybird-js-build) | 16118<br>55.3M<br>291/M | ✅unix<br>✅macArm<br>❌windows | Truly independent web browser |
| graaljs | <img src="https://cdn.jsdelivr.net/gh/devicons/devicon/icons/cplusplus/cplusplus-original.svg" width="20" style="vertical-align: middle;"/> | [graaljs](https://github.com/oracle/graaljs) | 8367<br>184.4M<br>45/M | ✅unix<br>✅macArm<br>✅windows | A ECMAScript 2023 compliant JavaScript implementation built on GraalVM. With polyglot language interoperability support. Running Node.js applications! |
| jjs | <img src="https://cdn.jsdelivr.net/gh/devicons/devicon/icons/java/java-original.svg" width="20" style="vertical-align: middle;"/> | [nashorn](https://github.com/openjdk/nashorn) | 1883<br>0<br>0/M | ✅unix<br>✅macArm<br>❌windows | Nashorn engine is an open source implementation of the ECMAScript Edition 5.1 Language Specification |
| hermes | <img src="https://cdn.jsdelivr.net/gh/devicons/devicon/icons/cplusplus/cplusplus-original.svg" width="20" style="vertical-align: middle;"/> | [hermes](https://github.com/facebook/hermes) | 1716<br>36M<br>47/M | ✅unix<br>✅macArm<br>✅windows | A JavaScript engine optimized for running React Native |
| quickjs | <img src="https://cdn.jsdelivr.net/gh/devicons/devicon/icons/c/c-original.svg" width="20" style="vertical-align: middle;"/> | [quickjs](https://github.com/bellard/quickjs)<br><br>[quickjs-build](https://github.com/ahaoboy/quickjs-build) | 1577<br>5.8M<br>272/M | ✅unix<br>✅macArm<br>✅windows | QuickJS is a small and embeddable Javascript engine. It supports the ES2023 specification including modules, asynchronous generators, proxies and BigInt. |
| llrt | <img src="https://cdn.jsdelivr.net/gh/devicons/devicon/icons/rust/rust-original.svg" width="20" style="vertical-align: middle;"/> | [llrt](https://github.com/awslabs/llrt) | 1181<br>14.1M<br>83/M | ✅unix<br>✅macArm<br>✅windows | LLRT (Low Latency Runtime) is a lightweight JavaScript runtime |
| txiki.js | <img src="https://cdn.jsdelivr.net/gh/devicons/devicon/icons/c/c-original.svg" width="20" style="vertical-align: middle;"/> | [txiki.js](https://github.com/saghul/txiki.js)<br><br>[txiki.js-build](https://github.com/ahaoboy/txiki.js-build) | 978<br>26.1M<br>37/M | ✅unix<br>✅macArm<br>✅windows | A tiny JavaScript runtime |
| rquickjs | <img src="https://cdn.jsdelivr.net/gh/devicons/devicon/icons/rust/rust-original.svg" width="20" style="vertical-align: middle;"/> | [rquickjs](https://github.com/DelSkayn/rquickjs)<br><br>[rquickjs-cli](https://github.com/ahaoboy/rquickjs-cli) | 852<br>1.5M<br>569/M | ✅unix<br>✅macArm<br>✅windows | High level bindings to the quickjs javascript engine |
| primjs | <img src="https://cdn.jsdelivr.net/gh/devicons/devicon/icons/cplusplus/cplusplus-original.svg" width="20" style="vertical-align: middle;"/> | [primjs](https://github.com/lynx-family/primjs)<br><br>[primjs-build](https://github.com/ahaoboy/primjs-build) | 843<br>6.6M<br>127/M | ✅unix<br>✅macArm<br>❌windows | JavaScript Engine Optimized for Lynx |
| njs | <img src="https://cdn.jsdelivr.net/gh/devicons/devicon/icons/c/c-original.svg" width="20" style="vertical-align: middle;"/> | [njs](https://github.com/nginx/njs)<br><br>[njs-build](https://github.com/ahaoboy/njs-build) | 761<br>14.1M<br>53/M | ✅unix<br>✅macArm<br>❌windows | A subset of JavaScript language to use in nginx |
| quickjs-ng | <img src="https://cdn.jsdelivr.net/gh/devicons/devicon/icons/c/c-original.svg" width="20" style="vertical-align: middle;"/> | [quickjs](https://github.com/quickjs-ng/quickjs) | 732<br>1.8M<br>412/M | ✅unix<br>✅macArm<br>✅windows | QuickJS, the Next Generation: a mighty JavaScript engine |
| ChakraCore | <img src="https://cdn.jsdelivr.net/gh/devicons/devicon/icons/cplusplus/cplusplus-original.svg" width="20" style="vertical-align: middle;"/> | [ChakraCore](https://github.com/chakra-core/ChakraCore)<br><br>[ChakraCore-build](https://github.com/ahaoboy/ChakraCore-build) | 624<br>11.9M<br>52/M | ✅unix<br>❌macArm<br>✅windows | ChakraCore is an open source Javascript engine with a C API |
| quickjs-emscripten | <img src="https://cdn.jsdelivr.net/gh/devicons/devicon/icons/typescript/typescript-original.svg" width="20" style="vertical-align: middle;"/> | [quickjs-emscripten](https://github.com/justjake/quickjs-emscripten)<br><br>[quickjs-emscripten-cli](https://github.com/ahaoboy/quickjs-emscripten-cli) | 594<br>0<br>0/M | ✅unix<br>✅macArm<br>✅windows | Safely execute untrusted Javascript in your Javascript, and execute synchronous code that uses async functions |
| duktape | <img src="https://cdn.jsdelivr.net/gh/devicons/devicon/icons/c/c-original.svg" width="20" style="vertical-align: middle;"/> | [duktape](https://github.com/svaarala/duktape)<br><br>[duktape-build](https://github.com/ahaoboy/duktape-build) | 589<br>3.3M<br>176/M | ✅unix<br>✅macArm<br>✅windows | embeddable Javascript engine with a focus on portability and compact footprint |
| mujs-one | <img src="https://cdn.jsdelivr.net/gh/devicons/devicon/icons/rust/rust-original.svg" width="20" style="vertical-align: middle;"/> | [mujs-one](https://github.com/ahaoboy/mujs-one) | 441<br>3.8M<br>114/M | ✅unix<br>❌macArm<br>❌windows | mujs by c2rust |
| mujs | <img src="https://cdn.jsdelivr.net/gh/devicons/devicon/icons/c/c-original.svg" width="20" style="vertical-align: middle;"/> | [mujs](https://github.com/ccxvii/mujs)<br><br>[mujs-build](https://github.com/ahaoboy/mujs-build) | 424<br>3.4M<br>126/M | ✅unix<br>✅macArm<br>✅windows | An embeddable Javascript interpreter in C |
| kiesel | <img src="https://cdn.jsdelivr.net/gh/devicons/devicon/icons/zig/zig-original.svg" width="20" style="vertical-align: middle;"/> | [kiesel](https://codeberg.org/kiesel-js/kiesel)<br><br>[kiesel-build](https://github.com/ahaoboy/kiesel-build) | 403<br>16.9M<br>23/M | ✅unix<br>✅macArm<br>✅windows | A JavaScript engine written in Zig https://kiesel.dev |
| ringo | <img src="https://cdn.jsdelivr.net/gh/devicons/devicon/icons/java/java-original.svg" width="20" style="vertical-align: middle;"/> | [ringojs](https://github.com/ringo/ringojs) | 323<br>0<br>0/M | ✅unix<br>✅macArm<br>❌windows | RingoJS is a JavaScript platform built on the JVM and optimized for server-side applications |
| bento | <img src="https://cdn.jsdelivr.net/gh/devicons/devicon/icons/go/go-original.svg" width="20" style="vertical-align: middle;"/> | [bento](https://github.com/tamnd/bento) | 291<br>52.4M<br>5/M | ✅unix<br>✅macArm<br>✅windows | A TypeScript runtime built in Go, a Bun alternative. Pure Go with zero cgo, so it ships as one static binary that cross-compiles everywhere |
| goja | <img src="https://cdn.jsdelivr.net/gh/devicons/devicon/icons/go/go-original.svg" width="20" style="vertical-align: middle;"/> | [goja](https://github.com/dop251/goja)<br><br>[goja-build](https://github.com/ahaoboy/goja-build) | 284<br>15.6M<br>18/M | ✅unix<br>✅macArm<br>✅windows | ECMAScript/JavaScript engine in pure Go |
| xst | <img src="https://cdn.jsdelivr.net/gh/devicons/devicon/icons/c/c-original.svg" width="20" style="vertical-align: middle;"/> | [moddable](https://github.com/Moddable-OpenSource/moddable) | 266<br>5M<br>53/M | ✅unix<br>✅macArm<br>❌windows | Tools for developers to create truly open IoT products using standard JavaScript on low cost microcontrollers |
| es5 | <img src="https://cdn.jsdelivr.net/gh/devicons/devicon/icons/rust/rust-original.svg" width="20" style="vertical-align: middle;"/> | [es5](https://github.com/ahaoboy/es5) | 255<br>2.6M<br>99/M | ✅unix<br>✅macArm<br>✅windows | A ES5 JavaScript engine written in Rust |
| boa | <img src="https://cdn.jsdelivr.net/gh/devicons/devicon/icons/rust/rust-original.svg" width="20" style="vertical-align: middle;"/> | [boa](https://github.com/boa-dev/boa) | 229<br>35.4M<br>6/M | ✅unix<br>✅macArm<br>❌windows | Boa is an embeddable and experimental Javascript engine written in Rust. Currently, it has support for some of the language. |
| jint | <img src="https://cdn.jsdelivr.net/gh/devicons/devicon/icons/csharp/csharp-original.svg" width="20" style="vertical-align: middle;"/> | [jint](https://github.com/sebastienros/jint)<br><br>[jint-cli](https://github.com/ahaoboy/jint-cli) | 202<br>74.8M<br>2/M | ✅unix<br>✅macArm<br>✅windows | Javascript Interpreter for .NET |
| JerryScript | <img src="https://cdn.jsdelivr.net/gh/devicons/devicon/icons/c/c-original.svg" width="20" style="vertical-align: middle;"/> | [jerryscript](https://github.com/jerryscript-project/jerryscript)<br><br>[jerryscript-build](https://github.com/ahaoboy/jerryscript-build) | 0<br>3.4M<br>0/M | ❌unix<br>❌macArm<br>❌windows | Ultra-lightweight JavaScript engine for the Internet of Things |
| nova | <img src="https://cdn.jsdelivr.net/gh/devicons/devicon/icons/rust/rust-original.svg" width="20" style="vertical-align: middle;"/> | [nova](https://github.com/trynova/nova) | 0<br>0<br>0/M | ❌unix<br>❌macArm<br>❌windows | Nova is a JavaScript and WebAssembly engine written in Rust |
| engine262 | <img src="https://cdn.jsdelivr.net/gh/devicons/devicon/icons/javascript/javascript-original.svg" width="20" style="vertical-align: middle;"/> | [engine262](https://github.com/engine262/engine262) | 0<br>0<br>0/M | ❌unix<br>❌macArm<br>❌windows | An implementation of ECMA-262 in JavaScript |
| dune | <img src="https://cdn.jsdelivr.net/gh/devicons/devicon/icons/rust/rust-original.svg" width="20" style="vertical-align: middle;"/> | [dune](https://github.com/aalykiot/dune) | 0<br>69.8M<br>0/M | ❌unix<br>❌macArm<br>❌windows | JavascriptA hobby runtime for JavaScript and TypeScript |
| rhino | <img src="https://cdn.jsdelivr.net/gh/devicons/devicon/icons/java/java-original.svg" width="20" style="vertical-align: middle;"/> | [rhino](https://github.com/mozilla/rhino)<br><br>[rhino-cli](https://github.com/ahaoboy/rhino-cli) | 0<br>0<br>0/M | ❌unix<br>❌macArm<br>❌windows | Rhino is an open-source implementation of JavaScript written entirely in Java |
| hako | <img src="https://cdn.jsdelivr.net/gh/devicons/devicon/icons/c/c-original.svg" width="20" style="vertical-align: middle;"/> | [hako](https://github.com/andrewmd5/hako)<br><br>[hako-cli](https://github.com/andrewmd5/hako-cli) | 0<br>0<br>0/M | ❌unix<br>❌macArm<br>❌windows | An embeddable, lightweight, secure, high-performance JavaScript engine |
| paserati | <img src="https://cdn.jsdelivr.net/gh/devicons/devicon/icons/go/go-original.svg" width="20" style="vertical-align: middle;"/> | [paserati](https://github.com/nooga/paserati) | 0<br>0<br>0/M | ❌unix<br>❌macArm<br>❌windows | TypeScript runtime implementation written in Go. **cough** |
| ant | <img src="https://cdn.jsdelivr.net/gh/devicons/devicon/icons/c/c-original.svg" width="20" style="vertical-align: middle;"/> | [ant](https://github.com/theMackabu/ant) | 0<br>11.3K<br>0/M | ❌unix<br>❌macArm<br>✅windows | javascript for 🐜's, a tiny runtime with big ambitions |

## bench
12/23/2026, 12:49:10 AM

### ubuntu
| Engine | lumen | JavaScriptCore | v8 | bun | deno | lo | node | bare | spidermonkey | mozjs | spiderfire | ladybird | graaljs | jjs | hermes | quickjs | llrt | txiki.js | rquickjs | primjs | njs | quickjs-ng | ChakraCore | quickjs-emscripten | duktape | mujs-one | mujs | ringo | xst | JerryScript | kiesel | bento | goja | es5 | boa | jint | dune | ant |
| --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- |
| Version | 0.1.11.7390048 |  | 16.2.0 | 1.5.1 | 2.9.10 |  | 27.0.0.alpha |  | 147.0 |  |  |  | 25.6.5.1 |  | 0.12.0 | 2026.06.04 | 0.10.0.beta | 24.12.0 |  |  | 1.0.3 | 0.18.0 | 1.13.0.0.beta |  | 2.99.99 |  | 1.3.8 | 4.1.0 | 17.9.3 | 3.0.0 | 0.5.0.dev |  |  | 0.1.1 25424eb | 0.22.0 |  | 0.12.1 | ant.[options] [target [target2 [target3] ...]]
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
| Total size | 12.4M | 88.3M | 72.7M | 155.7M | 97.7M | 52.7M | 126.1M | 51.2M | 46.9M | 39.1M | 50.6M | 55.3M | 184.4M | 0 | 36M | 5.8M | 14.1M | 26.1M | 1.5M | 6.6M | 14.1M | 1.8M | 11.9M | 0 | 3.3M | 3.8M | 3.4M | 0 | 5M | 3.4M | 16.9M | 52.4M | 15.6M | 2.6M | 35.4M | 74.8M | 69.8M | 11.3K |
| Exe size | 9.3M | 33.8M | 943.9K | 152.7M | 94.5M | 30.7M | 120.3M | 48.1M | 40.8M | 33.2M | 44.7M | 13.7M | 775.5K | 0 | 36M | 2.8M | 14.1M | 4.1M | 1.5M | 831.3K | 2.2M | 1.8M | 8.8M | 0 | 370.4K | 697.7K | 378.8K | 0 | 2M | 454.2K | 16.9M | 52.4M | 15.6M | 2.6M | 32.2M | 69M | 66.6M | 11.3K |
| Dll size | 3.2M | 54.5M | 71.8M | 3M | 3.2M | 22.1M | 5.8M | 3.2M | 6.1M | 5.9M | 5.9M | 41.6M | 183.7M | 0 | 0 | 3M | 0 | 22.1M | 0 | 5.8M | 12M | 0 | 3.2M | 0 | 3M | 3.2M | 3M | 0 | 3M | 3M | 0 | 0 | 0 | 0 | 3.2M | 5.8M | 3.2M | 0 |
| Richards | 102475 | 39545 | 38949 | 39319 | 33692 | 32485 | 34737 | 32326 | 11837 | 10824 | 11957 | 20546 | 36181 | 11787 | 1400 | 1127 | 821 | 793 | 781 | 676 | 566 | 420 | 227 | 386 | 335 | 270 | 251 | 175 | 83 | 287 | 250 | 259 | 210 | 167 | 168 | 108 |  |  |
| DeltaBlue | 101815 | 59843 | 96869 | 56518 | 77153 | 82476 | 73715 | 81272 | 13673 | 12834 | 13111 | 20378 | 18341 | 255 | 1157 | 952 | 783 | 806 | 707 | 666 | 554 | 447 | 196 | 511 | 372 | 387 | 346 | 216 | 158 | 293 | 213 | 243 | 256 | 242 | 157 | 127 |  |  |
| Crypto | 51404 | 47772 | 39856 | 45977 | 41835 | 42225 | 41024 | 41858 | 19769 | 18701 | 16344 | 18728 | 10977 | 5500 | 1687 | 1472 | 886 | 831 | 887 | 739 | 858 | 594 | 483 | 548 | 968 | 210 | 197 | 144 | 361 | 323 | 336 | 183 | 135 | 140 | 193 | 105 |  |  |
| RayTrace | 343059 | 108778 | 111146 | 94571 | 66155 | 83323 | 65933 | 80881 | 29718 | 27768 | 26122 | 28580 | 5678 | 1178 | 1711 | 1797 | 1627 | 1157 | 960 | 835 | 709 | 992 | 468 | 529 | 701 | 582 | 530 | 526 | 492 | 345 | 362 | 282 | 270 | 234 | 303 | 277 |  |  |
| EarleyBoyer | 76018 | 69752 | 77550 | 52460 | 60848 | 77707 | 57064 | 75475 | 36613 | 32118 | 32132 | 24690 | 21546 | 739 | 3853 | 2443 | 2085 | 1859 | 1403 | 1485 | 1705 | 1444 | 753 | 1064 | 692 | 715 | 635 | 570 | 305 |  | 478 | 493 | 514 | 362 | 372 | 309 |  |  |
| RegExp | 49144 | 15259 | 12497 | 14456 | 11285 | 11922 | 11296 | 11819 | 9173 | 8992 | 8667 | 2044 | 1154 | 556 | 619 | 499 | 375 | 271 | 186 | 273 | 118 | 266 | 2979 | 207 | 155 | 251 | 245 | 456 | 119 |  | 201 | 108 | 238 | 231 | 54 | 283 |  |  |
| Splay | 81304 | 26990 | 15475 | 27357 | 31146 | 15491 | 30176 | 15835 | 21000 | 12390 | 12264 | 17480 | 1684 | 4050 | 3291 | 3781 | 3146 | 1948 | 1615 | 1807 | 2157 | 2271 | 1797 | 1354 | 1385 | 1156 | 1411 | 937 | 316 |  | 1207 | 913 | 813 | 475 | 642 | 497 |  |  |
| NavierStokes | 40984 | 34246 | 34577 | 34064 | 32435 | 32467 | 32467 | 32583 | 21432 | 21327 | 21221 | 23035 | 13866 | 4892 | 2051 | 2921 | 1655 | 1387 | 1406 | 1253 | 1363 | 853 | 567 | 913 | 1150 | 546 | 521 | 170 | 939 |  | 925 | 328 | 219 | 341 | 387 | 163 |  |  |
| Score | 83174 | 43186 | 41422 | 40206 | 38660 | 38048 | 38029 | 37715 | 18608 | 16504 | 16245 | 16118 | 8367 | 1883 | 1716 | 1577 | 1181 | 978 | 852 | 843 | 761 | 732 | 624 | 594 | 589 | 441 | 424 | 323 | 266 |  | 403 | 291 | 284 | 255 | 229 | 202 |  |  |
| Score/MB | 6699 | 489 | 569 | 258 | 395 | 721 | 301 | 736 | 396 | 421 | 321 | 291 | 45 |  | 47 | 272 | 83 | 37 | 569 | 127 | 53 | 412 | 52 |  | 176 | 114 | 126 |  | 53 |  | 23 | 5 | 18 | 99 | 6 | 2 |  |  |
| Time(s) | 20 | 20 | 20 | 20 | 20 | 20 | 20 | 20 | 20 | 20 | 20 | 21 | 24 | 50 | 32 | 33 | 38 | 42 | 50 | 45 | 61 | 51 | 52 | 56 | 60 | 67 | 72 | 99 | 131 | 30 | 73 | 107 | 107 | 101 | 142 | 136 | 20 |  |
### macos-arm64
| Engine | JavaScriptCore | v8 | bare | deno | lo | node | bun | spidermonkey | lumen | ladybird | spiderfire | mozjs | graaljs | hermes | quickjs | quickjs-ng | llrt | txiki.js | rquickjs | primjs | njs | jjs | duktape | quickjs-emscripten | kiesel | mujs | es5 | xst | JerryScript | ringo | goja | boa | bento | jint | dune | ant |
| --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- |
| Version |  | 16.2.70 |  | 2.9.10 |  | 27.0.0.alpha | 1.5.1 | 147.0 | 0.1.11.7390048 |  |  |  | 25.6.5.1 | 0.12.0 | 2026.06.04 | 0.18.0 | 0.10.0.beta | 24.12.0 |  |  | 1.0.3 |  | 2.99.99 |  | 0.5.0.dev | 1.3.8 | 0.1.1 25424eb | 17.9.3 | 3.0.0 | 4.1.0 |  | 0.22.0 |  |  | 0.12.1 | ant.[options] [target [target2 [target3] ...]]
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
| Total size | 79.2M | 27.7M | 45.7M | 80.1M | 30.1M | 108.3M | 133.9M | 134.9M | 7.9M | 11M | 40M | 29.8M | 176.1M | 13.9M | 2M | 1.2M | 13M | 3.4M | 1.3M | 1.5M | 2.1M | 0 | 431.4K | 0 | 16.1M | 395.5K | 2M | 1.5M | 482.8K | 0 | 15M | 28.6M | 50.5M | 75.4M | 58.5M | 0.2K |
| Exe size | 737.1K | 27.7M | 45.7M | 80.1M | 30.1M | 108.3M | 133.9M | 67.5M | 7.9M | 11M | 40M | 29.8M | 91.8K | 7M | 2M | 1.2M | 13M | 3.4M | 1.3M | 1.5M | 1.6M | 0 | 431.4K | 0 | 16.1M | 395.5K | 2M | 1.5M | 482.8K | 0 | 15M | 28.6M | 50.5M | 75.4M | 58.5M | 0.2K |
| Dll size | 78.5M | 0 | 0 | 0 | 0 | 0 | 0 | 67.5M | 0 | 0 | 0 | 0 | 176M | 7M | 0 | 0 | 0 | 0 | 0 | 0 | 560.6K | 0 | 0 | 0 | 0 | 0 | 0 | 0 | 0 | 0 | 0 | 0 | 0 | 0 | 0 | 0 |
| Richards | 45042 | 40816 | 41053 | 50528 | 37515 | 32762 | 35535 | 14085 | 14569 | 16408 | 14117 | 12465 | 31521 | 1029 | 1036 | 1052 | 825 | 991 | 779 | 1031 | 681 | 159 | 393 | 522 | 333 | 277 | 224 | 96 | 213 | 189 | 281 | 212 | 192 | 140 |  |  |
| DeltaBlue | 68108 | 101504 | 104909 | 74006 | 76261 | 49192 | 46078 | 15326 | 1988 | 25508 | 15273 | 14447 | 20840 | 1016 | 1148 | 952 | 992 | 1012 | 897 | 1051 | 678 | 370 | 432 | 484 | 288 | 501 | 280 | 169 | 226 | 230 | 354 | 212 | 173 | 145 |  |  |
| Crypto | 69538 | 57587 | 61076 | 45517 | 56950 | 41135 | 45030 | 22067 | 26075 | 23572 | 19113 | 20728 | 31783 | 1115 | 1024 | 1144 | 777 | 943 | 801 | 1282 | 1040 | 2190 | 733 | 451 | 474 | 232 | 197 | 345 | 243 | 134 | 178 | 249 | 137 | 109 |  |  |
| RayTrace | 194321 | 142374 | 111812 | 85839 | 109962 | 72742 | 39441 | 47285 | 208085 | 51059 | 36223 | 37517 | 1367 | 2113 | 2182 | 2081 | 2007 | 1685 | 1207 | 1320 | 816 | 1290 | 762 | 692 | 451 | 769 | 548 | 560 | 310 | 683 | 330 | 361 | 277 | 296 |  |  |
| EarleyBoyer | 95832 | 105649 | 81803 | 85513 | 98190 | 71510 | 37565 | 55580 | 31025 | 32828 | 43750 | 38112 | 37223 | 4839 | 2648 | 2661 | 2712 | 2378 | 1951 | 1792 | 1936 | 1091 | 676 | 1270 | 598 | 832 | 693 | 367 |  | 671 | 592 | 423 | 409 | 326 |  |  |
| RegExp | 25820 | 17291 | 16044 | 13701 | 12962 | 10841 | 17711 | 11151 | 61096 | 2800 | 11229 | 11591 | 1524 | 586 | 412 | 382 | 400 | 241 | 264 | 189 | 183 | 693 | 206 | 227 | 227 | 266 | 484 | 285 |  | 595 | 294 | 78 | 97 | 188 |  |  |
| Splay | 49294 | 31896 | 24131 | 42294 | 23421 | 26330 | 33493 | 24447 | 9738 | 21823 | 15795 | 17627 | 2119 | 3273 | 4290 | 4099 | 3643 | 2102 | 2239 | 434 | 1641 | 1433 | 2203 | 1854 | 1548 | 737 | 888 | 545 |  | 932 | 735 | 912 | 911 | 504 |  |  |
| NavierStokes | 35284 | 36693 | 36915 | 31927 | 35171 | 26511 | 24413 | 19234 | 20841 | 25203 | 18790 | 17796 | 7376 | 1365 | 2073 | 2219 | 1319 | 1707 | 1180 | 2716 | 1649 | 380 | 1301 | 862 | 1090 | 531 | 443 | 943 |  | 179 | 278 | 505 | 246 | 161 |  |  |
| Score | 60454 | 54030 | 49209 | 46826 | 45627 | 35651 | 33489 | 22498 | 22268 | 19987 | 19598 | 19319 | 8422 | 1537 | 1501 | 1472 | 1267 | 1160 | 990 | 962 | 885 | 715 | 664 | 661 | 511 | 464 | 416 | 338 |  | 357 | 346 | 298 | 241 | 206 |  |  |
| Score/MB | 763 | 1952 | 1077 | 584 | 1516 | 329 | 250 | 166 | 2810 | 1816 | 489 | 649 | 47 | 110 | 736 | 1232 | 97 | 345 | 748 | 639 | 418 |  | 1576 |  | 31 | 1201 | 203 | 219 |  |  | 23 | 10 | 4 | 2 |  |  |
| Time(s) | 20 | 20 | 20 | 20 | 20 | 20 | 20 | 20 | 24 | 21 | 20 | 20 | 24 | 34 | 36 | 35 | 39 | 41 | 42 | 48 | 54 | 51 | 55 | 56 | 64 | 65 | 69 | 97 | 35 | 97 | 91 | 109 | 128 | 142 | 20 |  |
### windows
| Engine | lumen | v8 | bare | lo | node | deno | JavaScriptCore | bun | ChakraCore | spidermonkey | spiderfire | graaljs | ant | quickjs | hermes | quickjs-ng | llrt | rquickjs | txiki.js | duktape | mujs | xst | boa | quickjs-emscripten | kiesel | es5 | goja | jint | dune | bento |
| --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- |
| Version | 0.1.11.7390048 | 16.2.70 |  |  | 27.0.0.alpha | 2.9.10 |  | 1.5.1 | 1.11.24.0 | 147.0 |  | 25.6.5.1 | 18.0.41a64890.0 | 2026.06.04 | 0.12.0 | 0.18.0 | 0.10.0.beta |  | 24.12.0 | 2.7.0 | 1.3.8 |  | 0.22.0 |  | 0.5.0.dev | 0.1.1 25424eb |  |  | 0.12.1 |  |
| Total size | 17.9M | 65.8M | 67.6M | 49.1M | 115M | 127.9M | 154M | 163.9M | 15.8M | 54M | 81.5M | 190.6M | 51.3M | 10.2M | 90M | 6.6M | 47.2M | 9.3M | 40.7M | 8.2M | 8.3M | 6.6M | 52.4M | 0 | 31.4M | 15.7M | 22.9M | 99.6M | 96.3M | 60.2M |
| Exe size | 8.5M | 32.9M | 47.1M | 29.6M | 98.5M | 96.5M | 634.5K | 156M | 334K | 34.8M | 42.6M | 380.5K | 14.9M | 2.3M | 3M | 1.3M | 15.6M | 1.4M | 4.1M | 329.5K | 400.5K | 1.3M | 33.5M | 0 | 22.9M | 2.4M | 15.7M | 68.8M | 63.1M | 53M |
| Dll size | 9.4M | 32.9M | 20.5M | 19.5M | 16.5M | 31.4M | 153.4M | 7.9M | 15.5M | 19.2M | 38.8M | 190.3M | 36.4M | 8M | 87M | 5.3M | 31.5M | 7.9M | 36.7M | 7.9M | 7.9M | 5.3M | 18.9M | 0 | 8.5M | 13.2M | 7.2M | 30.7M | 33.2M | 7.2M |
| Richards | 106132 | 43418 | 38232 | 40403 | 38334 | 38066 | 39506 | 40244 | 24390 | 13281 | 13101 | 41523 | 3029 | 1069 | 828 | 665 | 495 | 597 | 477 | 229 | 248 |  |  | 527 | 249 | 219 | 240 | 125 |  | 228 |
| DeltaBlue | 109088 | 104354 | 87454 | 87150 | 74475 | 78601 | 46329 | 44610 | 27789 | 14751 | 14658 | 22293 | 3032 | 961 | 687 | 692 | 427 | 527 | 414 | 277 | 354 |  |  | 548 | 185 | 273 | 280 | 145 |  | 224 |
| Crypto | 52397 | 42162 | 46409 | 48065 | 40332 | 44584 | 49129 | 47885 | 34013 | 21379 | 18132 | 18905 | 9230 | 1300 | 954 | 892 | 471 | 475 | 499 | 335 | 183 |  |  | 523 | 315 | 168 | 144 | 107 |  | 194 |
| RayTrace | 206827 | 123208 | 93313 | 102414 | 81473 | 73851 | 109261 | 85395 | 52835 | 33965 | 31640 | 4405 | 1967 | 1929 | 1097 | 1266 | 1167 | 882 | 715 | 484 | 455 |  |  | 579 | 327 | 338 | 284 | 305 |  | 295 |
| EarleyBoyer | 49077 | 90029 | 89465 | 94196 | 65282 | 64209 | 68475 | 40326 | 43765 | 38897 | 36003 | 24941 | 5862 | 2499 | 2434 | 1852 | 1434 | 1141 | 1161 | 531 | 573 |  |  | 1152 | 484 | 493 | 540 | 339 |  | 452 |
| RegExp | 49102 | 11682 | 11331 | 10648 | 10574 | 10435 | 12872 | 13378 | 10605 | 9246 | 8983 | 1616 | 3301 | 503 | 421 | 372 | 336 | 197 | 203 | 109 | 225 |  |  | 226 | 176 | 327 | 242 | 359 |  | 112 |
| Splay | 92232 | 16104 | 16097 | 11778 | 25930 | 26093 | 21677 | 24455 | 21505 | 18319 | 12723 | 1860 | 5020 | 3777 | 2267 | 2763 | 2247 | 1320 | 1312 | 983 | 1068 |  |  | 1454 | 1054 | 670 | 848 | 373 |  | 850 |
| NavierStokes | 43333 | 44772 | 42654 | 43647 | 40810 | 37877 | 32287 | 32106 | 39396 | 23447 | 24117 | 23478 | 15285 | 2610 | 1179 | 1094 | 1236 | 695 | 814 | 1269 | 517 |  |  | 880 | 1075 | 360 | 231 | 182 |  | 364 |
| Score | 76785 | 45336 | 42210 | 41582 | 40224 | 39977 | 39611 | 36441 | 28843 | 19622 | 17982 | 10388 | 4723 | 1542 | 1063 | 1010 | 793 | 637 | 604 | 406 | 389 |  |  | 643 | 382 | 327 | 303 | 217 |  | 287 |
| Score/MB | 4278 | 689 | 624 | 847 | 349 | 312 | 257 | 222 | 1822 | 363 | 220 | 54 | 92 | 150 | 11 | 152 | 16 | 68 | 14 | 49 | 46 |  |  |  | 12 | 20 | 13 | 2 |  | 4 |
| Time(s) | 20 | 20 | 20 | 20 | 20 | 20 | 20 | 20 | 20 | 20 | 20 | 22 | 22 | 33 | 40 | 40 | 46 | 59 | 58 | 82 | 80 | 137 |  | 55 | 76 | 86 | 102 | 126 | 20 | 104 |
