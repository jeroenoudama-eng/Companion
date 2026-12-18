# NMT Market Companion

The official optional desktop companion for **Nightcodex Market Tracker** (WoW Forever 1.60.1). Supports EU Horde Normal (PvE), PvP, RP and RP-PvP markets. Hardcore has no online price feed.

## Download

[Get the latest release](https://github.com/jeroenoudama-eng/Companion/releases/latest). Download the Windows companion ZIP from the release's Assets section, not GitHub's automatic Source code archives.

## Installation

1. Install Nightcodex Market Tracker from CurseForge.
2. Install [Python 3 for Windows](https://www.python.org/downloads/windows/) with Tcl/Tk enabled.
3. Extract the companion ZIP to a normal folder such as Documents. Keep it separate from the game's AddOns folder.
4. **Double-click `NMT Market Companion.pyw`.** If the file association fails, open a terminal in the extracted folder and run `py -3 "NMT Market Companion.pyw"`.
5. Choose the installed NightcodexMarketTracker folder (or WoW root), and select your actual Horde ruleset.
6. Click **Start automatic**. The first update runs immediately; subsequent updates are attempted hourly while the app stays open.
7. Log in or type `/reload` in WoW, confirm your matching market in NMT, then check `/nmt sync`.

**The companion is required for automatically updated online AH data, not for core offline addon tools or native commodity price filling.** No manual AH scan is required for online prices. No batch files, extra Python packages or account credentials are needed. It does not read game memory, inject inputs, purchase or post auctions.

## Troubleshooting

- Synchronize again if an addon update replaces the generated price file. A successful download needs a game reload before imported prices change.
- Check the correct folder and ruleset. Data is supplied by [Umbral Market](https://umbralmarket.com/forever) and updates about hourly; snapshots are not live listings.
- Windows GUI and expanded-ruleset live-client testing are ongoing. Report problems on the CurseForge project or via Issues, with the version and local `/nmtdiag` report. Review the report before sharing.

[Official NMT user guide](https://docs.google.com/document/d/1vfAqm-dhWapq8rnf76j2Ep8Udoe-du9WW4B-G4a2gWE/edit)

**FOR THE HORDE!**
