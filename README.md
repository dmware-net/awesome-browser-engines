# Awesome Browser Engines [![Awesome](https://awesome.re/badge.svg)](https://awesome.re)

> Rendering engines and the libraries they are built from: parsers, style systems, layout, text, graphics, networking, TLS and media.

A browser engine is rarely written from scratch. Blink, Gecko and WebKit all depend on shared libraries such as HarfBuzz, Skia, libwebrtc, ICU, FFmpeg and dav1d. Newer engines like Servo, Ladybird and Blitz are assembled even more openly from reusable crates and libraries. This list covers the engines, how they descend from each other, and the components you would use to build one.

Related lists:
- [Awesome Browsers](https://github.com/dmware-net/awesome-browsers): which browser uses which engine and parts.
- [Awesome JavaScript Engines](https://github.com/dmware-net/awesome-javascript-engines): the script VMs.
- [Awesome WebViews](https://github.com/dmware-net/awesome-webviews): embedding these engines in apps.

## Contents

- [Family tree](#family-tree)
- [Engines in browsers today](#engines-in-browsers-today)
- [Independent and emerging engines](#independent-and-emerging-engines)
- [Embeddable HTML and CSS renderers](#embeddable-html-and-css-renderers)
- [Print and PDF engines](#print-and-pdf-engines)
- [Historical engines](#historical-engines)
- [Building blocks](#building-blocks)
  - [HTML parsing](#html-parsing)
  - [DOM implementations](#dom-implementations)
  - [CSS](#css)
  - [Layout](#layout)
  - [Text, fonts and internationalisation](#text-fonts-and-internationalisation)
  - [2D graphics and compositing](#2d-graphics-and-compositing)
  - [GPU and WebGPU](#gpu-and-webgpu)
  - [Networking](#networking)
  - [TLS](#tls)
  - [Images](#images)
  - [Media and real-time communication](#media-and-real-time-communication)
  - [PDF](#pdf)
  - [Sandboxing and security](#sandboxing-and-security)
  - [Accessibility](#accessibility)
- [Standards and tests](#standards-and-tests)
- [Learning](#learning)
- [Contributing](#contributing)

## Family tree

```text
NCSA Mosaic (1993) ── Spyglass Mosaic ── Trident / MSHTML (IE, 1997) ── EdgeHTML (2015, retired 2021)

Netscape (1994) ── Mozilla Classic ── Gecko (1998) ─┬─ Firefox's Gecko today
                                                    │    ├─ Stylo     ← from Servo (2017)
                                                    │    └─ WebRender ← from Servo (2019)
                                                    └─ Goanna (UXP fork, Pale Moon)

KHTML (KDE, 1998) ── WebKit (Apple fork, 2001) ─┬─ WebKit today (Safari, WebKitGTK, WPE, PlayStation, Haiku)
                                                └─ Blink (Google fork, 2013) ── Chromium, Edge, Opera, Brave …

Servo (Mozilla Research, 2012; Linux Foundation Europe since 2023)
Elektra ── Presto (Opera, 2003–2013)
LibWeb (SerenityOS, 2019) ── Ladybird (independent since 2024)
NetSurf (2002) · Dillo (1999) · Flow (Ekioh) · Blitz (Dioxus) · Chawan
```

## Engines in browsers today

| Engine | Lineage | Language | JavaScript | Used by | License |
|---|---|---|---|---|---|
| [Blink](https://www.chromium.org/blink/) | Forked from WebKit in 2013 | C++ | V8 | Chrome, Edge, Opera, Brave, Vivaldi, Samsung Internet, Electron, CEF, the Android WebView | BSD-3-Clause and LGPL ([source](https://chromium.googlesource.com/chromium/src/+/main/third_party/blink/)) |
| [WebKit](https://webkit.org) | Forked from KHTML in 2001 | C++ | JavaScriptCore | Safari and every iOS browser, GNOME Web, WPE devices, PlayStation, Haiku's WebPositive | LGPL-2.1 and BSD ([source](https://github.com/WebKit/WebKit)) |
| [Gecko](https://firefox-source-docs.mozilla.org/overview/gecko.html) | From Netscape's 1998 rewrite (NGLayout) | C++ and Rust | SpiderMonkey | Firefox, Tor Browser, LibreWolf, Zen, GeckoView | MPL-2.0 ([source](https://github.com/mozilla-firefox/firefox)) |
| [Goanna](https://repo.palemoon.org/MoonchildProductions/UXP) | A fork of Gecko from around 2017 | C++ | SpiderMonkey (fork) | Pale Moon, Basilisk, K-Meleon | MPL-2.0 |

## Independent and emerging engines

- [Servo](https://github.com/servo/servo) - A parallel, memory-safe engine in Rust. It has its own layout code and takes Stylo, WebRender, html5ever, SpiderMonkey (through mozjs), Taffy, HarfRust, ICU4X, hyper and rustls from elsewhere. Gecko took its style system and renderer from Servo. Hosted by Linux Foundation Europe and embeddable through `libservo`.
- [Ladybird](https://github.com/LadybirdBrowser/ladybird) - LibWeb and LibJS, written from scratch to the specs. It uses Skia, HarfBuzz, libcurl, OpenSSL, FFmpeg and ICU underneath. It came out of SerenityOS and is now run by a non-profit.
- [NetSurf](https://www.netsurf-browser.org) - A portable engine in C, built from separate libraries: [Hubbub](https://www.netsurf-browser.org/projects/hubbub/) (HTML parser), [LibCSS](https://www.netsurf-browser.org/projects/libcss/), libdom, and the libnsgif and libnsbmp image decoders.
- [Dillo](https://github.com/dillo-browser/dillo) - A small, fast engine in C and C++ on FLTK. It has no JavaScript.
- [Flow](https://www.ekioh.com/flow-browser/) - Ekioh's proprietary engine with multithreaded layout, aimed at set-top boxes and embedded devices. Its JavaScript engine is SpiderMonkey.
- [Blitz](https://github.com/DioxusLabs/blitz) - A modular engine in Rust from the Dioxus project. It is built from Stylo (CSS), Taffy (layout), Parley (text) and Vello or other renderers (painting), and has no JavaScript. It also powers Dioxus Native.
- [Gosub](https://github.com/gosub-io/gosub-engine) - A browser engine in Rust, in development, with pluggable rendering and JavaScript backends.
- [Chawan](https://chawan.net) - A terminal browser engine in Nim with CSS layout and JavaScript through QuickJS.
- [Cobalt](https://github.com/youtube/cobalt) - Google's lightweight HTML5 application container that runs YouTube on TVs, set-top boxes and consoles. It supports a subset of the web platform and uses V8 for JavaScript.
- [Kosmonaut](https://github.com/twilco/kosmonaut) - A small browser engine in Rust, built as a learning project.
- [Lightpanda](https://github.com/lightpanda-io/browser) - A headless engine in Zig with a DOM but no rendering. It uses V8, html5ever and libcurl.

## Embeddable HTML and CSS renderers

These are engines for drawing HTML and CSS inside an app rather than for browsing.

- [Ultralight](https://ultralig.ht) - A lightweight fork of WebKit with its own GPU renderer, built for game UIs and in-app HTML. Free for small projects, commercial otherwise. ([SDK](https://github.com/ultralight-ux/Ultralight))
- [Sciter](https://sciter.com) - An embeddable HTML, CSS and script engine for desktop UIs. Sciter.JS uses a modified QuickJS. Commercial, with a free tier.
- [litehtml](https://github.com/litehtml/litehtml) - A lightweight HTML and CSS rendering library in C++ with no JavaScript. You supply the drawing backend.
- [RmlUi](https://github.com/mikke89/RmlUi) - A C++ UI library based on HTML and CSS, used in games.

## Print and PDF engines

These render HTML and CSS to paged output.

- [WeasyPrint](https://github.com/Kozea/WeasyPrint) - An HTML and CSS to PDF engine in Python, with its own layout implementation.
- [Prince](https://www.princexml.com) - A commercial HTML to PDF engine with its own layout and JavaScript support.
- [Vivliostyle](https://github.com/vivliostyle/vivliostyle.js) - CSS Paged Media typesetting that runs in the browser.
- [Paged.js](https://pagedjs.org) - A polyfill for CSS Paged Media that runs in any browser.

## Historical engines

| Engine | Years | Browsers | Notes |
|---|---|---|---|
| Trident (MSHTML) | 1997–2022 | Internet Explorer 4 to 11 | Still inside Windows for Edge's IE mode. |
| EdgeHTML | 2015–2021 | Microsoft Edge Legacy | A fork of Trident with legacy code removed. |
| Presto | 2003–2013 | Opera 7 to 12 | Opera moved to Blink in 2013. |
| KHTML | 1998–2016 | Konqueror | The ancestor of WebKit and Blink. |
| Tasman | 2000–2003 | Internet Explorer for Mac 5 | A separate engine from Trident. |
| iCab | 1999–2009 | iCab | Replaced by WebKit. |
| NetFront | 1995– | Feature phones, PlayStation Portable, early Kindles | From Access Co. Later versions were based on WebKit. |
| Mozilla Classic | 1994–1998 | Netscape Navigator 1 to 4 | Replaced by Gecko. |

## Building blocks

### HTML parsing

- [html5ever](https://github.com/servo/html5ever) - A spec-compliant HTML5 parser in Rust, used by Servo, Lightpanda and many Rust tools.
- [Lexbor](https://github.com/lexbor/lexbor) - A fast, spec-compliant HTML and CSS parser in C. PHP 8.4's new DOM extension uses it.
- [Hubbub](https://www.netsurf-browser.org/projects/hubbub/) - NetSurf's HTML5 parser in C.
- [parse5](https://github.com/inikulin/parse5) - A spec-compliant HTML parser in JavaScript, used by jsdom.
- [html5lib-python](https://github.com/html5lib/html5lib-python) - The reference HTML5 parser for Python.
- [html5lib-tests](https://github.com/html5lib/html5lib-tests) - The shared tokenizer and tree-construction tests that every HTML5 parser runs.
- [Gumbo](https://github.com/google/gumbo-parser) - Google's HTML5 parser in C. Archived; a maintained fork lives inside [Nokogiri](https://github.com/sparklemotion/nokogiri).
- [html5gum](https://github.com/untitaker/html5gum) - A WHATWG-compliant HTML tokenizer in Rust.

### DOM implementations

- [jsdom](https://github.com/jsdom/jsdom) - The WHATWG DOM and HTML standards implemented in JavaScript for Node.js.
- [happy-dom](https://github.com/capricorn86/happy-dom) - A faster, less complete DOM for testing.
- [linkedom](https://github.com/WebReflection/linkedom) - A lightweight DOM for server-side rendering.
- [AngleSharp](https://github.com/AngleSharp/AngleSharp) - A spec-following HTML, CSS and DOM implementation for .NET.
- [libdom](https://www.netsurf-browser.org/projects/libdom/) - NetSurf's DOM implementation in C.

### CSS

- [Stylo](https://github.com/servo/stylo) - Servo's parallel CSS engine. Firefox, Servo and Blitz all use it.
- [rust-cssparser](https://github.com/servo/rust-cssparser) - A CSS Syntax Level 3 tokenizer and parser in Rust.
- [LibCSS](https://www.netsurf-browser.org/projects/libcss/) - NetSurf's CSS parser and selection engine in C.
- [Lightning CSS](https://github.com/parcel-bundler/lightningcss) - A CSS parser, transformer and minifier in Rust, built on the cssparser and selectors crates.
- [CSSTree](https://github.com/csstree/csstree) - A CSS parser and syntax validator in JavaScript.

### Layout

- [Taffy](https://github.com/DioxusLabs/taffy) - Block, flexbox and CSS grid layout in Rust. Servo and Blitz use it, as do several UI toolkits.
- [Yoga](https://github.com/react/yoga) - Meta's flexbox layout engine in C++, used by React Native.
- [LayoutNG design docs](https://chromium.googlesource.com/chromium/src/+/main/third_party/blink/renderer/core/layout/layout_ng.md) - Blink's layout architecture.
- [Layout Overview (Firefox)](https://firefox-source-docs.mozilla.org/layout/LayoutOverview.html) - Gecko's frame tree and reflow.

### Text, fonts and internationalisation

- [HarfBuzz](https://github.com/harfbuzz/harfbuzz) - The text-shaping engine used by Chrome, Firefox, Android, LibreOffice and Ladybird.
- [HarfRust](https://github.com/harfbuzz/harfrust) - A Rust port of HarfBuzz from the HarfBuzz project, used by Servo.
- [FreeType](https://freetype.org) - A font rasteriser used across Linux, Android and ChromeOS.
- [Fontations](https://github.com/googlefonts/fontations) - Google's Rust font stack, including Skrifa for loading and scaling fonts.
- [ICU](https://icu.unicode.org) - Unicode and locale data and algorithms. Every major engine uses it for `Intl`, line breaking and collation.
- [ICU4X](https://github.com/unicode-org/icu4x) - A modular rewrite of ICU in Rust, used by Servo and by Boa.
- [Parley](https://github.com/linebender/parley) - Rich text layout in Rust from Linebender, used by Blitz.
- [cosmic-text](https://github.com/pop-os/cosmic-text) - Pure-Rust text shaping, layout and rendering from System76.
- [Pango](https://gitlab.gnome.org/GNOME/pango) - GNOME's text layout library.
- [fontconfig](https://gitlab.freedesktop.org/fontconfig/fontconfig) - Font discovery and fallback on Linux.
- [Graphite](https://github.com/silnrsi/graphite) - SIL's smart-font system for complex scripts. Firefox supports it.

### 2D graphics and compositing

- [Skia](https://skia.org) - Google's 2D graphics library. Chrome, Android, Flutter, Firefox (for canvas), WebKitGTK, WPE and Ladybird all draw with it.
- [WebRender](https://github.com/servo/webrender) - A GPU renderer for web content that started in Servo and ships in Firefox.
- [Vello](https://github.com/linebender/vello) - A 2D renderer from Linebender that runs on GPU compute shaders.
- [tiny-skia](https://github.com/linebender/tiny-skia) - A small CPU rasteriser in Rust modelled on Skia.
- [Cairo](https://www.cairographics.org) - A vector graphics library. It was WebKitGTK's backend until 2.46 and Firefox's on Linux in the past.
- [Blend2D](https://blend2d.com) - A high-performance 2D vector graphics engine with a JIT compiler.
- [Chromium compositor (cc) docs](https://chromium.googlesource.com/chromium/src/+/main/docs/how_cc_works.md) - How Chromium composites layers.

### GPU and WebGPU

- [ANGLE](https://chromium.googlesource.com/angle/angle) - Translates OpenGL ES (WebGL) to Direct3D, Metal or Vulkan. Used by Chrome, Firefox, Safari and Ladybird.
- [Dawn](https://dawn.googlesource.com/dawn) - Chromium's WebGPU implementation.
- [wgpu](https://github.com/gfx-rs/wgpu) - A WebGPU implementation in Rust, used in Firefox and Servo and by many native apps.
- [SwiftShader](https://github.com/google/swiftshader) - A CPU implementation of Vulkan, used as a software fallback.
- [surfman](https://github.com/servo/surfman) - Cross-platform management of GPU surfaces in Rust, used by Servo.

### Networking

- [Chromium network stack](https://www.chromium.org/developers/design-documents/network-stack/) - Chromium's `//net`, design overview.
- [Cronet](https://developer.android.com/develop/connectivity/cronet) - Chromium's network stack packaged as a library for apps.
- [QUICHE](https://github.com/google/quiche) - Google's QUIC, HTTP/2 and HTTP/3 implementation, used in Chromium.
- [quiche](https://github.com/cloudflare/quiche) - Cloudflare's QUIC and HTTP/3 implementation in Rust.
- [neqo](https://github.com/mozilla/neqo) - Mozilla's QUIC and HTTP/3 implementation in Rust, used in Firefox.
- [Necko](https://firefox-source-docs.mozilla.org/networking/index.html) - Gecko's networking layer.
- [libcurl](https://curl.se/libcurl/) - A multi-protocol transfer library, used by Ladybird, NetSurf, Lightpanda and WebKit's Windows port.
- [libsoup](https://gitlab.gnome.org/GNOME/libsoup) - An HTTP library for GNOME, used by WebKitGTK and WPE.
- [hyper](https://github.com/hyperium/hyper) - An HTTP library in Rust, used by Servo.
- [ngtcp2](https://github.com/ngtcp2/ngtcp2) and [nghttp3](https://github.com/ngtcp2/nghttp3) - QUIC and HTTP/3 in C.
- [nghttp2](https://github.com/nghttp2/nghttp2) - HTTP/2 in C.
- [quinn](https://github.com/quinn-rs/quinn) - Async QUIC in Rust.
- [MsQuic](https://github.com/microsoft/msquic) - Microsoft's cross-platform QUIC implementation in C.

### TLS

- [BoringSSL](https://boringssl.googlesource.com/boringssl/) - Google's fork of OpenSSL, used in Chromium and Android.
- [NSS](https://firefox-source-docs.mozilla.org/security/nss/index.html) - Mozilla's Network Security Services, used in Firefox and Thunderbird.
- [rustls](https://github.com/rustls/rustls) - A memory-safe TLS library in Rust, used by Servo and Deno.
- [OpenSSL](https://github.com/openssl/openssl) - Used by Ladybird, NetSurf, Node.js and most text-mode browsers.
- [GnuTLS](https://gitlab.com/gnutls/gnutls) - Used by WebKitGTK through glib-networking.
- [LibreSSL](https://www.libressl.org) - OpenBSD's fork of OpenSSL.
- [Mbed TLS](https://github.com/Mbed-TLS/mbedtls) - A small TLS library for embedded devices, supported by Dillo.

### Images

- [libjpeg-turbo](https://github.com/libjpeg-turbo/libjpeg-turbo) - The SIMD JPEG codec used by nearly every engine.
- [libpng](https://github.com/pnggroup/libpng) - The reference PNG library.
- [Wuffs](https://github.com/google/wuffs) - Memory-safe decoders for GIF, PNG, JPEG and other formats, written in a language that proves bounds safety. Used by Chromium and Ladybird.
- [libwebp](https://chromium.googlesource.com/webm/libwebp) - The WebP codec.
- [libavif](https://github.com/AOMediaCodec/libavif) - The AVIF image container library.
- [libjxl](https://github.com/libjxl/libjxl) - The JPEG XL reference implementation.
- [jxl-rs](https://github.com/libjxl/jxl-rs) - A JPEG XL decoder in Rust.
- [image-rs](https://github.com/image-rs/image) - Image decoding and encoding in Rust, used across the Rust ecosystem.

### Media and real-time communication

- [FFmpeg](https://ffmpeg.org) - Media demuxing and decoding, used by Chromium, Firefox and Ladybird.
- [GStreamer](https://gstreamer.freedesktop.org) - The media framework behind WebKitGTK, WPE and Servo.
- [dav1d](https://code.videolan.org/videolan/dav1d) - VideoLAN's AV1 decoder, used in Chrome, Firefox and Ladybird.
- [libvpx](https://chromium.googlesource.com/webm/libvpx) - The VP8 and VP9 codecs.
- [libaom](https://aomedia.googlesource.com/aom/) - The AV1 reference codec.
- [Opus](https://opus-codec.org) - The standard audio codec for WebRTC.
- [libwebrtc](https://webrtc.googlesource.com/src/) - The WebRTC implementation in Chrome, Firefox and Safari.
- [Encrypted Media Extensions](https://www.w3.org/TR/encrypted-media/) - The specification for the API that plugs in DRM modules such as Widevine, PlayReady and FairPlay.

### PDF

- [PDFium](https://pdfium.googlesource.com/pdfium/) - Chromium's PDF engine, derived from Foxit's code.
- [PDF.js](https://github.com/mozilla/pdf.js) - Mozilla's PDF renderer in JavaScript. Firefox ships it, and Ladybird uses it too.

### Sandboxing and security

- [Chromium sandbox design](https://chromium.googlesource.com/chromium/src/+/HEAD/docs/design/sandbox.md) - Process sandboxing on each platform.
- [Site Isolation](https://www.chromium.org/Home/chromium-security/site-isolation/) - One process per site.
- [RLBox](https://rlbox.dev) - Sandboxes C libraries inside a process by compiling them to WebAssembly. Used in Firefox.
- [MiraclePtr](https://chromium.googlesource.com/chromium/src/+/main/base/memory/raw_ptr.md) - Chromium's protection against use-after-free bugs.

### Accessibility

- [AccessKit](https://github.com/AccessKit/accesskit) - Cross-platform accessibility trees in Rust, used by Servo and many Rust UI toolkits.

## Standards and tests

- [WHATWG HTML](https://html.spec.whatwg.org) - The HTML living standard.
- [WHATWG DOM](https://dom.spec.whatwg.org) and [Fetch](https://fetch.spec.whatwg.org) - Core platform standards.
- [CSS Working Group drafts](https://drafts.csswg.org) - Every CSS specification.
- [web-platform-tests](https://github.com/web-platform-tests/wpt) - The shared, cross-engine test suite.
- [wpt.fyi](https://wpt.fyi) - WPT results for each engine.
- [Interop](https://wpt.fyi/interop) - The yearly cross-vendor interoperability effort and its scores.
- [MDN browser-compat-data](https://github.com/mdn/browser-compat-data) - Feature support data by browser.
- [Baseline](https://web.dev/baseline) - Which features are safe to use everywhere.
- [Can I use](https://caniuse.com) - Feature support tables.

## Learning

- [Web Browser Engineering](https://browser.engineering) - A free book in which you build a browser in Python, by Pavel Panchekha and Chris Harrelson.
- [Let's build a browser engine!](https://limpet.net/mbrubeck/2014/08/08/toy-layout-engine-1.html) - Matt Brubeck's series on a toy layout engine in Rust. ([robinson](https://github.com/mbrubeck/robinson))
- [Inside look at modern web browser](https://developer.chrome.com/blog/inside-browser-part1) - Mariko Kosaka's four-part illustrated tour of Chrome's architecture.
- [How browsers work](https://web.dev/articles/howbrowserswork) - Tali Garsiel's classic overview of parsing, layout and painting.
- [Chromium design documents](https://www.chromium.org/developers/design-documents/) - Architecture documents for every layer of Chromium.
- [Firefox source docs](https://firefox-source-docs.mozilla.org) - Gecko, layout, networking and graphics internals.
- [WebKit documentation](https://docs.webkit.org) - WebKit architecture and contributor guides.
- [The Servo Book](https://book.servo.org) - Servo's architecture and contributor guide.
- [Ladybird documentation](https://github.com/LadybirdBrowser/ladybird/tree/master/Documentation) - Build guides and coding style for LibWeb and LibJS.

## Contributing

Contributions are welcome; read the [contribution guidelines](contributing.md) first. For an engine, say what it is descended from and which third-party parts it uses.

---

Curated by [DMWare](https://dmware.net). Released under [CC0](LICENSE).
