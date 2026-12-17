# Acceptance exercise: original toolkit and scoped adapter

All 15 cases are authored fictional fixtures. The original toolkit matched 12/15 expectations; two incomplete-coverage cases passed, and duplicate input was rejected with an explicit error instead of a structured readiness decision. The scoped adapter matched 15/15 separately defined outcomes on the same cases. It intercepted three cases before readiness ran. This is NOT 15/15 readiness-engine passes, an independent holdout, or evidence of superiority.

The duplicate case is explicitly classified as invalid input (ERROR), not a successful energy claim. The two coverage cases are MISSING_EVIDENCE. The original NOT_PASS expectations and original discrepancies remain visible in the summary. The revised taxonomy was chosen after observing the original results, so this is remediation replay, not a prospective test of independent expectations.

The small-overlap case passes under the declared fictional aggregate-quantity rule: prior export claim 1 kWh + new claim 3.5 kWh is within 6.7 kWh declared available; the overlapping 5 kWh prior claim is not. This does not establish exclusive ownership, registry-specific allocation rights or permission to issue a certificate.

## Replay

Download [the npm tarball](../policy-lab-verification-0.1.0-rc.2.tgz) and [acceptance replay scripts](acceptance-replay.zip) into a new directory. Extract the ZIP there. Use Node 22 and Python 3.11+.

```sh
npm init -y
npm install --offline --ignore-scripts ./policy-lab-verification-0.1.0-rc.2.tgz
python3 tools/run_buyer_acceptance.py --cli node_modules/policy-lab-verification/dist/bin/policy-lab.mjs --out acceptance-replay
```

Compare acceptance-replay/SUMMARY.json to [the published summary](acceptance-summary.json). The adapter supports one identified meter/site, hourly explicit zoned intervals, at most 31 days and 2 MiB inputs. It is separate from the npm package. Do not apply it to unsupported workflows or treat a coverage pass as authenticated evidence.
