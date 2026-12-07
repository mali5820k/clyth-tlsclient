# TLS 1.3 client

Open an authenticated loopback or stream-based connection with the selected trust anchor, expected DNS identity and trusted verification time. The client supports X25519, ChaCha20-Poly1305 and RSA-PSS/SHA-256 CertificateVerify.

| Package | Compiler | Maturity | Direct package dependencies |
|---|---|---|---|
| `tlsclient@0.3.0` | Clyth V1.0.0 | Experimental | `sha256@0.1.0`, `tlskeys@0.1.0`, `tlsrecords@0.2.0`, `x25519@0.1.0`, `x509@0.2.0` |

## Install with clythp

Once the official release assets and reviewed registry index are public, run these commands in your application directory. Keep the generated `clyth.lock` with the application's source to pin the package closure.

```sh
registry=https://raw.githubusercontent.com/mali5820k/clythp-public-registry/main/clyth-repo-store.json
clythp --registry "$registry" lock tlsclient@0.3.0 -o clyth.lock
clythp sync clyth.lock --dest .clythp
clythp verify clyth.lock --dest .clythp
```

## Try the example

The packaged GET example connects to an independent local OpenSSL peer, checks a binary HTTP response and emits bad_certificate after a mismatched DNS identity. See the [example source](examples/get.clyth).

Use the installed Clyth V1.0.0 SDK and Python 3.11 or later. Set `CLYTH_OFFLINE_REGISTRY` to the extracted official offline source registry. The test uses Python SSL and the OpenSSL command-line tool to create a fresh local test CA. Permit local loopback connections for the test. Run from the repository root.

```sh
python3 tests/check.py --registry "$CLYTH_OFFLINE_REGISTRY"
```

The check compiles the current checkout, exercises the resulting executable and keeps the executable and application license metadata in `.build/check/`. 
The `--sources /path/to/checkouts` option resolves manually downloaded sibling package sources with the exact versions in release.lock and works without clythp.

## Build the example against a locked installation

From this repository, with `clythp` and `clythc` on PATH and the offline source mirror extracted, run the following commands. The public compiler verifies the local installation against `release.lock` before binding the modules.

```sh
mkdir -p .build
clythp --offline --registry "$CLYTH_OFFLINE_REGISTRY" sync release.lock --dest .clythp
clythc build examples/get.clyth --package-lock release.lock --package-dir .clythp -o .build/example
```

## Qualification and dependencies

Experimental restricted client profile. Testing uses one temporary CA. System-wide trust-store fallback and the separate native preview are independent configurations.

## Reproduce a source release

From a clean checkout, run `python3 build-release.py --out .build/release` with the installed SDK on PATH and a new output directory. See [RELEASING.md](RELEASING.md) for the independent artifact and versioning procedure.

## Licensing & Implementation Provenance

| File | Description |
|---|---|
| [LICENSE](LICENSE) | MIT license covering original Clyth contributions, adaptations, and modifications. |
| [UPSTREAM_PROVENANCE.md](UPSTREAM_PROVENANCE.md) | Technical provenance, pinned upstream commits, original authors, applicable licenses, adapted components, and Clyth-specific modifications. |
| [ExternalLicenses.json](ExternalLicenses.json) | Canonical machine-readable external licensing records, including applicable license texts and copyright notices. |
| [ExternalLicenses.md](ExternalLicenses.md) | Generated human-readable representation of the external licensing records. |

Applicable upstream license terms and copyright notices remain in effect for their respective components. Retain original notices and the generated `.licenses.json` when redistributing compiled modules or applications. Run `python3 scripts/render-licenses.py --check` to verify the local inventory.


### Upstream Acknowledgment & Maintenance Responsibility

Clyth gratefully acknowledges the original developers, maintainers, and contributors whose open-source implementations have contributed to the development of its compiler, standard library, and package ecosystem.

Where an upstream implementation has been ported, translated, or adapted into Clyth, the resulting implementation is independently developed and maintained by the Clyth project. These adaptations are not official upstream releases and do not imply endorsement, affiliation, or maintenance responsibility on the part of the original developers.

Bug reports, feature requests, performance concerns, and support requests specific to Clyth implementations should be directed to the respective Clyth repository rather than to the original upstream maintainers.

All applicable upstream copyrights, licensing terms, and implementation provenance are preserved and acknowledged.
