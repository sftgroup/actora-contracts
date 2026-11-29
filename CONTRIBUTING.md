# Contributing

Thanks for your interest in Actora.

## Workflow

1. Fork the repository and create a topic branch.
2. Run the checks below before opening a pull request.
3. Sign off every commit with `git commit -s`.

## Checks

```bash
forge build
forge test
```

The frozen-ABI gate (`./tools/frozen-abi.sh`) compares ABIs against `legacy/`,
which is **not** part of this public mirror — it runs only in the private
upstream monorepo. Keep ABI changes deliberate; never edit `.frozen-abi/*` just
to silence a failure.

> **Public mirror notice.** This repository is a public mirror of a private
> monorepo; sourced files are overwritten on the next sync. Its CI is a public
> subset of the upstream gate, so a green check here does **not** guarantee the
> upstream (private) pipeline passes.

Contract changes must ship with tests under `test/`.

## Developer Certificate of Origin

All commits must include a `Signed-off-by` line, certifying the
Developer Certificate of Origin 1.1 (<https://developercertificate.org/>).

## License

By contributing you agree that your contributions are licensed under the MIT
License. The "Actora" name and logo are not licensed — see [TRADEMARK.md](./TRADEMARK.md).
