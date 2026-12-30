# Level Flight for Windows · Third-party notices

[Read the license texts and copyright notices](THIRD-PARTY-NOTICES.txt)

The Windows x64 release includes 213 package versions from the normal Rust dependency tree for `x86_64-pc-windows-msvc`.

Built with Rust 1.100.1. The Rust standard library is listed separately in the notices.

## Driver and fonts

[Wintun 0.14.1](https://www.wintun.net/) for AMD64 is distributed under the Prebuilt Binaries License (N001). The MIT license for the Rust bindings applies to the bindings only.

SHA-256 of `wintun.dll` · `e5da8447dc2c320edc0fc52fa01885c103de8c118481f683643cacc3220dafce`

The notices also cover the included Hack, Noto Emoji, Ubuntu Light and Emoji Icon fonts.

## Rust packages

| Declared license | Versions | Packages |
| --- | ---: | --- |
| MIT OR Apache-2.0 | 106 | `ahash 0.8.17`, `anyhow 1.0.105`, `arboard 3.7.0`, `arrayvec 0.7.9`, `base64 0.22.1`, `base64 0.23.1`, `bitflags 2.13.2`, `blake2 0.10.6`, `block-buffer 0.10.4`, `cfg-if 1.0.5`, `chacha20 0.10.2`, `cpufeatures 0.2.17`, `cpufeatures 0.3.2`, `crc32fast 1.5.6`, `crossbeam-utils 0.8.23`, `crypto-common 0.1.7`, `digest 0.10.7`, `displaydoc 0.2.7`, `document-features 0.2.12`, `ecolor 0.31.1`, `eframe 0.31.1`, `egui 0.31.1`, `egui-winit 0.31.1`, `egui_glow 0.31.1`, `emath 0.31.1`, `epaint 0.31.1`, `etherparse 0.21.2`, `fdeflate 0.3.7`, `flate2 1.1.11`, `form_urlencoded 1.2.3`, `futures 0.3.34`, `futures-channel 0.3.34`, `futures-core 0.3.34`, `futures-executor 0.3.34`, `futures-io 0.3.34`, `futures-macro 0.3.34`, `futures-sink 0.3.34`, `futures-task 0.3.34`, `futures-util 0.3.34`, `getrandom 0.2.17`, `getrandom 0.3.4`, `getrandom 0.4.4`, `http 1.6.0`, `httparse 1.10.1`, `idna 1.1.0`, `image 0.25.10`, `ipnet 2.12.3`, `itoa 1.0.19`, `libc 0.2.191`, `litrs 1.1.0`, `lock_api 0.4.14`, `log 0.4.35`, `num-traits 0.2.19`, `once_cell 1.21.4`, `parking_lot 0.12.5`, `parking_lot_core 0.9.12`, `percent-encoding 2.3.2`, `piper 0.2.5`, `png 0.18.1`, `ppv-lite86 0.2.21`, `proc-macro2 1.0.112`, `profiling 1.0.18`, `quinn 0.11.12`, `quinn-proto 0.11.19`, `quinn-udp 0.5.16`, `quote 1.0.47`, `rand 0.10.5`, `rand 0.9.5`, `rand_chacha 0.9.0`, `rand_core 0.10.1`, `rand_core 0.9.5`, `rand_pcg 0.10.3`, `reqwest 0.12.28`, `rustls-pki-types 1.16.0`, `scopeguard 1.2.0`, `serde 1.0.230`, `serde_core 1.0.230`, `serde_derive 1.0.230`, `serde_json 1.0.157`, `sha1 0.10.7`, `sha2 0.10.9`, `smallvec 1.16.7`, `smol_str 0.2.2`, `socket2 0.6.7`, `stable_deref_trait 1.2.1`, `static_assertions 1.1.0`, `syn 3.0.10`, `thiserror 2.0.21`, `thiserror-impl 2.0.21`, `tokio-rustls 0.26.6`, `ttf-parser 0.25.1`, `tungstenite 0.28.0`, `typenum 1.20.1`, `unicode-segmentation 1.14.0`, `url 2.5.9`, `utf-8 0.7.6`, `web-time 1.1.0`, `webbrowser 1.2.9`, `windows-link 0.101.0`, `windows-link 0.2.1`, `windows-sys 0.101.0`, `windows-sys 0.52.0`, `windows-sys 0.59.0`, `windows-sys 0.61.2`, `windows-targets 0.52.6`, `windows_x86_64_msvc 0.52.6` |
| MIT | 30 | `bytes 1.12.2`, `data-encoding 2.11.1`, `generic-array 0.14.7`, `glutin-winit 0.5.0`, `h3 0.0.8`, `h3-quinn 0.0.10`, `http-body 1.1.0`, `http-body-util 0.1.5`, `hyper 1.13.1`, `hyper-util 0.1.22`, `memoffset 0.9.1`, `mio 1.2.6`, `rfd 0.15.4`, `simd-adler32 0.3.10`, `slab 0.4.12`, `synstructure 0.14.0`, `tokio 1.55.0`, `tokio-macros 2.7.2`, `tokio-tungstenite 0.28.0`, `tokio-util 0.7.20`, `tower 0.5.3`, `tower-http 0.6.11`, `tower-layer 0.3.3`, `tower-service 0.3.3`, `tracing 0.1.45`, `tracing-core 0.1.37`, `try-lock 0.2.5`, `want 0.3.2`, `wintun-bindings 0.7.41`, `zmij 1.0.23` |
| Apache-2.0 OR MIT | 18 | `async-channel 2.5.0`, `async-task 4.8.0`, `atomic-waker 1.1.2`, `blocking 1.7.0`, `concurrent-queue 2.5.0`, `event-listener 5.4.2`, `event-listener-strategy 0.5.4`, `fastrand 2.5.0`, `futures-lite 2.7.0`, `idna_adapter 1.2.2`, `nohash-hasher 0.2.0`, `parking 2.2.1`, `pin-project-lite 0.2.19`, `rustc-hash 2.1.5`, `utf8_iter 1.1.0`, `utf_types 1.0.0`, `uuid 1.30.0`, `zeroize 1.9.2` |
| Unicode-3.0 | 18 | `icu_collections 2.4.0`, `icu_locale_core 2.4.0`, `icu_normalizer 2.4.0`, `icu_normalizer_data 2.4.0`, `icu_properties 2.4.0`, `icu_properties_data 2.4.0`, `icu_provider 2.4.0`, `litemap 0.8.3`, `potential_utf 0.1.6`, `tinystr 0.8.5`, `writeable 0.6.4`, `yoke 0.8.4`, `yoke-derive 0.8.4`, `zerofrom 0.1.8`, `zerofrom-derive 0.1.8`, `zerotrie 0.2.5`, `zerovec 0.11.9`, `zerovec-derive 0.11.7` |
| Apache-2.0 | 9 | `ab_glyph 0.2.33`, `ab_glyph_rasterizer 0.1.10`, `glutin 0.32.3`, `glutin_egl_sys 0.7.1`, `glutin_wgl_sys 0.6.1`, `ipstack 1.1.1`, `owned_ttf_parser 0.25.3`, `sync_wrapper 1.0.3`, `winit 0.30.13` |
| ISC | 4 | `libloading 0.8.9`, `libloading 0.9.1`, `rustls-webpki 0.103.17`, `untrusted 0.9.0` |
| MIT OR Apache-2.0 OR Zlib | 4 | `cursor-icon 1.2.0`, `glow 0.16.0`, `lru-slab 0.1.3`, `raw-window-handle 0.6.2` |
| Zlib OR Apache-2.0 OR MIT | 3 | `bytemuck 1.25.2`, `bytemuck_derive 1.12.1`, `tinyvec 1.13.3` |
| Apache-2.0 OR ISC OR MIT | 2 | `hyper-rustls 0.27.11`, `rustls 0.23.49` |
| BSD-3-Clause OR Apache-2.0 | 2 | `moxcms 0.8.2`, `pxfm 0.2.4` |
| BSL-1.0 | 2 | `clipboard-win 5.5.1`, `error-code 3.4.0` |
| MIT OR Zlib OR Apache-2.0 | 2 | `miniz_oxide 0.8.9`, `miniz_oxide 0.9.1` |
| MIT/Apache-2.0 | 2 | `serde_urlencoded 0.7.1`, `winapi 0.3.9` |
| Unlicense OR MIT | 2 | `byteorder-lite 0.1.0`, `memchr 2.8.4` |
| (MIT OR Apache-2.0) AND OFL-1.1 AND Ubuntu-font-1.0 | 1 | `epaint_default_fonts 0.31.1` |
| (MIT OR Apache-2.0) AND Unicode-3.0 | 1 | `unicode-ident 1.0.27` |
| 0BSD OR MIT OR Apache-2.0 | 1 | `adler2 2.0.1` |
| Apache-2.0 AND ISC | 1 | `ring 0.17.14` |
| Apache-2.0 AND MIT | 1 | `dpi 0.1.2` |
| Apache-2.0 OR BSL-1.0 | 1 | `ryu 1.0.23` |
| BSD-2-Clause OR Apache-2.0 OR MIT | 1 | `zerocopy 0.8.66` |
| BSD-3-Clause | 1 | `subtle 2.6.1` |
| CDLA-Permissive-2.0 | 1 | `webpki-roots 1.0.12` |
