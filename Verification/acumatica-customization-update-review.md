# Review: `acumatica-customization-update` Skill

## Context

Reviewed version 1.1.1 on 2026-12-02 for the 2026 R2 release. The six-file package contains the entry point, four references covering project structure, publishing, authoring, and upgrades, and a site-inspection script. The repository checklist and the four sources below guided the review. Technical verification focused on the revised five-step workflow and the publishing method table.

- The five numbered steps distinguish package preparation, validation, publication, and readback. The entry point directs the reader to stop at the requested stage and links to the publishing instructions.
- Each of the 15 methods documented in the publishing reference has a matching case in the `PublishOffline.Invoke` dispatcher in Acumatica source tag `26.200.0368`. Source checks also covered the required merge output path, snapshot company fallback, validation configuration, published-project deletion guard, and Modern UI cleanup before the selected tenants are rebuilt.
- The Skill Creator validator passed. The Copilot adapter's name and description match the canonical skill, and all four references and the script resolve. The PowerShell script parsed, reported missing components for a directory without a site, and rejected a nonexistent root.
- Repository contribution validation and local-link validation passed. The Claude, Codex, and Cursor manifests all declare DEV plugin version 1.3.3.
- This review used source inspection for the CLI methods. The October 2026 instance check on build `26.200.0368` exercised a project publish, frontend build, and browser readback. The revised CLI invocations received no live-site testing in this review.

## Verification Sources

| Abbreviation | Source |
|---|---|
| **[BP]** | [Skill authoring best practices](https://platform.claude.com/docs/en/agents-and-tools/agent-skills/best-practices) |
| **[SD]** | [Claude Code skills documentation](https://code.claude.com/docs/en/skills) |
| **[CG]** | [The Complete Guide to Building Skills for Claude](https://resources.anthropic.com/hubfs/The-Complete-Guide-to-Building-Skill-for-Claude.pdf) |
| **[SC]** | Skill Creator guidance and its bundled frontmatter validator |

---

## Findings

### P1 — High Severity (likely to cause functional problems)

P1 findings open: 0

### P2 — Medium Severity (reduces quality or violates best practices)

P2 findings open: 0

### P3 — Low Severity (style/polish issues)

P3 findings open: 0

---

## Summary Table

| # | Severity | Finding | Source |
|---|----------|---------|--------|
| 1 | P3 (closed) | Both validation rows link to the [shared directory setting](../DEV/skills/acumatica-customization-update/references/publishing.md#validation-temp-directory). Both methods call `FixConfig`, which reads `/CustomizationTempFilesPath` when the setting is missing or empty. | [BP], [CG] |
| 2 | P3 (closed) | The [BuildProject row](../DEV/skills/acumatica-customization-update/references/publishing.md#method-reference) marks `/include`, `/includeDirectory`, and `/system` as repeatable. The dispatcher processes each occurrence. | [BP], [SC] |
