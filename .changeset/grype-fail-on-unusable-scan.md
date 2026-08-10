---
"gh-aw": patch
---

`gh aw compile --grype` no longer reports zero vulnerabilities when the grype scan could not actually run. Grype exits with code 1 both when it finds vulnerabilities and when it fails to load its vulnerability database, and the failure case produces no JSON report. That empty report was previously parsed as a clean result, so an unreachable vulnerability database silently turned every scanned image into a passing scan. A scan is now only accepted when grype emitted a report, and the failure message includes the reported cause.

The daily container image scan workflow gate also fails when the compile output contains a `<scanner> scan failed for <N> image(s)` line, and the agent is instructed to raise an operational failure issue instead of treating images covered by a failed scanner as clean.
