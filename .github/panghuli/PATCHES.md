# Fork patches

Upstream base: `MetaCubeX/sing-tun@meta` at `28b73db26483ea2360c2890c510d1737fc4bf5cc` (after `v0.4.29`). Consumed only by `panghuli-studio/mihomo`, which pins an exact commit of `dev` with a `replace` directive.

| Patch | Reason | Reference | Status |
| --- | --- | --- | --- |
| Replace the Go callback that `memmod` installs for `RtlPcToFileHeader` with an assembly routine (`windows/amd64`, `windows/386`) | The callback entered the Go runtime with the Windows loader lock held and deadlocked the whole process shortly after the TUN came up | [MetaCubeX/sing-tun#36](https://github.com/MetaCubeX/sing-tun/pull/36) by `cbrscn`; report [MetaCubeX/mihomo#3300](https://github.com/MetaCubeX/mihomo/issues/3300) | Not merged upstream |

`windows/arm` and `windows/arm64` still use the Go callback and keep the defect; no release of ours runs `memmod` on them.

## Syncing upstream

When mihomo needs a newer `sing-tun`, merge the upstream tag into `dev` through a PR, keeping upstream ancestry, then move the `replace` pin in mihomo. Once upstream fixes the hook, drop this patch and remove the `replace` directive.

The upstream `lint` and `test` workflows are disabled in this fork; `panghuli-ci.yml` is the gate.

Licensing is unchanged: see `LICENSE` (GPL-3.0-or-later); the `memmod` files carry their own MIT SPDX headers.
