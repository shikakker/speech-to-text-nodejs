# speech-to-text-nodejs — Provenance and Modernization Notes

## Repository provenance

The current README identifies this codebase as an IBM Watson Speech to Text Node.js sample application and links to IBM / watson-developer-cloud infrastructure. It should therefore be treated as upstream sample/reference code unless account-specific original modifications can be verified in commit history.

## 10 improvement tasks

1. Add explicit IBM sample provenance so the repository is not mistaken for an independently authored speech-recognition product.
2. Compare commit history against the upstream IBM sample and identify any genuinely original modifications.
3. Document only those modifications as personal engineering work.
4. Audit the old Node.js dependency tree before running the application; do not assume the historical lockfile/packages are safe or compatible.
5. Replace obsolete Travis / Cloud Foundry deployment guidance in any modern fork with a currently supported CI/deployment path.
6. Verify current IBM Speech to Text SDK/API authentication and WebSocket behavior before attempting a live deployment.
7. Keep real credentials out of Git and ensure `.env` remains ignored; examples must use obvious placeholders rather than credential-like strings.
8. Add tests for any new authored integration layer instead of modifying upstream sample behavior without coverage.
9. If speech-to-text experimentation is portfolio-relevant, build a small original wrapper/product flow and link this repository only as historical learning/reference material.
10. Preserve the Apache 2.0 license and upstream attribution for redistributed IBM sample code.

## Portfolio decision

Do not feature the repository itself as an original AI product. It can support a historical narrative of experimenting with cloud speech APIs if the wording is explicit about using IBM's sample/service.

## Modern alternative

For a current portfolio project, demonstrate an original user problem, product flow, transcription UX, error/retry states, privacy handling and measurable latency/cost trade-offs. The value should come from the product/integration decisions around the model or API, not from possession of a vendor sample repository.