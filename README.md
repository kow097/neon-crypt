# ⚡ NEON CRYPT

> *The crypt is dark. The bullets are not.*

A neon roguelite dungeon crawler that fits in **one HTML file**. No engine, no libraries, no build step, no asset folder. Just Canvas, JavaScript and a questionable amount of glow.

You move. You dash. Your character handles the aiming and attacking. Your only job is to **not be where the bullets are**. (Harder than it sounds.)

## 🕹️ The loop

Clear rooms → grab loot → level up → find the treasure and the shop → delete the boss → jump into the portal → do it all again, but angrier.

Every floor is a freshly generated maze of **7–10 rooms**, and enemies get tougher the deeper you go (with a cap tied to your best weapon, so a weak loadout doesn't turn them into endless damage sponges). There's no final floor. The crypt always wins eventually. The question is *when*.

## 🔫 Pick your problem solver

| Weapon | Vibe |
|---|---|
| **Plasma Blaster** | Reliable pew-pew. Gains extra projectiles as it levels. |
| **Scattergun** | Personal space enforcer, with knockback. |
| **Cyber Katana** | **Slices enemy bullets out of the air.** From Lv 4, throws energy waves too. |
| **Tesla Staff** | Why zap one guy when you can zap his friends? |
| **Railgun** | One beam, straight through everyone in line. |
| **Rocket Launcher** | Subtlety is overrated. |
| **Flamethrower** | Short range. Sets things on fire. Keeps them that way for a bit. |
| **Gravity Cannon** | Pulls enemies together, then implodes. The boss is too heavy to pull, not too heavy to hurt. |

Weapons go up to **Lv 50** across five rarities, from *Common* to *Legendary*. Carry one in your hands and **5 more in your inventory**. Pick up a duplicate of anything you own and it gains **+1 level**. Inventory full? Choose what to swap, or leave the new one on the floor. Stat comparisons pop up before you commit.

## 🧬 Break the game (politely)

Level up and pick **1 of 3** random perks:

- ⁂ **Multishot**: more projectiles, waves or lightning
- ↯ **Ricochet**: walls are just suggestions (Tesla gets extra chain jumps)
- ♥ **Vampirism**: every 8th kill gives HP back
- ❄ **Frost Rounds**: chill them out, literally
- » **Swiftness**: move faster, dash more often
- ⚡ **Attack Speed**: self-explanatory, extremely satisfying
- ✚ **Max HP Up**: for the cautious
- ✹ **Explosion on Kill**: for everyone else

## 👾 The locals

- **Rushers** line you up, then charge
- **Blasters** keep their distance and shoot
- **Turrets** don't move. They don't need to.
- **Bombers** want a hug. Do not hug the bomber. It still goes off after you "kill" it.
- ☠️ **NEON OVERLORD** fires bullet fans, dashes and summons minions. At half HP it **enrages** and adds a spiral attack. Good luck.

Also: **floor spikes**. They blink before they bite.

## 🎮 Controls

| | Mobile | Desktop |
|---|---|---|
| Move | Left side of the bottom pad | `WASD` / arrows |
| Dash (you're invulnerable!) | Right side of the bottom pad | `Space` / `Shift` |
| Pick up / upgrade weapon | On-screen button | `E` |
| Switch weapon | Tap an inventory slot | `1`–`5` |
| Pause | ⏸ button | `Esc` / `P` (or the ⏸ button) |
| Mute | Settings | `M` or Settings |
| Aim & attack | Automatic | Automatic |

Right-click on the arena also dashes. On desktop the touch pad hides itself to give the arena more room.

Left-handed? **Settings** lets you swap the joystick and dash sides.

## 💾 Saving

- The game **autosaves** in your browser (room entry, room clear, purchases, pause and more). Hit **Continue** to jump back in.
- It pauses itself when you switch away.
- **Export save** downloads your run as `neon-crypt-save.json`; **Import save** loads it back, even on another device.
- Browser storage for local files varies and gets wiped with browsing data, so export runs you care about.
- It's a roguelite: **dying deletes the saved run.** Your best score stays.

## 🚀 Run it

1. Download the HTML file.
2. Open it in a browser.
3. That's it. That's the whole install guide.

Want it playable online? Rename it to `index.html`, push, and enable **GitHub Pages**.

## 🌍 Speaks your language

Hrvatski · English · Deutsch · Español · Français · Italiano · Português (BR) · Polski · Русский · 简体中文

The game picks your browser's language on first launch (English if it isn't on the list), and you can change it any time in **Settings**. Weapon and perk names stay in English. Spotted an awkward translation? Fixes are welcome.

## 🛠️ Under the hood

- Vanilla JavaScript + Canvas 2D
- Procedural dungeons with a minimap
- Grid-based pathfinding so enemies can get around pillars
- All sound effects **synthesized live** with the Web Audio API (zero audio files)
- All graphics drawn in code (zero image files)
- Saves are plain JSON
- UI in **10 languages**, all inside the same file

## 🤖 Made with vibes

Vibe coded for the pure joy of making games.

## 📜 License

[MIT No Attribution (MIT-0)](LICENSE)

Take it. Mod it. Break it. Ship it. Use it for private or commercial projects, even sell your version. **No credit required.** It comes as-is, with no warranty.

---

**How deep can you go?** Post your best floor. 👇
