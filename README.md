# Custom Hooks SDK for Workshop

Run host-managed setup scripts inside
[Workshop](https://ubuntu.com/workshop) containers.

The SDK mounts a host directory read-only at `~/.config/custom-hooks` and runs
`setup-project/run.sh` as the workshop user after the project directory is
mounted and plugs are connected. Keep your personal git, SSH, omp, and gh
configuration on the host and run it in the workshop on demand or during
workshop launch/refresh.

## Use

```yaml
# workshop.yaml
name: dev
base: ubuntu@24.04
sdks:
  - name: custom-hooks
    channel: latest/stable

actions:
  setup-project: |
    export HOOK_ROOT=/home/workshop/.config/custom-hooks/setup-project
    bash "$HOOK_ROOT/run.sh"
```

On the host, place your setup hook at
`~/.config/custom-hooks/setup-project/run.sh` (alongside any files it reads,
for example `~/.config/custom-hooks/setup-project/git/config`).

By default the `custom-hooks` plug is backed by an internal Workshop directory.
Point it at your host directory while the workshop is stopped:

```sh
workshop stop dev
workshop remount dev/custom-hooks:custom-hooks ~/.config/custom-hooks
workshop start dev
workshop run dev setup-project
```

The remount persists across workshop restarts and refreshes. After editing
host hook files, re-apply them with:

```sh
workshop run dev setup-project
```

`workshop refresh` does not rerun `setup-project` when the workshop definition
is unchanged; `workshop run` invokes the same host hook explicitly.

## What it does

`setup-project` runs `~/.config/custom-hooks/setup-project/run.sh` when present,
with `HOOK_ROOT` pointing at that directory. It exits successfully when no
script is supplied.

## Plugs

### `custom-hooks`

- Interface: `mount`
- Workshop target: `/home/workshop/.config/custom-hooks`
- Mode: `0o700`, read-only
- Purpose: exposes host-managed setup scripts and configuration to the workshop.

## Development and releases

```sh
sdkcraft pack
sdkcraft try
```

Then launch a workshop with `sdks: [{name: try-custom-hooks}]`. Pushing a
`vX.Y.Z` tag runs `.github/workflows/release-sdk.yml`, which packs and uploads
the SDK to `latest/stable`.

## License and copyright

Copyright 2026 Ryan Britton.

Licensed under the [MIT License](LICENSE).
