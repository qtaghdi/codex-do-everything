# Getting started

## Use it in this repository

```sh
git clone https://github.com/qtaghdi/codex-do-everything.git
cd codex-do-everything
```

Open the checkout in Codex and start your request with `$codex-do-everything`. The repository includes the complete skill under [`.agents/skills/codex-do-everything/`](../.agents/skills/codex-do-everything/SKILL.md).

## Use it in another project

From the root of the cloned repository on macOS or Linux, link the skill to your user skill directory:

```sh
mkdir -p "$HOME/.agents/skills"
skill_link="$HOME/.agents/skills/codex-do-everything"
test ! -e "$skill_link" && test ! -L "$skill_link" &&
  ln -s "$PWD/.agents/skills/codex-do-everything" "$skill_link"
```

You can also copy the complete skill folder to `.agents/skills/` in the project where you want to use it. If the destination already exists, inspect it before replacing it. If the skill does not appear, check that the chosen directory contains `SKILL.md`, then restart Codex. [Codex skill discovery](https://learn.chatgpt.com/docs/build-skills#where-codex-loads-local-skills)

Update a linked installation with `git pull --ff-only` in the original clone. For a copied installation, update the copy itself.

## What to put in your first request

1. **User and task.** Say who will use the product and what they need to accomplish.
2. **Finish line.** Specify the result you want, such as a local app, a reviewable preview, or a verified production release.
3. **Constraints.** Mention the stack, existing brand, data restrictions, or access rules that should guide the work. You can also delegate design decisions.

Deploying or changing data through a connected service requires access to the intended destination. See [example workflows](workflows.md) for requests at different stages.
