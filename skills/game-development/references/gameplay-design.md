# Gameplay And Level Design

Consult this reference for a playable loop, a content or balance decision, levels, NPC conduct or branching narrative.

## Prototype And Playtest

1. Express the player activity, its consequence and the question the prototype must resolve. Model one cycle from player action to result, failure and retry. Use substitute assets and isolate experimental code; build only what the experiment requires.
2. For a jam, plan in reverse from submission. Reserve time for an export, external playtest, installation and submission. Obtain a runnable build early; defer secondary content or visual refinement rather than the principal loop and delivery.
3. Capture playtest evidence: time to first successful action, recoveries, confusion, decisions and repeat attempts. Observe without coaching during the first attempt. Decide whether to retain, adjust or abandon the mechanic and identify the observation that affected the decision.
4. Maintain a concise design record: intended experience, rules, controls, progression, failure, excluded scope and unresolved hypotheses. Keep technical architecture and production planning separate when they have distinct readers. Revise the record when observed play changes a decision.

## Compose Levels And Generated Content

- Establish traversal limits from the real controller: distance, elevation, time and stopping distance on representative surfaces. Greybox a critical route first; graph prerequisites and gates, check reachability and recovery and include a margin below measured limits.
- Alternate introduction, practice, combination and respite where appropriate. Use space, illumination, landmarks and sound to direct attention. Test checkpoint placement, optional routes, backtracking and recovery after an interrupted sequence.
- Use explicit, reproducible random seeds and independent streams for systems whose call order may change. Persist the generator version with a seed when regenerating saved content. Do not promise identical results between platforms or engine revisions without evidence.
- Bound retries and supply an explicit result when generation exhausts its budget. Sweep seeds for connectivity, reachable starts and exits, constraint violations and distribution; record seeds that reproduce defects. Validate weights, exclude ineligible items and specify the result when the eligible total is zero.

## Select The Genre Contracts

| Genre | Decisions And Evidence |
|---|---|
| Card game | Define deck, hand, discard and other zones, legal transitions, turn priority, effect ordering and tie resolution. Test card conservation, absent legal actions and deterministic draws for a recorded seed. |
| First-person action | Define camera and input response, ability cadence and readability of fictional encounters. Verify simulated cooldowns at different frame rates and inspect controller parity, comfort and accessible cues. |
| Platformer | Specify acceleration, jump height and duration, early release, grace periods, checkpoints and moving surfaces. Verify brief and extended presses and a late or buffered press at a ledge. |
| Puzzle | Specify legal moves, resolution order, win and deadlock states and undo scope. For cascading boards, resolve to stability with an explicit termination condition; test known solvable, deadlocked and repeated states. |
| Roguelike | Define seeded run identity, turn cost, stable ordering, run conclusion and persistent progression. Test repeatable event sequences and solvable generation; specify which state survives a run. |
| Role-playing game | Define ordering and rounding for statistic modifiers, status expiry and progression. Verify monotonicity where intended, boundary values, competing effects and quest recovery. |
| Survival crafting | Model each recipe as one inventory transition: validate ingredients and capacity, then consume and produce together. Test full inventory, repeat requests, elapsed-time bounds and interruption. |
| Tower defence | Define wave data, resource income, placement and whether the route may be obstructed. Verify a complete wave cycle, resource conservation and route validity after placement and reversal. |
| Visual novel | Preserve stable narrative identifiers, choice order, backlog and visited state. Test reveal completion, skip rules, auto-advance, save/resume at a choice and translated text. |

## Model Decisions And Dialogue

- Prefer a finite-state machine for explicit modes, a behaviour tree for hierarchical priority with interruption, and utility scoring for continuously ranked alternatives. State ownership, cancellation and completion rules. Use hysteresis, cooldowns or a stable tie rule to prevent oscillation; test perception loss, an unreachable destination and state re-entry. Separate decision-making from navigation and presentation.
- Validate dialogue as a data graph of stable identifiers, guards, choices and bounded effects. Use an explicit interpreter state, persist the current location and flags and validate absent destinations or accidental unreachable nodes. For an existing Ink or Yarn Spinner project, preserve the compiler and runtime contract; route dialogue commands via an enumerated set of domain operations. Never evaluate dialogue data as arbitrary code.
