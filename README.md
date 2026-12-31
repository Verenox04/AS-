# Ascension Overhaul (Immortal Ink)

A visual, UI, animation, audio, and narrative overhaul mod for **Ascension Sandbox** on Android — designed for portrait mobile screens with a dark-gold *Immortal Ink* aesthetic.

> **Visual & QoL only:** Does not alter combat math, cultivation rates, or core gameplay mechanics.

| Target Game | Mod Version | Platform |
| :--- | :--- | :--- |
| [Ascension Sandbox](https://ascensionsandbox.itch.io/ascension-sandbox) `0.14.16` | Immortal Ink `v14.2` | Android (`arm64-v8a`) |

---

## Features & Changes

### UI, HUD & Navigation
- **Immortal Ink Theme:** Dark-ink panels, gold trim, and improved contrast across menus and dialogs.
- **Mobile HUD Cockpit:** Compact top status bar with portrait, realm, age, spirit stones, and cultivation progress.
- **Bottom Navigation Dock:** Thumb-friendly bottom tab bar replacing cramped stock tab rows.
- **Classic UI Bypass Fix:** Automatically disables `0.14.16`'s legacy Classic UI mode so the modern modded layout always loads.
- **Mobile Ergonomics:** Safe-area padding, touch-friendly tooltips, and diagram pinch/zoom support.

### Tab Overhauls
- **Character Tab:** Identity hero card, 3-KPI summary, visual attribute bars, standing gauges, and a Sacred Physique showcase card.
- **Location Tab:** Uniform 2-column action grid, dynasty/levies snapshot, cleaner Market spacing, and persistent layout hooks.
- **Rankings Tab:** Stepped top-3 podium, custom rank seals/nameplates, and a sticky **Your Standing** bar.
- **World History:** Story-style reader with expandable significance blocks, category filters, and **Your Legacy** highlights.
- **Factions Tab:** Organized faction cards with prestige progress bars, custom emblems, and inline map buttons.
- **Professions, People & Inventory:** Tighter visual hierarchy, cleaner grouping, and reduced text clutter.

### Portraits & Visuals
- **HD Character Portraits:** 12 distinct face shapes plus expanded hairstyles, robes, eyes, mouths, and marks.
- **Physique Portraits:** Custom procedural artwork across 10 physique archetypes and 4 rarity tiers.
- **Faction & Art Portraits:** 8 faction archetypes, 8 sigils, 4 prestige frames, and bespoke art visuals.

### Combat Presentation
- **Animated Duel Stage:** Procedural articulated fighters with stance, strike, and hit-reaction animations.
- **Combat FX & Injuries:** Visual hit flashes, slashes, and clear injury/fracture indicators (cosmetic only).
- **Streamlined Combat UI:** Clean action layout with all default skills (`Strike`, `Feint`, `Aim`, `Attacks`, `Defence`, `Movement`) preserved.

### Immersion, Narrative & Audio
- **Novel Chronicle & Annals:** Literary prose formatting for logs and life events.
- **Visual-Novel Dialogue:** Styled speaker framing for NPC conversations.
- **Feedback Overlays:** Event toasts, milestone banners, and a session recap card.
- **Xianxia OST & Audio:** 9 CC-BY 4.0 Chinese Xianxia background tracks with an in-game Now Playing bar and combat SFX.
- **In-Game Mod Settings:** Dedicated Overhaul Settings panel and optional FPS overlay.

---

## Installation (Android)

1. Download your clean `AscensionSandbox-0.14.16-android.apk` from [itch.io](https://ascensionsandbox.itch.io/ascension-sandbox).
2. Extract the latest Termux ModKit zip into `/sdcard/Download/AscensionOverhaul-ImmortalInk-v14.2-0.14.16-Termux-ModKit` and copy the clean APK into the same folder.
3. Patch the APK in **Termux**:
   ```bash
   cd /sdcard/Download/AscensionOverhaul-ImmortalInk-v14.2-0.14.16-Termux-ModKit
   python3 patch_my_apk.py
   ```
4. Sign `AscensionSandbox-0.14.16-Overhaul-ImmortalInk-v14.2-unsigned.apk` in **MT Manager** using **V1 + V2 + V3**, then install.

---

## Recent Changelog

- **v14.2 (`0.14.16`):** Fixed `0.14.16` Classic UI fallback hijacking the main game screen.
- **v14.1 (`0.14.16`):** Restored default combat skill sections (`Strike`, `Feint`, `Aim`, `Attacks`, `Defence`, `Movement`).
- **v14 (`0.14.16`):** Ported to `0.14.16`; added full Character Tab overhaul, Physique Portrait Engine, 12 face shapes, Location grid/persistence fix, Rankings podium, History filters, and Factions prestige cards.

---

## Credits & Disclaimer

- Fan-made unofficial mod for [Ascension Sandbox](https://ascensionsandbox.itch.io/ascension-sandbox). No proprietary game files are distributed; patching applies directly to the user's own APK.
- Includes CC-BY 4.0 licensed Chinese Xianxia music tracks.
