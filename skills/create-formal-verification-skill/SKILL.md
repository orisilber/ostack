---
name: create-formal-verification-skill
description: "Generate a project-local skill that formally verifies the code where a bug costs the most and tests reach the least, in any language, with whichever verification tool fits. Use for /create-formal-verification-skill, \"model-check this race\", \"prove this invariant\", or when concurrency, retries, state machines, parsers, or unsafe code need more than tests."
disable-model-invocation: true
---

# Create a formal verification skill

A test checks the cases that someone thought to write. Formal verification
checks every case in a stated scope: every order of steps in a model, every
input up to a bound, or every input. This skill finds the part of the repo
where that matters most, verifies one property of it, and leaves a
project-local skill that lets the next agent check a change against that
property. Write that skill for an agent who reads it cold, mid-change, and has
never seen your work. The user must be able to trust the result and act on it
without learning the verification language.

## Outcomes and edit scope

End with one outcome:

- **verified**: the property holds within the stated bounds, the generated
  skill caught a scratch break, and the check is back to passing.
- **finding**: the current code breaks the property. The check and skill are
  done, and the counterexample is the result.
- **draft**: the skill is written but was never followed end to end. Say
  which step did not run.
- **blocked**: no check could run. Name the exact blocker, such as a tool that
  needs network access or a global install this environment does not allow.

Write only the generated skill directory, the model, harness, and property
files it owns, and an ignore entry for the tool's output. Never leave product
code changed: the scratch break is reverted before hand-off, and a bug is
reported, not fixed, unless the user asks for the fix. Leave the result as a
local change; commit, push, or open an MR only when the user asked for that
outcome.

## Choose the target from the code

Answer from the codebase, and ask the user only what you cannot observe. If the
user named an area or a bug, start there.

A good target is a promise the code makes, where a break harms users and tests
rarely reach the case that breaks it. Choose the strongest such target in the
repo, not the one that is easiest to verify. Search `.agents/skills/`,
`.cursor/skills/`, and `.claude/skills/` for an existing skill that already
checks the target; extend it instead of writing a second one.

## Let the question choose the tool

Pick the tool that answers the question at the lowest cost: a model checker, a
proof assistant, an SMT-backed verifier, or another tool. Whether events can
happen in a bad order usually suits a model checker over a small model of the
design, and TLA+ is the default for that in any language. Whether the code
itself behaves for every input, as with memory safety, overflow, or a
data-structure invariant, usually suits a verifier that runs on the code. If no
verifier runs on this language, say so, and test the real code with generated
inputs, not a hand model of the function; report that as bounded testing, not
proof. A property that must hold at every size, where a bound is not enough,
can need a proof. Prefer a tool that the repo's developers can install and run,
pin its version through the repo's own mechanism (a lockfile, `mise`, a
container image), and tell the user why you chose it.

## What makes it good

- **True to the code.** Every part of the model or proof points to code that a
  reviewer can open. What the verification treats as one indivisible step is
  one indivisible step in the code. Names come from this repo.
- **Able to fail.** A check that you have never seen fail proves nothing. Show
  each property failing on a broken variant of the code it guards, such as a
  removed check or a reordered step.
- **Findings stay findings.** When the current code breaks the property, replay
  the counterexample against the real code one step at a time. A step that
  cannot happen in the code means the model is wrong; fix the model and say
  what was wrong. When every step can happen, report the bug with the
  counterexample in the code's terms, and add a cheap test or reproduction
  against the real code as evidence when one exists. Do not weaken the
  property or the model until it passes.
- **Honest about scope.** Say what is verified, under which bounds and
  assumptions, and what is left out. A pass covers the model or the bound, not
  the whole system.
- **Readable without the tool.** State the property and the harm in one plain
  sentence each. Tell a counterexample as a short numbered sequence of steps in
  the code's words, not the tool's state dump.
- **Cheap to rerun.** One command, a reproducible tool version, and a run short
  enough, ideally a few minutes, that the next agent will use it on every
  relevant change. Keep bounds small enough to finish, and record them.
- **Kept in step with the code.** Record which files and functions each check
  covers, and the commit at which you last confirmed that the verification
  describes them. When the covered code changes after that commit, the next
  agent can see that the verification needs another look.

## Generate the verify skill

Put it in the first existing skill root of `.agents/skills/`,
`.cursor/skills/`, or `.claude/skills/`, or `.agents/skills/` when none
exists, as `formal-<area>/`. Do not name it `verify-*`: that prefix belongs to
the user-path verifiers that `verify-changes` and `verification-skill` read.
Keep the model, harness, and run script inside that directory unless the tool
needs them beside the code, as a code-level verifier often does.

Write frontmatter whose `name` matches the directory and whose description
names the area, the covered paths, and the property, so the skill registers
and is selected when a change touches that code. Keep automatic invocation
enabled. From the skill alone, the next agent must be able to:

- tell whether a change touches the verified code, from a coverage table of
  paths and functions;
- run the check with one command and read its result;
- tell a real bug from a modeling error, by replaying the counterexample
  against the code;
- update the verification when a change is intended, from the code and not
  from the result, changing a property only when evidence in the change (a
  doc comment, tests, a changelog, a commit message) says the promise changed;
- notice drift it did not cause: before trusting a pass, diff the covered paths
  from the sync commit with `git diff --name-only <sync-commit> -- <paths>`
  and `git ls-files --others --exclude-standard -- <paths>`, and treat a
  renamed, split, or moved covered function, or new code anywhere that writes
  the guarded state, as covered.

Put the coverage record, the bounds, the assumptions, and the sync commit in
the skill, and tell the next agent to move the sync commit forward only after
it confirms that the verification describes the code at the new commit. A
pass on a model that no longer describes the code is the dangerous case,
because it looks like a proof. Use this repo's real commands, paths, and nouns,
and leave no placeholders.

If the check is a TLA+ model or a Lean 4 proof, run it through the
[`statechart`](../statechart/SKILL.md) skill yourself, and tell the next agent
to read every result with it. It shows each invariant violation as its
shortest path in plain words, draws how the system moves between states when
the check passes, and audits a Lean proof for gaps and custom axioms. Ship a
`--view` module beside the model so its labels use this repo's nouns. Refer to
`statechart` by name: its commands, options, and install paths change between
releases and machines, so copy none of them into the generated skill or its
scripts.

## Prove it before you hand off

Follow the generated skill once, as the next agent would, on a scratch change
that breaks the property in the real code. It must catch the break. For a check
that runs on the code, the check fails. For a hand-written model, the skill's
coverage table flags the change, the agent updates the model from the new code
as the skill says, and the check fails. Then revert the scratch change, confirm
`git status` shows no product file changed, and confirm that the check is back
where it started: passing, or failing only on the findings you will report. A
verify skill that was never run is a draft. If the skill misses the break or a
step does not run, fix the skill or the verification, not the scratch change.

## Hand off

Tell the user the outcome, what you verified, which tool you used and why, the
bounds, what the check found in plain words, how to run it, the scratch break
it caught, and what it does not cover. Suggest a second target only if you
found a close one.
