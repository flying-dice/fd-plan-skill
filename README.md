# product-requirements-skill

The `product-requirements` agent skill.

A general-purpose agent skill for product requirements, for any product or repository. It turns briefs, feedback,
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
- keep the skill itself current as processes change and findings come in.

[`SKILL.md`](SKILL.md) is the skill. [`assets/`](assets) holds the templates: `requirements.md.j2` (the single page)
and `vault/` (`index.md.j2`, `story.md.j2`, `design.md.j2`, `decision.md.j2`, and the shared `relations.j2` macros).
[`scripts/check_links.py`](scripts/check_links.py) checks every relative link, image and heading anchor in a vault and
refuses wikilinks:

```sh
python3 -I .agents/skills/product-requirements/scripts/check_links.py requirements
```

It pairs with the [fd-coding](https://github.com/flying-dice/fd-coding-skill) skill, which specifies the code by the
same user stories.

## Install it in a project

The repository is one skill. Add it as a submodule in the shared skills folder, beside any other skills, and
link it for Claude Code, which reads `.claude/skills`:

```sh
git submodule add https://github.com/flying-dice/product-requirements-skill.git .agents/skills/product-requirements
mkdir -p .claude/skills
ln -s ../../.agents/skills/product-requirements .claude/skills/product-requirements
git add .gitmodules .agents/skills/product-requirements .claude/skills/product-requirements
git commit -m "Add the product-requirements skill"
```

Agents that read `.agents/skills` (Codex and others) find it there; Claude Code finds it through the link.
Both read the same files.

Anyone cloning the project gets the skill with

```sh
git clone --recurse-submodules <project repository>
# or, in an existing clone
git submodule update --init .agents/skills/product-requirements
```

## Update it

A project pins one commit of the skill. To move it to the latest:

```sh
git submodule update --remote .agents/skills/product-requirements
git add .agents/skills/product-requirements
git commit -m "Update the product-requirements skill"
```

To pick up a pin someone else committed, run `git pull` and then `git submodule update`.

## Remove it

```sh
git rm .agents/skills/product-requirements .claude/skills/product-requirements
rm -rf .git/modules/.agents/skills/product-requirements
git commit -m "Remove the product-requirements skill"
```

## Change the skill

Edit it here, not inside a project's submodule, and push to `main`; projects pick it up when they update. Keep it
to what has been used: every template and rule must have produced a real requirements vault or page, and
`check_links.py` must pass on the vaults that use it.

## Licence

MIT or Apache-2.0, at your option: [LICENSE-MIT](LICENSE-MIT), [LICENSE-APACHE](LICENSE-APACHE).
