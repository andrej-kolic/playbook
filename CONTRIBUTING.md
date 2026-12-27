# Contributing

Skills and rules are written in `.rulesync/`. Everything under `.claude/` and `.cursor/` is generated from there; edits made there are overwritten.

## Setup

```bash
pnpm install
pnpm test               # unit tests
pnpm test:e2e           # end-to-end tests
pnpm test:linux         # unit tests on Linux, in Docker; needs Docker Desktop running
pnpm generate           # regenerate this repo's own rules into .claude/rules/ and .cursor/rules/
pnpm skills:install     # install the skills from this working tree
```

CI runs `pnpm test` and `pnpm generate:check` on Linux, macOS and Windows; `generate:check` fails if the committed rules don't match `.rulesync/`. Small updates go straight to `main`, where CI only reports after the push: run `pnpm test:linux` before pushing a change that touches a script.

## Add a skill

1. Create `.rulesync/skills/<name>/SKILL.md`, with an `x-` prefix on the name ([why](docs/design.md#the-x--prefix)).
2. Set `name`, `description` and `targets` (only hosts that should invoke it). Frontmatter shared by all hosts, such as `disable-model-invocation`, goes at the **root** of the file, not only under a host section.
3. Start the body with the [version lines](#version-lines).
4. Run `pnpm skills:install`, and check that the installed copy's modified time changed before testing it. A stale installed copy keeps serving the old behavior: a fix once did nothing in a test run because the run used a copy installed before the fix.
5. Add it to the skills table in the README.
6. A script the skill ships goes in `.rulesync/skills/<name>/scripts/`, must run under plain POSIX `sh` (no bash or zsh extras: skills run on Linux, macOS and Windows through Git Bash), and gets tests in `test/`.
7. Write a flow that branches or loops as a `dot` flowchart, the only place that says what comes next; each step's section says only what to do. Straight steps stay a numbered list. Example: `x-review-with-cursor-next`. `test/skill-flow.test.js` checks every skill that has one.

## Add a rule

1. Create `.rulesync/rules/<name>.md` with `root: false` and real `globs`. Use `cursor: { alwaysApply: true }` only for a rule with no natural file type, as `conversation-style`, `decisions`, `git`, `testing` and `security` do.
2. Start the body with the [version lines](#version-lines).
3. State what the rule does *not* cover, and name the sibling rule that does.
4. If the rule is about file content (not chat behavior), state a precedence, not just "defer to the project": machine-enforced config → what the project states for agents → the rule's defaults. Whether the repo's existing practice outranks those defaults depends on the rule: for `documentation` it does, since matching neighbouring files *is* the requirement; for `git` it does not, since a commit has no neighbours; for `code-comments` it does not, since agents copy bad comments from neighbouring files.
5. Run `pnpm generate`, and commit the rule together with its generated copies in `.claude/rules/` and `.cursor/rules/`.
6. Add it to the rules table in the README.

Other projects get the change with `pnpm rules:update`. To try an unpushed rule change in another project first, see [Add rules to a project](docs/add-to-a-project.md#try-unpushed-rule-changes).

## Version lines

Each rule and skill starts its body with two comment lines:

```
<!-- playbook:<name> vN (date)[ — <what changed, a few words>] -->
<!-- source: andrej-kolic/playbook <path>; edits elsewhere are overwritten -->
```

Bump the version by hand on meaningful changes; the change note is optional. The source line never changes. Why: [Design notes](docs/design.md#version-lines).

1. **Bump at most once per push.** If the file's last bump hasn't reached `origin` (`git log --oneline origin/main..HEAD -- <file>`), edit the content but keep the number: nobody can have installed an unpushed version.
2. **The change note says what changed, not why**, e.g. `host-genericized; zed removed from targets`. It ships into every installed copy; the why goes in `docs/` or the commit message.
