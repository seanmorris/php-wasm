# php-wasm

Changes

## v0.2.1

* `WITH_PDO_PGLITE` now defaults to `dynamic` on PHP 8.1 and newer, like the other optional extensions. A custom build whose settings file does not name it now produces the `php<version>-pdo-pglite.so` side module, loaded through the `pdo-pglite` package, where it used to compile the driver into PHP. Set `WITH_PDO_PGLITE=1` to keep the driver compiled in. Until now the demo's default profile requested a side module that a default build never produced, and every CGI request returned a 500.
* Fixed the runtime failing to start when an `EM_ASYNC_JS` import is called from a function that uses `setjmp`. Such a call goes through an `invoke_*` wrapper that needs the import's address, and Emscripten's dynamic linker could not find it under its `__asyncjs__` name. Optimised builds hit this through waitline's `readline()`. The builder's Emscripten patch now resolves it, so rebuild the builder image (`make image`).

* Fixed a crash when PHP suspended while compiling. A user error handler that awaited JavaScript or switched Fibers on a compile-time deprecation ended the runtime with `RuntimeError: unreachable`, because the build had removed Asyncify's instrumentation from PHP's compiler. The compiler is instrumented again.

* Fixed PHP itself being compiled without optimisation. Since the build began removing `-O2` from PHP's compile flags in June 2024, the engine, the SAPIs and the statically built extensions were compiled at `-O0`, and link-time optimisation skipped every function. PHP's sources now get `-O${OPTIMIZE}`, as the link already did. In a PHP 8.3 Node test build, interpreter micro-benchmarks ran 1.6 to 2.1 times faster and the main module was 19% smaller before compression. PHP's compiler, `zend_compile.c`, stays unoptimised by default: optimised, deeply nested code exhausted the JavaScript engine's stack about a third sooner. `PHP_COMPILER_CFLAGS=` optimises it as well.

* Fixed the shared demo's Backup and Restore actions by loading the runtime's native support libraries. Filesystem errors now show their message instead of `{}`.

* Added a PHP cURL example to the embedded demo. It loads the optional curl module for that example in dynamic and shared builds, requests a same-origin fixture, and keeps the module choice in shared links.

* Fixed extension compatibility values such as `WITH_FILEINFO=1` when supplied on the Make command line or through `make -e`. GD's `1` alias now selects `dynamic`, and codec aliases are normalized before GD selects their dependencies.

* Added SDL joystick and game-controller rumble APIs, including trigger motors where the browser supports them. The patched SDL port selects the advertised browser effect, preserves both motor pairs, refreshes active effects, and stops them on expiration and cleanup. PHP bindings validate motor strengths and uint32 durations, including decimal-string durations on wasm32. Coverage uses simulated gamepads; physical controller support still depends on the browser and device.

* Fixed `glUseProgram` costing about 70 microseconds per call in `php-sdl-wasm`. The binding checked every program, and every shader passed to the shader functions, with `glIsProgram` or `glIsShader`, which in browsers are synchronous queries that wait on the GPU process. A game that switched shaders a few times a frame lost a large share of its frame budget to the checks. The bindings now check the names PHP created in the current context, and the browser context generation that made them, so a name from before a lost context is still rejected. In Chrome, `glUseProgram` now costs about 1.3 microseconds.

* The uniform-block and reflection bindings (`glGetUniformBlockIndex`, `glUniformBlockBinding`, `glGetActiveUniform`, `glGetActiveAttrib`, `glGetUniformIndices`, `glGetActiveUniformsiv` and `glGetActiveUniformBlockiv`) now check their program the same way, without a `glIsProgram` query. Like `glUseProgram`, they reject a program that PHP did not create in the current context, with the same error message. `glBindBufferBase` and `glBindBufferRange` check their buffer, and the sampler functions their sampler, without `glIsBuffer` or `glIsSampler` queries. A buffer that was generated but never bound can now be given to `glBindBufferBase`, as in OpenGL ES; `glIsBuffer` reported it as not a buffer.

* Added versioned dynamic loaders for PDO-PGlite and optional custom Vrzno/Waitline builds. Standard profiles retain static Vrzno and Waitline; dynamic PDO-PGlite loads explicitly with the existing static bridge. Shared PDO-PGlite falls back to static bindings because its JavaScript provider has no native support library. PHP 8.0 and Cloudflare keep PDO-PGlite disabled. Loader objects now work in the runtime TypeScript declarations, and demos load the driver where needed.

* Fixed static Vrzno mode validation for the Cloudflare PDO-CFD1 build. The dedicated Cloudflare profile keeps its existing restricted extension set and memory limits.

* `php-cgi-wasm` now declares Node `>=22` instead of `>=24.5.0`, so installing it on Node 22 no longer warns or fails under `engine-strict`. CI runs the CGI server suite on Node 22 as well as 24 for PHP 8.4.

* Fixed the `php-cloud-wasm` README example: `exec()` evaluates a single PHP expression, so `php.exec('return PHP_VERSION;')` returned an empty string. It now reads `php.exec('PHP_VERSION')`.

* The Node wrappers (`PhpNode`, `PhpCgiNode`, `PhpCliNode`, `PhpDbgNode`) no longer load the wrong runtime file when a global `require` or `__dirname` exists, as in `node -e`, the Node REPL, or webpack/esbuild bundles for Node. Each version's runtime is imported by a fixed path again, so bundlers can resolve it, and the CommonJS build selects its own files at build time. Bundles also no longer warn about a standalone `import.meta` in `PhpBase`.

* Runtime artifacts now include the native loaders used by `PhpWorker`, `PhpWebview`, `PhpCgiWeb` and `PhpCgiWebview` in both module formats. WebView builds enable asynchronous asset loading, so preloaded files and shared libraries can load at startup.

* `php-dbg-wasm`: added `PhpDbgWorker` (`php-dbg-wasm/PhpDbgWorker`), which runs phpdbg inside a module worker with the same API as `PhpDbgWeb`. `make worker-dbg-mjs` and `make worker-dbg-js` build it, and `dbg-all`, `dbg-mjs` and `dbg-cjs` include it. Web and worker builds now write an `.assets.json` manifest beside each loader, listing its `.wasm` filename, SHA-256, required shared libraries and bridge version.

* `php-dbg-wasm`: added an optional bridge for embedding the debugger in a page (bridge version 1, exported as `php_wasm_dbg_bridge_version`). `onDbgOutput({type, fd, bytes, evaluating})` receives program output and debugger output separately, and `onDbgEvent` reports exception details. With `dbgYieldInterval` set, a running script yields to the event loop at that interval and can be paused or stopped through the module's `dbgPauseRequested` and `dbgStopRequested` flags. `dbgManagedShutdown: true` enables shutdown functions, destructors and output handlers during managed cleanup. Callers that set none of these keep their console output and do not yield.

* `php-dbg-wasm`: `dumpBacktrace()` now numbers frames from the innermost frame whichever frame `switchFrame()` selected, and marks the selected frame with `selected`. Before, the list started at the selected frame and numbered it 0, so its indexes stopped matching `switchFrame()` once a caller was selected.

* `php-dbg-wasm`: the debugger wrappers accept `dbgArgs`, extra phpdbg command-line arguments. `dbgArgs: ['-q']` starts without the welcome banner; command notices are unaffected.

* `php-dbg-wasm`: with a Vrzno that provides debugger API 2 (`debuggerApiVersion()`), backtrace frames carry `functionName` and `className` and are counted the way `switchFrame()` counts them; `dumpGlobals({user: true})` lists user-defined globals from any frame; and `describeVars()`, `describeGlobals()`, `describeConstants()`, `describeChild()` and `describeValue()` report each value's PHP type, class, size and whether it is a reference. Frame 0 is the innermost frame running PHP code, also when the list is requested while PHP is inside an internal function such as `vrzno_await()`. An anonymous class is reported under PHP's full name for it, which continues past a NUL byte with the file and line that declare it. Existing methods keep their results.

* `php-dbg-wasm`: `dl()` is now registered under phpdbg, as it is under the CLI. PHP leaves `dl()` to each SAPI and phpdbg did not add it.

* `php-dbg-wasm`: the debugger runtime exports `phpdbg_globals`, `phpdbg_restore_frame` and `phpdbg_arm_auto_global`. A Vrzno built as a side module (`WITH_VRZNO=dynamic`) reaches phpdbg through the dynamic linker, which binds exported symbols only; without these three, `dumpGlobals()` returned no superglobals and `switchFrame()` returned -1 in such a build. Standard runtimes link Vrzno in and behave as before.

* `WITH_VRZNO=dynamic` and `WITH_WAITLINE=dynamic` build working side modules in a tree that has already built the extension statically. The side-module build copied the extension directory together with the static build's objects and linked those, which gave a `php8.x-vrzno.so` or `php8.x-waitline.so` without `get_module` that PHP rejected as "Invalid library". It now starts from the sources.

* The `vrzno` and `waitline` packages ship the side modules their loaders name, `php8.x-vrzno.so` and `php8.x-waitline.so` for PHP 8.0 to 8.5. `make bridge-modules` builds them in any profile that enables the extensions, including the standard ones that link both into the runtimes.

* Fixed an intermittent failure building `php8.x-simplexml.so`: `Parse …/simplexml.stub.php to generate …/simplexml_arginfo.h`, then a shell syntax error from `/src/lib/php8.x/bin/php`. The package copied the extension's sources without their timestamps, so `simplexml.stub.php` could end up newer than its generated header and phpize's Makefile tried to regenerate the header with the Emscripten build of PHP. The copy now keeps timestamps, as every other extension's does.

* `php-dbg-wasm`: the debugger constructors are typed with `PhpDbgRuntimeArgs`, which declares `dbgArgs`, `onDbgOutput`, `onDbgEvent`, `dbgYieldInterval` and `dbgManagedShutdown`. The result types `PhpDbgFrame`, `PhpDbgSymbol` and `PhpDbgValue` are exported from `php-dbg-wasm/public`.

## v0.2.0 - Ramifying Sympodia

* Added two runtime packages for PHP 8.0–8.5, neither of which depends on `php-wasm`. `php-sdl-wasm` is a standalone browser runtime with SDL2, SDL_image, SDL_mixer, SDL_ttf and OpenGL shader bindings (`import { PhpSdl } from 'php-sdl-wasm/php8.4-sdl.mjs'`). `php-cloud-wasm` runs PHP in Cloudflare Workers with Vrzno, zlib/ZIP and PDO-CFD1 for D1 (`import { PhpCloudflare } from 'php-cloud-wasm/php8.5-cloudflare.mjs'`). See the [SDL guide](packages/php-sdl-wasm/README.md) and the [Cloudflare guide](packages/php-cloud-wasm/README.md).

* **Breaking:** SDL has moved out of `php-wasm`. The package no longer ships the `php8.x_sdl-web.mjs` runtimes; a nonempty `variant` option or `data-variant` script-tag attribute now throws a migration error. Install `php-sdl-wasm` and replace `new PhpWeb({version, variant: '_sdl', ...options})` with `new PhpSdl(options)` from the matching version's entry. This package also replaces the `php-wasm-sdl` extension shim.

* Relicensed from Apache-2.0 to `Apache-2.0 OR GPL-2.0-only`. The dual license covers the build scripts and wrapper code in every package; compiled binaries (PHP and the bundled libraries) remain under their original licenses. Each package ships `LICENSE`, `LICENSE-GPL` and `NOTICE`.

* Added `make clean-packages`, which removes every generated package file while keeping build caches, and `make release-overlay RUN_ID=<id>`, which cleans the packages and overlays the output of a successful Build Artifacts run for the current commit before publishing. `make clean` now also removes stale SDL/Cloudflare runtimes, manifests, compressed sidecars and generated test files.

* Browser CGI in a Service Worker no longer falls back to a synchronous XMLHttpRequest when the Wasm binary fails to load. Service Workers have no XMLHttpRequest, so the fallback replaced the real failure with "XMLHttpRequest is not defined"; startup now reports Emscripten's own load error. Dedicated workers keep the fallback.

* Expanded Bun testing to the shared Node/Deno suites, including extensions, documentation, packaging, CLI PHPT cases, CGI HTTP/cookies, and CommonJS/debugger coverage. CI now checks Bun 1.4.0 across PHP 8.0–8.5, all three library profiles, and raw/compressed artifacts, with fast wrapper and build-helper checks before native builds.

* Fixed embedded-editor highlighting and false EOF diagnostics for indented PHP heredoc/nowdoc endings followed by expressions. Ace syntax validation remains enabled, including errors after the string.

* Fixed closed SDL_mixer cleanup replacing the existing error and retaining a stale audio format. Decoder initialization after shutdown no longer recreates decoder lists; repeated PHP refresh stays at zero SDL allocations, and reopening supports a different audio format.

* Browser, worker, webview and debugger runtimes now use the existing local lock fallback when Web Locks are unavailable, including HTTP LAN testing on iOS. Worker/webview refresh also waits for filesystem synchronization before releasing its lock. The fallback coordinates one page or worker; cross-context locking still requires Web Locks.
* Fixed SDL keyboard capture swallowing other page editors: native keys now follow canvas/IME focus, and leaving that target releases held keys and modifiers.
* SDL_image now aborts short PNG reads through libpng cleanup, with valid-image recovery checked after truncated headers, image data and CRCs.

* Fixed an SDL_mixer leak when chunk format detection fails: owned input streams now close on that failure path. Repeated malformed image/font/audio tests cover native allocations, file descriptors, decoder recovery and borrowed/owned RWops behavior.

* Isolated PHP configure caches by version and configure settings, fixing iconv detection when switching between PHP releases. SDL JavaScript changes now relink runtime outputs without reconfiguring PHP or recompiling unchanged C sources. The existing fast CI gate checks cache selection and all 32 runtime link targets.
* Hardened SDL pointer-lock requests and teardown. Unsupported/no-window requests return SDL errors, browser Promise rejection is handled, and deferred/late work is tied to window ownership. Window/video/request cleanup releases the SDL canvas without unlocking another element.

* Connected SDL text-input start/stop and candidate rectangles to browser Unicode/composition input, preserving physical keys and native UTF-8 event splitting. Window/video/request teardown retires editing callbacks. Fullscreen IME uses EditContext; browsers without it report the limitation and retain ordinary keypress input.

* Fixed SDL fullscreen on canvases with empty/custom IDs and in shadow roots. Unavailable or policy-blocked fullscreen changes return an SDL error. Window/video teardown and PHP refresh cancel delayed style/resize work before native window data is freed, preserving newly created windows.

* Added immutable, volume and array OpenGL texture storage/uploads, checked compressed transfers, and context-owned samplers with scalar parameter queries. Pixel transfers support checked row/image offsets and padding; surface uploads preserve unpack state and readback never exposes uninitialized gaps.
* Fixed SDL WebGL context restoration by retiring invalidated GPU names, resetting cached bindings and restoring automatically enabled extensions. Applications can recreate ordinary/compressed textures and render targets after restoration; GPU assets still need to be reloaded by the application.

* Added SDL window/logical coordinate conversions with fractional viewport and scaling support, checked numeric bounds, and safe output references.

* Stopped SDL window garbage collection from refreshing native properties or invoking their PHP destructors. This fixes PHP 8.0 collection crashes and preserves live property values on newer PHP versions.

* Closed PHP 8.0 subclass serialization bypasses for SDL native resource handles while preserving valid subclasses and ordinary value-object serialization. Shared guards also make crafted object payloads fail with catchable exceptions; PHP 8.1+ retains its existing class-flag behavior.

* Hardened SDL window aliases, subclass conversion, constructor reentry, property callbacks and typed outputs. Rectangle updates validate counts and reject targets changed by getters. Window and input handles reject ownership copying; repeated window destruction is harmless and native creation errors remain visible.
* Hardened SDL_mixer ownership, stale channel aliases, channel bounds, callback outputs and audio restarts. Unused audio objects release on last PHP reference; channels and active music retain playback. Freeing or replacing fading music returns while browser audio is suspended. Final audio shutdown invalidates loaded objects and PHP refresh closes every mixer open reference. Mixer RWops loaders snapshot input before native decoding; pre-video cursor selection now fails safely.

* Corrected SDL cursor construction, aliases, video teardown and native cleanup. Bitmap dimensions, hotspots and system IDs are checked; cloning, serialization and reinitialization are rejected. Cursor visibility queries no longer change visibility and return the pinned SDL integer state. Mouse outputs respect typed references and callback exceptions. SDL input callbacks follow the supplied canvas, including custom IDs and shadow roots.
* Hardened SDL RWops allocation, memory ownership and PHP stream callbacks; BMP loaders close aliases consistently and snapshot source pixels across callbacks. Invalid ranges now raise exceptions, zero-length transfers are no-ops, and unsigned reads outside PHP's integer range return exact decimal strings. SDL_ttf fonts now follow initialization counts and ordinary PHP ownership, with callback and typed-output lifetime checks.

* Fixed SDL pixel conversion writing into the source, uninitialized blit destination rectangles, stale surface/format/palette views, and renderer callbacks using destroyed resources. Views retain their owners and reject explicit/native teardown; checked conversions support overlapping buffers. Texture-lock output failures preserve newer locks created by callbacks.

* Fixed SDL GL context construction, ownership and borrowed-alias invalidation. Window/video teardown releases remaining PHP-created GPU resources, while subsystem reference counts preserve live contexts. Context-changing output destructors and deleted shader/program handles now fail with catchable PHP errors; rectangular matrix setters reject WebGL1 safely.
* Added checked SDL triangle geometry and packed-buffer drawing, integer/float primitive batches, and renderer capability, color/blend, viewport, clipping and scaling controls. Batches reject invalid buffers and keep renderer lifetime checks valid across PHP property callbacks.
* Added checked WebGL2 instancing, integer vertex attributes, uniform buffers and reflection, exact unsigned uniforms, depth/stencil/multisample renderbuffers, framebuffer resolve, and multiple render targets. Typed state queries return correctly sized scalar or array results. New WebGL2 operations report a catchable error when given a WebGL1 context.
* Filled out SDL event payloads, safe streaming textures, UTF-8 font rendering/metrics/styles, standard controller polling, OpenGL uniform variants, and precise timers. The cube uses native bold/outline fonts for its cyan/white/sand text scroller. Texture/window/controller teardown invalidates handles safely; SDL surface blits now honor destination rectangles.
* SDL_mixer now decodes MP3 through its bundled minimp3 implementation. The cube plays the supplied **Unreal Superhero 3** by **Kenët and rez** and displays the artist credit from the file's ID3 tags.
* Embedded PHP links now store source in the URL fragment, avoiding request-header limits while preserving old query links. The SDL cube fills its preview and adapts its viewport, perspective, and text overlay to resizing without interpolating its pixel-art texture.
* Expanded the `_sdl` browser runtime with SDL_image, SDL_mixer, SDL_ttf, and PHP 8 OpenGL shader bindings through the existing Make build. The SDL Cube demo uses the `sean-icon-32` texture with nearest filtering, text, focused keyboard controls, and audio after a user gesture. Added resource cleanup, context recovery, checked asset loading, and PHP 8.0–8.5 coverage across all three library profiles. See the [SDL guide](packages/php-sdl-wasm/README.md) for build flags, supported APIs, and measurements.
* Made the CGI queue timing tests portable to pinned Deno 2.5.6 without changing the 25 ms idle wait or 250 ms processing bound. The fast Deno gate now includes the queue suite before native builds.
* Browser CGI now journals filesystem mutations and commits only changed IDBFS records, avoiding full-tree scans at the end of each request. Existing storage remains compatible. Failed commits retain changes for retry; renamed trees, native writes, metadata, symlinks and deletions are covered by browser persistence tests. Symlinks hydrate their own metadata without following their targets.
* Restored the browser CGI filesystem queue's 25 ms idle batching window. Concurrent calls share hydration and persistence, mixed read/write batches always commit, and acknowledgments wait for the shared commit. Failed commits reject the whole batch, and bounded batches release the lock for other work. HTTP CGI requests retain their per-request flush.
* Recover failed CGI startup with two automatic retries after 1 and 2 seconds, including registration and replacement failures. Saved files are preserved; a manual startup retry appears only after all three attempts fail. Framework and VS Code startup share the readiness check. Worker assets use flat hashed paths so Vite serves rebuilt dependencies reliably.
* Added typed directory listings with `readdir(path, {withFileTypes: true})` across runtime wrappers and declarations. Browser CGI reads refresh storage without flushing, and writes still wait for persistence. The VS Code bridge forwards listing options so updated File Bus hosts can expand and search directories without per-entry RPCs.
* Expanded the lightweight editor's file handling with explicit Save, untitled documents, file/folder operations, transfers, recovery, and conflict checks. Empty workspaces retain a saveable untitled document. Removed the redundant standalone Waitline link from the home-page extras.
* Fixed the lightweight editor's Files menu and debugger prompt overflowing on narrow screens.
* Expanded PDO-CFD1 with named/numbered parameters, direct execution, quoting, insert IDs, binary values, buffered scroll cursors, and result metadata. Atomic `cfd1Batch()` reuses bound PDO statements; ordinary `execute([...])` remains available without explicit binding.
* Cloudflare builds now use the ordinary Make/Docker Compose flow and a selectable configuration file. The CLI honors `.php-wasm-rc`; shared build workspaces preserve incremental native state across unchanged builds and isolate different configurations. Packaging leaves the raw JavaScript/Wasm pair intact.
* Fixed the nightly PHP information page's embedded logos by permitting data images in its Content Security Policy.
* Nightly Cloudflare deployment now reconciles versioned cache rules for encoding-aware downloads and uncached PHP/D1, preserving unrelated zone rules and purging only the release's manifest URLs. CI requires the zone-scoped cache token and zone ID documented in `CLOUDFLARE.md`.
* Nightly verification checks repeated identity/Brotli/gzip downloads at the same URL, HEAD responses, encoding exclusions and public CDN cache hits. Phase diagnostics retain the failing URL, encoding, HTTP/network error, cache status and first retry failure. A read-only verification CLI rechecks uploaded releases; bounded retries and automatic Pages rollback remain in place.
* Consolidated the PGlite, CFD1, Vrzno, and Waitline source importers and their regression fixtures. Each package command passes its policy to one shared importer in the builder workspace; refs, input policies, manifests, and build behavior are preserved. CI covers checkout, installed builder, Cloudflare snapshot, and Docker ownership layouts, including CFD1. See the [importer maintenance notes](bin/README.md).
* Import the PHP 8.0–8.5 PDO-CFD1 driver directly from its upstream commit. The driver fixes and unit tests now live in PDO-CFD1; php-wasm no longer applies or ships a compatibility patch. Existing imported-source manifests migrate to the direct source on the next build.
* Corrected runtime declarations and package exports for Deno, TypeScript Bundler/NodeNext resolution, and CommonJS. Existing wrapper import paths remain supported; CommonJS entrypoints now select matching `.d.cts` declarations. Constructor values come from the wrapper modules, while `public` exposes types.
* TypeScript consumers should await `tokenize()` for its serialized string result, use the metadata returned by `mkdir()`, and expect unsigned `HEAPU8` bytes. `readFile()` now distinguishes UTF-8 text from binary bytes; `writeFile()` accepts strings and ArrayBuffer views, matching Emscripten FS.
* CLI `run()` accepts optional string flags. Node CLI can resolve to `undefined` for runtime errors without an exit status; browser CLI rejects those errors. Embedded `run()` requires PHP source. Browser refresh methods return `Promise<void>`, embedded refresh returns a numeric result, and CGI refresh returns its binary. CGI `putEnv()` returns a number, and CGI wrappers do not inherit `EventTarget`. Debugger declarations now include `isRunning()`, synchronous `dumpSymbols()`, optional symbol tables, file arrays, and structured backtraces.
* Added `npm run test:types` with pinned Deno 2.5.6, strict isolated npm fixtures, declaration checking, and coverage for all six generated Cloudflare versions. Both CI workflows run these checks before native builds. Regenerate CommonJS declarations and export mappings with `npm run generate:types`.
* Artifact packaging now stages every declared wrapper with `make runtime-wrappers`, independent of the selected native profile. The isolated type fixtures use the same Make target and verify every explicit package export is present in the npm tarball.
* Dynamic extensions and support libraries now preserve their native frames when PHP callbacks await JavaScript. This fixes crashes when libxml warning handlers perform asynchronous work, such as database logging. Rebuild side modules with the current Make flags.
* Asyncify import rejections and failed unwinds or rewinds now reach the caller with the original error. Failed instances reject later native calls. CGI returns a non-cacheable HTTP 500 and replaces the runtime before queued requests proceed; replacement initialization failures also produce HTTP 500 responses.

## v0.1.0 - Aiming for the (GitHub) Stars

* Rebuilt `demo-web` around Vite, reorganized it into `pages`, `components`, `lib`, and `assets`, and added the newer browser/e2e harnesses plus runtime path helpers for the worker and page builds.
* Added Quickbus-backed browser messaging, a richer `phpdbg` bus session, and a VSCode debugger bridge for the demo app and debugger workflow.
* Expanded runtime/build coverage across older targets, including `phpdbg`, SDL, and Vrzno support in PHP `8.0` builds. SDL now ships as the `_sdl` runtime variant instead of a separately loaded shared library.
* Added `version` and `variant` support to `php-tags`, making it possible to select non-default runtimes from static HTML.
* Standardized the maintained runtime sources on `.mjs` modules and expanded type/JSDoc coverage across `php-wasm`, `php-cgi-wasm`, `php-cli-wasm`, `php-dbg-wasm`, and the extension helper packages.
* Reworked shared and dynamic extension loading so built-in support libraries, ICU payloads, OpenSSL, libxml/XML, DOM, SimpleXML, XMLReader, and XMLWriter behave consistently across Node, browser, demo, and docs/test harnesses.
* Suppressed implicit `libxml2.so` loading when it is not provided in `sharedLibs`, which reduces startup download size for minimal runtime configurations.
* Broadened verification with vendored `php-wasm-site` docs fixtures, split docs/CGI coverage suites, deeper CLI-node PHPT coverage, richer XML/intl/tidy/iconv/sqlite smoke tests, and browser-test race-condition fixes.
* Tightened the build/test pipeline by preserving `BUILD_TYPE` through CI, adding a dynamic fallback when it is omitted, smoke-testing packaged demo artifacts, centralizing shared-lib resolution, and refreshing the workflow matrix for the newer runtime surface.
* Improved local workspace and release plumbing with symlink-aware package loading, action-artifact overlay support, and refreshed README/package docs around runtime defaults, versioned `.wasm` assets, extension wiring, interactive CLI/debugger behavior via `waitline`, and Cloudflare D1 setup through `pdo_cfd1`.

## v0.0.9 - Here there be dragons

*Version 0.0.9 is represented by a near endless stream of letter-tagged alpha releases and will be considered officially skipped. The changes in v0.1.0 mostly landed somewhere in this range, but since the API is not stable, here there be dragons.*

* Adding PHP-CGI support!
* Runtime extension loading!
* libicu, freetype, zlib, gd, libpng, libjpeg, openssl, & phar support.
* php-wasm, php-cgi-wasm, & php-wasm-builder are now separate packages.
* Vrzno now facilitates url fopen via the fetch() api.
* pdo_cfd1 is now a separate extension from Vrzno.
* pdo_pglite adds local Postgres support.
* SQLite is now using version 3.46.
* Demos for CodeIgniter, CakePHP, Laravel & Laminas.
* Drupal & all other demos now use standard build + zip install.
* Modules are now webpack-compatible out of the box.
* Exposing FS methods w/queueing & locking to sync files between tabs & workers.
* Fixed the bug with POST requests under Firefox.
* Adding support for PHP 8.3.7 & 8.4.1.
* Automatic CI testing for PHP 8.0, 8.1, 8.2, 8.3, & 8.4.

## v0.0.8 - Preparing for Lift-off

* Adding ESM & CDN Module support!
* Adding stdin.
* Buffering stdout/stderr in javascript.
* Fixing `<script type = "text/php">` support.
* Adding fetch support for `src` on above.
* Adding support for libzip, iconv, & html-tidy
* Adding support for NodeFS & IDBFS.
* Custom builds.
* Updating PHP to 8.2.11
* Building with Emscripten 3.1.43
* Modularizing dependencies.
* Compressing assets.

## 0.0.7 - Remodermizing

* Updating PHP to 8.2.4
* Updating SQLite to 3.41
* Updating Drupal to 7.95
* Correcting hiccups in the build process

## 0.0.6 - Ease

* Correcting hiccups in the build process

## 0.0.5 - Alignment

* Ensuring npm & github have matching tags
* Ensuring Drupal re-builds correctly with no nested duplicate directory
* Removing some extraneous files from example application
* Separating php-web-drupal from php-web for real this time
* Publishing php-web-drupal to npm

## 0.0.4 - Revisiting

* Separated Drupal from standard php-web to save bandwidth
* Running the build automatically on push in CircleCI
* Getting the automatic build working for Drupal

## 0.0.3 - New Horizons

* php.exec() may be used to evaluate a single php expression & return its result.
* php may now access & traverse the dom and access nodes.
* The querySelector method is available on dom nodes.
* addEventListener/removeEventListener is also available on dom nodes.
* sqlite3 v3.33 is now statically linked to php & the sqlite3 extension is enabled.
* The following extensions are now enabled: sqlite3, pdo, & pdo-sqlite.
* Totally revamped build process that tracks build artifact relationships.
* Builds for web, node, shell, worker & webview.

## 0.0.2 - Gaining Momentum

* php objects now have persistent memory, may be cleared with `php.refresh();`.
* php code may now access Javascript (and thus, the DOM) via the [VRZNO](https://github.com/seanmorris/vrzno) project. The extension is preinstalled with php-wasm.
* `<script type = "text/php">` tags are now supported, both inline and with `src=...`. Both require opening tags as of now.
* Building of object files is now separated from building of binary files so multiple binaries may be built from the same set of objects.
* License changed from MIT to Apache-2.0, which has similar terms, but USERS must have visibility of the attribution, rather that just DEVELOPERS.
* Build dependencies are now expressed in the makefile
* Project can be built in its entirety by running `make`.
* Ensuring newlines in PHP output are respected.

## 0.0.1 - Humble Beginnings

* Event-oriented interface added to php object.
* Buildscript was slightly improved with a makefile
