---
name: deep-review
description: Conduct an interactive walkthrough of changes on the current Git branch, pull request, commit range, or supplied diff. Use when the user wants to understand changed code in depth, review a branch one cohesive behavior at a time, inspect implementation intent, identify opportunities to simplify or trim changed behavior, or discuss each code unit before continuing. Present the relevant code with what-and-why explanations and a focused simplification assessment, answer questions about the current unit, and advance only after an explicit request.
---

# Deep Review

Walk through changed code as a paced conversation. Cover exactly one cohesive unit per turn and keep the user in control of progression.

## Establish the Change Set

1. Honor a supplied commit range or diff exactly, and honor any requested file scope.
2. Otherwise, choose the integration target in this order: a base named by the user, the pull request's target branch, then the repository's default branch. Compare the merge-base of that target and the reviewed branch against the reviewed branch. Do not treat a feature branch's tracking upstream as its base unless it is verified to be the integration branch.
3. Honor the reviewed branch or pull request named by the user. Resolve both comparison endpoints to commit SHAs before starting, state the pinned comparison, and reuse those SHAs throughout the walkthrough unless the user asks to refresh it. For a supplied diff, identify it as the fixed comparison instead.
4. Read repository instructions and enough surrounding code to understand the changes. Inspect the full change set before choosing the first unit so units and ordering reflect the implementation rather than diff-file order.
5. Keep the walkthrough and reviewed code read-only while the walkthrough is active.

If the comparison is ambiguous and different choices would materially change the walkthrough, ask one concise question before starting.

## Choose One Cohesive Unit

Group code by behavior, not by arbitrary diff hunks or file boundaries. A unit may include multiple functions, types, tests, or configuration changes when they jointly implement one behavior. Keep unrelated behaviors separate even when they share a file.

Include each changed test with the production or source code whose behavior it verifies, even when they are in different files. Present and explain those tests within the same unit; do not defer them to a later tests-only unit. When a test file covers several behaviors, include only the cases and shared test support relevant to the current unit, then group its other cases with their corresponding source units.

Choose an order that makes dependencies understandable. Start with an entry point or core domain behavior when possible, then cover supporting internals and boundaries in later units. Include unchanged surrounding code only when it is needed to explain the change or connect a test to the behavior it verifies.

## Maintain a Deferred Action Ledger

Start an empty ledger before presenting the first unit. Record every simplification or trimming item raised during the walkthrough with:

- The unit name and exact code references.
- Its **Definite** or **Question** classification.
- The candidate change and evidence or rationale.
- The tradeoff or capability that removal would lose.

Merge duplicate entries only when they describe the same candidate change, and retain every relevant code reference. Do not implement ledger items or edit the reviewed code while the walkthrough is active.

If the user requests an edit during the walkthrough, explain that the action is queued until the walkthrough is complete. Keep it deferred unless the user explicitly exits or ends the walkthrough; if they do, acknowledge that the walkthrough has ended before starting a separate editing task.

## Present the Unit

For the current unit only:

1. Name the behavior and list the relevant files or line ranges.
2. Give one or two sentences of context: where the unit fits and what changed relative to the base.
3. Display the relevant code beside its explanation. Prefer the host's collaborative code viewer or a two-column layout. For deleted-only or replacement units, show clearly labelled **Base (deleted/replaced)** and **Branch (replacement)** excerpts, omitting the branch excerpt when nothing replaced the deletion. A focused diff is acceptable when it communicates the change more clearly. Pair each excerpt or diff with:
   - **What:** the control flow, data flow, state change, or contract.
   - **Why:** the requirement, invariant, tradeoff, or failure mode that motivates it.
4. Split a large unit into small, ordered excerpts while keeping all excerpts within the same cohesive behavior.
5. Distinguish evidence from inference. Say when intent is inferred from code, tests, commit context, or naming rather than explicitly documented.
6. Display and explain the relevant tests after the source excerpts in the same unit. State which behavior, boundary, regression, or failure mode each test verifies and what that reveals about the implementation's intent. If no relevant test changed, say so and mention meaningful existing coverage only when it clarifies the unit.
7. Add a **Simplify or trim** assessment for the unit:
   - Label concrete opportunities as **Definite** only when the code provides evidence, such as duplicated logic, redundant state, unreachable branches, unnecessary indirection, or behavior already supplied by an existing dependency. Cite the relevant code and state the tradeoff.
   - Label potentially unnecessary features or behavior as **Question** unless repository evidence establishes that they are unused or outside the requirement. Explain what could be removed and what capability would be lost; do not invent product requirements from missing context.
   - State `None found` when there is no evidence-based opportunity rather than forcing a suggestion.
   - Add every reported opportunity to the deferred action ledger before pausing.

When a true side-by-side layout is unavailable, show each exact code excerpt immediately followed by its matching **What** and **Why** notes. Preserve source formatting and provide clickable file-and-line links when the host supports them.

Avoid dumping an entire diff, narrating syntax the user can already see, or mixing unrelated review findings into the walkthrough. Keep critique in this workflow focused on simplification and trimming unless the user asks for a broader review.

## Pause at the Unit Boundary

After every non-final unit, end with a short statement that the walkthrough is paused. Invite questions about that unit or an explicit command such as `next` or `continue`.

Do not preview, explain, or begin the next unit until the user explicitly asks to advance. Treat questions, corrections, acknowledgements, and requests for more detail as discussion of the current unit, not permission to continue. Revisit the code as needed and remain paused after answering.

When the user explicitly advances, select and present exactly one next cohesive unit using the same format. After presenting the final unit, state that the walkthrough is complete, present the consolidated ledger, and invite questions about that unit. Show `No items recorded` when the ledger is empty. Ask which ledger items, if any, the user wants actioned; do not treat the ledger or an edit request deferred during the walkthrough as authorization to edit after completion.
