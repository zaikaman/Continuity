# Feature Specification: Combine behaviors from two app revisions

**Feature Branch**: `main`

**Created**: 2026-12-26

**Status**: Draft

**Input**: [Continuity product brief](../../IDEA.md), especially sections 6–9 and 12–16.

A solo developer wants last week's six-way drawing tool back while keeping today's rainbow brush and eraser. Both requests can be satisfied in two ways. Should erasing one tip change all six, or leave the other five intact? Continuity lets the owner try both in working copies, choose by behavior and take away the proposed edits and a test that remembers the answer.

## User Scenarios & Testing *(mandatory)*

### User Story 1 - Show what to bring back and what to keep (Priority: P1)

As a project owner, I can demonstrate what matters in each version without knowing where the behavior lives in the source. I can check that the agent understood me before it proposes edits.

**Why this priority**: The owner needs evidence that keeping either version unchanged would lose something they selected.

**Independent Test**: Open the two original drawing revisions, demonstrate a curved stroke away from the center and erase a mark. Inspect the following expected observations before requesting any edits.

| Observation | Earlier | Current | Required of every proposed version |
| --- | --- | --- | --- |
| One drag draws six rotated copies | Yes | No | Yes |
| Ink changes color along the stroke | No | Yes | Yes |
| Erasing removes ink at the touched point | Tool absent | Yes | Yes |

**Acceptance Scenarios**:

1. **Given** two authorized versions, **When** I start a comparison, **Then** I can identify and run each version, see that edits will target Current and replay an input on either or both.
2. **Given** a recorded example, **When** I mark what to bring back or keep, **Then** I see the replay, a plain-language expectation, what it ignores and examples that satisfy and contradict it. A missing tool is identified separately.
3. **Given** the proposed eraser check, **When** I limit it to the touched point, **Then** the other tips remain undecided. I can revise or reject checks and review any source sharing separately before generation.
4. **Given** a proposed external request, **When** I decline sharing, **Then** no material is sent and my recorded evidence remains available. If I approve, I can compare the recorded operation and cost with the permissions I granted.

---

### User Story 2 - Try the choice that neither version settles (Priority: P1)

As the owner, I can try the same new gesture in two working combinations and decide what should happen, including rejecting both.

**Why this priority**: A real interaction lets the owner judge a choice that a description of the original features leaves open.

**Independent Test**: Start with the two recorded demonstrations and approved checks. Withhold the intended alternatives from the agent. Inspect the resulting edits, then draw a new curve and touch one isolated tip with the eraser.

**Acceptance Scenarios**:

1. **Given** confirmed checks and permissions, **When** the agent proposes two solutions, **Then** I can inspect distinct edits to the same Current revision and see evidence that each running copy passes every required check.
2. **Given** two valid copies, **When** one common gesture repeatedly distinguishes them, **Then** I can replay it, reset both and try my own. In the drawing case one copy loses six tips and the other loses one. Unrelated marks and the remainder of each branch survive.
3. **Given** the previews in either order, **When** I choose “Erase all matching tips” or “Erase only where I touch”, **Then** the selected behavior follows its matching edits. Neither answer is preselected.
4. **Given** neither outcome suits me, **When** I choose “Neither”, **Then** I can explain why and revise the request. No preference is saved and my original files are unchanged.
5. **Given** a comparison awaiting my choice, **When** I leave and return, **Then** I can resume with the same evidence or see why the comparison has expired.
6. **Given** a proposal that changes its own checks or an unrelated file, **When** the agent evaluates it, **Then** it is excluded even if the preview looks correct. The original checks remain available for the next attempt.

---

### User Story 3 - Prove and take away the decision (Priority: P1)

As the owner, I want a reviewable patch (the proposed source edits) and a test I can run in my own project, even if I change coding assistants.

**Why this priority**: The value of a choice depends on being able to reproduce it outside the preview.

**Independent Test**: Take a known pair of valid alternatives and choose each in a separate run. Apply each exported patch to its stated clean starting version and run the supplied test without a Continuity account.

**Acceptance Scenarios**:

1. **Given** I chose local erasing, **When** verification repeats the original gesture and a previously unseen one, **Then** five other tips retain ink in the selected copy. The rejected copy fails specifically because it erased those tips. Both still pass the original checks.
2. **Given** I chose symmetric erasing, **When** verification repeats those trials, **Then** all six tips lose ink and the alternative fails because five remain. The same protections for untouched areas apply.
3. **Given** independent verification succeeds, **When** I review the result, **Then** I can try the preview, inspect the changes and download the patch, runnable test, gestures, decision and reproduction instructions.
4. **Given** a patch fails on a clean copy, both results pass the decision test or one cannot launch, **When** verification ends, **Then** I see the specific gap in proof and no verified export.
5. **Given** the isolated Excalidraw renderer example and a request for the earlier sketchiness with current defaults, **When** I resize a filled shape from 49 to 50, **Then** I can inspect the same sketchiness on both sides of the boundary, the current line width, fill and corner treatment, and the evidence for the generated patch. If no unresolved interaction is found, there is no preference question.

---

### User Story 4 - Catch a later change to my preference (Priority: P2)

As a returning owner, I can check a new revision against a decision I made earlier without teaching the agent the same interaction again.

**Why this priority**: This makes the decision useful across work sessions and future edits.

**Independent Test**: Start with a saved local eraser decision, restart Continuity and check three later revisions, one unchanged in behavior, one erasing all tips and one unable to start.

**Acceptance Scenarios**:

1. **Given** a saved decision, **When** I manually check a new authorized revision, **Then** I see a pass, a confirmed change or an inconclusive result with a reason for each active decision.
2. **Given** the eraser now removes all six tips, **When** I repeat the check, **Then** one report for that decision and revision shows the first differing action, the expected result and the observed one. Opening it changes no source.
3. **Given** a reopened decision, **When** I request a repair, revise my preference or retire it, **Then** repair requires a new authorized run, revised preferences require fresh verification and retired checks stop running. I can review the prior decision.
4. **Given** an expired download link, **When** I use it, **Then** access is denied and I can request a fresh link as the owner. Once I delete the project, even previously valid links stop working and the project and its decisions cannot be reopened.

---

### User Story 5 - Try the public example independently (Priority: P2)

As a visitor, I can experience the difference and see what my choice protects without installing software, signing in or paying for model access.

**Why this priority**: A visitor can judge the result directly, including on a phone or without drawing.

**Independent Test**: Open two fresh sessions, one on a phone and one using only a keyboard. Make opposite choices and reset one session.

**Acceptance Scenarios**:

1. **Given** a prepared run, **When** I open the sample, **Then** I can identify what was generated earlier, try the working versions immediately and see whether a fresh run is available.
2. **Given** touch, mouse or keyboard input, **When** I replay or draw, pause, reset and choose, **Then** both alternatives receive the same actions once and I can read how many tips changed without relying on color.
3. **Given** another active visitor or private project, **When** I choose or reset, **Then** only my session changes. I can access only the approved sample and my session's results.
4. **Given** the public allowance for fresh runs is exhausted, **When** I open the example, **Then** I see the limit and can still try a new gesture and run the check on the labeled prepared copies.

### Edge Cases

| Situation | Expected outcome |
| --- | --- |
| A revision is missing, unsupported or identical on the selected property | Identify the missing prerequisite or shared observation and request a usable reference or clearer demonstration. |
| The stroke overlaps itself, the eraser can reach two tips or a target has moved ambiguously | Explain why the measurement is unreliable and request a new gesture. Never guess the target. |
| Neither candidate passes | Show the failed expectations and let the owner revise the request. Keep all approved checks intact. |
| Only one passes | Offer inspection of the surviving copy and explain the rejection. Withhold a two-way choice. |
| Both pass but agree, or the difference varies across repetitions | Report the explored actions and limit reached or describe the instability. Withhold the question. |
| A preview lags or the phone rotates | Pause and restore a common state from the same actions, or explain why a reset is needed. |
| The source advances or a proposal changes during review | Keep the original comparison fixed. Reject an outdated choice and require fresh verification for changed edits or a different base. |
| Access is denied, a run times out or a paid request is interrupted | Preserve the last confirmed stage, identify the blocked step and offer a safe retry. Resolve uncertain charges or ask before spending again. |
| Cancellation races with completion | Stop pending work and ignore late results. No decision or verified export may appear from the cancelled attempt. |

## Requirements *(mandatory)*

### Functional Requirements

#### Demonstration and consent

- **FR-001** Continuity MUST accept a prepared project or two owner-authorized runnable revisions of one supported project. It MUST fix and display both identities, identify Current as the patch base and report readiness separately for each.
- **FR-002** Owners MUST be able to record, replay and replace short demonstrations using drawing strokes, buttons and sliders. Replays MUST preserve starting state, target, action order, tool settings and position relative to the drawing area. Unsupported inputs MUST be explained.
- **FR-003** Owners MUST be able to select, edit, exclude and confirm observable expectations in everyday language. Each check MUST state its scope and allowed variation, show a known pass and a counterexample, and distinguish unavailable actions from observed failures.
- **FR-004** Continuity MUST show why neither unchanged revision satisfies the combined request. It MUST protect confirmed checks and their evidence throughout the run. Changes to expectations MUST require renewed confirmation and verification.
- **FR-005** Before external model use, owners MUST see the recipient, information to be shared, purpose and spending limit and be able to decline. Only approved material may be shared. Declining MUST leave local review of existing evidence available.

#### Generating and comparing working alternatives

- **FR-006** The agent MUST derive proposed edits from the approved sources, demonstrations and checks. For a plausible unresolved interaction it MUST attempt two distinct solutions. It MUST exclude answer keys, prewritten solutions and reserved test inputs from generation and disclose human hints.
- **FR-007** Every proposal MUST start independently from the same clean Current revision. Continuity MUST reject changes outside approved source areas, including changes to tests, dependencies, verification rules, deployment or account settings.
- **FR-008** Continuity MUST independently run each proposed version and record its result for every approved check and existing required test. Only working proposals passing all requirements may enter a choice. Owners MUST see why others were excluded.
- **FR-009** The agent MUST try a bounded set of short action sequences using available controls, prioritizing interactions between requested behaviors. It MUST remove unnecessary actions where the same distinction survives and confirm the difference twice from clean starts before asking a question.
- **FR-010** Owners MUST be able to replay the distinguishing action, experiment with fresh input, reset both working previews and compare measured results in words. Each action MUST reach each active preview once. A stale preview MUST receive no further input.
- **FR-011** Continuity MUST accept an explicit choice by meaning or “Neither” with optional feedback. It MUST bind the answer to the exact project, owner, run and proposals reviewed, ignore duplicate submissions and reject conflicting or stale submissions. Only owner-supplied reasons may be recorded as their rationale.

#### Proof and reuse

- **FR-012** For a two-way choice, Continuity MUST turn the selected outcome into an independent check, reapply the patch to a fresh copy of Current and repeat verification on the original interaction and at least one unseen variation. Both alternatives MUST retain their required behaviors. The selected one MUST pass the new check on both inputs. The rejected one MUST fail that specific assertion on each. If there is no valid pair to choose between, report preservation results for each viable patch and allow inspection without claiming a verified decision or offering a decision export.
- **FR-013** A verified decision MUST include a working preview, readable edits, per-check observations and an owner-downloadable package with the exact base, patch, executable test, actions, decision note, required attribution, prerequisites and replay instructions. The package MUST work without a Continuity account and exclude secrets and unrelated source.
- **FR-014** Continuity MUST leave original files and published versions untouched at every stage. It MUST never apply, merge, push, publish or deploy changes to the owner's project automatically.
- **FR-015** Verified decisions MUST survive restart. On owner request, Continuity MUST replay active checks on a newly authorized fixed revision, distinguish changed behavior from unavailable evidence and reopen each confirmed change once per decision and revision with the first differing action.
- **FR-016** Owners MUST be able to compare outcomes, request a new repair, replace or retire a decision and review its history. Explicit project deletion MUST remove retained project data and invalidate access to its downloads.

#### Trust, access and recovery

- **FR-017** Continuity MUST show actual progress, attempts, limits, elapsed time, cost when known and rejection reasons. Each retry MUST have a recorded reason. It MUST bound simultaneous work, elapsed time, output size, retries and spend, support cancellation and resume safe work after interruption without duplicating a charge or accepting obsolete results.
- **FR-018** Source, previews, decisions, evidence and time-limited downloads MUST be restricted to the authorized project and owner. Running copies MUST have no access to provider credentials, each other's files, privileged actions or previous sessions. Owners MUST see retention and cleanup terms before sharing source and the expiration time when they obtain a download link.
- **FR-019** For the hosted demonstration, Continuity MUST provide run-specific evidence of a real authorized source read or model request through the required service connection. Record provider, operation, time, status and run reference without secrets. Label prepared work, live actions, denied operations and unattempted steps distinctly.
- **FR-020** Public visitors MUST be limited to approved examples in independent sessions. Prepared alternatives MUST come from genuine prior runs with retained evidence. Live gestures and checks MUST run on the working examples. Offer a fresh run within published limits and keep prepared examples usable when that allowance runs out.
- **FR-021** Visitors and owners MUST be able to compare and choose on desktop and phone, with touch, mouse or keyboard. Provide keyboard-selectable examples, replay without drawing, pause, reset, visible focus, reduced motion, text equivalents for visual differences and announcements of meaningful stage changes.

### Key Entities

- **Project and revision** — The owner's authorized app, privacy choices and fixed versions used as Earlier, Current or a later revision.
- **Demonstration** — A starting state, ordered actions, observed result and the property the owner selected.
- **Check** — A versioned expectation with allowed variation and examples of passing and failing behavior.
- **Run** — One comparison with fixed revisions, approved checks, permissions, limits, attempts, progress and evidence.
- **Candidate** — One proposed version with its own edits, assumption, working preview and verification results.
- **Difference** — A repeatable common action and the two observed outcomes that justify asking the owner.
- **Decision** — The approved meaning, alternative declined, distinguishing action, verified check and history for one owner and project.
- **Export** — The verified patch, test, supporting material and reproduction instructions for a specific revision.

## Success Criteria *(mandatory)*

### Measurable Outcomes

These are acceptance targets. Record actual results, including unsuccessful attempts, separately.

- **SC-001** In at least two of the first three independent drawing trials, the agent produces two genuine working patches that pass all three original checks, demonstrate the same meaningful difference twice from clean starts and yield a test that rejects the alternative on a fresh gesture. Any attempt given a hint about the eraser alternatives stays in the three-trial count and cannot qualify as a success.
- **SC-002** Across four trials covering both choices in both preview orders, every saved test passes on the clean selected version and fails for the intended reason on the other. Repeat with a new stroke, angle and eraser radius. All unrelated marks, untouched branch portions and surrounding background remain intact in every trial. A filled canvas, a solid-color stroke on a multicolored background and a full-canvas erase must each fail the relevant original check.
- **SC-003** In the isolated shape example, one generated patch restores the earlier sketchiness setting of 1 at shortest sides of 20, 40 and 49 and retains 1 at 50 and above (test 60). At all five sizes it preserves Current's line width of 2, solid fill and treatment of corners. Compare against both originals with identical drawing conditions and a visible fill. Restoring the entire earlier version must lose the new line width and fill, replacing only the shape file must lose the new corner treatment and the unchanged Current version must fail the small-shape check. No second choice is required where none is observed.
- **SC-004** After a restart, checking three later revisions correctly distinguishes preserved behavior, a broken preference and an unavailable preview. Checking the same broken revision twice produces exactly one actionable report with the first differing action.
- **SC-005** On the prepared sample, a first-time participant in each of three trials (desktop mouse, phone touch and keyboard only) can try the interaction, describe both effects and identify what their choice will protect in under 30 seconds without coaching.
- **SC-006** In two simultaneous visitor sessions and one private owner session, opposite choices and independent resets cause zero cross-session changes or disclosures. Across rejection, cancellation, duplicate submission, interrupted work and stale-choice trials there are zero original file changes, duplicate decisions or duplicate paid requests.
- **SC-007** An independent reviewer can reproduce both drawing outcomes from their exports without an active account and inspect at least one redacted live service receipt linked to a hosted run. The reviewer can distinguish prepared work from live verification and identify any manual assistance.

## Assumptions

- The first release serves one owner working on one small interactive web app at a time. Both revisions must start reproducibly with supported, fixed local dependencies. Production services, arbitrary installations, unrestricted public projects and recovery without a runnable reference are outside scope.
- Rechecks are owner-initiated. Scheduled monitoring, team workflows, billing, cloud exports and automatic publication are deferred. Public choices belong to the current sample session.
- Starting limits are one active run per project, two simultaneous proposals, one repair attempt per invalid proposal and twelve short search sequences. Time, output and cost ceilings must be set before a run. No spending or publication is authorized by this specification.
- The [Hack-mas brief](https://fly.io/hackmas/) requires the hosted personal agent to run on Fly Sprites and use at least one Sprites connector. An authorized account, available capacity, approved source and model access are delivery dependencies. Local trials alone cannot establish event readiness.
- The drawing example is purpose-built. The second case uses the same comparison process on a licensed, attributed historical renderer excerpt from [the independent example](../../IDEA.md#4-an-independent-example). Preserve the upstream license and disclose any project-specific measurements. Results apply only to the demonstrated cases.
- Compare leaving Current unchanged, restoring the older file, a single ordinary coding-agent request and Continuity on identical inputs. Assess discovery before revealing the preference, then give all methods the same answer. Record dates, revisions, assistance, attempts, check results, time, cost and failures separately from this specification.
