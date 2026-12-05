# Workflow Management

## Branch Strategy

Keep `main` stable. Do feature work on short-lived branches.

```
main          ← always deployable
├── feat/xxx  ← new features
├── fix/xxx   ← bug fixes
├── docs/xxx  ← documentation
└── chore/xxx ← maintenance
```

Branch naming: `<type>/<short-description>`, use kebab-case. Examples:
- `feat/user-authentication`
- `fix/login-timeout`
- `chore/upgrade-dependencies`

## Rebase-First Workflow

Prefer rebase over merge to keep history linear and readable.

### Sync with upstream (instead of `git merge main`):
```bash
git fetch origin
git rebase origin/main
```

### Interactive rebase to clean up before PR:
```bash
git rebase -i HEAD~<N>    # squash/reorder last N commits
git rebase -i origin/main # clean up all commits since branching
```

Common interactive rebase commands:
- `pick` — keep the commit as-is
- `reword` — change the commit message
- `squash` — meld into previous commit, combine messages
- `fixup` — meld into previous commit, discard this message
- `drop` — remove the commit entirely

### When NOT to rebase

Never rebase commits that have been pushed to a shared branch and others have based work on. Rebase rewrites history — if someone else has those commits, it will cause divergence.

### 合并策略：squash merge

功能分支合并到 `main` 时一律使用 squash merge：一个分支对应 `main` 上的一个提交，不产生 merge commit，也不把分支上的过程提交带进 `main`。

本地合并：

```bash
git checkout main
git pull --ff-only
git merge --squash feat/my-feature
git commit -m "feat: ..."   # 按 commit-message.md 生成
git push origin main
```

GitLab MR：合并时勾选 **Squash commits when merging**，合并后删除源分支。

不要使用：

- `git merge --no-ff` 产生的 merge commit
- rebase merge 把多条过程提交带进 `main`
- 直接在 `main` 上开发

## Typical Feature Workflow

```bash
# 1. Start from latest main
git fetch origin
git checkout -b feat/my-feature origin/main

# 2. Work, commit often with conventional commits
git add -p
git commit -m "feat: add initial implementation"
git commit -m "test: add unit tests for feature"

# 3. Before PR, sync and clean up
git fetch origin
git rebase origin/main
git rebase -i origin/main   # squash fixup commits, reword if needed

# 4. Push (force-with-lease since we rebased)
git push --force-with-lease origin feat/my-feature

# 5. Create PR, merge with squash (one branch → one commit)

# 6. Clean up
git checkout main
git pull --ff-only
git branch -d feat/my-feature
```
