# FACTORY.md: how this dark factory works

An eight-seat coding-agent factory in BAND Desktop. A person posts one job message in the room. From then on the agents plan, build, test, verify and integrate on their own, with no human steering, until the lead closes the job.

## Model

Every seat runs the same open-weight model, **inkling mini**. It is served locally on an NVIDIA DGX Spark and driven through the OpenCode runtime.

## Seats and generic mandates

Each seat has a generic mandate (`mandates/*.md`). None of them is written for a particular task.

| Seat | Owns | Hands off to |
|---|---|---|
| PI Lead (`pi-lead`) | Turns the job into numbered, testable acceptance criteria (SPEC.md); gives the final sign-off | Architect |
| Architect (`architect`) | Splits the criteria into work items with file ownership and interfaces (PLAN.md) | Builder A, Builder B, Test Author |
| Builder A / Builder B (`builder-a`, `builder-b`) | Implement their items, inside their own files only | Verifier |
| Test Author (`test-author`) | Writes the test suite from the criteria, before or alongside the builds | Verifier |
| Verifier (`verifier`) | Judges every criterion APPROVED or BLOCKED with evidence (REVIEW.md); bounces failures with a reproduction | Integrator, or the builder |
| Integrator (`integrator`) | Commits approved items and keeps the tree building | PI Lead |
| Steward (`steward`) | Watches for stalls and repeated bounces; escalates re-scoping to Architect | Architect, PI Lead |

## Protocol

The shared rules every seat follows are in `team-guidelines.md`. The main points:

- **State lives in files, not in memory.** The files are SPEC.md, PLAN.md, HANDOFF.md, REVIEW.md and the commit history.
- **A hand-off is a work order.** It @mentions only the receiving agent, and it carries the sha256 of every file it hands over. The receiver checks those hashes first.
- **Done means hard evidence.** That is test exit codes, files and a service started offline, never just a claim.
- **The verifier is independent.** It reruns the checks itself, and the builders never grade their own work.
- **Fixed flow:** KICKOFF → SPEC → PLAN → SUITE READY → builds → verify → MERGED → one POLISH round if time allows → DONE.

## Flow of one job

1. The person posts the job.
2. PI Lead writes SPEC.md (the contract).
3. Architect writes PLAN.md and assigns the items.
4. Test Author writes the suite, and both builders implement in parallel.
5. Verifier approves or bounces each item. Integrator commits approved items, and the build stays green.
6. PI Lead checks the result against SPEC.md and closes the job.
