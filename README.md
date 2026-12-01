# Main Memory 3D Lab — OS Chapter 9 (CS3608, Assignment 2)

An interactive 3D simulation of **Chapter 9: Main Memory**. Rotate the model with the mouse or a finger, zoom with the wheel or a pinch, click any part to read what it is (taken from the chapter slides), and run each process step by step.

## How to run
Open `index.html` in any modern browser (Chrome, Edge, Safari, Firefox). No internet and no installation are needed.

## Layout
Top: the chapter in order (Computer, then the 5 topics inside memory). Middle: the 3D model. Side: one panel with four tabs — **Controls**, **Info** (slide content), **Steps** (the process log) and **Chapter** (index). A short welcome guide opens on every visit, and each topic shows a small "what to do here" card the first time (the i button shows it again).

## Controls
| Action | Mouse | Touch |
|---|---|---|
| Turn the model | drag (at normal size) | drag with one finger |
| Zoom | wheel or + / − (zooms toward the pointer) | pinch |
| Move around | drag when zoomed in (or Shift + drag) | drag when zoomed in, or two fingers |
| What is this part? | click it: a card shows what it is, with **Try it** and **Look inside** | tap it |
| Look inside a part | double-click it, or **Look inside** (CPU, MMU, TLB, disk, RAM, page table) | double-tap / button |
| X-ray (take the model apart) | slider at the top | same |
| Pause / next step | pause and next buttons (or Space, then →) | same |
| Speed | 1× chip (0.5× · 1× · 2× · 3×) | same |
| Undo | undo button or Ctrl + Z (contiguous and paging) | button |
| Guided tour | walks through the chapter in order, slide by slide | same |
| Presentation mode | hides the side panels for a projector (Esc to leave) | same |
| Sound | soft sounds, off by default | same |

### Direct interaction inside each mode
| Mode | What you can do directly |
|---|---|
| Contiguous | drag a job card onto a hole (you act as the OS), tap a card to let First / Best / Worst-fit place it, or turn on **Compare** to see the three algorithms side by side in three copies of memory; tap a process to end it |
| Paging | slide the logical address and watch the mapping line and target byte live; tap any letter in a page to run it; tap a process chip to context-switch |
| Segmentation | pick a segment chip and slide the offset; past the limit the result turns into a trap |
| Protection | slide the address; the marker in memory or the trap box reacts live |
| Structures | type a hex address (two-level), slide the page number (hashed) or choose pid / page (inverted) |
| Inside the TLB | run a parallel lookup and see a hit and a miss |

### Look and feel
Two bright, glossy palettes — glowing colours on navy (dark) and vivid colours on white (light); each part type keeps the same role colour, light that changes with the camera angle, a faint floor grid (no drop shadows), line icons, and buttons with a soft shine. On small or slower devices the heavy effects turn off automatically.

The language button switches Arabic / English and the sun / moon button switches dark / light.

## What the simulation covers
| Level / mode | Chapter topics |
|---|---|
| Computer (level 1) | CPU, registers, cache, MMU, TLB, RAM, disk, memory access, loading a program |
| 1 · Protection, MMU & binding | base & limit, relocation register, privileged load, trap, compile / load / execution-time binding |
| 2 · Contiguous allocation | variable partitions, holes, First / Best / Worst fit, external & internal fragmentation, 50% rule, wait queue, compaction |
| 3 · Segmentation | `<s, d>`, segment table (base, limit), trap |
| 4 · Paging & TLB | pages / frames, p \| d split, page table, PTBR / PTLR, TLB hit / miss, FIFO / LRU replacement, ASIDs & flush, valid–invalid bit, protection bit, free-frame list |
| 5 · Page-table structures | size problem, two-level (forward-mapped), hashed, inverted page tables |

The numbers in the examples match the chapter (e.g. 14K with First / Best / Worst fit, 80K external fragmentation, base 300040 / limit 120900, relocation 14000 → 14346, `<2, 53>` → 4353, logical 3 → physical 23).

## Code structure
| File | Role |
|---|---|
| `index.html` | page layout: controls · 3D stage · info & steps |
| `css/style.css` | look of the panels, 3D faces, dark / light themes, mobile layout |
| `js/engine3d.js` | small CSS-3D engine: camera (mouse / touch), lighting, floor grid, boxes, planes, labels, lines, moving "packets", step runner |
| `js/i18n.js` | interface words in English and Arabic |
| `js/palette.js` | the colour palette used by every part |
| `js/icons.js` | line icons (SVG) |
| `js/info.js` | chapter content shown when a part is clicked, and the chapter index |
| `js/modes/overview.js` | level 1: the whole computer |
| `js/modes/protection.js` … `structures.js` | the five modes inside RAM (each has `build`, `controls`, and its animations) |
| `js/modes/inside.js` | "Look inside" views of the CPU, MMU, TLB and disk |
| `js/extras.js` | guided tour, presentation mode, undo, sounds, button ripples |
| `js/app.js` | connects everything: levels, modes, part cards, navigation, language, theme |

Each animation is an `async` function: it moves a packet, highlights a part and calls `MM.R.step(text)`, which shows the step and waits (automatic, or until **Next step** in step-by-step mode).
