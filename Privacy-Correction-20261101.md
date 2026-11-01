# Privacy correction

Private operator context and infrastructure identifiers have been removed from the documentation publication and every reachable historical blob, including archive contents. Original files and a complete original mirror remain retained privately.

The [correction receipt](assets/docs/receipts/hv/20261101T160215-operator-context-publication-correction-wiki.json) records original and derivative hashes, JSON string-change proofs, archive inventory checks and current evidence-binding corrections. The [native wiki commit map](privacy-history/commit-map.txt) resolves original wiki revisions to their sanitized historical counterparts. Historical original hashes and review outcomes keep their original meaning.

Current document references were mapped in an ordinary follow-up commit after the fixed history pass. This privacy repair creates no new game test, hostile review, deployment, or contest submission. Remote caches, pull-request refs, forks and third-party clones require separate provider cleanup.

Use the [guarded validation entrypoint](scripts/Invoke-WikiPrivacyCheck.ps1) as [documented](privacy-history/validation.md). It verifies the complete current and historical receipt digests and the published scanner configuration before constructing narrowly qualified temporary scanner settings for verified native chunk-boundary fragments. The published [configuration](.gitleaks.toml) contains full known SHA-256 proof values only. Native negative controls cover mutations, wrong paths, wrong fields and token-shaped values; the receipt is not exempted as a whole. Exact byte-stability attributes preserve the pinned files across checkout platforms.
