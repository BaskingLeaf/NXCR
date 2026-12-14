# AGENTS.md — NXCR public source

- NXCR is a local-first Nintendo Switch recorder for Atmosphère with a Tesla overlay. Preserve direct-to-microSD capture; phone or network integration must not be required.
- Inspect README.md, BUILDING.md, TESTING.md, SOURCE_PROVENANCE.md, LICENSE and THIRD_PARTY_NOTICES.md and the relevant branch/commit before changing code. Check current releases and issues rather than assuming README wording proves publication.
- Use isolated branches and reviewable pull requests; do not merge experimental changes or publish releases without maintainer approval.
- Keep source and distributed binary correspondence, reproducible builds, upstream credits and applicable licensing obligations accurate.
- Never claim a successful build or simulator run proves real hardware compatibility. Identify exact tested candidate, test environment, evidence, limitations and remaining checks.
- Preserve storage protections and existing recordings; do not change active-recording configuration until a safe boundary is verified. Treat HOME transitions, pause, interruption and stopping as distinct.
- Keep future networking optional and authenticated, and input visualization separate from controller injection. Do not represent planned functionality as shipped.
- Update relevant public docs and tests alongside verified changes; do not include private repository material, internal links, tokens, personal logs or recordings.
