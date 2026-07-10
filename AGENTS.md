# AGENTS.md

## Cursor Cloud specific instructions

HAMi is Kubernetes middleware (not a standalone app). It is one product built as three
Go binaries in this module (`github.com/Project-HAMi/HAMi`):

- `scheduler` (`cmd/scheduler`) — scheduler-extender HTTP server + mutating admission webhook.
- `nvidia-device-plugin` (`cmd/device-plugin/nvidia`) — Kubernetes device plugin.
- `vGPUmonitor` (`cmd/vGPUmonitor`) — in-container GPU monitor/limiter (DaemonSet).

Standard build/test/lint/run commands are documented in `CLAUDE.md` and the `Makefile`
(`make build`, `make test`, `make lint`, `make verify`). Prefer those; the notes below only
capture non-obvious caveats for this environment.

### Go toolchain caveat (important — affects `make test`)

`go.mod` pins `go 1.26.2`, but the base image ships Go 1.22, so Go auto-downloads the 1.26.2
toolchain. That auto-downloaded toolchain hits a known upstream bug
([golang/go#75031](https://github.com/golang/go/issues/75031), fixed in Go 1.27): it does not
provide a prebuilt `covdata`, so `go test -cover` (i.e. `make test`) fails with
`go: no such tool "covdata"` for the cgo packages (e.g. `pkg/device-plugin/.../cdi`,
`pkg/device-plugin/.../imex`, `pkg/monitor/nvidia`).

Fix (already applied persistently via `go env -w` in the update script):

```
go env -w GOTOOLCHAIN=go1.26.2+auto
```

If `make test` ever reports `no such tool "covdata"`, re-apply the command above.

### Lint

`make lint` auto-installs `golangci-lint` v2.12.2 into `$(go env GOPATH)/bin`
(`/home/ubuntu/go/bin`). Ensure that dir is on `PATH` before invoking, e.g.
`export PATH="$PATH:$(go env GOPATH)/bin"`.

### Running the binaries / services

- `./bin/<binary> version` and `--help` work standalone.
- The `scheduler` does NOT fully start without a real kube-apiserver: `Scheduler.Start()`
  blocks on informer `WaitForCacheSync` before the HTTP server binds. Likewise the
  device plugin needs a kubelet socket and `vGPUmonitor` needs NVML + a GPU. There is no GPU
  or cluster in this VM, so full service startup and true end-to-end require an external
  Kubernetes cluster with NVIDIA GPUs.
- The unit-test suite exercises the real scheduling (filter/score/bind/webhook) and
  device-allocation logic against fake Kubernetes clients (`make test`), which is the
  practical way to validate core behavior here.
- E2E tests require a live cluster: `make e2e-env-setup`, `make helm-deploy`, `make e2e-test`
  (driven by `KUBE_CONF` / `E2E_TYPE`).

### Docker image build

`make docker` compiles `libvgpu.so` from the `libvgpu` git submodule (HAMi-core) using a
CUDA base image; it is not needed for `make build`/`make test`/`make lint`. The update script
initializes the submodule so it is present when needed.
