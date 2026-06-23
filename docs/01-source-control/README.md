# Domain 2: Design and Implement Source Control (15–20%)

## Key Topics

1. [Git Branching Strategies](#git-branching-strategies)
2. [Azure Repos vs GitHub](#azure-repos-vs-github)
3. [Managing Repositories](#managing-repositories)
4. [Pull Requests and Code Review](#pull-requests-and-code-review)
5. [Git Hooks and Policies](#git-hooks-and-policies)
6. [Large File Storage (LFS)](#git-lfs)
7. [Migrating to Git](#migrating-to-git)

---

## Git Branching Strategies

### Trunk-Based Development
- All developers commit to a single branch (`main` or `trunk`)
- Short-lived feature branches (< 1–2 days)
- Requires strong CI/CD and feature flags
- Best for: experienced teams, high-frequency releases

### Feature Branch Workflow
- Each feature gets its own branch
- Merged via pull request after review
- Common with GitHub Flow

### GitHub Flow
```
main → feature/my-feature → PR → review → merge to main → deploy
```
- Simple, CI-focused
- main is always deployable
- No release branches

### GitFlow
```
main ← release ← develop ← feature/x
                          ← hotfix → main
```
- `main`: production-ready
- `develop`: integration branch
- `feature/*`: new features
- `release/*`: release prep
- `hotfix/*`: urgent production fixes
- Best for: versioned software with scheduled releases

### Release Flow (Microsoft)
- Based on trunk-based development
- Short-lived topic branches
- Deploy to rings (canary → broad)

---

## Azure Repos vs GitHub

| Feature | Azure Repos | GitHub |
|---|---|---|
| Git hosting | Yes | Yes |
| TFVC support | Yes | No |
| Integration with Azure Pipelines | Native | Requires connector |
| Pull Requests | Yes (with policies) | Yes |
| Branch policies | Yes | Yes (branch protection rules) |
| Wiki | Integrated | Separate (GitHub Wiki) |
| Unlimited private repos | Yes (with Azure DevOps) | Yes (free tier) |

### When to use Azure Repos
- Team already in Azure DevOps ecosystem
- Need TFVC migration path
- Fine-grained Azure AD permissions required

### When to use GitHub
- Open source projects
- Wider developer community
- GitHub Actions CI/CD preferred
- GitHub Copilot integration

---

## Managing Repositories

### Repository Permissions (Azure Repos)
- **Reader**: Clone and read
- **Contributor**: Push commits, create branches
- **Project Administrator**: Manage permissions, delete repos

### Branch Policies (Azure Repos)
Configure in: **Project Settings → Repositories → Policies**

Critical policies for exam:
- **Require minimum number of reviewers** — prevents self-approval
- **Check for linked work items** — traceability
- **Check for comment resolution** — all comments must be resolved
- **Limit merge types** — squash, rebase, no fast-forward
- **Build validation** — auto-trigger pipeline on PR
- **Automatically include code reviewers** — CODEOWNERS equivalent

### Branch Protection Rules (GitHub)
- Require pull request reviews before merging
- Require status checks to pass
- Require signed commits
- Restrict who can push to matching branches
- CODEOWNERS file: `CODEOWNERS` in root, `.github/`, or `docs/`

---

## Pull Requests and Code Review

### PR Best Practices
- Keep PRs small (< 400 lines of change)
- Link to work items / issues
- Use PR templates (`.azuredevops/pull_request_template.md` or `.github/pull_request_template.md`)
- Resolve all comments before merging

### Merge Strategies
| Strategy | Description | Preserves History |
|---|---|---|
| Merge commit | Creates a merge commit | Yes |
| Squash merge | Combines all commits into one | Loses individual commits |
| Rebase and fast-forward | Replays commits on top of target | Linear history |

### Azure DevOps PR Templates
Place file at: `/.azuredevops/pull_request_template.md`

```markdown
## Summary
<!-- What does this PR do? -->

## Testing
<!-- How was this tested? -->

## Related Work Items
- AB#<work-item-id>
```

---

## Git Hooks and Policies

### Client-Side Hooks
| Hook | When it fires |
|---|---|
| `pre-commit` | Before commit is created |
| `commit-msg` | Validates commit message |
| `pre-push` | Before push to remote |
| `post-checkout` | After branch switch |

### Server-Side Hooks (Azure Repos)
Configured via **Service Hooks** in Azure DevOps:
- Triggers on push, PR created, PR updated
- Can call external webhooks

### Pre-receive Hooks
- Block pushes server-side
- Use **repository policies** in Azure Repos instead of raw hooks

---

## Git LFS

Large File Storage for binary assets (images, videos, datasets).

### Setup
```bash
git lfs install
git lfs track "*.psd"
git add .gitattributes
git commit -m "Track PSD files with LFS"
```

### Azure Repos LFS
- Enabled per-repository: **Repo Settings → LFS**
- Stores pointers in Git, blobs in Azure Blob Storage

### Key Exam Points
- LFS pointers replace large files in the Git tree
- `git lfs migrate` converts existing history
- Cloning without LFS downloads pointers only

---

## Migrating to Git

### From TFVC to Git
1. Use `git-tfs` or Azure DevOps built-in import
2. **Azure DevOps → Repos → Import Repository** (TFVC source)
3. Preserves history with `git-tfs clone`

### Important Considerations
- TFVC shelvesets ≠ Git stash (not directly migratable)
- Branching model is fundamentally different (folders vs commits)
- `.tfignore` → `.gitignore`

### From SVN to Git
```bash
git svn clone --stdlayout http://svn.example.com/repo
```

---

## Exam Tips for Source Control

- Know the difference between **merge, squash, and rebase** — expect scenario questions
- **Branch policies in Azure Repos** require at least Contributor role to create PRs
- **TFVC to Git migration** — Azure DevOps supports built-in import
- **CODEOWNERS** file controls automatic reviewer assignment in GitHub
- **GitFlow** is best for versioned software; **Trunk-based** is best for continuous delivery
- Branch policies can require **build validation** (CI on every PR)
- Git LFS stores **pointers** in Git, **blobs** externally
