# Tasks

Open tasks for this project, one Markdown file each. A closed task is a
deleted file; with git, history is the archive. There is no tool or database:
edit the files by hand, or let Claude Code do it with the
[tasks plugin](https://github.com/nikicat/claude-tasks).

## File

`xxxxx-short-slug.md`, where `xxxxx` is a random id from `0-9a-z` without
`i l o u`, so tasks made in parallel don't clash. Never reuse an id,
including those of deleted tasks. In references the id is written `T7kq2x`
(`other-project#T7kq2x` for another project), so GitHub doesn't link it to
PR #7.

```markdown
---
status: todo                 # todo | doing; blocked or ready comes from deps
deps: [Tc9wdr, other#Tm3xaj]   # optional; other = a project's directory name, or with git its repo name (owner/repo for another owner)
due: 2026-11-07              # optional
tags: [backend]              # optional
---
# Title

## Goal
## Decisions
## Ruled out
## State
## Next
```

Only the title is required; use the sections as the task grows.

## Workflow

- **Start:** set `status: doing`.
- **Waiting:** list the tasks it waits on in `deps`. A task is blocked while
  one of them is open and ready once all are closed, so never write
  `status: blocked`. Write other blockers in the body.
- **Multistep work:** one task per step. Turn the original task into an
  umbrella whose `deps` lists the step tasks, and write `part of Txxxxx` in
  each step's body.
- **Done:** delete the file in the change that resolves it. With git, write
  `(task Txxxxx)` in the commit message.
- **Someone else's task** (with git, the author of the commit that added it):
  ask them before you close or rewrite it.

## History (with git)

```sh
git log --diff-filter=D --name-only -- .tasks/   # closed tasks
git show <commit>^:.tasks/xxxxx-slug.md           # read a closed task
git log -- '.tasks/xxxxx-*'                       # everything that touched it
```
