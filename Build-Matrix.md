_Last update: 2025-09-08_

| Where     | Platform                     | Compiler                   | CMake  | Qt        | lib3mf | Python          |
|-----------|------------------------------|----------------------------|--------|-----------|--------|-----------------|
| [CircleCI](https://app.circleci.com/pipelines/github/openscad/openscad?branch=master)  | MacOS x86_64/arm64                       | AppleClang 17.0.0.17000404 (Xcode 26.1.1)| 4.2.1 | Qt6 ✅    | v2     | no              |
| [CircleCI](https://app.circleci.com/pipelines/github/openscad/openscad?branch=master)  | Windows x86_64 (MXE)                | GNU 13.2.0                 | 3.27.5 | Qt5       | v1     | no              |
| [CircleCI](https://app.circleci.com/pipelines/github/openscad/openscad?branch=master)  | Linux (AppImage @ 22.04)     | GNU 11.4.0                 | 3.22.1 🔴 | Qt5       | v1     | 3.10.12 / venv  |
| [CircleCI](https://app.circleci.com/pipelines/github/openscad/openscad?branch=master)  | WASM                         | Emscripten/Clang 17.0.0    | 3.22.1 | N/A       | N/A    | N/A             |
| Snapcraft | Snap (Nighly @ core24)       | Clang 18.1.3               | 3.31.6    | Qt5       | v2     | 3.12.3 / core   |
| Flathub   | Flatpak (Beta @ 6.8)         | GNU 14.2.0                 | 3.31.5    | Qt6 ✅    | v2     | 3.12.9 / venv   |
| ci.o.org  | Docker (dev @ bookworm-slim) | GNU 12.2.0                 | 3.25.1    | Qt5       | v1     | no              |
| OBS       | Debian 11/x86_64             | GNU 10.2.1 🔴              | 3.22.1 🔴 | Qt5.15.2  | v1     | 3.9.2 / native  |
| OBS       | Raspbian 11/aarch64          | GNU 10.2.1 🔴              | 3.22.1 🔴 | Qt5.15.2  | v1     | 3.9.2 / native  |
| OBS       | Debian 12/x86_64             | GNU 12.2.0                 | 3.25.1    | Qt5.15.8  | v1     | 3.11.2 / native |
| OBS       | Raspbian 12/aarch64          | GNU 12.2.0                 | 3.25.1    | Qt5.15.8  | v1     | 3.11.2 / native |
| OBS       | Debian 13/x86_64/aarch64     | GNU 14.2.0                 | 3.31.6    | Qt5.15.15 | v1     | 3.13.5 / native |
| OBS       | Ubuntu 22.04/x86_64/aarch64  | GNU 11.2.0                 | 3.22.1 🔴 | Qt5.15.3  | v1     | 3.10.4 / native |
| OBS       | Ubuntu 23.10/x86_64/aarch64  | GNU 13.2.0                 | 3.27.4    | Qt5.15.10 | v1     | 3.11.4 / native |
| OBS       | Ubuntu 24.04/x86_64/aarch64  | GNU 13.2.0                 | 3.28.3    | Qt5.15.13 | v1     | 3.12.3 / native |
| OBS       | Ubuntu 24.10/x86_64/aarch64  | GNU 14.2.0                 | 3.30.3    | Qt5.15.15 | v1     | 3.12.6 / native |
| OBS       | Ubuntu 25.04/x86_64/aarch64  | GNU 14.2.0                 | 3.31.6    | Qt5.15.15 | v1     | 3.13.3 / native |
