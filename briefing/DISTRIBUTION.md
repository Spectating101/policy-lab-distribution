# Software distribution — evaluator quickstart

Four delivery formats, with no token sale, wallet or account required.

| Deliverable | Audience | Scope |
|---|---|---|
| Public workbench | Hiring teams, researchers | Interactive research cases at https://spectating101.github.io/policy-lab-distribution/try/index.html |
| policy-lab-offline-web.zip | Solar analysts, evaluators | Extract all files, open index.html, load synthetic example or local CSV. The browser screen is not physical authentication. |
| policy-lab-verification-0.1.0-rc.2.tgz | Developers | Offline Node 22 CLI and JS API; no npm registry dependencies. |
| spk_derivatives-0.5.0-py3-none-any.whl | Quantitative researchers | Historical derivatives pricing models; separate from verification, not an energy valuation oracle. |

## Install from the files

In a new directory with Node 22.12 or newer within Node 22:

```sh
npm init -y
npm install --offline --ignore-scripts ./policy-lab-verification-0.1.0-rc.2.tgz
npx --no-install policy-lab --help
```

**Python research release candidate:** requires Python >=3.11. Clean installed-wheel smoke tests passed on Python 3.11.14, 3.12.12 and 3.13.5. Full behavioral compatibility and historical API migration remain unverified. Install the downloaded wheel directly: the PyPI name still points to historical 0.2.0, not this 0.5.0 candidate.

```sh
python -m venv .venv
# Activate the virtual environment for your operating system.
python -m pip install ./spk_derivatives-0.5.0-py3-none-any.whl
spk-derivatives price --spot 100 --strike 100 --volatility .2 --years 1 --rate .05 --steps 100
```

The numerical illustration uses declared hypothetical parameters, not observed prices or a recommended trading model. The [evidence guide](EVIDENCE.md) explains why irradiance-derived volatility should not be treated as observed market-price volatility.

## Maintainer build (authorized source access only)

Use Node 22, Python with the build/setuptools/wheel packages available, and run from repository root:

```sh
python3 scripts/build_external_distribution.py --out out/external-kit-new
```

The output directory must not exist. The zip contains the two packages, offline web app, selected briefing files and SHA-256 manifest tied to a source revision. The exported briefing includes selected aggregate evidence; full reproduction requires authorized source access. The build never publishes anything. A dirty source is explicitly flagged in the manifest. Review licensing, namespace ownership, version bump and test results before a public registry release.

## Validation, 17 December 2026

- Standalone npm suite: 68/68 passed.
- Fresh offline npm consumer installed the tarball; CLI help and a deliberately double-counted synthetic claim worked (expected exit 2 and two review files).
- Python wheel built and installed into a separate virtual environment with pre-existing system dependencies, imported from the wheel installation, and returned a finite binomial price (10.430611662249113). Earlier network timeouts and a warning in the existing environment were superseded by a successful clean Python 3.13.5 installation. pip check returned no broken requirements; the installed CLI reproduced the binomial price and a seeded Monte Carlo result (10.345182037175292, 95% interval 10.055783017886228–10.634581056464356). No warning appeared in the clean smoke test.
- Offline browser code is the same package demo covered by the standalone suite; no new manual cross-browser review. No new registry publication was performed. The project documentation and versioned GitHub research release are public.

## Licensing

The Python wheel and npm toolkit declare MIT licensing and include their software license. The offline browser ZIP includes the same MIT software license. This does not grant rights to third-party meter records or imply that the private repository is publicly accessible. The release kit contains selected research summaries, not raw third-party data.

## Public release

The same build generates `index.html` and `try/` alongside the release assets, plus `solarpunk-static-site.zip`, an allowlisted deployment candidate with a site checksum manifest. Serve the output directory with a static web server or open the landing page locally. Only the allowlisted output is intended for review; do not publish the private source tree. The original research archive is immutable; this live documentation incorporates subsequent clarifications.


## External access boundary

The source repositories are private. References to them are provenance, not public download instructions. The attached aggregate evidence is not a complete replication package; contact the maintainer for an authorized review. Use the included npm package and browser ZIP to reproduce the synthetic demo without repository access.

## Additional public research replay

See [acceptance exercise scope and commands](../technical/acceptance-review.md) and [versioned research release](https://github.com/Spectating101/policy-lab-distribution/releases/tag/research-2026-12-17). The GitHub release has seven assets, including two manifests and the fictional challenge. The original archive manifest applies to the frozen release, not these updated live documentation pages; see [PUBLIC_MANIFEST.json](../PUBLIC_MANIFEST.json) for current site hashes.
