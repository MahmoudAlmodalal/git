# Git Practice

A small repository for exploring commits, branches, and merges. The two `.test` files are sample files for Git exercises; this is not an application or a test suite.

## Explore the history

```sh
git log --graph --oneline --decorate --all
git log --oneline -- m.test s.test
git branch --all
```

The default branch includes a merged practice change. Compare the branch history with the file-specific log to see which changes affected each sample file.

## Try a local exercise

In a fresh clone, create a new branch without changing the default branch:

```sh
git switch -c practice/readme-note
printf 'A local Git practice change.\n' > practice.txt
git status --short
git add practice.txt
git diff --cached
```

Use this exercise to compare untracked, staged, and committed changes. Commit only in your practice branch if you want to continue; there is no need to push anything.
