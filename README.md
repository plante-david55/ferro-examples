# Ferro Examples (`ferro.toml`)

Starter [`ferro.toml`](https://ferro.calyro.io/docs/ferro-toml) pipelines and pre-push offload setups for [**Ferro**](https://ferro.calyro.io) — a flat-fee control plane for running GitHub CI and pre-push terminal builds (`ferro run`) on Linux servers you own or rent (Hetzner, OVHcloud, Vultr, AWS, GCP, or bare metal).

> **Quick note on scope:** Ferro pipelines are defined in `ferro.toml` (it does not parse `.github/workflows/*.yml`). If you are evaluating whether self-hosted Linux servers beat GitHub-hosted runners for your monthly volume, check the public [2026 GitHub Actions Cost Calculator](https://ferro.calyro.io/github-actions-cost-calculator) first — it tells you plainly when hosted runners are cheaper.

## Included Templates

| Directory | Stack | What it shows |
| --- | --- | --- |
| [`rust/`](./rust/ferro.toml) | Rust / Cargo workspace | Pre-push `ferro run "cargo test --workspace"`, warm `target/` NVMe cache keyed by `Cargo.lock`, parallel `fmt`/`clippy`/`test` steps |
| [`bun-nextjs/`](./bun-nextjs/ferro.toml) | Bun + TypeScript / Next.js | Warm `node_modules` cache, `cancel_in_progress`, parallel `lint`, `typecheck`, and `bun test` steps |
| [`go/`](./go/ferro.toml) | Go | `go vet` + `go test -race ./...` with `auto_accel` toolchain caching and branch filters |
| [`python/`](./python/ferro.toml) | Python + `uv` | Warm `.venv` cache keyed by `uv.lock`, `ruff check`, and `pytest` |
| [`postgres-services/`](./postgres-services/ferro.toml) | Sibling Postgres container | `[[pipeline.services]]` running `postgres:16-alpine` with `pg_isready` health check alongside integration tests |

## Quickstart

1. Install the `ferro-agent` daemon on your Linux x64/arm64 box and the `ferro` CLI on your workstation: [Quickstart docs](https://ferro.calyro.io/docs/quickstart).
2. Copy one of the templates into the root of your repository as `ferro.toml` and update `project = "..."` to match your Ferro project slug.
3. Offload a run from your laptop before pushing:

```bash
ferro run
# or run any ad-hoc command against your warm Linux cache:
ferro run "cargo test --workspace"
```

## Documentation & Links

- Website: [ferro.calyro.io](https://ferro.calyro.io)
- Quickstart: [ferro.calyro.io/docs/quickstart](https://ferro.calyro.io/docs/quickstart)
- `ferro.toml` reference: [ferro.calyro.io/docs/ferro-toml](https://ferro.calyro.io/docs/ferro-toml)
- Remote `cargo test` guide: [ferro.calyro.io/docs/guides/remote-cargo-test](https://ferro.calyro.io/docs/guides/remote-cargo-test)
- Security model (`systemd-run` / `bwrap` + cgroup v2): [ferro.calyro.io/docs/security-model](https://ferro.calyro.io/docs/security-model)
- Built by [Calyro](https://calyro.io) (Québec, Canada)

## License

MIT — see [LICENSE](./LICENSE).
