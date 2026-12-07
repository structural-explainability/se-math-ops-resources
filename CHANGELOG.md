<!--
============================================================
CHANGELOG.md (ALL-DOC-SITE-REPOS)
============================================================
Updated: 2026-12-07

APPLIES: Repositories whose primary deliverable is a continuously
published documentation, educational, reference or resource site.

Examples:
- Documentation guides
- Educational materials
- Curated resource collections
- Living scholarly bibliographies
- Reference websites

DOES NOT APPLY:
- Repositories that distribute versioned software packages.
- Repositories whose primary deliverables are versioned instruments.
- Finalized scientific records governed by preservation contracts.

REQ: Maintain documentation quality and publication workflows.
REQ: Preserve repository history.
WHY: Support continuous publication without unnecessary releases.

CUSTOM: Replace project-specific entries and links.
============================================================
-->

# Changelog

<!-- markdownlint-disable MD024 -->

Notable changes to this project are documented in this file.

This repository follows a continuous publication model.
Changes are recorded by date rather than software version.

Git history provides the complete record of repository changes.

---

## 2026-12-07

### Added

- Collection structure with eight topic pages: discoveries, visualization,
  proofs, connections, computation, AI, knowledge and history.
- Initial curated resources, each credited to its creators.
- Pending Resources intake page (`docs/en/resources-pending.md`) with a
  vetting checklist and resource metadata.
- Declined resource records to preserve previous curation decisions.
- Unvetted URLs kept as inline code so they stay out of link checks.
- Zensical site, link checking and SE repository declaration.

### Checked

- Initial resource links checked.
- YouTube channels and videos checked through viewing
  and/or YouTube's oEmbed endpoint.
- Project Euler, zbMATH Open and Keith Conrad's expository papers
  manually checked and added to their respective collections.
- Markdown, documentation build, manifest and citation metadata validated.

### Deferred

- Encyclopedia of Mathematics (502): unavailable when checked.
  Retained on the intake page for subsequent review.

---

## Notes on Publication

- This repository follows a continuous publication model.
- Git history records changes and their timestamps.
- Git commit identifiers identify exact repository states.
- Documentation deploys to GitHub Pages on pushes to `main`
  and can also be deployed manually.
- Significant changes may be summarized in this changelog.
- Routine changes do not require changelog entries.
- Semantic versioning, version tags and GitHub Releases
  are not required.

## Versioning Metadata

- `pyproject.toml`: When project metadata is required,
  use a fixed version of `1.0.0`.
  This is tooling metadata, not a documentation release version.
- `CITATION.cff`: Omit project version and release date
  for continuously published documentation.
- `CHANGELOG.md`: Record significant changes by date.
- Git commit identifiers distinguish exact repository states.
- Routine publication does not require version increments,
  Git tags or GitHub Releases.
- Archived snapshots may have independent version
  and citation metadata.

## Maintenance Procedure

Follow these steps when preparing repository updates.

### Task 1. Review Metadata

Update as appropriate:

1. `README.md`: purpose, information and links
2. `CITATION.cff`: citation and contributor information
3. `CHANGELOG.md`: significant changes
4. `SE_MANIFEST.toml`: repository declaration

### Task 2. Validate

Recommended. Cleanup, update, validate,
update dependencies and check with zizmor.

```shell
uvx pup-clean@latest
uvx pup-clean@latest --delete

uv self update

uvx cffconvert --validate

uvx gha-tools@latest autoupdate --pin=all --write .github/workflows
uvx zizmor@latest .github/ --fix
# 1 informational or suppressed are still okay
```

Update environment:

```shell
uv python install
uv lock --upgrade
uv sync
uv audit
```

Check and format Markdown (requires additional tooling).

```shell
npx markdownlint-cli2 --fix
```

Build documentation:

```shell
uv run python -m zensical build
```

Review the generated documentation site.

Confirm:

- Documentation builds successfully.
- Navigation and internal links resolve.
- External resources are appropriately credited.
- Citation metadata is accurate.
- Generated and temporary files are excluded from Git.
- Repository changes are intentional.

If the repository uses the standard `sit.ps1` script,
run it last to include all changes.

```pwsh
./sit.ps1
```

### Task 3. Commit and Publish

```shell
git add .
git commit -m "Describe changes"
git push -u origin main
```

Verify automated workflows complete successfully
and the published documentation is accessible.

No version tag or GitHub Release is required.

## Scholarly Preservation

Routine documentation updates do not require archival deposits.

Selected snapshots may be archived when independent
preservation or persistent scholarly citation is warranted.

Identify the exact Git commit when archiving a snapshot.
Record the archival identifier in the repository.

Archival preservation is independent of routine publication.

## Links

- [Repository](https://github.com/structural-explainability/se-math-ops-resources)
- [Documentation](https://structural-explainability.github.io/se-math-ops-resources/)
- [Commit History](https://github.com/structural-explainability/se-math-ops-resources/commits/main/)

<!-- markdownlint-enable MD024 -->
