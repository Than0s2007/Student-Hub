# Contributing to Student Hub

## Branches

Each contributor works **only** on their own branch:

| Branch     | Owner                    |
| ---------- | ------------------------ |
| `Abdallah` | Abdallah                 |
| `Adham`    | `adhamredwan46`          |
| `Elsam`    | `eslamramadankamil-tech` |
| `Mohyee`   | `mmohyee100-cloud`       |
| `Omar`     | Omar                     |
| `Youessef` | Youessef                 |

`main` is the stable branch and is **protected**:
- No direct pushes allowed (except the repo owner).
- Every change must go through a Pull Request.
- A Pull Request needs approval from the code owner (`@Than0s2007`) before it can be merged.

## Workflow

```bash
# 1. Clone (first time only)
git clone https://github.com/Than0s2007/Student-Hub.git
cd Student-Hub

# 2. Switch to your own branch
git checkout Adham        # replace with your branch name

# 3. Get the latest changes
git pull origin Adham

# 4. Make your changes, then
git add .
git commit -m "Describe what you changed"
git push origin Adham
```

## Opening a Pull Request

1. Go to the repository on GitHub.
2. Click **Compare & pull request** for your branch (base: `main` ← compare: your branch).
3. Write a short description of what you changed.
4. Submit and wait for review from `@Than0s2007`.

**Do not merge your own Pull Request.** Only the repo owner merges into `main`.

## Rules

- ❌ Never push directly to `main`.
- ❌ Never work on someone else's branch.
- ❌ Never force push (`git push --force`) to a shared branch.
- ✅ Pull from `main` into your branch regularly to stay up to date.
- ✅ Keep commits small and messages clear.
