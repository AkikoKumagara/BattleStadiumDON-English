<p align="center">
  <img src="images/logo-large.png" width="617" alt="Battle Stadium D.O.N: Dragon Ball Z, One Piece, Naruto">
</p>

<h1 align="center">Battle Stadium D.O.N – English Translation</h1>

<p align="center">An unofficial English fan translation for <b>GameCube</b> and <b>PlayStation 2</b>.</p>

These patches contain only the changes. To use them, you need your own copy of the Japanese game.

## Downloads

| Version | Patch |
| --- | --- |
| GameCube | [Battle Stadium D.O.N (GameCube) English.xdelta](https://github.com/AkikoKumagara/BattleStadiumDON-English/releases/latest/download/Battle%2EStadium%2ED%2EO%2EN%2EGameCube%2EEnglish%2Exdelta) |
| PlayStation 2 | [Battle Stadium D.O.N (PS2) English.xdelta](https://github.com/AkikoKumagara/BattleStadiumDON-English/releases/latest/download/Battle%2EStadium%2ED%2EO%2EN%2EPS2%2EEnglish%2Exdelta) |

## What's translated

- Menus, missions, move lists, tickets, results and the gallery
- Save and load messages
- Button guides and controller layouts
- A new English logo

Other changes:

- **Region and game ID:** both versions are set to USA. The IDs are `DONEAF` (GameCube) and `SLUS-25675` (PS2).
- **PS2 menu buttons:** ✕ confirms and ○ cancels, as in western releases. Battle controls are unchanged.

## What you need

A disc image in plain `.iso` format that matches your version:

| | GameCube | PlayStation 2 |
| --- | --- | --- |
| **Original ID** | `G8SJAF` | `SLPS-25675` |
| **Size** | 1,459,978,240 bytes | 1,770,487,808 bytes |
| **SHA-1** | `491cf401284f35733823d007a67c91190ef232d2` | `d81eff5e209a923f6ee954c2620ccb6738f716e8` |

> [!NOTE]
> If your GameCube file is `.rvz`, convert it first. In Dolphin, right-click the game, choose **Convert File**, and pick **ISO**.

## How to apply the patch

Use any xdelta3 patcher, such as Delta Patcher, or run:

```bash
xdelta3 -d -s "original.iso" "patch.xdelta" "english.iso"
```

If you get a checksum error, your disc image doesn't match the one listed above.

<details>
<summary>Check the patched file (optional)</summary>

| Version | SHA-1 after patching |
| --- | --- |
| GameCube | `3833a618542c9f701f15c35e262ee13892a879e3` |
| PlayStation 2 | `1b8e96ee5aca2203941edcc21d1d75e87261ce82` |

</details>

## Good to know

- Saves from the Japanese version don't carry over.
- Voices, battle sound-effect lettering and text in the scenery are still in Japanese, and so is the tiny logo on the tickets.

## Disclaimer

This is an unofficial, non-commercial fan project. It is not affiliated with or endorsed by the game's owners. All characters, names and logos belong to their respective owners. Please don't share patched disc images.
