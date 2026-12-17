# Evidence before issuance
## SolarPunk / Policy Lab — research and engineering brief

**Public reproducibility:** the synthetic CLI/browser demonstrations and scoped acceptance replay are executable from the public distribution. The PVDAQ, meter and testnet research results below are reported summaries; full reproduction needs authorized source access.

**Research question:** When can a renewable electricity measurement justify a financial or accounting claim?

SolarPunk began as an energy-linked monetary hypothesis. The research found that energy expenditure does not establish a reliable price anchor and that renewable electricity's time, location, storage and verification constraints matter. The surviving proposition is narrower and testable: an energy claim must be bounded by independently authenticated evidence and explicit rules.

Policy Lab implements this as a research workbench with MIT-licensed software release candidates. Its deterministic engine separates source evidence, assurance, policy admission, quantity limits and settlement, preserving a replayable decision. The SPK reference application demonstrates hour-level claim issuance and overlap rejection on test networks. No token is being marketed.

### Selected documented results

| Research / engineering evidence | Result |
|---|---|
| Fabricated-site benchmark | 99.0% of 2,880 constructed site-months passed the public-data checks; plausibility is not proof of existence. |
| Independent-record experiment | In a corrected PVDAQ replication on 12 systems and 168 complete system-months, 10% scaled readings were blocked in 1.2% of cases without a reference record and 100% with a simulated independent record; replay of the best day went from 0% to 100%. |
| Real public meter-data pipeline | 1,160,004 kWh across 12 site-months; no issuance without independent signatures; six sites admitted with test authority signatures, six held on data-quality findings. |
| Public testnet engineering | The recorded test-signed runs reproduced a supply of 871,479.99613818 SPK on Ethereum Sepolia, Base Sepolia and Arbitrum Sepolia (871,480 SPK admitted off-chain, rounded down per mint). Replay, overlap and single-signature rejection are documented; these are test tokens only. |
| Policy Lab outside-data checkpoint | Ausgrid public evidence (actual L0), 336 intervals: deterministic replay; open policy admits up to 33.066 kWh, pilot policy blocks. No promotion to operator authentication. |

These are repository-reported results, not independently endorsed performance. The reference record is simulated; attacks are planted, and the sample is not representative. PVDAQ observations are concentrated in two systems. An important timestamp correction is disclosed in the replication. [Evidence and limits](EVIDENCE.md).

### What could be useful now

- Renewable generation reconciliation and claim-readiness screening.
- Research on granular certificates, hourly matching and double-claim prevention.
- Reproducible evidence packages for technical and policy review.
- Applied energy economics, quantitative modelling and research software development.

### What we seek

**Employers:** energy economics, energy data, computational policy, research engineering or related roles where this programme can serve as a work sample.

**Research and standards partners:** technical feedback on the independent-record requirement, a benchmark reproduction, or a standards compatibility assessment. No endorsement assumed.

**Operators:** an authorized historical dataset and a separately sourced reference record for one installation and one month, with agreed review and data-handling boundaries.

**Funders:** support for independent validation, interoperable evidence formats, and reproducible pilot delivery, not a token launch.

### What this is not

Not accredited meter certification, an energy certificate registry, a production financial product, a price guarantee, verified emissions reduction, legal issuance authority, or demonstrated market demand. No utility has independently authenticated the reported SPK run. Any field or commercial deployment requires separate review, authorization and appropriate security and regulatory checks.

Public demonstration: https://spectating101.github.io/policy-lab-distribution/try/index.html
Repository provenance: Spectating101/solarpunk-coin (private source; access by arrangement). See [Evidence and limits](EVIDENCE.md) for a self-contained summary of the financial research limits.


## External access boundary

The source repositories are private. References to them are provenance, not public download instructions. The attached aggregate evidence is not a complete replication package; contact the maintainer for an authorized review. Use the included npm package and browser ZIP to reproduce the synthetic demo without repository access.
