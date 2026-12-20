# dev-lucio · 2026-12-20

Recovery only. Do not merge this branch. The original commits, worktrees and stashes listed below are reachable through the parents of this branch. Fetch the full branch history before restoring.

- Restore a branch or a working copy with `git switch -c recovered <sha>` in a clean checkout.
- For a stash use `git stash store -m recovered <sha>` and then `git stash apply --index` on its original base.
- An index entry contains staged content. A files entry contains the working copy including unstaged changes. Ignored files, credentials and build outputs are excluded from working copies.

| Kind | Name | Commit |
| --- | --- | --- |
| branch | fix/ieee-access-frontmatter | 96f3dfdf4383b62e906476e80f4715ec5dbd63f0 |
