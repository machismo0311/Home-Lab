# Security Policy

This is a personal project maintained by Kyle Mason. If you believe you have found a security issue (for example an exposed credential, a sensitive value committed by mistake, or a vulnerability in published code), please report it privately rather than opening a public issue.

## Reporting

Email **Kyle@kylemason.org** with details and, where possible, steps to reproduce. I will acknowledge receipt and address valid reports as quickly as I am able.

## Scope

These repositories document and support a personal home lab. Internal IP addresses, hostnames and network topology are published on purpose in many documents, and I do not consider them vulnerabilities. Some hardware notes also still list drive and board serial numbers.

MAC addresses have been removed from the text of the current tree, and the only MAC-shaped strings left in text files are obviously fake test values. The compiled audit PDF `docs/audits/quarkylab-comprehensive-review/main.pdf`, formerly the exception, has been rebuilt and now shows a placeholder instead of the two real MAC addresses, though earlier versions of it in Git history still contain them. The current tree holds no live credentials, private keys or tokens. `release-gate/scripts/publication_mutations.py` contains a synthetic token-shaped string and a private-key header with no key material, both test fixtures for the release gate.

Git history has not been rewritten, so earlier commits can still contain values that were later removed, including MAC addresses. The Dell factory-default iDRAC password, a public vendor default, appears in earlier history and in two documentation lines that name it.

Reports of genuinely sensitive material (live credentials, private keys, tokens) are always welcome.
