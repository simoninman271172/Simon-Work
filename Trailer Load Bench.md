# Trailer load bench

12 m flat · deck 12,000 × 2,600 mm, 3,600 mm headroom, 22 t payload · free placement, nothing enforced

## Keyboard

Placing

| drag | move a piece in any view |
| --- | --- |
| ← → ↑ ↓ | nudge it by the step shown on the bar |
| shift + ← → ↑ ↓ | butt it that way until it meets steel |
| Page Up / Page Down | raise and lower it |
| , and . | smaller and larger nudge |
| G | drop it until it lands |
| N | try all eight poses and say what each beds at |

Turning

| R | roll a quarter turn about its own length |
| --- | --- |
| F | end for end — watch the gold A jump |

Seeing

| I | show only what is selected |
| --- | --- |
| shift + click | add a piece to the selection |

This load

| D | lay a baulk of timber |
| --- | --- |
| Delete | take the piece off the trailer |
| Ctrl + Z | undo |
| Ctrl + shift + Z | redo |

Shown for Windows. Nothing here uses alt, so none of it collides with the browser's Back and Forward.

46 pieces

4.52 t weight

21% of payload

2,600 stack mm

81% deck covered

0.58 m³ steel

22.1 m³ boxes book

3% of it steel

0 timber laid

20% of envelope

40.8% CoG along

+99 mm CoG across

2 clashes 30 pairs of boxes overlap — normal where steel nests

Bring in from this lot 17.5 t of payload spare on load 1 · 44 pieces on the lot's other loads

| mark | section | length | weight | on | fit |  |
| --- | --- | --- | --- | --- | --- | --- |
| B1 | UB686x254x125 | 13,633 mm | 1.86 t | load 2 |  |  |
| C9 | UB610x305x149 | 9,439 mm | 1.77 t | load 3 |  |  |
| C6 | UB533x210x92 | 9,610 mm | 1.68 t | load 3 |  |  |
| C2 | UB406x140x39 | 9,608 mm | 1.09 t | load 3 |  |  |
| B4 | RHS350x250x12.5 | 7,165 mm | 816 kg | load 2 |  |  |
| R1 | UB406x140x46 | 12,139 mm | 739 kg | load 2 |  |  |
| C5 | SHS250x250x8.0 | 9,638 mm | 728 kg | load 3 |  |  |
| R2 | UB406x140x46 | 11,341 mm | 691 kg | load 2 |  |  |
| B3 | RHS350x250x12.5 | 5,667 mm | 645 kg | load 2 |  |  |
| B28 | UB533x210x82 | 6,886 mm | 582 kg | load 2 |  |  |
| B11 | UB457x191x67 | 5,514 mm | 408 kg | load 2 |  |  |
| B12 | UB457x191x67 | 5,495 mm | 400 kg | load 3 |  |  |
| R6 | UB254x146x31 | 6,866 mm | 269 kg | load 2 |  |  |
| B5 | UB406x140x39 | 6,278 mm | 254 kg | load 2 |  |  |

Heaviest first, because the deck runs out of payload long after it runs out of room. **Where?** searches every metre along the deck and all eight poses and says where the piece would come to rest; **bring it on** moves it there. It stays on its own load until you do.

Poses

Each pose settled to the millimetre and butted against its neighbours. Nothing is applied until you pick one; ctrl+arrow nudges 1 mm if you want the last of it by hand.

Clashes 2 pairs sharing steel

R10 × R3 477 cm³ of shared steel · 2,650 mm² of section over 180 mm · from 5.14 m along

A3 × A3 0.0012 m³ of shared steel · 2,550 mm² of section over 457 mm · from 1.01 m along

Loaded so far 46 / 46 the whole load Nudge 50 mm

Section the trailer at off the end elevation shows everything at once

On this load 46 · 4.52 t · 4 clashing

Order

Off the trailers 0 · 0.00 t

Every piece is on a trailer.

Drag a piece from either list onto a view to put it on the load you are looking at, or drag one out of a view onto this panel to take it off.

Plan — drag to move along and across 12,000 × 2,600 mm · gold band is the axle window

Side — along and up hatched = timber · headroom 3600 mm

End — across and up 2600 mm

Three quarter view — click a piece to select it drag to turn

Drag a piece in any flat view: plan moves it along and across, side along and up, end across and up. Arrows nudge it by the step on the bar above; shift with an arrow butts it that way until it meets steel. R rolls it, F turns it end for end, G drops it, N tries all eight poses. With Snap on a piece catches the deck edges, the headboard and a neighbour's faces; with Bump on it stops at the steel rather than passing through it. Nothing is enforced — the numbers tell you what a position costs.

Timber

Selected piece

Nothing selected. Click a piece in any view or in a list. shift-click adds to the selection.

Where the room is

- **light load** 4.52 t of a 22 t payload. Room for 17.5 t more by weight alone.
- **load 23** L6, 1 piece, 0.24 t.
- **load 28** L9, 11 pieces, 0.68 t.
- **load 8** L2, 4 pieces, 0.77 t.

The packer's plan is the starting point and its rules are not applied here. Export when you are happy and run recheck.py — that re-checks every edited load against bearing, dunnage, the neighbour step, overhang and strapping, and tells you what it would refuse.