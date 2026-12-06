# fd-plan-skill

The `fd-plan` agent skill.

The planning skill of the [fd skills](#the-fd-skills). A general-purpose agent skill for product requirements, for any product or repository. It turns briefs, feedback,
research and existing behavior into user stories, acceptance criteria, non-functional requirements, designs and
decisions, and keeps work tied to them. It tells an agent how to

- start every behavior change from the requirements it serves: read the stories, criteria, decisions and design
  first, update them before implementation, and add the acceptance checks before the code;
- write one story per outcome ("As a [role], I want [goal], so that [benefit]") with small, independently verifiable
  acceptance criteria and MoSCoW importance;
- lead each design with a UX mockup or a consumer-facing API proposal (types, methods, events, examples and errors in
  Markdown), and prototype a UI as the last design stage before development;
- record settled product decisions with their rationale, and keep scope, assumptions, shared non-functional
  requirements and open questions on the index;
- lay out a linked Markdown vault in `requirements/` (index, `stories/`, `designs/`, `decisions/`) from Jinja2
  templates, with relative links only, checked by `scripts/check_links.py`;
- produce the same content as a single page for Confluence or a chat draft;
- hand the settled stories over to fd-build, which turns each acceptance criterion into Gherkin scenarios before any
  code;
- keep the skill itself current as processes change and findings come in.

[`SKILL.md`](SKILL.md) is the skill. [`assets/`](assets) holds the templates: `requirements.md.j2` (the single page)
and `vault/` (`index.md.j2`, `story.md.j2`, `design.md.j2`, `decision.md.j2`, and the shared `relations.j2` macros).
[`scripts/check_links.py`](scripts/check_links.py) checks every relative link, image and heading anchor in a vault and
refuses wikilinks:

```sh
python3 -I .agents/skills/fd-plan/scripts/check_links.py requirements
```

## The fd skills

Four skills that work as one: plan, build, review, and the coordination that delegates them.

- [fd-plan](https://github.com/flying-dice/fd-plan-skill) (this skill): what to build: product requirements, user stories, acceptance criteria, designs and decisions in a linked requirements vault.
- [fd-build](https://github.com/flying-dice/fd-build-skill): how to build it: the coding standard, per-language rules, testing and coverage, performance, and UIs with atomic design, Storybook, Karate v2 UI specs and `data-testid`s.
- [fd-review](https://github.com/flying-dice/fd-review-skill): whether it is ready: one checklist for the author and the reviewer of a pull or merge request, reporting only high-value findings.
- [fd-coordinate](https://github.com/flying-dice/fd-coordinate-skill): how to run it: the main thread coordinates and delegates plan, build and review to workers in fresh, isolated contexts.

Stories and acceptance criteria written with fd-plan are what fd-build turns into `.feature` files before the code,
and what fd-review checks a change against. fd-coordinate is how the main thread hands each of those to a worker.
To install all four in a project:

```sh
mkdir -p .claude/skills
for s in plan build review coordinate; do
  git submodule add https://github.com/flying-dice/fd-$s-skill.git .agents/skills/fd-$s
  ln -s ../../.agents/skills/fd-$s .claude/skills/fd-$s
done
git add .gitmodules .agents/skills .claude/skills
git commit -m "Add the fd-plan, fd-build, fd-review and fd-coordinate skills"
```


## Install it in a project

The repository is one skill. Add it as a submodule in the shared skills folder, beside any other skills, and
link it for Claude Code, which reads `.claude/skills`:

```sh
git submodule add https://github.com/flying-dice/fd-plan-skill.git .agents/skills/fd-plan
mkdir -p .claude/skills
ln -s ../../.agents/skills/fd-plan .claude/skills/fd-plan
git add .gitmodules .agents/skills/fd-plan .claude/skills/fd-plan
git commit -m "Add the fd-plan skill"
```

Agents that read `.agents/skills` (Codex and others) find it there; Claude Code finds it through the link.
Both read the same files.

Anyone cloning the project gets the skill with

```sh
git clone --recurse-submodules <project repository>
# or, in an existing clone
git submodule update --init .agents/skills/fd-plan
```

## Update it

A project pins one commit of the skill. To move it to the latest:

```sh
git submodule update --remote .agents/skills/fd-plan
git add .agents/skills/fd-plan
git commit -m "Update the fd-plan skill"
```

To pick up a pin someone else committed, run `git pull` and then `git submodule update`.

## Remove it

```sh
git rm .agents/skills/fd-plan .claude/skills/fd-plan
rm -rf .git/modules/.agents/skills/fd-plan
git commit -m "Remove the fd-plan skill"
```

## Change the skill

Edit it here, not inside a project's submodule, and push to `main`; projects pick it up when they update. Keep it
to what has been used: every template and rule must have produced a real requirements vault or page, and
`check_links.py` must pass on the vaults that use it.

## Licence

MIT or Apache-2.0, at your option: [LICENSE-MIT](LICENSE-MIT), [LICENSE-APACHE](LICENSE-APACHE).
