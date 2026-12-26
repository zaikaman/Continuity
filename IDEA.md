# Continuity

**Bring back the thing I loved. Keep what I built since.**

Continuity is a personal coding agent that combines behaviors you demonstrate in two versions of your app. When the combination creates a new choice, you try the alternatives in running software. Continuity turns your answer into a test that future edits have to pass.

| Project handoff | Decision |
| --- | --- |
| Working directory | `D:\Continuity` on Windows. This document is self-contained. |
| Prepared | 26 December 2026 for [Fly.io Hack-mas](https://fly.io/hackmas/) |
| Target | The $2,500 Grand Prize. One entry. Prioritize a live, credible personal agent. |
| Status | Research and design. No application, repo initialization, credentials, deployed Sprites, working repairs or benchmark results are included. |
| Builder assumption | One builder with coding agents. Start with TypeScript, React, Vite, Node, Express, Playwright and SQLite. Verify the current project and builder preferences before locking dependencies. |
| First deliverable | Two real patches that preserve the same requested features but disagree on one meaningful interaction. A fresh gesture must prove the difference. |
| Decisive risk | A beautiful snowflake example that succeeds only because the answer was programmed into the product. Prove transfer to a second, unrelated case early. |

### Reading guide

| If you need… | Go to… |
| --- | --- |
| The idea and its audience | [1. Story](#1-the-story) · [2. Event](#2-event-and-strategy) · [3. Alternatives](#3-why-continuity) |
| Evidence and positioning | [4. Real example](#4-an-independent-example) · [5. Prior work](#5-prior-work) |
| The first working experiment | [6. Scope](#6-product-scope) · [7. First four hours](#7-first-four-hours) · [8. Agent loop](#8-agent-loop) |
| How the system works | [9. Interaction tests](#9-interaction-tests) · [10. Fly deployment](#10-fly-deployment) · [11. Engineering](#11-engineering-handoff) |
| What the user sees | [12. Experience](#12-the-experience) · [13. Demo](#13-the-90-second-demo) |
| What to verify and ship | [14. Evaluation](#14-evaluation) · [15. Delivery](#15-delivery-plan) · [16. Submission](#16-submission-and-definition-of-done) |

**For the next coding agent.** Use PowerShell for shell work. Never use `rg`. Use the `design-taste-frontend` skill for all UI design, implementation and review. Read applicable project instructions first. Respect the existing design system and accessibility requirements. Start with section 7 before building a dashboard or landing page. Record measured results and decisions separately so this proposal never turns into a misleading progress report.

## 1. The story

You made a little drawing app. Last week, one stroke made six beautiful branches of a snowflake. Today your app has rainbow brushes and an eraser. But somewhere along the way you lost the snowflake trick.

You want the old trick back. You also want to keep the new tools. Restoring the old project would throw those tools away.

You show your personal coding agent the stroke you miss in the old version. You show it the rainbow brush and the eraser in the new version. It tries to combine them on copies of your project.

Then it asks you a question by **letting you try both answers**.

> When you erase one branch, should all six change together, or just the one you touched?

In one working copy the whole snowflake stays symmetric. In the other you can carve one tiny notch into a single branch. You try both and pick one. You can also reject both.

You get a working preview, the proposed code changes, and a test that remembers your choice the next time an AI changes your app. The agent leaves your actual project alone.

**The most important moment is the eraser.** Neither old version could answer that question. This is what separates Continuity from a better Undo button. It finds a decision you didn't know you needed to make, shows you what it means in your own software and remembers what you chose.

### The words we use

- A **revision** is a saved version of the project. The old and current revisions are the two starting points.
- A **gesture** is a short action someone can repeat, such as dragging the brush in a curve, selecting the eraser and touching one tip.
- A **check** is a measurable statement about what happened after an action. For instance, five of six tips still have ink.
- A **candidate** is an actual modified copy of the current project. Each candidate has its own source changes and running preview.
- A **patch** is the set of edits that would change the current revision into the chosen candidate. It can be reviewed without touching the original project.
- A **saved decision** includes the approved behavior, the interaction that shows it and a check that will catch a future change. It belongs to one person and one project.
- A **Sprite** is a Linux computer hosted by Fly. A **connector** lets it use an external provider through Fly's gateway while the provider credential stays off that computer.

### What the name means

A director can film different takes on different days. Continuity keeps the details consistent between them. Here, the details are interactions the person cares about. The strongest final scene is the next time someone changes the app and Continuity catches the exact decision they made earlier.

## 2. Event and strategy

**Contest check.** [Official Hack-mas rules](https://fly.io/hackmas/) require a project built Dec 26–Jan 1, a personal agent on Sprites, at least one Sprites connector, a Fly account, one entry, an eligible jurisdiction and compliance with Fly terms. Share a short demo on X, Bluesky, LinkedIn or Reddit with @flydotio. Submit the code link, demo and one or two sentences before midnight PST at the end of Jan 1. Video has no formal scoring bonus. I found no numerical rubric or confirmed partner-specific requirement on the page during this review. Recheck rather than invent weights. The prior [Hacksgiving results](https://x.com/flydotio/status/2127958114662314462) and [Airlock repository](https://github.com/FilippoGalli001/airlock) support making the infrastructure claim independently testable. They do not prove what the new judges will prefer.

The event runs from 26 December 2026 through Friday, 1 January 2027. The end-of-day PST boundary is 08:00 UTC on 2 January. Target 16:00 PST on 1 January or earlier. Follow the live form if it specifies an earlier cutoff. The event permits AI development tools. Review the geographic exclusions and [Fly terms](https://fly.io/legal/terms-of-service/) before committing. The event asks for a code link. No specific license for the entry was stated in the brief checked.

**Published requirements and proposed proof**

| Requirement or goal | Evidence to put in front of the judge |
| --- | --- |
| Personal agent | Save a choice, restart, check a later revision and see the same behavior protected without repeating the request. |
| Runs on Sprites | Show a real controller run, the worker identities, matching clean starting point and independent changes. Keep provider credentials and tokens out of the recording. |
| At least one Sprites connector | A redacted receipt tied to that run for the actual GitHub source read or model request via the Sprites gateway. A regular provider SDK call alone does not demonstrate this. |
| Project built within the window | Honest repository history, a dated build log and clear attribution separating upstream reference code from original work. |
| Demo and code | A judge can try a new stroke, pick a different answer, rerun the test, open the source and reproduce the result. |
| Inferred preference for originality | Show the newly discovered question with two valid answers. The user chooses a behavior by interacting with the application. |
| Inferred preference for technical depth | Show the rejected build failing a new check, the selected patch applied cleanly and an independent historical example. |

The public event page lists Box, Pinecone, Deepgram and WorkOS. Partner challenges may change. Prioritize the required integration and the working product. Do not add a second database or voice layer just for a logo. A partner challenge might justify an optional export of the patch and decision bundle to Box if it fits the rules and time. Verify eligibility before making a claim.

## 3. Why Continuity

A good entry needs a useful outcome for one person, an agent doing work that matters, a reason to run isolated copies, a live interaction under 30 seconds, and a way to check the result independently. These are selection criteria for this decision, not Fly's scoring weights.

| Finalist | Strongest case | What changes the decision |
| --- | --- | --- |
| **Continuity** | Rescue one behavior from a previous version, preserve another and resolve their interaction by trying it. | One builder controls both versions. A judge can try an unfamiliar gesture, make a different choice, and see an executable consequence. The implementation risk is real but testable early. |
| **Dress Rehearsal** | An agent takes an HTML talk and its demo, rehearses the actual clicks on a clean offline machine, repairs local dependencies and retests. | Excellent failure proof and the fallback. Covers fewer everyday tasks. [Webrecorder](https://github.com/webrecorder/create-archive-now) already handles archival replay. Packaging a real dynamic backend for offline use is an especially poor one-week bet. |
| **Countershot** | Find another recording of a family memory and ask for an approved excerpt. | Strongest emotional story. Needs a second useful recording and cooperation. [Memory Multi View](https://apps.apple.com/us/app/memory-multi-view/id6832116660) already offers overlapping videos, approval and synchronized playback. |

The research also screened restoring backups, recreating old coding incidents as exercises, automatic bug reports, repairing slide and spreadsheet versions, family photo curation, playable Git timelines, sketch-to-game agents and personal archive repair. Several were compelling until compared with existing [restore drills](https://checkyourbackup.com/restore-test.html), [AI culling](https://support.aftershoot.com/en/articles/5223473-get-started-with-aftershoot-culling), [sketch games](https://devpost.com/software/sketchquest) and [minimal repro agents](https://github.com/iamprinceforever/ai-bug-reproducer-agent). Generic email, RAG, holiday shopping, memory dashboards and personal assistant bundles give the judge too little to verify.

**A dependency to disclose.** Continuity also depends on a second input. The user needs a runnable older revision, or two saved alternatives, and rights to work on them. A solo developer with Git controls that history. They don't need someone else's camera, recordings or permission. A user with no history cannot recover a missing feature from thin air. Say this in the product.

### Why someone would return

A developer can ask a coding assistant to restore an old feature today. The hard part is explaining exactly what counts as restored, which newer interactions must survive and how those decisions persist across agent sessions. The proposed advantage is an executable memory the user can take back into their existing codebase. The first use ends with a patch and a test. The second use can start with that test, even if the developer switches coding assistants.

For a personal project, the owner supplies authorized code and pays the small processing cost. There is no marketplace or need for a second participant. Longer term, a local test pack could stay free and hosted parallel runs could be metered. There is no verified pricing or demand study. Skip monetization during the hackathon.

## 4. An independent example

### A real person wanted a selective rollback

An [Excalidraw user in issue 7239](https://github.com/excalidraw/excalidraw/issues/7239) missed the hand-drawn appearance of small shapes. They described deploying an older release and asked for an option to restore the previous appearance. This was a real preference, not a universal bug. A [Vercel community thread](https://community.vercel.com/t/bug0-the-v0-team-is-going-on-a-bug-fixing-speedrun/20069) also documents frustration when AI edits undo earlier work. This establishes a problem and an existing workaround, not market size or willingness to pay.

The research checked both sides of [Excalidraw change 6698](https://github.com/excalidraw/excalidraw/pull/6698) in the upstream source. The [merged commit](https://github.com/excalidraw/excalidraw/commit/afea0df1417b38030d1276a092f3908bfaeb896c) changed 14 files including snapshots. It changed the roughness calculation, line width, default fill style and vertex handling together. Both package manifests use Rough.js 4.6.4. That makes this a promising small, licensed reproduction target without having to boot two complete historical monorepos on stage.

| Checked source | Before | After |
| --- | --- | --- |
| Shape options | [d2a5081, Shape.ts](https://github.com/excalidraw/excalidraw/blob/d2a508104e19446e9cc4b95f47e74f3c3775b08d/src/scene/Shape.ts#L47-L49) | [afea0df, Shape.ts](https://github.com/excalidraw/excalidraw/blob/afea0df1417b38030d1276a092f3908bfaeb896c/src/scene/Shape.ts#L22-L63) |
| Defaults | [Old constants](https://github.com/excalidraw/excalidraw/blob/d2a508104e19446e9cc4b95f47e74f3c3775b08d/src/constants.ts#L311-L312) | [New constants](https://github.com/excalidraw/excalidraw/blob/afea0df1417b38030d1276a092f3908bfaeb896c/src/constants.ts#L317-L318) |

**Source-level calculation.** With the same input roughness of 1, the older function passes 1 through. For a shortest side below 50, the newer function passes 1 divided by (2 + (50 − shortest side) / 10). It passes 1 through at 50 and above. These values describe a renderer parameter, not an amount of perceived visual change.

| Shortest side | Old | Updated | Requested combination |
| --- | ---: | ---: | ---: |
| 20 | 1 | 0.2 | 1 |
| 40 | 1 | 0.3333 | 1 |
| 49 | 1 | 0.4762 | 1 |
| 50 | 1 | 1 | 1 |
| Default line width | 1 | 2 | 2 |
| Default fill style | Hachure | Solid | Solid |

The **proposed** combined preference is ours. The issue author specifically requested the older feel. We do not claim they requested this exact mix. Keep the newer vertex policy and explicitly test it. Use a nontransparent fill and deterministic seed. Zoom the small shapes for inspection. A user can drag the size from 49 to 50. Testing only a large rectangle would miss the difference.

A full rollback fails the modern-default checks. The newer version fails the old roughness check. Replacing the entire shape file changes the vertex policy too. A precise patch can satisfy all three. This is a falsifiable comparison, not evidence that an agent has already produced that patch.

**Scope of the demonstration.** Extract the relevant real source and use an identical thin renderer harness on both sides. Keep the [license and attribution](https://github.com/excalidraw/excalidraw/blob/master/LICENSE). Label it “isolated Excalidraw renderer example.” Do not say the agent repaired the whole app unless both full apps were actually run. Keep this case outside the snowflake-specific logic. If edits are hard-coded to either project, we have built a scripted demonstration.

### A second independent behavior to test later

[Excalidraw issue 7997](https://github.com/excalidraw/excalidraw/issues/7997) asks for automatic attachment of arrows after it was deliberately scaled back. [Change 7946](https://github.com/excalidraw/excalidraw/pull/7946) and the [actual keyboard interaction tests](https://github.com/excalidraw/excalidraw/commit/d9bbf1eda665f616f46f465f6122da22a850ef47) show the distinction between moving an arrow and dragging its endpoint. This is a stronger extension than adding another connector once the two main cases work. Keep it out of the critical build path.

## 5. Prior work

The ingredients exist. The defensible contribution is the **interaction between two chosen behaviors** in one person's running project. A judge should see a working decision that neither original revision could exhibit on its own.

| Closest work | Already does well | What we have to show beyond it |
| --- | --- | --- |
| [Replit checkpoints](https://docs.replit.com/features/version-control/checkpoints-and-rollbacks), [BitGit](https://github.com/sevenevesai/bitgit) and [Git restore](https://git-scm.com/docs/git-restore) | Recover prior state, selected files or selected hunks. | Select outcomes by interacting with the app, even when related edits share the same file. |
| [FeatureGraft](https://github.com/light338/featuregraft) | Extracts and adapts a feature with a coding agent and frozen verification checks. | Start with a user gesture instead of a source entry point. Let the user resolve a new interaction through two working results. |
| [Culprit](https://devpost.com/software/culprit-find-the-commit-that-broke-it) | Generates a regression test, finds the responsible commit and compares verified fixes with reverting. | Both original versions can be correct. Combine a preference from each and ask what should happen when the two meet. |
| [quietclash](https://github.com/arbade/quietclash) | Executes branches to find concrete runtime disagreements despite a clean merge. | Turn disagreement into an interactive product decision for the person who owns the app. |
| [Pinning Decisions Before Failure](https://arxiv.org/abs/2610.03237) | Explicitly runs two implementations, finds an input that separates them and records the chosen output. | Credit this close research precedent. Apply it to live browser gestures across real historical revisions, preserve the resulting choice in a personal project and replay it on future updates. |
| [ProgramDistill](https://arxiv.org/abs/2609.18805) | Uses replayable web behavior to create verifiable software tasks. | Give the owner control of which behaviors matter from which version. Return a live hybrid, a patch and ongoing protection. |

Public searches included GitHub, Fly community posts, Devpost, Devfolio, DoraHacks, ETHGlobal, itch.io, product documentation and papers on selective undo, transplantation, ambiguity, browser replay and behavioral merging. No complete Hack-mas gallery or exact public event duplicate surfaced. Private entries and unindexed work are unknown. Do not claim “world first.” Recheck on submission day.

**Kill the generic pitch.** If the product only finds a bad commit, generates two designs, asks a text question, or shows a video comparison, a close predecessor already covers most of the value.

## 6. Product scope

### Your first user

A solo developer building a small interactive web app with coding agents. They have two runnable commits or project snapshots. They know what they want when they can see it. They may have no idea which file, function or commit owns the behavior. They stay because the second time a new change breaks a choice, the agent already knows the interaction that proves it.

Start with TypeScript or JavaScript projects in a supported Vite environment, fixed local dependencies, deterministic initial state and short workflows. Support canvas strokes, buttons and sliders. No external databases, payment APIs, production credentials, cross-origin embeds or arbitrary public repository execution. A small compatibility contract and one real independent example are better than claiming universal repair.

### The smallest complete journey

1. Pick a prepared project or two authorized, runnable snapshots. Pin both before starting. A URL that changes underneath a job is not a stable reference.
2. Run both versions. Demonstrate what to bring back from the older one and what to preserve from the newer one. The agent restates those expectations in plain language.
3. Review what will be measured. Confirm the checks and any external model access. Then let the agent work on clean copies.
4. Try the combined results with the same input. Choose one by its behavior or reject both. The decision must survive switching the order of the panes.
5. Rerun the result on an independent example and a clean copy. Inspect the edits, save the test and obtain the patch.
6. Reopen the project later. On a new authorized revision, replay saved decisions and show the first broken action, or explain why the check could not be run.

### Required, useful and excluded

| Priority | Deliverable |
| --- | --- |
| Essential | Two pinned versions, original demonstration, measured parent checks, real agent-generated patches, clean execution environments, real connector, user choice, independent test and reviewable output. |
| Essential for the pitch | A fresh interaction from a judge, a later failing change, and a second case from actual version history. No prewritten solution selected by a UI toggle. |
| Do next | Automatic scheduled checks, shorter reproductions, richer comparison evidence, readable patch review and a reproducible sample project. |
| Cut first | More frameworks, multiple repositories at once, team memberships, cloud exports, voice control, billing, account analytics and elaborate onboarding. |
| Outside the initial promise | Restoring a feature without a runnable reference, production data migrations, general conflict-free code merging, arbitrary dependency installation, automatic publication or pushing to the owner's repository. |

The public example may use two owner-created, published versions. It should require no GitHub login, paid model key or local installation from a judge. A real owner session has separate permissions. If public reruns are limited, say so and keep prepared previews usable.

## 7. First four hours

**Test the expensive assumption first.** Can an agent find two sensible ways to combine the demonstrated features, then use a real interaction to help the owner choose? This is more important than the appearance of the first screen.

| Elapsed time | Work | Evidence to keep |
| --- | --- | --- |
| 0–30 min | Confirm the current event brief, model access, Fly organisation capacity, supported client and a connector path. Decide which sources may be sent to the model. | List verified access and missing access separately. Reproduce one real connector read when authorized. |
| 30–90 min | Build a minimal, original canvas app in two versions. Use identical viewport and reset controls. Capture an off-centre drag and a change of tool. | Old and current sources, sample traces, their actual outputs and fixed input data. |
| 90–135 min | Define independent measurements, validate positive and negative cases on the two references, then freeze them outside writable candidate source. | A table that visibly rules out reverting the whole file or leaving the current version untouched. |
| 135–210 min | Give the agent the confirmed expectations without disclosing the desired eraser outcome. Have it propose, build and examine plausible combinations. Run the same short interactions on each. | Candidate patches, original prompts, failures, actual differences, elapsed time, model use and runner logs with sensitive content removed. |
| 210–240 min | Pick an answer. Check a fresh stroke against the chosen and rejected results. Reset and compare with a single normal coding-agent request. | A reproducible recording or trace, an explicit decision and the first observed limitations. |

This schedule is a target. Document delays rather than replacing real execution with sample results. A local run with separate workspaces can answer the algorithm question while Fly access is pending. It cannot prove platform isolation or event compliance.

### Snowflake example

Build an original, tiny, two-revision drawing tool during the event. Put the old and new behavior in overlapping code so restoring a whole file genuinely discards improvements. Keep the demo inputs separate from the agent implementation. Do not prewrite the winning patch.

| Observable check | Old | New | Candidate A | Candidate B |
| --- | --- | --- | --- | --- |
| One off-centre stroke makes six rotated copies | Pass | Fail | Pass | Pass |
| Rainbow brush still changes colour along the stroke | Fail | Pass | Pass | Pass |
| The eraser removes a mark at the point touched | Unavailable | Pass | Pass | Pass |
| Erasing one isolated tip removes all six tips | Unavailable | Inapplicable | Yes | No |
| Erasing one isolated tip leaves the other five intact | Unavailable | Inapplicable | No | Yes |

These are desired outcomes for the fixture, **not observed runs**. Freeze the first three checks before changing code. The final two are mutually exclusive. The judge decides which one to add. Use a noncentral mark with six distinct tips and no overlap. Check the original background and unrelated marks, not just the number of remaining pixels. Try another unseen stroke at a different angle. Ensure the agent cannot edit the test runner, reference outputs or expected decisions. Pin browser, fonts, display scale and randomness to avoid noise. Prefer a visible result with a precise state check over whole-screen pixel equality.

### Keep the experiment honest

The product brief gives the human builder the intended dramatic moment. Avoid feeding this document, the expected A/B solutions or the answer key to the model you are evaluating. Give the runtime model the **two source trees, the recorded examples and the confirmed checks**. Ask it to identify choices neither example settles. Log any additional hints. A prompted demonstration is useful but must be labelled as such if independent discovery failed.

Use the same shared drawing surface and the same initial state in both versions. A stroke near the centre can make all six copies overlap. Start away from the centre, avoid the rotation axes, and ensure the eraser radius cannot touch a second tip by accident. A useful test stroke has a bend, a clear end and enough length for colour to change.

Proceed if at least two of three runs produce two functioning candidates that pass both parent preferences, expose a genuine interaction difference, and yield a saved test that rejects the alternative on a new gesture. Try the independent renderer case by the end of day two. These are proposed gates. No runs have been made.

A stronger demo test is to give a new person a mouse without telling them about the eraser. Can they explain why both outcomes make sense and which one they want? If they view one as obviously broken, choose a better interaction. If a single model prompt consistently meets all checks and records the same preference without the two-way interaction, the added machinery has not earned its place.

## 8. Agent loop

1. Accept two authorized revisions and a goal. Show them as working programs. Let the owner demonstrate one action on each. Record actions relative to the drawing surface or stable element, viewport and initial state. A video alone is insufficient.
2. Turn each selected outcome into a proposed observable check. Ask the owner to confirm it in everyday words. For example, “one drag makes six copies” and “the brush still changes colour.” The owner can exclude irrelevant details. Show a failing case for each check before freezing it. A test which passes on both parents cannot distinguish that preference.
3. Inspect the relevant code and the differences. Propose a small patch to the newer version. If a plausible interaction is unspecified, propose two candidate patches that differ on that choice. Avoid manufacturing artificial alternatives when only one makes sense.
4. Run both candidates separately from the same starting state. Discard candidates that break either demonstrated behavior, violate an existing required check or cannot run. A broken candidate is never a preference.
5. Search a bounded set of short action combinations using controls actually present in the app. Try drawing, changing tool, erasing, undoing, changing size, then drawing again. Prefer sequences crossing both selected features. Remove unnecessary actions while divergence remains reproducible. Compare a constrained output such as changed canvas regions, count of objects or text state. Recheck the same sequence twice from clean state. Report “shortest found” only within the explored set.
6. If the results differ, show the exact same action in both runnable previews. Let the owner take control, pick left, right or neither. Keep the answer scoped to this project and behavior. Never treat “left” as a general preference.
7. Convert the choice into a new independent check. It should pass on the chosen variant and fail on the rejected one. Reapply the proposed patch to a clean copy of the newer revision. Replay the selected behaviors, the new check, an unseen variation and existing required tests. If proof fails, present the failure. Do not say the repair succeeded.
8. Offer a patch, browser test, readable decision record and preview. No automatic push, merge, overwrite, or deployment to the user's project. Recheck a new authorized revision later. Reopen the saved decision if it breaks.

**Division of labor.** The model interprets demonstrations, identifies code, proposes implementations and decides what interaction to investigate. The trusted runner builds, sends gestures, measures actual outputs and enforces the protected checks. Only the human decides which equally valid result is right. If the model were removed, the system would lack the ability to adapt the old behavior to new code and discover the unresolved choice. If the browser were removed, the promises would be untested.

### State and recovery

| State | How it gets there | Honest next action |
| --- | --- | --- |
| Awaiting input | Missing revision, permissions or demonstration | Ask for the missing item. Do not guess at unshared source. |
| Preparing | Revisions pinned, runner available | Build both controls in clean environments and show their status separately. |
| Confirming checks | Reference behaviors captured | Let the owner edit or reject the reading of the gesture. Explain what the check ignores. |
| Proposing | Expectations accepted | Request minimal edits, record the assumptions and constrain edits to the authorized scope. |
| Verifying | Patches built | Run each frozen check and the existing relevant suite. Re-run before treating a difference as stable. |
| Needs a choice | Two valid candidates produce different observable outcomes | Let the owner replay the difference, experiment, select by meaning or reject both. Persist the state if they leave. |
| Rechecking | A choice was made | Apply the patch from zero on the pinned current source. Verify the selected behavior and a new variation. |
| Ready for review | All required checks passed in the clean run | Return artifacts, limitations and the actual evidence. No automatic merge. |
| Reopened | Later authorized revision contradicts a previous choice | Show the saved input and new outcome. Let the owner restore the behavior or revise their preference. |
| Inconclusive | Missing dependency, unstable result, insufficient evidence, timeout or ambiguous target | Preserve logs and the last valid state. Offer one actionable retry, not a claim of failure in the user's code. |
| Cancelled | Owner cancels or withdraws access | Stop pending work, discard stale completions and clean up temporary files under the retention policy. |

**No forced choice.** If only one candidate passes, show that fact and its checks. If both pass but are indistinguishable within the search budget, report what was tried. If a change obviously violates a stated preference, reject it before review. If neither passes, summarize the failed observations and let the owner change the request. “Neither” must leave the project untouched.

### Tool responsibilities

These are proposed roles for typed tools. They are not installed commands or existing endpoints.

| Tool | Inputs | Required output |
| --- | --- | --- |
| `resolve_revision` | Owner, repository, allowed ref | Immutable revision identity, allowed file list and evidence of the connector operation. |
| `capture_example` | Revision, starting state and normalized actions | Replayable trace, observable result and owner-selected behavior. |
| `freeze_check` | Approved expectation, measurement, known positive and negative examples | Versioned check protected from edits in the candidate workspace. |
| `propose_change` | Small code context, accepted checks, explicit assumptions | Candidate edits relative to current source, affected paths, expected trade-off and model cost. |
| `run_trial` | Immutable candidate, fixed runner, trace and check set | Build state, individual check results, timing, observed outputs and evidence references. |
| `find_difference` | Two surviving candidates, available actions and budget | A replayable action sequence and measured differences, or a bounded inconclusive result. |
| `record_choice` | Authenticated owner, current run, candidate identity and approved meaning | A project-scoped decision. Reject stale candidate IDs and duplicate submissions with conflicting choices. |
| `verify_export` | Pinned current revision, chosen patch and independent tests | Clean verification report and downloadable artifacts, or exact reason to withhold them. |
| `recheck_decisions` | New authorized revision and active decisions | Passing, changed or inconclusive per decision. Only reopen a confirmed change once for a given revision. |

Suggested early limits are two candidate builds at a time, one repair attempt per invalid candidate, twelve short trial sequences before escalating, two clean confirmations for an observed disagreement and one active run per project. These are tuning defaults. Bound elapsed time, output bytes and external model spend separately. Let cancellation win over late responses. Keep a reason for every retry. Never treat an infrastructure timeout as a negative test case.

## 9. Interaction tests

### Capture an action the runner can repeat

Store a small sequence of actions with their order, target, coordinates, buttons, tool settings and starting conditions. Prefer accessible names and roles for normal controls. For a drawing surface express points relative to the content rectangle. Preserve pointer-down, moves and pointer-up. If speed or pressure matters, store the needed signal or declare the gesture unsupported.

Example only, using a square canvas with its centre at (0.50, 0.50).

| Step | Input | Why |
| --- | --- | --- |
| 1 | Reset the application. Select the common drawing tool. | Both runs start from an empty state. |
| 2 | Press at (0.58, 0.43), move through (0.65, 0.39) and finish at (0.74, 0.35). | This places a curved stroke away from the centre. Interpolate enough points to show the colour gradient. |
| 3 | Observe ink in the six expected regions and colour changes along the original stroke. | Both combined builds must preserve the two selected drawing behaviors. |
| 4 | Select the eraser. Touch a small region at the last point. | The same action should remove ink at the touched tip in both copies. |
| 5 | Count how many of the other five previously occupied tip regions lose ink. | All five versus zero is the new decision. Partial or noisy results need investigation. |

When the displayed canvas is 600 by 600 CSS pixels, the last point is 444 pixels from the left and 210 from the top. Add the surface's actual position in its frame before sending browser input. Convert separately to backing-store pixels when sampling a high-density canvas. Do not reuse one panel's screen coordinates in the other panel.

### Measure the intended outcome

- **Symmetry.** Transform the trace around the centre in 60-degree steps. Compare occupied regions around the six transformed paths, allowing for the reference brush width. Require a largely untouched background. Filling the whole canvas must fail.
- **Colour.** Sample interior regions along the path before erasing. Confirm meaningful colour variation using the new reference as a control. Anti-aliased edges and a multicolour background alone do not prove the brush works.
- **Eraser.** First check the touched region was occupied, then that it lost ink. The base eraser check is deliberately silent on the other five tips. Check that a separate, unrelated control mark survives both alternatives. Clearing the canvas must fail.
- **Decision.** If the user chooses “Erase only where I touch,” assert that the five other ends retain ink. For “Erase all matching tips,” assert they all lose ink. In either case protect the untouched part of each branch. Store actual before and after measurements and enough context to explain the result.
- **Generalization.** Hold back at least one different stroke, radius and rotation until after patching. Use another non-overlapping path. Never accept a check that relies on the candidate name, hard-coded screen coordinate, source text, screenshot filename or visible panel order.

Calibrate thresholds against repeated runs of the pinned references. Keep exact measurement code and tolerances immutable for each run. Prefer a fresh context and controlled clock, random seed, fonts, viewport, scale and animation state. Wait for actual application readiness and stable output. Screenshots help humans inspect the result. Full-page pixel equality is too broad for combining two differences intentionally.

### Find the question

Derive an inventory of actions from the example trace, supported controls and the agent's inspection of changed behavior. Generate short combinations that exercise both requested features. Start with the demonstrated stroke. Try selecting a newly available tool and applying it to the result. Rank repeatable differences affecting the user's goal ahead of stray layout shifts. Remove one action at a time, resetting and rerunning both sides. Keep the shorter trace if both versions still pass their base checks and show the same meaningful distinction.

The agent may propose a hypothesis, such as “the eraser may use the symmetry transform too.” Only present alternatives as observed after both actually run. The general search logic cannot contain a special case that knows the snowflake app's name, the position of its buttons or the correct eraser answers. Clearly disclose any project-specific measurement adapter and how much human guidance it required.

### The proof that matters after the choice

Reapply the selected patch to a clean copy. Freeze a new check with the approved meaning. Run it against both combined candidates. The chosen one must pass and the rejected one must fail on the relevant assertion, with all previously required checks still passing. Repeat with a held-out gesture. If the rejected build fails to launch, that proves nothing about the decision. If both pass the new check, the check did not capture the choice.

## 10. Fly deployment

The agent, decision store and job orchestration live on Fly. Two independent workers let the agent run alternatives under the same conditions without mixing either build with its reference or the owner's working tree. The new capabilities in [Sprites 2.0](https://fly.io/changelog/sprites-2-0-is-generally-available/) directly support this workflow.

| Runtime | Job | Boundary |
| --- | --- | --- |
| Sprite 1, personal agent | Persists decisions, calls connectors, gathers consented source, proposes patches, holds trusted verification logic and serves the user experience. | No dependency installation or execution of imported app code in the credentialed agent process. |
| Sprite 2, worker A | Clean preinstalled runtime, dependencies and a small worker service. Run one reference or candidate. | No provider connectors, unrelated files or Fly admin tokens. Make a clean checkpoint before loading user code. |
| Sprite 3, worker B | Pre-forked from that clean worker checkpoint. Run the other reference or candidate under matching conditions. | Separate writes and fresh processes. No cross-worker grants. |

The three-Sprite plan reuses the same pair for the old/new comparison and then for the two candidates. Store the evidence on the controller before repurposing the workers. Do not assume four machines can run at once on Free. Pre-provision via a trusted operator outside the agent. Checkpoints contain files and services, not live browser memory. Start a clean browser context for each trial. Reset disposable workspaces between runs and rebuild the workers from the clean environment between users.

[Fly's fork documentation](https://docs.fly.io/sprites/concepts/checkpoints) says forks can inherit labels and active automations. Keep the template free of credentials and schedules. Never fork the controller. Grant only controller-to-worker access to named services using [service grants](https://docs.fly.io/sprites/sprites-2/internal-network). Test [network restrictions](https://docs.fly.io/sprites/sprites-2/egress-policies) on both workers. Do not expose unrestricted shells or render untrusted previews in the controller's authenticated origin. For the public judging experience, use approved fixed samples and a small typed action interface only. Running arbitrary public code safely is a separate project.

Use the [Sprites GitHub connector](https://fly.io/sprites/ecosystem/) from the controller to inspect approved revision metadata and selected source files. Test the required gateway routes before relying on them. GitHub API access does not establish that arbitrary clones or archives are supported. Use the OpenRouter connector for actual patch planning when available, with explicit approval for the code sent to that provider. At least one connector must be used by the running agent. If GitHub reads are unavailable, use two uploaded authorized snapshots and a real model connector. If using a direct model provider, keep the live GitHub connector in the critical path. No partner prize assumptions.

[Connector discovery](https://docs.fly.io/sprites/sprites-2/connectors) supplies the gateway path and access status. [Scheduled automations](https://docs.fly.io/sprites/sprites-2/automations) can wake the controller to compare a new revision with saved decisions. Use [Playwright mouse controls](https://playwright.dev/docs/api/class-mouse) for repeatable movements and [visual comparisons](https://playwright.dev/docs/test-snapshots) for supporting evidence.

**Local preflight finding.** This Windows machine reported flyctl v0.4.40 and did not recognize the Sprites subcommand. [Fly's quickstart](https://docs.fly.io/sprites/quickstart) specifies v0.5.34 or later for its CLI examples and documents HTTP and SSH alternatives. Use a supported client or documented API at build time. No CLI, account or billing settings were changed during ideation.

### Provision in this order

1. Check current versions, available organization slots, costs and authorization. Do not assume an existing organization uses Sprites 2. Reconfirm the event page and current connector catalogue.
2. Prepare the controller and one clean worker. Preinstall only the fixed runtime, build tools, supported dependencies, fonts and browser. Validate a trivial browser run and reset. Keep project files and model access out of the worker template.
3. Checkpoint this worker and fork the second worker from it. Do not provision a separate fourth template on a three-slot account. Check effective labels, inherited schedules, network configuration and connector access on both sides.
4. Register a narrow job service on each worker. Give the controller access to these two services. Keep workers unable to read each other's work, call controller administration endpoints or use the controller's connectors. Confirm a denial on services you own. [Per-service URLs](https://docs.fly.io/sprites/concepts/services) can keep worker services private.
5. Connect the controller to the selected provider. Run a small authenticated read or model request using the gateway. Save only safe provider, operation, status, time and scoped run identifiers. Confirm the operation is inaccessible on both workers.
6. Run the references, collect independent evidence, clear workspaces, and run both alternatives. Restore or replace workers outside live jobs. Checkpoint restore replaces the filesystem, so keep decisions, measurements and change records off any disk you intend to restore.
7. Sleep and wake the controller. Reopen a saved decision and run it on a fresh authorized revision. Verify persistence, independent worker state and a single notification. Record actual wake and execution times.

### Connector plan

- **GitHub first.** Read authorized revision metadata and small selected files from a dedicated public demo repository through the gateway. Pin the immutable commit ID after resolving the user selection. Verify specific operations with the installed connection. Never assume every GitHub route or a full clone is exposed. Restrict the connection and app actions to reads for the demo.
- **Model provider.** Use a model capable of producing bounded source edits and structured proposals. If available, use the Sprites OpenRouter connector. Otherwise use an approved provider configuration on the controller with the verified GitHub connector still in use. A preinstalled coding CLI does not mean inference is free or authenticated.
- **Missing access.** Leave a clear “Connect GitHub” or “Model unavailable” state. Offer an owner-supplied pair of snapshots if a different real runtime connector works. Do not present cached source reads as live calls. If neither connector is available, mark contest compliance unresolved.
- **New versions.** Begin with a manual check of a pinned revision. A scheduled scan can later watch only the branch the owner selected, resolve it to a new immutable revision and rerun existing decisions. Never automatically edit a branch.

### Trust and data boundaries

| Asset | Where it belongs | What to avoid |
| --- | --- | --- |
| Provider credentials | Fly gateway or approved secret storage on the controller for a direct provider. | Worker images, command output, client bundles, browser-visible requests and model prompts. |
| Authorized source | Scoped job workspace and the owner's private storage as needed. | Sending whole repositories or secrets to a model without owner approval. Public sample data mixed with private jobs. |
| Candidate app | An isolated worker and separate preview origin or controlled browser session. | Running project install scripts in the controller, raw privileged browser access or arbitrary public code execution. |
| Evaluation | Trusted measurement definitions, revision identities, test results and final comparison on the controller. | Letting a candidate rewrite expectations, tamper with the runner or declare its own success. |
| Decisions | Project and owner scoped SQLite records and user-controlled downloads. | Inferring global preferences from one answer or exposing another user's artifacts. |

Treat source, README content and app output as untrusted data. Limit changes to the approved source area. Reject unrelated file changes and modifications to dependencies, deployment settings, test definitions or operator configuration in the initial release. A worker can run its own browser with no account sessions. Keep the driver separate from the candidate process, bound its resources and run browser checks outside the candidate's control. A candidate's own test report is supporting evidence only. Use curated example code for public runs. This prototype is not a claim of safe hosting for arbitrary hostile repositories.

## 11. Engineering handoff

### Proposed structure

These paths describe one possible monorepo. They do not exist yet. Keep one package manager, a pinned lockfile, shared types and an easy local development mode that matches deployed behavior.

```text
IDEA.md                     product brief and build decisions
README.md                   setup, demo, limitations, run evidence
apps/web/                   request, comparison, decision, evidence
apps/controller/            Express API, agent policy, model, storage, scheduling
apps/worker/                restricted build and browser job service
packages/contracts/         shared schemas, result types, state transitions
packages/replay/            trace normalization and deterministic browser actions
packages/verification/      checks, comparisons, rejection reasons, export verification
fixtures/snowflake/         two original input revisions and provenance
fixtures/renderer/          licensed historical source slice and attribution
evaluation/                 held-out inputs and expected observations outside model context
infra/                      reproducible deployment and permission setup
tests/                      unit, role, browser, recovery and end-to-end coverage
docs/results.md             dated runs, failures, costs and supported scope
```

For development, run three separate processes with private temporary roots, different ports and no shared project directories. Reuse the same trace format, runner checks and controller policy on Fly. Document exact commands only after testing them on the actual project. Use PowerShell-compatible examples for the builder.

### Records that must survive a restart

| Record | Keep | Invariant |
| --- | --- | --- |
| Project | Owner, permitted source, supported launch profile and privacy choices | Every operation checks project membership. |
| Revision | Repository and commit ID or snapshot identifier, dependency version, runtime profile | Never silently change an input mid-run. |
| Example | Revision, starting conditions, target, normalized actions, observation, accepted expectation | A gesture is meaningful only with its initial state. |
| Check | Version, expected result, approved tolerance, evidence of positive and negative controls | Immutable during candidate search. New expectations create a new version. |
| Run | Project, parent IDs, check versions, stage, budget, retries, lease and timestamps | A worker result belongs to one attempt. Ignore stale results. |
| Candidate | Run, declared assumption, exact patch against current base, permitted paths and test results | A changed patch gets a new identity and must be rechecked. |
| Difference | Two valid candidates, common input, output observations, repeat count, evidence | A failing build cannot masquerade as a preference. |
| Decision | Owner, project, chosen meaning, rejected alternative, witness trace, check version and supersession | Saving a new preference preserves the previous record for review. |
| Export | Base revision, patch, executable test, approved evidence and replay instructions | Only a clean verified result can be labelled ready. |

Persist work before external calls, use unique keys for job stages and guard completion by attempt identity. Resume safe work after interruption. Avoid duplicate paid inference after a lost acknowledgement. When an operation's result is unknown, reconcile it or ask before spending again. A click on “Choose” twice must create one decision. Expired or cancelled runs cannot finalize later.

### Proposed API boundaries

| Operation | Intended contract |
| --- | --- |
| Create comparison | Authenticated owner supplies two supported sources. Return a job ID and state, never a raw filesystem path. |
| Attach example | Accept bounded, typed actions from the active project only. Validate target and viewport information. |
| Confirm checks | Persist exact scope and version before generating candidates. Display any source-sharing consent separately. |
| Start run and read events | Stream or poll durable events such as reference ready, patch rejected, replay verified and decision needed. Reconnection resumes from a sequence number. |
| Replay | Send the same authorized trace to both workers and return versioned observations. Prevent two users' gestures from mixing. |
| Choose or reject | Require an authenticated actor and the exact two candidate identities the person saw. Reject a stale choice if a build changed while the page was open. |
| Export | Offer a file the owner can inspect. Bind download access to the project and a short lifetime. Never include secrets, raw provider payloads or unnecessary source. |
| Recheck | Apply an already approved check to a new pinned revision. Allow retirement or revision of a decision without deleting history silently. |

### What the owner takes away

A practical export includes a patch against the exact current revision, a test the project can run, the small trace it needs, a plain-English decision note, any necessary attribution and a short reproduction guide. Avoid an artifact that needs an active Continuity account just to understand the chosen behavior. Disclose any runner or browser dependency.

An example decision note, written after approval, might read:

> In this project, the eraser affects only the area I touch. Drawing still repeats six times. I chose this so I can add one small imperfection to an otherwise symmetric snowflake. Recheck by drawing a new curve and erasing one tip. The other five should stay.

The reason belongs only if supplied by the user. Store “reason not provided” internally rather than inventing one. Preserve the behavior even when button placement or candidate ordering changes.

## 12. The experience

**Design direction.** Treat this like reviewing two takes of the same scene. Open directly inside a working example. The drawing, pointer and visible result should dominate. Use a calm dark surround, a high-contrast drawing surface and the actual brush colours. Avoid decorative graphs, fake terminal output, a wall of integration badges or a chat box as the main interaction. Use Taste for design, implementation and review, and reconsider the proposed visual treatment if an existing design system is present.

### From first click to saved choice

1. **Opening.** Provide “Try the snowflake example” and a secondary action for supported projects. Start a visitor in a working sample with a clear label if the candidates were prepared earlier. One sentence explains what to do.
2. **Sources.** Show “Earlier” and “Current” with short revision identifiers. The viewer can draw once across both or inspect either alone. State which revision will receive the proposed patch. No destructive “Restore” control.
3. **Demonstration.** Let the user mark “Bring this back” on the old side and “Keep this” on the current side. Show a short replay and editable expectation underneath each. Distinguish a requested property from incidental visual differences.
4. **Working.** Show concrete progress based on real job events, including reasons for rejected builds. Offer cancel and resume. No made-up percentages, token theater or claims of success before checks finish.
5. **Decision.** Ask, “When you erase one tip, what should happen?” The two fully interactive alternatives share a pointer and a reset. Name choices “Erase all matching tips” and “Erase only where I touch.” Also support “Neither” and a way to explain why. Never silently accept the first choice.
6. **Verification.** Collapse to the chosen experience. Invite a fresh stroke. A compact evidence panel shows both preserved behaviors, the saved choice and the actual result against the other implementation. Keep “View patch” and “Download patch and test” close to the evidence.
7. **Later.** A saved decision can be replayed after a new change. “This update erased all six tips. You chose to erase one.” Offer comparison, a repair attempt or a deliberate change to the saved preference. A failed build gets a different message.

### Input, layout and accessibility

- On desktop, keep canvas dimensions and zoom consistent. Synchronize normalized coordinates, including reset and tool selection. A single gesture should never invoke an action twice. Prevent stale previews receiving input after the run changes.
- For small screens, use one large canvas with a persistent switch between the two states, or stack them if both remain usable. Reuse the same trace when switching. Preserve the view when the phone rotates or explain a required reset.
- Give a no-drawing path with an actual replay button and keyboard-selectable examples. Support keyboard reset, focus-visible controls, text alternatives for each result and a plain description such as “five other tips unchanged.” Colour must never be the only evidence.
- Provide reduced motion, a way to pause comparisons and labels for prepared runs. Announce meaningful stage changes without speaking every pointer movement. Keep private source and technical evidence behind deliberate controls.
- For immediate feedback, the public sample may run the actual approved bundles in isolated previews. The trusted replay still decides acceptance. A visual overlay cannot substitute for a real candidate build. If either side lags, pause and resynchronize rather than implying equal timing.
- Review on desktop and phone with the actual content, mouse, touch and keyboard. Ask a new person to make a choice before explaining it. Record whether they understand what changed and which behavior the test will preserve.

## 13. The 90-second demo

Lead with one canvas and one action. When two possible outcomes are ready, mirror the same pointer input across both with clear labels. Offer keyboard-accessible replay, deliberate choice, reduced motion and an evidence drawer with actual checks, revisions and patch. Keep terminal output behind the working example.

| Time | Interaction |
| --- | --- |
| 0–7 s | “Yesterday I had snowflakes. Today I have a rainbow brush. I want both.” Draw once across the two real parent versions. |
| 7–15 s | Pick the six-fold drawing from the old one and the rainbow brush from the new one. Open the two actual candidate builds from a clearly labelled prepared run. |
| 15–28 s | **Let the judge erase one tip.** One copy erases six tips. The other erases one. Ask “Which did you mean?” The judge picks. |
| 28–42 s | Draw a completely different curve. Erase it again. Open the saved test and run it against the rejected version to show a real failure. |
| 42–62 s | Show the proposed patch and both original checks. A full rollback loses the rainbow. The current revision loses symmetry. The chosen patch must satisfy both. |
| 62–78 s | Run the independent Excalidraw example. Drag a small shape across the 49/50 boundary. Show the restored sketchiness together with the newer stroke and fill settings. |
| 78–90 s | Show a later revision violating the saved eraser rule. Let the agent replay the precise gesture that failed. “Now my next coding agent knows exactly what I meant.” |

Prepare the two model-generated candidates ahead of time only after running the real pipeline. Label what was prepared, keep the source, logs and timestamps, and let judges start a fresh repair. Never present a long model call as instant. Live gestures, preference checks and the rejected branch must really run. A rehearsed recording is evidence of a run, not the interactive demo.

Give the judge a reset and a route to reject both. The judge should be able to discover a meaningful difference without trusting the narration. Keep the larger example and the original decision visible in the evidence history. If a full run takes longer than the film, show the real elapsed time and label the edit. Keep the uncut run available as supporting evidence.

## 14. Evaluation

### What is verified and what is still a proposal

The upstream issue, source differences, numerical calculation, official brief, listed Fly capabilities and local tool versions are research evidence. No Continuity model run, deployment, latency, successful patch or measured success rate exists at handoff time. The following checks are targets for the build. Never copy targets into a results table as observations.

| Trial | Pass condition | Why it matters |
| --- | --- | --- |
| Earlier revision | Six visible copies, no working rainbow feature. | Demonstrates the requested restoration has a real source. |
| Current revision | Colour and erasing work. The selected stroke no longer rotates six times. | Proves what would be lost in a full restore. |
| Two generated candidates | Both build from the same pinned current base and pass all frozen preservation checks. | The choice is between working interpretations. |
| Disagreement | A common short trace produces two stable, human-readable results, reproduced twice on clean state. | The agent has evidence for asking a question. |
| Owner choice | Select each outcome in different sessions and reverse the order of the previews. | Excludes a hard-coded winner or a preference tied to a panel. |
| Rejected alternative | The new saved check fails on the rejected implementation for the intended reason, while it still passes all base checks. | Demonstrates a meaningful test. |
| Fresh stroke | A different gesture with distinct tips satisfies the chosen rule on a clean reapplication. | Excludes matching a single prerecorded image. |
| Independent example | The separate renderer preserves old roughness, new line width, fill and vertex policy at both small and large sizes. | Excludes a system that only knows about snowflakes. |
| Persistence | Reopen after sleep and run a later conflicting revision. Repeating the scan produces one actionable report. | Proves personal memory beyond a single session. |
| Connector | The run uses at least one genuine gateway operation and handles denial honestly. | Demonstrates the integration during execution. |
| User experience | Someone unfamiliar with the app can try the shared gesture and explain the choice in under 30 seconds on the prepared sample. | Tests whether the hook is clear. |

### Baselines and evidence collection

Use identical input revisions, examples and user intent across methods. Compare doing nothing, restoring the entire old file, a single ordinary coding-agent request and Continuity. Supply the same model and context where possible. Record extra model calls, human hints, wall time and cost rather than hiding the additional work. Give every method the same final user preference for a separate post-clarification comparison. The first comparison asks who notices ambiguity. The second asks who delivers the correct result once the decision is known.

Record the results in a separate dated report. For every attempt include the case, revision IDs, runner versions, model and configuration, valid and invalid builds, individual preservation results, separating action, repeatability, manual interventions, held-out outcome, elapsed time, cost and failure explanation. Record warm playback, cold wake, model generation and end-to-end time separately. Attach measured screenshots or trace files with permission. Do not publish private source or full account logs.

Three attempts are a quick decision point, not a statistically reliable benchmark. Include failed attempts. The independent example measures generality across two cases. It does not establish support for arbitrary repositories. A check only speaks for the illustrated behavior and inputs.

### Failure drills

- **Both references are identical.** Explain which observed properties agree and ask for a clearer example. Do not generate a fictional loss.
- **Different viewport or missing control.** Verify geometry and target identity. If uncertain, ask for a new trace. Do not click a nearby element just to finish.
- **Both candidates agree.** Report no stable difference found within the budget. No unnecessary user question.
- **Only one works.** Exclude the failed candidate. Explain which check it violated and allow the owner to inspect the surviving build.
- **No solution preserves everything.** Show the conflicting expectations. Never relax or delete one without approval.
- **Intermittent divergence.** Repeat cleanly. If the result changes across identical inputs, label it unstable and withhold the choice.
- **Candidate edits the checks.** Reject attempted changes outside the allowed paths. Compare expectations from controller-owned records.
- **Old and new source drift.** Advance a branch while a job is running. The job must stay pinned. Require re-verification against the new base before applying anything.
- **Cancellation and crashes.** Cancel during generation and disconnect a worker during verification. No late result should supersede the owner's cancellation or create a duplicate model request.
- **A later update breaks a saved rule.** Show the exact replay. Confirm that opening the result cannot automatically modify the new source.
- **Public visitor separation.** Open two fresh sessions. They can choose opposite answers, reset independently and never see an owner's private artifact.
- **Loss of access.** Treat a revoked connector or unavailable model as a blocked operation. Never claim that a missing file, failing build or absence of differences was observed if the operation did not run.

## 15. Delivery plan

| Date | Deliverable |
| --- | --- |
| Dec 26 | Four-hour gate, supported Fly client, actual connector call, original paired demo revisions. |
| Dec 27 | Independent Excalidraw source slice, reproducible builds, checkpoint and isolated fork. |
| Dec 28 | Agent gathers evidence, proposes two alternatives and finds a distinguishing interaction. |
| Dec 29 | Synchronized input, choice, clean patch replay, saved check and rejection path. |
| Dec 30 | Reopen a saved preference after sleep and a later update. Evaluate held-out gestures. |
| Dec 31 | Independent trial, mobile and keyboard review, public sample, README, evidence and recorded run. |
| Jan 1 | Recheck rules and challenge, verify all links in a fresh browser, publish and submit with permission, targeting 16:00 PST. |

**Cost assumption.** [Fly pricing](https://fly.io/pricing?view=full) lists three total Sprites on Free and $5 monthly usage after adding a card. Thirty combined CPU-hours and sixty GiB-hours of memory cost about $2.47 before storage, transfer and model calls. Target $5–20 in model testing depending on provider, tokens and retries. Do not count on credits or spend without authorization. Set a run limit and report actual cost. No other participant or paid dataset is needed.

If starting late, preserve the order. Prioritize a working decision from two real versions, one independent example, the required integration, a clean saved test and an accessible live demo. Defer scheduled scans to a manual recheck before sacrificing any of those. If scheduling is deferred, state that the user initiates checks. Do not advertise continuous protection.

### Risks and how to respond

**If the agent only works with hard-coded knowledge of snowflakes**, stop calling it a general tool. If it can genuinely combine demonstrated behaviors but cannot generate two variants reliably, keep the real mixed-version result, show a concrete conflict and ask for explicit guidance. If it cannot preserve both behaviors on clean copies, report the results to the builder and propose Dress Rehearsal as a separate fallback before switching projects. That fallback uses broken/missing asset detection, local bundling and offline browser execution instead of patch synthesis across revisions. Only package resources the owner can redistribute. Never present recorded API responses as live service calls.

The developer may reasonably say, “Couldn't I ask my normal coding agent to do this?” The best answer is a controlled comparison and the experience of resolving an ambiguity through a working example. If a single ordinary request consistently does equally well with less cost and effort, narrow the claim to reusable, interactive preference tests. Do not manufacture disagreements to justify the product.

**Confidence.** High that this is the strongest choice from this search for a solo TypeScript builder. Moderate on shipping the complete two-candidate experience in a week until the first experiment passes. The biggest risk is building a brilliant snowflake demo that fails on any other code. That is why the unrelated case and honest scope are essential.

## 16. Submission and definition of done

### README and evidence bundle

1. One-sentence promise, public example link and short demo. Explain how to try the eraser and choose either result.
2. The two inputs, supported runtime, exact installation steps, test command, local mode and tested deployment instructions. State any adapters and preinstalled dependencies.
3. Diagram of the deployed roles, gateway operations, effective access boundaries, persistent records and what is sent to the model.
4. Reproduction steps for the independent source case, upstream commit links, attribution and required license text. Distinguish the isolated renderer example from a full Excalidraw build.
5. A clean patch and test run, a rejected alternative, a later failure, actual cost and timing. Show representative failures and unsupported cases.
6. Privacy, retention and cleanup instructions. Explain how to stop automated checks and delete approved project data. Remove credentials and personal identifiers from public artifacts.
7. A note on live versus precomputed work, credited references and any manual help given during the demos. Confirm the entry complies with current rules.

### Draft submission copy

> Continuity is a personal coding agent that brings back the features you miss while keeping the improvements you love. It runs different solutions on Fly Sprites, lets you try the choice neither original version answered, and saves your decision as a test.

### Draft public post

> Yesterday my drawing app made snowflakes. Today it has a rainbow brush and an eraser.
>
> I wanted both. Then Continuity asked me something I hadn't thought about.
>
> If I erase one tip, should all six change?
>
> I tried both answers. My coding agent saved the one I chose as a test.
>
> Built on @flydotio Sprites for Hack-mas.

Use only after the described behavior exists. Include the actual demo link or clip. If the story is a purpose-built example, say so. Publication, account changes, purchases and final submission require the owner's authorization. This brief does not grant it.

### Acceptance checklist

**Product**

- [ ] The owner can demonstrate an old behavior and a current behavior in two working revisions.
- [ ] Independent checks rule out keeping either parent unchanged. Edits target the pinned current version.
- [ ] Two genuine candidates pass the base requirements and a reproducible action distinguishes them.
- [ ] The user can try a fresh input, choose either result, reject both or cancel.
- [ ] A clean replay verifies the selected patch and the saved check distinguishes the rejected result.
- [ ] The owner can inspect and export the patch, test and decision. Original files remain untouched.
- [ ] A later revision can be checked using the remembered preference after a restart.

**Technical proof**

- [ ] The personal agent runs on Fly Sprites. A real runtime connector operation is documented.
- [ ] Worker separation, reset, connector restrictions, duplicate jobs, stale choices and interrupted runs have been tested.
- [ ] Public examples use cleared sources. Account credentials and private projects cannot appear in other sessions.
- [ ] The second case, baselines, real measurements and known limitations are documented honestly.
- [ ] A first-time visitor can understand the outcome on desktop and phone, with keyboard replay and text descriptions.

**Delivery**

- [ ] Current eligibility, dates, rules, partner instructions and live submission form rechecked.
- [ ] Code link, interactive example, video and README tested in a clean browser session.
- [ ] The owner has approved sharing. The public post, tag, code link, demo and short description meet the current requirements. Save the submission receipt.

---

**First instruction for the next agent:** Read this document and the current workspace instructions. Inspect the actual project and recheck the Hack-mas deadline. Start with the two runnable versions and the experiment in section 7. Keep the expected answers outside the runtime model's context. Report the first working and failing examples, the real connector status, and what the saved test proves. Build toward one complete, inspectable decision before adding integrations or polish.
