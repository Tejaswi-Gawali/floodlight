# Auction Live: guide for the person running it

Everything comes **automatically from Cricbuzz's Auction Tracker** (paid RapidAPI key). Nobody has to type bids.
What it shows by itself: countdown to the start, teams and purses, full squads, every sold / unsold player (with the SOLD hammer, confetti and the lady announcer), the up-next list, and each player's past auction prices.
Everything is refreshed at least every 30 seconds (sold and live status every 10-15 seconds).

## Setup (do it the evening before, then test)
1. **Stage page:** `https://dharamrawatsingh11-max.github.io/floodlight/auction.html`
   - In OBS add a **Browser Source** with this address, 1920x1080. It fetches the data by itself. No other window is needed.
   - (Or open it in Edge, press F11, and use OBS Window Capture. Keep that window visible, not minimised or covered.)
2. **Cricbuzz key (once per browser/OBS):** click the stage (in OBS: right-click the source, **Interact**), press **Y**, paste the paid key (the one starting `bec2…`), press **Save**. Keys are stored in that browser only.
3. Check: if the key is missing or wrong, a small red box appears at the bottom-left of the stage ("NO CRICBUZZ KEY" / "FEED PROBLEM"). No red box = fine. Before the start the screen shows "AUCTION YET TO BEGIN" with a countdown.
4. Press **M** once (stage clicked) to switch the announcer voice on. In OBS tick "Control audio via OBS" if you want to hear it.
5. Optional **DESK** page (`.../auction.html?view=desk`) in the same browser: shows a green "Connected" line, lets you fix a wrong value by hand and has a key box. Not needed if the stage is running.

## Keys on the stage screen (click it once first; in OBS use Interact)
`1-9, 0` that team's full squad (1=CSK 2=MI 3=RCB 4=KKR 5=SRH 6=DC 7=PBKS 8=RR 9=GT 0=LSG) · `G` upcoming players set by set · `T` player history and past prices · `L` coming up · `K` big auction hall · `R` recent sales · `E` most expensive · `P` purses · `U` unsold · `Q` squads · `Space` back to live · `M` voice · `Y` paste key · `H` help
Any key screen returns to the live screen by itself after 30 seconds, and when a new player comes or one is sold.

## If something looks wrong
- Red box on stage: press **Y** and paste the key again; check internet. It retries by itself every 20 seconds.
- Screen frozen or odd: reload the stage (Ctrl+F5 / OBS "Refresh cache of current page"). Data is kept.
- Cricbuzz may show a result a few seconds after the TV does.
- If Cricbuzz shows no bid-by-bid updates, the stage shows the player, then the SOLD result. This is the feed, not a fault.
- Practice any time: `.../auction.html?view=stage&demo=1` runs a fake auction (orange DEMO bar).
- The key's monthly limit is 20,000 calls; the auction uses about 7,000 for 8 hours. Do not run the stage in many windows at once (only one window fetches at a time anyway).
