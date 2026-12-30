# Installation and runtime prerequisites

## Offline pattern

The bundled Amass JSON-line fixture is normalized with Python's standard library. It does not require Amass, credentials, network access, or a domain:

```bash
python examples/pattern.py
python -m unittest discover -s tests -v
```

## Optional Amass v5.1.1

The README records a historical v5.1.1 installation from a size-verified upstream tarball. The cookbook does not execute Amass or validate current release assets. For an authorized live deployment, obtain the exact v5.1.1 release asset from the official [OWASP Amass repository](https://github.com/owasp-amass/amass), verify its published checksum/signature where provided, and install the binary into an isolated user-owned tools directory. Do not download an arbitrary mirror or replace a pinned release with a moving latest build.

Verify the installed binary with its version/help command before use. Keep passive enumeration separate from active techniques; use only domains you own or are explicitly authorized to research. Preserve the source, mode, query scope, time, version, and terms with any collected result.

**Status: offline fixture runnable; Amass v5.1.1 binary installation and live passive enumeration are not validated by this cookbook.**
