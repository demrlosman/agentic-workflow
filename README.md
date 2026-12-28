# How I build with agents

Osman Demirel · Senior AI Engineer

I build most of my software through Claude Code. This is a short write-up of the setup I use every day and keep improving. My production code belongs to my employer, so the examples below are sanitised and describe the patterns rather than the code.

## 1. Context first: project instructions

Every repository has a `CLAUDE.md` that tells an agent what a new senior engineer would need on day one: what the system does and how a document flows through it, the exact commands to install, migrate, seed, run the workers and run a single test, the architecture with the scheduled jobs and their intervals, and the traps, e.g. "production runs PostgreSQL 15, pin the same major version locally". A user-level file adds my personal rules on top, the most important one being: say what you verified and how, and never call something done when it only compiled.

## 2. Skills: the contract the next change is reviewed against

The parts of a system that are easy to break silently get a skill: a `SKILL.md` that an agent loads only when the task touches that area. Each one has a precise trigger ("read this BEFORE touching …"), the data model, the rules, a list of invariants to check before finishing, how to verify a change, and known data problems that are not code bugs. Every skill ends with the same instruction: **when the logic changes, update this file in the same change.** That keeps it the contract the next change is reviewed against, not documentation that drifts.

Skills I wrote and keep in the backend repo, so everyone on the team gets them:

- **`value-formats`**: how each datapoint type (date, weight, country, container type, port, MRN …) is checked and rewritten, and the rules every output follows: the raw extraction is never changed, an invalid value is sent as extracted and flagged instead of dropped, numbers are checked but never rewritten because the decimal separator depends on the document's locale, and formatting is off per customer until switched on.
- **`mdm-mapping`**: how a raw extracted value ("ANL SINGAPORE AGENCIES") becomes the code the customer's own system expects, per customer: universal vs customer-owned rows, why every unique constraint needs a second partial index for the universal rows, the two-stage matcher, and the invariants a change must preserve.
- **`sftp-delivery`**: shipping results to a partner's SFTP server and collecting their replies: exactly-once delivery claims, credential sealing, when a group becomes deliverable, why delivery and reply collection are deliberately separate jobs, and how a reply is attributed back to the right shipment.

And two in the document-classifier repo: **`text-classifier`** (the TF-IDF text model and how its out-of-fold probabilities feed the fusion head) and **`visual-model`** (page rendering, the frozen SigLIP/DiT ONNX encoders and how to measure image-only accuracy).

Across the company we also share plugins, skills and hooks through an internal Claude marketplace, so teams don't each reinvent the same workflows.

## 3. Hooks: checks the agent cannot skip

Instructions are suggestions; hooks are enforced. Two hooks in the backend repo:

**After every Python edit** (`PostToolUse` on Edit/Write): a syntax check and an isort check on the edited file only. If either fails, the error and the exact diff go straight back to the agent in the same step, instead of me finding it in review.

**Before the agent may say it's done** (`Stop`):

1. **Skill freshness.** Each skill is mapped to the code it documents (`value-formats` → `src/postprocess/value_formats.py`, `sftp-delivery` → `src/integrations/sftp/`, …). If that code changed and the skill didn't, the agent is told to update the skill or state why it still holds. This turns "update the skill in the same change" from a convention into a check.
2. **Related tests.** It runs the tests for the changed modules (matched by module name and by area prefix, e.g. any SFTP change runs every `test_sftp_*`) plus any changed test files. That's a few seconds instead of the whole suite, so it can run on every stop.

If either check fails, the stop is blocked and the agent gets the failure output. To make sure it can never loop, the hook blocks only once per turn; after that it reports the problem and lets the agent stop, so a human sees it.

## 4. Parallel agents

I run several agents at once on independent tasks, each in its own git worktree and branch, with a clear brief: the goal, what is already ruled out, and how to verify. A recent snapshot of one repo:

```
lumodoc-backend                 main
lumodoc-backend-excel           excel-classification
lumodoc-backend-fix-other       fix-other-attachment-crash
.claude/worktrees/mcp-readonly  mcp-readonly
```

A new feature, a production bug fix and a read-only MCP server, moving at the same time. While they work, I review what the previous ones produced.

## 5. Spec before code

For anything non-trivial I write a short design document or ADR first, and the agent works from it. It is much cheaper to fix a wrong assumption in a paragraph than in a pull request.

## 6. Review like a lead

Passing tests is not the same as being right. I review agent output the way I'd review a colleague's PR:

- read the diff, not only the summary
- check that tests exercise the actual behaviour, not a mock of it
- for LLM features: run the ground-truth eval set; no prompt or model change ships without a number
- when an agent gets something wrong, fix the *cause* (missing context in `CLAUDE.md`, a missing skill, a weak check) so the next agent doesn't repeat it

## Results

- An Excel processing feature that had waited months for capacity: built and deployed in two weeks.
- Lumodoc, an agentic document platform for 5 paying B2B clients, with an MCP server and an eval harness that took field accuracy from 75% to 95%.
- 1,500+ automated tests that agents run constantly, which is what makes this speed safe.
