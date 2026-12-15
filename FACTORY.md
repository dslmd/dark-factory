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

A ninth identity, the room host (`factory-setup-gnjh`), only opens the room before the job is dispatched: the person's start script uses it to create the room and add the first members. It runs no model, sends no messages and does no work, but its participant events are in the room log, so it has a mandate of its own (`Model: none`).

## Protocol

The shared rules every seat follows are in `mandates/shared/team-guidelines.md`. The main points:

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

## Proof that the service runs offline

Every service the factory delivers ships a `Dockerfile`. Before the lead may close the job, Verifier and then Integrator each clone the committed tree into a scratch folder, `docker build` it, start it with `docker run --network none`, and probe it inside the container with `docker exec`. A service that does not answer there is not done (team rule on "clean container with no outbound network").

## Running unattended

- **Patrol.** A scheduled Band routine wakes Steward every ten minutes. Its message is labelled as automated and carries no instruction about the job; Steward only acts on stalled hand-offs and repeated bounces.
- **Watchdog.** A local script checks every five minutes that each seat is still connected to Band and restarts any seat that dropped. It never posts in the room.
- **Time budget.** The job message states the time budget. At 75 percent the lead freezes optional work; at 100 percent it closes the job with what is committed and passes.
- **Clean close.** The lead commits the final status line itself, and the integrator leaves no untracked files (each deliverable carries a `.gitignore`). After [DONE] a closing script pauses the patrol, stops the watchdog and exports the room.

## What we reused

- Open-source tools: BAND Desktop and CLI, OpenCode (agent runtime), Colima and Docker (container proof), git.
- Model: inkling mini (open weights), served on our own NVIDIA DGX Spark.
- Our own earlier work: the eight mandates and team rules, and a small local harness of check scripts the seats call (status, offline start, page check), all built before kick-off.
