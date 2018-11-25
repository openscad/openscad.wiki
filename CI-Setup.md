# Travis [![Travis (master)](https://img.shields.io/travis/openscad/openscad/master.svg?logo=travis&logoColor=black&colorA=f9d72c&style=plastic)](https://travis-ci.org/openscad/openscad/)
URL: https://travis-ci.org/openscad/openscad

Configured via [`.travis.yml`](https://github.com/openscad/openscad/blob/master/.travis.yml) in the github repo. Builds all commits and pull requests.
## Ubuntu 14.04 LTS (trusty)
* gcc 4.8.4
* additional repo with lib3mf from [OBS](http://download.opensuse.org/repositories/home:/t-paul:/lib3mf/xUbuntu_14.04/)
## Ubuntu 16.04 LTS (xenial)
* gcc 5.4.0
* additional repo with lib3mf from [OBS](http://download.opensuse.org/repositories/home:/t-paul:/lib3mf/xUbuntu_16.04/)
## MacOS 10.13.3 (High Sierra)
* toolchain is Xcode-9.4.1
* build is using Homebrew
* additional repo with lib3mf from [homebrew-tap](https://github.com/openscad/homebrew-tap)

# CircleCI [![CircleCI (master)](https://img.shields.io/circleci/project/github/openscad/openscad/master.svg?logo=circleci&logoColor=black&colorA=f9d72c&style=plastic)](https://circleci.com/gh/openscad/openscad/tree/master)
URL: https://circleci.com/gh/openscad/workflows/openscad

Docker based build for Windows application using MXE, configured via [`.circleci/config.yml`](https://github.com/openscad/openscad/blob/master/.circleci/config.yml). Builds every commit and pull request, artifacts are stored for 6 month on the CircleCI servers. This does not run the test suite.

The CircleCI build of the main OpenSCAD repo uses the `mxe-{i686|x86_64}-deps` containers

* gcc 7.3.0
* using [openscad-snapshot-build](https://github.com/openscad/mxe/tree/openscad-snapshot-build) branch of the cloned MXE repo, currently with added `lib3mf` and `opencsg-1.4.2`

The containers defined in the [docker-openscad](https://github.com/openscad/docker-openscad) repo, which are pushed to docker hub
* `mxe-requirements` -> base Linux setup
* `mxe-{i686|x86_64}-gcc` -> builds GCC, currently using plugins/gcc7
* `mxe-{i686|x86_64}-deps` -> builds all OpenSCAD dependencies
* `mxe-{i686|x86_64}-openscad` -> builds OpenSCAD application

# AppVeyor [![AppVeyor (master)](https://img.shields.io/appveyor/ci/kintel/openscad/master.svg?logo=appveyor&logoColor=black&colorA=f9d72c&style=plastic)](https://ci.appveyor.com/project/kintel/openscad)
URL: https://ci.appveyor.com/project/kintel/openscad

Builds OpenSCAD on Windows via the MSYS2 environment and runs the test suite (currently lib3mf is disabled as there are no MSYS2 packages for lib3mf). Configured via [`appveyor.yml`](https://github.com/openscad/openscad/blob/master/appveyor.yml).
The test results are uploaded as AppVeyor build artifacts, so on test failures the HTML can be downloaded and viewed locally.

# Coverity Scan [![Coverity Scan](https://img.shields.io/coverity/scan/2510.svg?colorA=f9d72c&logoColor=black&style=plastic)](https://scan.coverity.com/projects/2510)
Static code analysis based on commits to the `coverity_scan` branch. This branch is just manually tracking `master` currently.