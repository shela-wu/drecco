# Target Draft — Territory: maintenance

Local revision: 2026-12-16; signed cards and targets; default numbers 2–8, target 120. Author/team: Zonghao Xu. Entry: iframe.html.
Open directly in a modern browser, or serve as static files. No installation,
backend, account, network fetch, CDN, sound or keyboard listener. Source
JavaScript and CSS are readable inline in iframe.html; this is built output.

Files: index.md (website metadata and rules), iframe.html (game and source),
thumbnail.png (4:3 diagram), README.markdown (this documentation).
The website supplies its popup control. No Fullscreen API is used.
Responsive CSS centers the board at desktop sizes and stacks at narrow widths;
long collections, formulas and history scroll internally. No iframe sandbox
permissions, persistent storage or cross-frame communication are required.

## TerritoryDraft functions

| Function | Inputs | Output/purpose | Side effects |
|---|---|---|---|
| initial | ranks/cards, target, options | Initial square match; integer cards -100..100, target -10000..10000; rejects Aces/invalid modes | Throws on invalid inputs |
| grid | size,target,min,max,options,RNG | Public random layout and match, default 8/120/2/8 | Consumes RNG |
| available | state | Untaken card objects | None |
| neighbors | state,cell ID | Eight-neighbor IDs within board | None |
| frontier | state,player | Untaken cells next to any owned cell | None |
| legal | state,player | Frontier, or all remaining cells if no frontier | None |
| restarting | state,player | Whether a nonempty territory needs a new area | None |
| scoreCards | cards,target,pair IDs | Total,expression,distance; all cards counted once | Throws for incomplete, duplicate or unowned pair |
| best | state,player | Score of the submitted expression, not a replacement pairing | None |
| optimal | cards,target | Exact closest zero/one-pair expression, with ties choosing lower total | Enumerates all card pairs; no positive-only pruning |
| possiblePairs | cards | Zero-pair and distinct value-pair candidates | None |
| actions | state | Legal picks plus Pass; empty if finished | None |
| act | state,action | New match, scoring, log and end checks; preserves input | Throws on illegal action |
| rematch | state | Fresh match preserving actual layout/rules | None |
| choose | state,budget milliseconds | Heuristic legal action and pair; search statistics | Reads clock; budget is approximate |
| workerSource | none | Standalone Blob Worker source | Returns text; no network imports |

TargetDraft is the shared arithmetic library bundled before TerritoryDraft.
Territory uses its available-card lookup. Territory has its own signed-card
initialization and exact single-pair solver for Easy mode, previews and computer.
The positive-only arithmetic pruning in the legacy library is not used. Legacy functions do
not enable Freeze/Ban/Thaw in this entry. No legacy game UI is shipped.

The computer scores distance advantage and frontier size, considers a reply,
and handles P2's extra opening move as the same player's next action. It
checks terminal wins first. A timed-out search returns a completed fallback;
no claim of optimality or certified balance is made.

## UI functions

| Function | Inputs | Output/purpose | Side effects |
|---|---|---|---|
| draftCards / draftScore | current UI state | Owned plus pending card; preview expression | Reads state; invalid pair can throw |
| render | current UI state | Board, both scores, composer, controls, history | Replaces DOM contents and handlers |
| resetDraft | none | Reset preview to current player's submitted pair | Mutates selected/draftPair |
| reset | new state,mode | New game and UI | Cancels old AI, clears undo, renders/schedules |
| perform | pick/pass action | Validated next state, or error notice | Pushes undo, updates DOM, schedules AI |
| schedule | none | Computer action if needed | Creates/terminates Blob Worker or bounded timer fallback |
| cancel | none | Invalidate outstanding results | Increments epoch, terminates Worker, revokes Blob URL |

Buttons select/confirm cards, edit pair membership, clear to addition, Pass,
undo, rematch or validate settings. There is no free pair-change win: new
expressions are evaluated for victory only when Take/Pass commits the turn.

## Validation scope

Rule and generated-HTML DOM checks cover edge/restart rules, manual pairing,
Pass, extra opening action, immutable states, rematch, offline Worker payload,
computer replies and stale-result cancellation. Release validation also checks
the extracted ZIP, front matter, resource paths and shipped entry.
On December 16, the built game was exercised in an actual browser over local
HTTP: opening order, territory restrictions, manual pair submission, Undo, Pass,
rematch, signed setup, zero-target victory, invalid input, and computer play in
both seats. The local website-frame and 390-pixel mobile previews were inspected.
The standalone game reported no captured console warnings or errors. A separate
preview-host console reported a MutationObserver error with no source URL; this
has not been attributed to the game (which contains no MutationObserver calls).
These checks do not certify production deployment or game balance. The maintainer
should confirm the final site iframe and popup after integration.
