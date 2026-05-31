## CI Setup (plan for new setup including automatic releases)

### CI trigger

* Open Pull Request
  * Run tests on all major platforms (GitHub Actions)
  * Check clang-format and clang-tidy
  * Build snapshot builds (CircleCI)
* Merge to master
  * Run tests
     * Standard tests on all major platforms (GitHub Actions)
     * Examples tests on Linux (both experimental and non-experimental) (GitHub Actions)
  * Non-experimental build (GitHub Actions)
  * Build variants (GitHub Actions)
    * Tests on/off
    * Headless on/off
    * Manifold on/off
  * Build and distribute snapshots (CircleCI)
  * Check clang-format and clang-tidy
* Tag release
  * Build and distribute source tarball and release builds (CircleCI)

### Platforms

* Windows 64bit (MXE)
  * CircleCI for snapshots
  * Installer created via `cpack`
* Windows 64bit (MSYS2, test only)
  * Github Actions, no distribution
* MacOS
  * CircleCI for snapshots
  * Github Actions for tests, no distribution
* Linux AppImage
  * Build based on a [Docker Image](https://github.com/openscad/openscad/blob/master/scripts/docker/appimage-base/Dockerfile) with dependencies installed, Integrated into CircleCI build itself
  * CircleCI for snapshots
* Linux (test-only)
  * Github Actions, no distribution
* WASM
  * Build based on a [Docker image](https://github.com/openscad/openscad-wasm) with dependencies installed
  * CircleCI for snapshots
* Docker
  * Builds using various [Dockerfiles](https://github.com/openscad/docker-openscad/tree/main/openscad)
* Snap
  * Build via official snapcraft service
  * Snapshot build via [snapcraft.yaml](https://github.com/openscad/openscad/blob/master/snap/snapcraft.yaml)
  * Release build via separate [github repo](https://github.com/openscad/openscad-snap), needed by snapcraft
* Flatpak
  * Build via official flathub service (hosted on github)
  * Snapshot build not possible, manual beta build via [beta](https://github.com/flathub/org.openscad.OpenSCAD/tree/beta) branch
  * Release build via official [Flathub repo](https://github.com/flathub/org.openscad.OpenSCAD)
* Debian Packages
  * Build via OBS ([OpenSUSE Build Service](https://build.opensuse.org/package/show/home:t-paul/OpenSCAD))
    * Debian 12, 13, Testing, Unstable
    * Raspian 12, 13
    * Ubuntu 24.04, 24.10, 25.04, 25.10, 26.04
