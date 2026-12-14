# Showcase preparation

> Historical preparation record. An `origin` remote is now configured locally; remote availability and hosted publication have not been verified during documentation cleanup. The no-remote statements below describe the original preparation state.

Prepared on 2026-12-14. This is a standalone local portfolio repository, with no remote configured, no GitHub repository created and no push performed.

## Location and blocker

The requested workspace parent could not be initialized: its existing `.git` directory is an empty read-only mount. `git init -b main .` failed with `.git/hooks/: Read-only file system`. The completed fallback lives in `showcase/` beneath that workspace. Parent initialization remains blocked by filesystem access; no protected directory was removed or replaced.

This repository can be used independently or relocated intact to a writable destination. Keep the entire directory, including `.git/` and its submodule metadata. It does not depend on the original child checkouts. No parent-level Git metadata was successfully initialized.

## Prepared tree

```text
showcase/
├── .gitignore
├── .gitmodules
├── README.md
├── docs/
│   └── PREPARATION.md
├── gitops-platform-app/       (submodule)
├── gitops-platform-config/    (submodule; existing docs/screenshots reused)
└── gitops-platform-infra/     (submodule)
```

The three clean submodules use the originals' GitHub SSH origin URLs:

| Submodule | Exact commit |
|---|---|
| gitops-platform-app | `7f87397f0aa59a19fd0cc98b2ce927ce27e137f9` |
| gitops-platform-config | `2a5cac824b1fc8df51d7669d1a03041add3385b3` |
| gitops-platform-infra | `513e1e3c48f58a1a998731a85d288f75646a22bc` |

All requested commits matched the original repositories' cached `origin/main`. No network refresh or hosted link/protection validation was attempted. Independent local clones used copied Git objects, without hardlinks or object alternates, then were registered as submodules at detached commits. Submodule origin URLs and `.gitmodules` use GitHub URLs, not workstation paths.

## Preservation and exclusions

Original checkouts were neither absorbed nor checked out to other commits. App/config remain on main; infra remains on `codex/pre-publication-hardening`. All branches and worktree registrations, including stale/prunable entries, were preserved. The infrastructure closeout worktree remains separate on main. Config's untracked `tests/test_alloy_deploylab_metrics.py` remains untouched and is absent from the showcase. Existing local dependencies, artifacts and ignored files were not copied.

The root allowlist includes only four documentation/metadata files and three Gitlinks. It excludes `.worktrees`, local tool/cloud directories, old workspace status/history/publication documents, the original aspirational specification, credentials, environment files, Terraform state/variables and unrelated artifacts. Submodule contents are their existing published tracked snapshots; root ignore rules do not remove files or history already tracked in those repositories. Historical metadata/publication limitations remain documented in the acceptance record; no full-history security audit or history rewrite was performed.

The recruiter README synthesizes the verified config/app/infra documentation. All seven screenshots stay in their existing config submodule; three are embedded directly without duplication or alteration. Existing child documentation, application code, workflows, infrastructure and deployment definitions were not edited.

## Lightweight validation

- Exact Gitlink/HEAD pins, GitHub submodule URLs, detached/clean submodules and absence of object alternates checked.
- Local Markdown link/image paths checked across the new root documents and tracked child Markdown; no hosted URL requests or live availability claims.
- Root ignore behavior, tracked-file allowlist and Git whitespace checks checked.
- Original checkout heads, all refs, worktree registrations, status, tracked diffs and untracked-file hashes compared with the pre-work baseline.
- No builds, application tests, infrastructure/deployment changes or live inventory performed.

The only unresolved preparation requirement is initialization at the exact original parent path; this fallback repository is otherwise ready for local review. Publishing and a new end-to-end deployment remain separate future actions.
