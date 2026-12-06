---
name: fd-plan
description: Plan what to build. Refine product briefs, feedback, or existing behavior into user stories, non-functional requirements, UX design, and decisions, for any product or repository. Use to build or update a linked Markdown requirements vault in a repository, to author a product requirements page in Confluence or in conversation, or at the start of any task that changes behavior, to find and update the requirements it serves before coding.
---

# fd-plan

## Work from the requirements

Requirements say what the product promises; code is evidence of what ships today. Start every task that changes behavior from them:

1. Find the affected requirements in the product's vault (`requirements/index.md`, or the page or space the project uses). Read the applicable stories, acceptance criteria, decisions and design before proposing or editing behavior. When a task links a ticket, reconcile it with those requirements.
2. For new or changed behavior, update the requirements before implementation: the intended outcome, verifiable acceptance criteria, and any decisions the task leaves to the implementer. Then add or update the acceptance checks that verify those criteria, before changing code. A bug fix against an existing requirement can start with the regression check for that criterion.
3. Resolve material conflicts between the task, the code and the requirements before coding. Keep the change scoped to the applicable criteria, run the checks that exercise them, and update the requirements' status from the results.

## Refine the input

1. Identify the intended users, their goals, and the problem the product should solve. Ground the vault in the brief, feedback, research, designs, or existing behavior. Keep each page in the product space by describing observable behavior, the user experience, and product trade-offs. Keep implementation choices and test plans with the implementation.
2. Write one story per distinct outcome in the form “As a [role], I want [goal], so that [benefit].” Add concise acceptance criteria that describe what the user can observe when the story is complete. Use MoSCoW for Importance (`Must have`, `Should have`, `Could have`, `Won't have`) and use `TBD` when priority is undecided.
3. Lead each design page that has no prototype with a UX mockup or a consumer-facing API proposal. Use mockups to show the main interaction and any important alternate states. Use API proposals to show the public and private domain types, the methods and the event types, with example input, result, and relevant failure behavior; a Markdown catalogue is enough, so do not reach for a formal schema (OpenRPC, OpenAPI) unless a tool will consume it. Support the asset with short captions or bullets for details it leaves unclear. Link each story to the designs that support it. For a UI, this is a first sketch to settle intent, and step 5 replaces it with the prototyped design, whose page opens with how it was designed and shows its previews in the design section, not first. For an agent-facing or other programmatic surface, the design is a Markdown API proposal, not a schema: a domain model of its types, a catalogue of methods, and a catalogue of event types, each marked public or private, with the examples, errors and edge-case semantics (marked as proposals) beside them, and a rationale.
4. Record settled product decisions with the choice, rationale, date when known, and affected pages. Put the rest on the index, including objective, scope, assumptions, shared non-functional requirements, and open questions. Describe cross-cutting requirements as verifiable product expectations with relevant conditions.
5. **Prototype the UI as the last design stage, before development.** When the product has a screen, build a prototype once the stories, decisions and index are settled enough to design against. If the project carries a prototyping skill (such as `swift-prototypes`), invoke it: it builds and verifies the prototype and writes the design page. Otherwise prototype in the product's own UI stack as Storybook stories of the page and its states, following the `fd-build` skill's UI rules, and render the design page's images from them. A UI story is not ready for development until its design page has been through that stage and its open decisions are recorded. Anything the prototype shows to be wrong or unclear goes back into the stories, decisions or index first, then the design is updated. Products with no screen (an API, a CLI, an agent-facing operation) skip this stage and finish with an API proposal.

Write each acceptance criterion as one independently verifiable outcome. Include a threshold or precondition when it determines what passes. Performance is a criterion, not a story: keep the story generic ("As a user I want a performant JSON encoder") and state the bound relative to the pinned reference the user would otherwise choose, for example "takes at most 1.5x the time OpenResty's cjson takes; above 1.1x warns". Not an absolute time, which depends on the machine. Keep the set small enough to describe completion and put unsettled outcomes under Open Questions. [Atlassian's acceptance criteria guide](https://www.atlassian.com/work-management/project-management/acceptance-criteria)

## Deliver the document

For a repository, use `requirements/` as the vault root, plain Markdown that any editor or repository browser renders, with the relevant product materials. Use the page templates below and create pages only when there is content for them.

| Path in the vault | Template | Content |
| --- | --- | --- |
| `index.md` | [Vault index](assets/vault/index.md.j2) | Status, product context, scope, shared non-functional requirements, open questions, and links grouped by page type |
| `stories/nnn-slug.md` | [Story](assets/vault/story.md.j2) | One user story, its MoSCoW importance, its acceptance criteria, and links to designs |
| `designs/nnn-slug.md` | [Design](assets/vault/design.md.j2) | A UX mockup or consumer-facing API proposal with concise supporting notes |
| `decisions/nnn-slug.md` | [Decision](assets/vault/decision.md.j2) | One product choice, its rationale, and the pages it affects |
| `prototype/` | None (written by the prototyping step) | The prototype a UI design is built and verified in, when it lives in the vault, and the only source of the design's images |
| `designs/images/` | None | Images the design pages show. For a UI they are rendered from the prototype, never drawn or captured elsewhere, so the picture and the prototype cannot disagree |

For a UI design, the prototyping step (step 5 above) writes the `designs/nnn-slug.md` page as its designer handover: how it was designed, then the previews rendered from the prototype, then the states and open choices. The design template is for pages with no prototype, such as an API proposal or a short UX sketch. Either way the page ends with `## Related` linking its stories and decisions, and `check_links.py` below covers it.

Use a three-digit sort prefix and a descriptive lowercase slug, such as `001-renew-membership.md`. Sequence new pages independently within each folder. Keep existing filenames stable when titles or ordering change. Use relative Markdown links everywhere, never wikilinks (`[[...]]`) or Obsidian embeds, so every page works in a repository browser: `[Renewal flow](../designs/001-renewal-flow.md)`, `![Renewal, light](images/renewal-light.png)`, and `<img src="images/renewal-light.png" width="200" alt="...">` when a preview needs a width. Link to a heading with its GitHub slug, such as `[Verify](#verify)`. Stories link to designs. Decisions link to the stories or designs they affect. Record those relations in a closing `## Related` section, and link back from a design to its stories when that helps the reader, since there are no backlinks. After writing or moving pages, run `python3 -I .agents/skills/fd-plan/scripts/check_links.py <vault>` from the repo root (for example `requirements` or `apps/web/requirements`) and fix every broken link and any wikilink it reports.

For Jinja2, load templates from `assets/` and use the variable names in each file. Index link groups take lists of `page` and `title` records. `page` is the numbered filename without `.md`. Relation fields take lists of `page` and `title` records, like the index groups. The index's `non_functional_requirements` field is Markdown prose or a list written in Markdown. `document_status` defaults to `DRAFT`. In the single-page template a requirement's `issue` is its tracker reference (a Jira key, a GitHub issue); `jira_issue` is still read. Use `YYYY-MM-DD` for known dates.

For Confluence, use the [single-page template](assets/requirements.md.j2) as the content structure and the connected Confluence tools for the requested page or space. Follow the connector's authoring guidance and put the primary mockup or API proposal first in Design. Use the same template for an inline draft when the user requests chat output or leaves the destination open.

## Hand over to fd-build

The plan is done when its stories and acceptance criteria are settled enough to build against. Building starts with the `fd-build` skill, whose first step turns them into Gherkin `.feature` files before any code: one feature per story, in the user's voice, linking the story page, and each acceptance criterion as one or more scenarios run against the built product as a black box. Write each criterion so it can become a scenario: one observable outcome, concrete enough to check. When writing the features shows a criterion is unclear or missing, fix it here first, then the feature.

## Keep this skill current

When a piece of work changes how requirements are written or turns up something the next author should know, update the skill in its own repository, [flying-dice/fd-plan-skill](https://github.com/flying-dice/fd-plan-skill), never inside a project's `.agents/skills/fd-plan` submodule. Push to `main`, then bump the submodule in the project you are working in (`git submodule update --remote .agents/skills/fd-plan`).
