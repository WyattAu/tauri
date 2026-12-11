# Requirements: tauri

Contract-level requirements. Measurement requirements follow the estate
measurement standard (MS-1..MS-12): every crate declares its blast-radius
tier, and "not measured" is only allowed when documented here.

## Measurement tier (MS-1)

| Crate | Tier | Why | N/A items |
|-------|------|-----|-----------|
| tauri | T2 | application framework runtime | MS-5, MS-6, MS-7, MS-12: no hot path, binary or telemetry |
| tauri-runtime | T2 | runtime abstraction over webview and event loop | MS-5, MS-6, MS-7, MS-12: no hot path, binary or telemetry |
| tauri-runtime-wry | T2 | wry bindings for the Tauri runtime | MS-5, MS-6, MS-7, MS-12: no hot path, binary or telemetry |
| tauri-utils | T2 | shared utilities and config types | MS-5, MS-6, MS-7, MS-8, MS-12: no hot path, service, binary, numeric output or telemetry |
| tauri-plugin | T2 | plugin definitions, build and runtime | MS-5, MS-6, MS-7, MS-8, MS-12: no hot path, service, binary, numeric output or telemetry |
| tauri-macros | T1 | proc-macro codegen, build time only | MS-4, MS-5, MS-6, MS-7, MS-8, MS-12: offline tooling, no runtime consumers |
| tauri-codegen | T1 | code generation, build time only | MS-4, MS-5, MS-6, MS-7, MS-8, MS-12: offline tooling, no runtime consumers |
| tauri-build | T1 | build-script crate, build time only | MS-4, MS-5, MS-6, MS-7, MS-8, MS-12: offline tooling, no runtime consumers |
| tauri-cli | T1 | developer CLI, offline tooling | MS-4, MS-5, MS-6, MS-7, MS-8, MS-12: offline tooling, no runtime consumers |
| tauri-bundler | T1 | app bundle packaging, offline tooling | MS-4, MS-5, MS-6, MS-7, MS-8, MS-12: offline tooling, no runtime consumers |
| tauri-macos-sign | T1 | code signing utility, offline tooling | MS-4, MS-5, MS-6, MS-7, MS-8, MS-12: offline tooling, no runtime consumers |
| tauri-driver | T1 | WebDriver server for tests, offline tooling | MS-4, MS-5, MS-6, MS-7, MS-8, MS-12: offline tooling, no runtime consumers |
| tauri-cli-node | T1 | Node wrapper for the CLI, offline tooling | MS-4, MS-5, MS-6, MS-7, MS-8, MS-12: offline tooling, no runtime consumers |
| tauri-schema-generator | T1 | schema generation, offline tooling | MS-4, MS-5, MS-6, MS-7, MS-8, MS-12: offline tooling, no runtime consumers |
| tauri-schema-worker | T1 | schema worker, offline tooling | MS-4, MS-5, MS-6, MS-7, MS-8, MS-12: offline tooling, no runtime consumers |
| restart | T1 | example app, offline | MS-4, MS-5, MS-6, MS-7, MS-8, MS-12: offline tooling, no runtime consumers |
| acl-tests | T1 | ACL test harness, offline | MS-4, MS-5, MS-6, MS-7, MS-8, MS-12: offline tooling, no runtime consumers |
| tauri_bench | T1 | benchmark tooling, offline | MS-4, MS-5, MS-6, MS-7, MS-8, MS-12: offline tooling, no runtime consumers |
| bench_cpu_intensive | T1 | benchmark example app, offline | MS-4, MS-5, MS-6, MS-7, MS-8, MS-12: offline tooling, no runtime consumers |
| bench_files_transfer | T1 | benchmark example app, offline | MS-4, MS-5, MS-6, MS-7, MS-8, MS-12: offline tooling, no runtime consumers |
| bench_helloworld | T1 | benchmark example app, offline | MS-4, MS-5, MS-6, MS-7, MS-8, MS-12: offline tooling, no runtime consumers |
| tauri-file-associations-demo | T1 | example app, offline | MS-4, MS-5, MS-6, MS-7, MS-8, MS-12: offline tooling, no runtime consumers |
| resources | T1 | example app, offline | MS-4, MS-5, MS-6, MS-7, MS-8, MS-12: offline tooling, no runtime consumers |
| api | T1 | example app, offline | MS-4, MS-5, MS-6, MS-7, MS-8, MS-12: offline tooling, no runtime consumers |
| tauri-plugin-sample | T1 | example plugin, offline | MS-4, MS-5, MS-6, MS-7, MS-8, MS-12: offline tooling, no runtime consumers |
