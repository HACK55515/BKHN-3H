# BKHN-Trinity Handshake Protocol (`BKHN-3H`) v3.0

A cross-platform cryptographic handshake protocol combining the **BACH-KLEF (`ZJBACHDKEFLGMNST`)** hexadecimal translation cipher, **Android hardware sensor entropy** (Kotlin + C++ & Rust NDK JNI bridges), **3-headed UTF-8 Unicode/Emoji framing**, and **Wireshark / CLI packet inspection tooling**.

## Repository Layout

```text
bkhn-trinity-protocol/
├── python_server/
│   ├── __init__.py
│   ├── bkhn_cipher.py              # Core BKHN-1 cipher, sensor entropy, & HMAC emoji framing
│   └── bkhn_server.py              # Multi-threaded TCP server with ReplayGuard & RST handling
├── android_kotlin/
│   ├── build.gradle.kts            # Android library + CMake NDK build configuration
│   ├── consumer-rules.pro          # R8 / ProGuard keep rules (including NativeBridge JNI)
│   └── src/main/
│       ├── AndroidManifest.xml     # Permissions & optional hardware sensor features
│       ├── cpp/
│       │   ├── CMakeLists.txt      # C++17 NDK build file linking libandroid & liblog
│       │   └── bkhn_sensor_jni.cpp # Hardware ASensorManager burst poller & C++ encoder
│       └── java/com/bkhn/trinity/
│           └── BkhnTrinityClient.kt # Unified Kotlin + Rust/C++ NDK JNI client
├── android_native_rust/
│   ├── Cargo.toml                  # Rust cdylib crate (jni, ndk, sha2, hmac, getrandom)
│   └── src/lib.rs                  # Native Rust ASensorManager poller & HMAC frame signer
├── tools/
│   ├── bkhn3h.lua                  # Wireshark Lua dissector for TCP port 9333
│   └── bkhn_sniffer.py             # Live CLI wire dissector & UTF-8 hex byte dumper
├── tests/
│   └── test_bkhn_protocol.py       # Unit, sniffer, & live TCP socket integration tests
├── .github/workflows/
│   └── ci.yml                      # GitHub Actions CI pipeline
├── pyproject.toml
└── README.md
```
