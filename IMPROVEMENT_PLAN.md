# Completion plan

1. Verify provenance first. The repository structure, Apache-style license, IBM Cloud/Cloud Foundry artifacts, multilingual Watson sample audio and extensive original-style documentation strongly suggest a fork/copy of an IBM Watson Speech to Text Node.js sample. Identify upstream repository/version and preserve attribution.
2. Compare this tree against the verified upstream commit and isolate any authored modifications. Portfolio claims must describe those deltas, not ownership of the complete sample application.
3. Treat credentials as P0: inspect `.env.example`, manifest/config code and git history for Watson service keys/URLs or other secrets. Rotate any real credentials discovered and ensure only placeholders remain.
4. Assess service viability: identify deprecated IBM Watson SDK/API/model names and Cloud Foundry deployment assumptions. Document what still works in 2026 before attempting dependency upgrades.
5. Audit the nearly 500 KB lockfile/dependency graph for unsupported Node packages and known vulnerabilities; upgrade in controlled steps while preserving the speech streaming/upload flow.
6. Review Express/security middleware and all upload/audio handling: MIME/size limits, temporary-file behavior, error handling, headers, rate limits and user-controlled parameters.
7. Reduce repository weight for a maintained demo: keep only a small licensed set of representative audio fixtures and move/archive unusually large samples where licensing/provenance permits.
8. Add tests around request validation, service-client configuration and transcription response/error handling using mocks so tests do not consume paid external API calls.
9. Replace obsolete Travis/Cloud Foundry instructions with one verified local workflow and, only if useful, a current container/deployment path. Do not promise a live Watson demo without credentials and verified service availability.
10. Rewrite README with an explicit upstream/provenance section, current compatibility status, setup/security guidance and exact authored contribution. Position it as an API integration experiment/reference unless commit history demonstrates substantial original engineering.
