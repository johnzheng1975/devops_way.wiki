## Challenge
- Istio-proxy build environment is difficult to set up, easy to fail. It costs time since different istio-proxy has different  environment.

## Analyze
- Actually, we can know exact bazel version, and exact llvm version. 
  Here is details:
  - *Bazel version*: 
    - From: ..\istioproxy1.4\.bazelversion
    - Value: 1.1.0
  - *Llvm version*:
    - From: ..\istioproxy1.4\scripts\check-style.sh
    - Value: CLANG_VERSION_REQUIRED="9.0.0"

- And, we can know how to install environment: 
  Here is details:  
  - Refer to ..\istioproxy1.4\scripts\check-style.sh
  - Other script under ..\istioproxy1.4\scripts is also very valuable.

- Know Go version
  - From: ..\go.mod
  - Value: `go 1.12`

- Know based envoy version
  - From: ..\WORKSPACE
  - Value: `ENVOY_SHA = "524ab4cfd64ad6c9b9fb24f1ff0f79cabcc7d0ed"`

- Know build image
  - From: ..\istioproxy1.4\.bazelrc
  - Value: `build:docker-sandbox --experimental_docker_image=envoyproxy/envoy-build@sha256:3ca8acc35fdb57ab26e1bb5f9488f37095f45acd77a12602510410dbefa00b58`
  - Note: need add envoy-build*-ubuntu*

- Why still build fail?
  - Answer: Need initialize build environment after enter into container.
  - Refer to: ..\istioproxy1.4\prow\proxy-presubmit.sh
```
WD=$(dirname $0)
WD=$(cd $WD; pwd)
ROOT=$(dirname $WD)

#######################################
# Presubmit script triggered by Prow. #
#######################################

source "${WD}/proxy-common.inc"

echo 'Code Check'
make lint

echo 'Bazel Build'
make build

echo 'Bazel Tests'
make test
```
