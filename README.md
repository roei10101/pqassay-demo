# pqassay demo

A small nginx TLS server, gated by
[pqassay](https://github.com/roei10101/pqassay), with three pull requests
that migrate it to the hybrid post-quantum key exchange `X25519MLKEM768`.
Each pull request has the report that pqassay posted on it.

| Pull request | Change to `ssl_ecdh_curve` | pqassay verdict | Why |
| --- | --- | --- | --- |
| [#1 Migrate TLS to X25519MLKEM768](https://github.com/roei10101/pqassay-demo/pull/1) | `"X25519MLKEM768 / X25519:P-256"` | pass | Hybrid first, with a classical fallback that every reference client can use. |
| [#2 Post-quantum only TLS](https://github.com/roei10101/pqassay-demo/pull/2) | `X25519MLKEM768` | fail | Drops the classical groups: OpenSSL 3.0, Java 21 and Go, rustls and BoringSSL clients without post-quantum support cannot connect. |
| [#3 Add X25519MLKEM768](https://github.com/roei10101/pqassay-demo/pull/3) | `X25519MLKEM768:X25519:P-256` | pass with a warning | A client that sends an X25519 key share first stays on classical key exchange, although it also supports the hybrid group. |

All three changes are one line, and all three start and serve requests.
The differences only show up when real clients connect, which is what
pqassay does: it builds the server from the pull request, starts it in an
isolated container with no network access and no secrets, and runs TLS
handshakes against it with OpenSSL 3.5, 4.1 and 3.0, Go, rustls, Java 27
and 21, and BoringSSL.

## Files

- [`server/`](server): the application, an nginx image built from Ubuntu
  26.04 (system OpenSSL 3.5).
- [`pqassay.yml`](pqassay.yml): tells pqassay how to build and reach the
  server.
- [`.github/workflows/pqassay.yml`](.github/workflows/pqassay.yml): the
  workflow that runs pqassay on every pull request.
- [`.github/workflows/pqassay-main.yml`](.github/workflows/pqassay-main.yml):
  checks `main` after every push and keeps a signed evidence pack of the
  result (artifact `pqassay-evidence`). `main` is the server before the
  migration, so this run fails on purpose: its evidence pack records that
  the migration has not landed yet.

## Use it in your repository

Copy `pqassay.yml` and the workflow, then point `pqassay.yml` at your own
Dockerfile and port. The workflow uses `pull_request_target`: the workflow
and `pqassay.yml` come from the base branch, and the pull request's code is
only used as a `docker build` context, so a pull request cannot switch the
gate off.

On a public repository, GitHub blocks `pull_request_target` by default
since 2 December 2026. Allow it for this one workflow in **Settings >
Actions > Policies > New policy**, or use the `pull_request` mode. See the [quick start](https://github.com/roei10101/pqassay#quick-start)
and [docs/usage.md](https://github.com/roei10101/pqassay/blob/main/docs/usage.md)
for the details, the simpler `pull_request` mode and pinning the action to a
commit SHA.

## Try it locally

From a checkout of one of the pull request branches (needs Docker and
Python 3.10 or later):

```sh
git clone --depth 1 --branch v0.2.0 https://github.com/roei10101/pqassay /tmp/pqassay
python3 /tmp/pqassay/checks/pqassay.py --config pqassay.yml
```
