# Energy claim challenge — fictional work sample

Five explicitly constructed scenarios using the same fictional meter file. Expected outcomes are declared by the author and evaluated by the shipped Policy Lab CLI. This is a capability demonstration, not a fraud-detection accuracy estimate or evidence of superiority over another platform.

| Case | Scenario | Expected | Quantity-only | Policy Lab |
|---|---|---|---|---|
| consistent | Declared quantities and supporting records agree. | PASS | PASS | PASS |
| inflated | Increase the self-consumption claim from 11.2 to 14.2 kWh. | BLOCK | BLOCK | BLOCK |
| missing-reference | Remove all separately sourced reference records. | MISSING_EVIDENCE | PASS | MISSING_EVIDENCE |
| reference-mismatch | Change declared generation reference from 26.1 to 40 kWh. | BLOCK | PASS | BLOCK |
| overlap | Claim 14.9 kWh export already declared sold; keep other supporting records. | BLOCK | PASS | BLOCK |

The illustrative amount-only control matched 2/5 authored expectations; the complete readiness check matched 5/5. The three differences demonstrate what additional evidence checks do on these selected fixtures, not a measured advantage over existing QA.

Reproduce using the accompanying Policy Lab tarball in a fresh Node 22 directory:

```sh
npm init -y
npm install --offline --ignore-scripts ./policy-lab-verification-0.1.0-rc.2.tgz
# Extract the challenge ZIP as challenge/; the following case is expected to exit 2.
npx --no-install policy-lab readiness --csv challenge/meter.csv --request challenge/overlap/request.json --out new-review
```

Repeat for each case in SUMMARY.json using a fresh output directory. Compare the result status and check IDs, not filesystem paths. A PASS does not authenticate the meter, records or rights; BLOCK is not a determination of fraud. The next commercial step is a separately authorized comparison against the buyer’s own expected outputs.
