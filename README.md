# setup-mkcert

GitHub Action that installs [mkcert](https://github.com/FiloSottile/mkcert) and trusts its local CA, so jobs can
serve locally-trusted HTTPS (e.g. `https://*.myapp.test` for end-to-end tests).

- Downloads the official release binary (v1.4.4) and verifies its SHA-256 — no `apt-get update`, no Homebrew.
- Runs `mkcert -install`: the CA lands in the system trust store and, on Linux, in Chrome/Chromium's NSS database
  (`~/.pki/nssdb`, created if missing; installs `libnss3-tools` if `certutil` is missing), so Playwright's Chromium
  trusts it too.
- Puts `mkcert` on `PATH` for later steps.

Runners: Linux (x64, ARM64, ARM) and macOS (x64, ARM64).

## Usage

```yaml
- id: mkcert
  uses: mstaack/setup-mkcert@v1

- run: mkcert -cert-file cert.pem -key-file key.pem "*.myapp.test" myapp.test

# Node does not read the system trust store:
- run: echo "NODE_EXTRA_CA_CERTS=${{ steps.mkcert.outputs.ca-cert }}" >> "$GITHUB_ENV"
```

## Inputs

| Name | Default | Description |
|---|---|---|
| `install-ca` | `true` | Run `mkcert -install` (create the CA and trust it). `false` only installs the binary. |

## Outputs

| Name | Description |
|---|---|
| `caroot` | CA directory (`mkcert -CAROOT`) |
| `ca-cert` | Path of `rootCA.pem` |

## License

MIT
