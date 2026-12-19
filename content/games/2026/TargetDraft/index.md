+++
title="Target Draft — Territory"

[extra]
team="Zonghao Xu"
thumbnail="thumbnail.png"
+++

Claim numbers, expand your territory and combine your collection to reach the target.
All board numbers and both players' collections are public.

## Start a game

The default game is local two-player on an 8×8 grid, with numbers from 2 to 8
and a target of 120. The layout is randomized once at the start and stays fixed.
The opening order is P1, P2, P2, then P1, P2, P1, P2, and so on.
P2's extra opening turn is compensation, not a guarantee of equal winning chances.

## Take a turn

1. Select a number on the board. Your first pick may be anywhere. Later picks
   must touch any cell you already own, horizontally, vertically or diagonally.
   If no remaining number touches your territory, you may start a new area anywhere.
   You cannot take an opponent's cell. Claimed cells remain part of your territory.
2. In **Your arithmetic**, either use **Addition only** or select exactly two
   cards to multiply. The selected board number appears with a + marker and may
   be one of those two cards. Every other collected number is added.
3. Click **Take selected card** to commit your pick and expression.

There is at most ONE multiplication pair: 2×3 + 4 = 10 is allowed;
2×3×4 and 2×3 + 4×5 are not. Every collected card must count exactly once.
You may choose a different pair on each of your turns; cards are never discarded.
Selecting only one multiplication card is incomplete and disables Take and Pass.

You may instead **Pass** without taking a card. You may still change your pair,
but it must use cards you already own. Clear a pending card from the pair before
passing. Pair changes take effect only when you commit Take or Pass.

## Win or end the game

- A committed expression that equals the target wins immediately. You need at
  least one collected card: an empty collection does not win at target 0.
  Taking a zero card at target 0 can win.
- Going above the target is allowed. Distance is the absolute difference:
  at target 120, totals 115 and 125 are both 5 away.
- If both players Pass consecutively, or the board runs out, compare their
  last committed totals. The smaller distance wins; equal distance is a draw.
  Taking a card resets the Pass sequence. Two Pass actions by P2 during the
  double opening turn do not count as both players passing.

## Settings and controls

**Setup / New game** offers an 8×8 or 10×10 board, local play or a computer in
either seat, the default opening or ordinary alternating turns, and manual
arithmetic or **Easy — automatic pair**. Easy mode automatically chooses the
closest expression after each action; manual mode uses the pair you submit.

Card bounds are integers from -100 to 100, with minimum ≤ maximum. The range
includes both endpoints and may contain negatives and zero. Each cell is sampled
independently, so numbers may repeat; a particular number need not appear.
The target may be any integer from -10000 to 10000. The number 1 is always 1,
not an Ace. For example, (-4)×3 + 1 = -11 and (-4)×(-3) = 12.
These are supported input limits, not recommendations for balanced games.

**Undo turn** restores the position before the last human action, including any
computer replies. In local play it undoes one action. **Play again** resets the
same board and settings; **Start match** creates a new random layout.

The computer uses a time-bounded heuristic search and is not guaranteed to play
optimally. There are no hidden hands, freezing, bans, hints or betting.
