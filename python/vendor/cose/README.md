# cose (vendored)

This is [`cose` 0.9.dev8](https://pypi.org/project/cose/0.9.dev8/) from PyPI with one change:
`cose/algorithms.py` signs and verifies ES256, ES384 and ES512 through `cryptography`
instead of the pure-Python `ecdsa` package. Nothing else differs from the published wheel.

## Why it is vendored

`pycardano` requires `cose`, and `cose` 0.9.dev8 (its last release under that name) requires
`ecdsa`. `ecdsa` is affected by [GHSA-wj6h-64fc-37mp](https://github.com/advisories/GHSA-wj6h-64fc-37mp),
a timing side channel in P-256 signing, and has no fixed release.
This copy drops the `ecdsa` requirement, so the package no longer appears in any `uv.lock`
in this repository.

## What changed

- `_Ecdsa.sign` derives the key with `cryptography` and signs with RFC 6979 nonces, as before.
  It falls back to random nonces when the linked OpenSSL is older than 3.2.
- `_Ecdsa.verify` checks the signature with `cryptography`. A signature of the wrong length
  returns `False`. A public key that is not on the curve raises `ValueError`
  (upstream raised `ecdsa.errors.MalformedPointError`).
- Signatures keep the COSE wire format, the fixed-width concatenation `r || s`.
- `Es256.get_curve()`, `Es384.get_curve()` and `Es512.get_curve()` return `cryptography`
  curve objects, and `get_hash_func()` returns `cryptography` hash classes.

## How it is wired in

`python/x402/pyproject.toml` lists `cose` in the `cardano` extra and maps it to this directory
under `[tool.uv.sources]`. Projects that depend on `x402` by path pick up the same source.

The package published to PyPI cannot carry a path source, so `pip install "x402[cardano]"`
still resolves `cose` from PyPI, which installs `ecdsa`. x402 does not import `cose`, and PyCardano
uses it only for Ed25519 message signing (CIP-8), so the `ecdsa` code path is never reached.

## License

BSD 3-Clause, see [LICENSE](LICENSE). Copyright (c) 2018, Timothy Claeys and Henry-Joseph Audeoud.
