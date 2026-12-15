# Auction Live: guide for the person running it (नए operator के लिए)

Two screens, same browser, same website address:

| Screen | Address | Who uses it |
|---|---|---|
| **DESK** (controls) | `.../auction.html?view=desk` | You, to type bids |
| **STAGE** (what viewers see) | `.../auction.html` | Shown on the stream |

**Important:** the desk and the stage talk through the browser's own memory, so they must be in the **same browser**. OBS has its own separate memory, so a stage inside an OBS Browser Source will NOT see a desk opened in Edge.
**Safest setup:** open DESK in one Edge window and STAGE in another Edge window (same Edge, same profile, not InPrivate). In OBS use **Window Capture** on the STAGE window. Shortcut keys then also work on the stage window.
The page shows only what is typed on the DESK. There is no automatic feed of the real auction, so someone must follow the TV and type the bids.

## Before the auction (30 min earlier)
1. Open **DESK**. Press **"Fill with demo data"** once to practise, then **Reset everything** (bottom) before going live.
2. In DESK, **Teams box**: one team per line, `CSK, 43.4, 18, 6, 25, 8, MS Dhoni; Ruturaj Gaikwad` = purse in Cr, players in squad, overseas in squad, max squad, max overseas, names already in the squad (separated by `;`, optional). (Copy from the IPL retention list.)
3. **Players box**: one player per line, in the order they will come:
   `Virat Kohli, Batter, India, 2 cr, 1, RCB 21 Cr 2025; RCB 17 Cr 2022, IPL 252 matches`
   Columns: Name, Role, Country, Base, Set, **Past prices** (optional, separate with `;`), **Stats** (optional).
4. Open **STAGE** in a second Edge window, press F11 for full screen, and capture it in OBS (Window Capture).
5. Click once on the stage, press **M** to turn the announcer voice on (needs sound on in OBS: tick "Control audio via OBS").

## During the auction (every player)
1. **N** (or "Next from my list") puts the next player on the block. The lady announces him.
2. A team raises its paddle: press its number key **1–9, 0** (CSK=1, MI=2, RCB=3, KKR=4, SRH=5, DC=6, PBKS=7, RR=8, GT=9, LSG=0). The bid goes up by the usual step. The lady announces that team and the price.
3. Wrong click? **Z** undoes the last bid.
4. Hammer falls: **S** = SOLD (gavel, confetti, camera flashes). **U** = UNSOLD.
5. Mistake after SOLD? "Undo last sale" button in DESK.

## Keys on the STAGE screen (click the stage once first)
`1-9, 0` that team's full squad (1=CSK, 2=MI, 3=RCB, 4=KKR, 5=SRH, 6=DC, 7=PBKS, 8=RR, 9=GT, 0=LSG) · `G` upcoming players set by set (press again for more sets) · `T` player history · `L` coming up · `K` auction hall (all tables) · `R` recent sales · `E` most expensive · `P` purses · `U` unsold · `Q` squads · `Space` back to live · `M` voice on/off · `H` help

Between players, if nobody touches anything for 12 s, the stage rotates through the hall, sales, top buys, list, purses and squads by itself.

## If something looks wrong
- Stage not updating: reload the stage page (Ctrl+F5). Data is not lost.
- Wrong team or price: fix with **Set bid** box in DESK.
- Never press **Reset everything** during the auction.
- Back up: DESK → **Copy backup** copies everything; keep it in Notepad now and then.

Everything is typed by hand; numbers can lag the TV a few seconds. The stage already carries the "fan-made, not official" notice. Keep it.

## Shortcut keys: when do they work?
Any time, not only in the real auction. Two rules: (1) the keys go to the **stage page**, so click on it once first; (2) in **OBS** a Browser Source does not receive keys unless you right-click it → **Interact**. Easier: open the stage in a normal Edge window, press the keys there, and let OBS capture that window (or keep Interact open).
