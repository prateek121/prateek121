# Prateek | Defensive security tools

I build small tools for people who run backups, review software releases and manage certificates. You can try each project locally with sample data.

### Which systems have backups but no recent restore test?

[Restore Manifest Check](https://github.com/prateek121/restore-manifest-check) compares restic snapshots with dated file checks. In this sample, both hosts have a recent backup. Only one has a recorded restore test.

| Host | Latest snapshot | Last verified restore | Follow-up |
| --- | --- | --- | --- |
| billing | 9 Apr 2026 | 7 Apr 2026 | Within policy |
| docs | 9 Apr 2026 | Missing | Run a restore drill |

Try the three-host example on Linux or macOS with Python 3.9+. It runs offline after cloning and needs no backup credentials.

```sh
git clone https://github.com/prateek121/restore-manifest-check.git
cd restore-manifest-check
python3 drill_report.py examples/drill/systems.json examples/drill/snapshots.json examples/drill/billing-check.json --as-of 2026-04-10
```

Expect exit code `1`. The report flags `docs` for a missing restore check and `directory` for missing snapshot and restore evidence. [Use your own restic export](https://github.com/prateek121/restore-manifest-check#review-a-backup-drill)

### More tools for release and infrastructure teams

| Task | Project |
| --- | --- |
| See which packages changed between two CycloneDX inventories | [SBOM Inventory Diff](https://github.com/prateek121/sbom-inventory-diff) |
| Measure whether a replacement certificate chain fits a byte limit | [Certificate Chain Budget](https://github.com/prateek121/cert-chain-budget) |
| Rehearse hybrid TLS, signing-key rotation and certificate renewal with OpenSSL | [Enterprise PQC Migration](https://github.com/prateek121/enterprise-pqc-migration) |
| Check what kinds of sensitive data a browser trace contains before sharing it | [HAR Privacy Summary](https://github.com/prateek121/har-privacy-summary) |

If a restore report misses a case you care about, [share a synthetic example](https://github.com/prateek121/restore-manifest-check/issues/new) with the expected and actual findings. Keep real hostnames, paths and backup records private.
