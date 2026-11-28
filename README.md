# NFT – Nitwaks' Fisching Tool

An auto-fishing macro for **Fisch** on Roblox. It watches the game's screen
and plays for you: cast, shake, reel, repeat. It never touches the game's
files or memory.

## Install

1. Open the **[latest release](https://github.com/Nitwaks/NFT-Releases/releases/latest)**
   and download `NFT_…_x64-setup.exe` (under **Assets**).
2. Run it. Windows will probably say **"Windows protected your PC"**: NFT
   isn't signed with a paid certificate. Click **More info → Run anyway**.
3. NFT opens when the install is done, and has a Start-menu shortcut.

NFT updates itself: when a new version is out, it shows a banner with an
**Install and restart** button.

## First run

1. Open Roblox and Fisch, with your rod in hand.
2. In NFT, **Fishing › #mode**:
   - **Hybrid**: you cast, NFT plays every reel.
   - **Full auto**: NFT casts, shakes and reels. **F1** starts, **F2** stops.
3. **F3** is the panic key: NFT lets go of everything at once.

NFT only clicks while Roblox is the focused window and your cursor is over it.

Rods with their own minigame have their own settings in **Fishing › RODS**.
Supported so far: normal rods, Tryhard Rod, Lullaby, Stellarwave Melody.

## Beta

Want the newest versions before everyone else? **Settings › #updates →
Beta**. They can have bugs: tell Nitwaks what breaks.

## Something's wrong?

Send Nitwaks:

- what happened, and which rod you had;
- the newest files in `%LOCALAPPDATA%\NFT\recordings\_debug\reels`
  (paste that path into the Explorer address bar). They're small logs of what
  NFT saw and pressed during each reel.

Settings live in `%LOCALAPPDATA%\NFT\config\nft.toml`. Uninstall from
Windows' **Apps** settings like any app.
