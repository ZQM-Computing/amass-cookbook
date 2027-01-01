# Amass Cookbook — normalize passive subdomain-enumeration output

<!-- ZQM-START -->
<!-- markdownlint-disable MD033 -->
<p align="center">
  <strong>ZQM Computing — Geospatial Engineering & Scientific Computing</strong><br>
  <a href="https://github.com/ZQM-Computing">ZQM Computing</a>
</p>
<!-- markdownlint-enable MD033 -->
<!-- ZQM-END -->

![License: MIT](https://img.shields.io/badge/License-MIT-yellow.svg)

## Purpose and scope

A **Amass cookbook** for passive subdomain enumeration and graph output. Patterns are drawn from the ZQM fleet's Amass v5.1.1 installs (size-exact tarball) and its passive demo against zqmlabs.com only, whose FQDN list contained only the apex. Note: a keyless passive enum took about 14 minutes on the fleet — output lands at the end, climbing CPU means it is progressing. It is intended for OSINT practitioners who map subdomains and infrastructure passively. Validate each pattern against your own data, software versions, and operating environment before adopting it.

## Status

**Status:** Active, public — first pattern pass landed. The offline pattern below is runnable; live-tool passes remain planned.

**What this repository is:** Amass patterns — see the table below.

**What it contributes:** Part of the ZQM Computing geospatial portfolio. The umbrella index for the series is [geospatial-cookbooks](https://github.com/ZQM-Computing/geospatial-cookbooks).

**Standing:** This repository is maintained independently. Automated checks cover only the paths and environments configured in its workflows; they do not establish production readiness or operational certification.

## Who this is for

OSINT practitioners who map subdomains and infrastructure passively.

## Installation

See [docs/installation.md](docs/installation.md) for software setup, platform prerequisites, and verification boundaries.

For the defensive operating pattern, see [Own-domain inventory with Amass](docs/own-domain-inventory.md).

## Prerequisites

None of the items below are required for the offline pattern; they apply to live-tool passes.

- Amass v5.1.1
- An in-scope domain you own or are authorized to research
- Bash or PowerShell

## Quickstart

The only runnable pattern normalizes one bundled Amass JSON line into a flat FQDN record. From the repository root:

```bash
python examples/pattern.py
python -m unittest discover -s tests
```

Expected result: the offline fixture is parsed and emitted as a normalized JSON record. No credentials, network calls, or Amass binary are required. This does not run enumeration or contact any domain/infrastructure. The documented passive demo against zqmlabs.com is historical context only; its output contained the apex FQDN only and is not the offline fixture's result.

## Examples / Patterns

One offline pattern is runnable now. It uses bundled fixture data; no credentials, network calls, or upstream binaries are required.

| # | Example | What it demonstrates | Status |
|---|---------|----------------------|--------|
| 01 | `examples/pattern.py` | Normalize one Amass JSON line into a flat FQDN record. | Runnable offline with bundled fixture |
| 02+ | planned live-tool passes | Documented in the original roadmap notes | Not written |

## Repository layout

```text
amass-cookbook/
├── examples/          # runnable offline pattern
├── tests/             # stdlib unittest checks
├── README.md
└── LICENSE
```

## Verification

Run from the repository root:

```bash
python examples/pattern.py
python -m unittest discover -s tests
```

The pattern contains original MIT code only; the upstream tool keeps its own license and is not bundled here.

## Validation

The repository's documented offline standard-library test path checks the bundled JSON-line transformation and serialization; the offline pattern does not launch Amass. The README's fleet installation and passive enumeration observations are not a current runtime test of this repository. Live-tool behavior, source coverage, graph output, and the exact Amass v5.1.1 invocation remain outside the verified offline path. Keep the passive-only boundary explicit.

## Coordinate reference systems and spatial semantics

The offline fixture normalizes a fully qualified domain name and does not create geographic coordinates or perform spatial analysis. No CRS/SRID, coordinate order, or units apply. DNS/domain relationships do not establish physical location; any separate geolocation enrichment must cite its source, accuracy, timestamp, and uncertainty.

## Data provenance and licensing

The bundled JSON-line record is a synthetic/offline normalization fixture. The README separately records a historical passive demo against zqmlabs.com whose FQDN list contained only the apex; do not conflate that observation with fixture coverage or current domain state. Limit live enumeration to domains you own or are authorized to research, and preserve collection mode, query scope, timestamp, tool version, and source terms. Repository code and fixture are MIT-licensed; Amass and third-party data retain their own licenses and terms.

## Performance and operational limits

The offline pattern processes one JSON line and establishes no enumeration speed or coverage. The README's approximately 14-minute keyless passive fleet observation is a historical timing, not a benchmark or service-level expectation. Enumeration output may arrive only after the run completes. Do not increase source load or add active techniques to work around slow results.

## Security

Use passive collection only within an owned or explicitly authorized scope. Keep API keys and service credentials out of source control, shell history, and logs. Do not use active scanning or intrusive techniques under this cookbook's stated passive scope. Treat discovered hostnames and infrastructure relationships as potentially sensitive; minimize retention and review before publication. The offline fixture requires no secrets or network access.

## Relationships

- **Passive source normalization:** [theHarvester cookbook](https://github.com/ZQM-Computing/theharvester-cookbook) and [SpiderFoot cookbook](https://github.com/ZQM-Computing/spiderfoot-cookbook) document separate offline fixture transformations.
- **Permitted web extraction:** [Scrapy cookbook](https://github.com/ZQM-Computing/scrapy-cookbook) covers robots-respecting site scraping, a distinct collection workflow.
- **Documentation relationship:** [geospatial-cookbooks](https://github.com/ZQM-Computing/geospatial-cookbooks) indexes the series.

## More from this series

- [theharvester-cookbook](https://github.com/ZQM-Computing/theharvester-cookbook) — Passive reconnaissance: domains, emails, and hosts from public sources
- [spiderfoot-cookbook](https://github.com/ZQM-Computing/spiderfoot-cookbook) — Passive OSINT automation as a service
- [shodan-cookbook](https://github.com/ZQM-Computing/shodan-cookbook) — Internet-device search from the command line

## Maintenance

Maintained independently by ZQM Computing. The documented fleet version is Amass v5.1.1, installed from a size-verified tarball. The offline fixture/test path does not require the upstream binary. Recheck the exact version, passive source configuration, and authorized domain scope before adding or running live patterns.

## Contributing

A contributing guide lands with the first pattern pass. Report security issues to <zqmcomputing@gmail.com> — please do not open a public issue for those.

## License

MIT — see [LICENSE](LICENSE). Amass and third-party source data retain their own terms.
