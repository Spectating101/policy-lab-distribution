# Evidence and reproduction

Research-report baseline: `730d1af`; figures below refer to underlying reports, not independently rerun in this packaging pass. The distribution manifest separately identifies the current packaging source revision.

| Claim | Primary repository source | Qualification |
|---|---|---|
| Public plausibility checks passed 99.0% of 2,880 fabricated site-months | Fabricated-site benchmark (private source reference; see [aggregate evidence](../evidence/AGGREGATES.json)), programme synthesis (private source reference; see [aggregate evidence](../evidence/AGGREGATES.json)) | Constructed adversarial data, not real fraud incidence or universal detection performance. |
| PVDAQ: 10% scaling blocked 1.2% vs 100%; best-day replay 0% vs 100%; clean prepared data blocked 1/168 | Corrected replication report (private source reference; see [aggregate evidence](../evidence/AGGREGATES.json)), results (private source reference; see [aggregate evidence](../evidence/AGGREGATES.json)) | Simulated independent record, planted faults, 146 of 168 complete months from two systems; negative readings require preparation; timestamp correction documented. |
| Twelve real site-months: 1,160,004 kWh; 0 mint without signatures, 6 with test signatures | Real meter run (private source reference; see [aggregate evidence](../evidence/AGGREGATES.json)) | Real public readings, test authority and attestors; no physical or legal authority. |
| Same test supply 871,479.996 SPK on both L2 testnets and Sepolia | L2 report (private source reference; see [aggregate evidence](../evidence/AGGREGATES.json)) | Test tokens only; no monetary or environmental value, and historical fee estimates are not current quotes. |
| Outside-data checkpoint L0 with replay and policy divergence | Current surface (private source reference; see [aggregate evidence](../evidence/AGGREGATES.json)), README (private source reference; see [aggregate evidence](../evidence/AGGREGATES.json)) | Public data checkpoint not the controlled interactive pack; R4 monetary performance untested. |

## Financial research limits

The programme's December 2026 synthesis reports that standard option-pricing calibration from irradiance gave 189% volatility at the Taiwan site, while dispersion after removing seasonality was 2.4–3.3 times smaller. The benchmark is not a market-price estimate; non-storable electricity requires contract-horizon price data and attention to mean reversion. These are reported research findings, not a recommendation to trade.

The chain supply of 871,479.99613818 SPK is recorded on all three test networks; the integer off-chain admitted amount of 871,480 is higher because each mint rounds down. The Ausgrid checkpoint covers 336 intervals, L0 assurance, an open-policy limit of 33.066 kWh and a blocked pilot decision; R4 remains untested. See the attached aggregate evidence.

## A five-minute external review

1. Open the [public browser demo](../try/index.html).
2. Run the [fictional challenge](../technical/work-sample.md) with the standalone Node 22 toolkit.
3. Review the [scoped acceptance replay](../technical/acceptance-review.md), including the original discrepancies and full input-generation commands.

The empirical and testnet studies are summary-only here; their source and detailed reproduction require authorized access. No private repository clone is required to reproduce the public fictional tests.

## Remaining gates

Independent utility/metrology record; independently controlled attestor keys; registry-specific double-counting agreement; external reviewer feedback; scope-specific legal and security review before any real-money or certificate-related use. A successful replay does not close these gates.

## Packaging-pass verification (2026-12-17)

- Canonical surface and preflight: PASS under Node 22.21.1.
- Fixture pipeline: exit 0, product_conforms=true, verified=true, problems=[]; ledger entry 1.
- Separate private monorepo verification (not a public installation requirement): full monorepo clean offline npm install blocked by missing cached tarball. Standalone npm package offline installation and 68/68 package tests subsequently passed. The demo was rerun with existing node_modules from a test worktree at the same baseline, with byte-identical package-lock.json; this is not proof of a clean install.
- Research benchmarks and public chain transactions were not independently rerun or re-queried.


## External access boundary

The source repositories are private. References to them are provenance, not public download instructions. The attached aggregate evidence is not a complete replication package; contact the maintainer for an authorized review. Use the included npm package and browser ZIP to reproduce the synthetic demo without repository access.
