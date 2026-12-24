# TRIO 45

**A folding chessboard that knows its pieces and moves them by itself.**

![TRIO 45, corner view](board.png)

You play with real pieces on a real board. TRIO 45 sees your move, answers it by sliding its own piece, and is designed for fast games.

## The idea
Online chess is quick and always has an opponent, but you play it on a screen. A wooden board feels better, but it cannot answer you. TRIO 45 joins the two: real pieces in your hand, and an opponent that moves its own.

## A game with TRIO 45
1. Open the board and put the pieces on any squares. It sorts them into the starting position.
2. Make your move by hand. The board notices it by itself.
3. It thinks and slides its own piece, passing between the others.
4. Pieces it takes go to the storage on the right, next to the controls.
5. When a pawn reaches the last row, the board swaps it for a queen.
6. Fold it in half and take it with you.

## What it does
- Recognises the type and colour of every piece, not only that a square is occupied.
- Moves its pieces with no arm or other machinery visible on top.
- Shows moves with a light ring on each square.
- Understands spoken moves, such as "queen d4".
- Offers five playing levels, a chess clock and a two-player mode.
- Runs on a rechargeable battery built into the case.

![TRIO 45 from above, with taken pieces stored on the right](top.png)

## Where the project stands
| | |
|---|---|
| Mechanical design | complete 3D model, no collisions found while moving or folding |
| Electronics | circuit boards designed, not built |
| Software | written, passes its tests on a computer |
| First real board | **not built yet** |

Results so far come from simulation:
- 7,194 random chess moves recognised from the board position, none wrong
- 372 of 372 promotions by the machine completed
- a one-square move takes about 0.2 s, plus the time to pick up the piece

Size: 525 x 534 mm open, 45 mm squares.

The pictures are drawn from the real 3D model. They are not photos.

## What comes next
1. An independent check of the battery electronics.
2. Order the parts and build the first board.
3. Measure recognition, speed, noise and battery life on the real board.
4. Online play.

## For investors
This page shows the product. How it works inside, the drawings, the circuit boards and the software are not published. They are available to investors under a signed confidentiality agreement.

## Rights
Copyright 2026, the TRIO 45 project. **All rights reserved.** This is not an open-source project. No licence is granted to copy, change, build, sell or otherwise use the text, the pictures or the design shown here.
