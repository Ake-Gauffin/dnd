# D&D Character Tracker

A free, mobile-friendly character tracker for **Dungeons & Dragons 5e** (2024 rules).
Live at **https://dnd.akegauffin.com**

No account, no server – everything runs in your browser. You bring your character as a file and take it with you when you're done.

---

## Getting started

When you open the page you'll see the welcome screen. Pick one:

- **Load character from file (.json)** – a character you saved earlier with this app.
- **Import a PDF from D&D Beyond** – on D&D Beyond, open your character → *Export to PDF* → choose that file here.
  The app reads name, class, level, HP, AC, stats, skills, spells, spell slots, features, weapons and per-rest resources.

> **Remember to save before you leave!**
> Open **Characters** → **Save [name] as a file**. Next session, just load that file again and you're exactly where you left off – on any device.

---

## Using the app

### Status
- **Hit points** – type a number (or tap 1 / 5 / 10) and press **Damage**, **Heal** or **Temp HP**. Damage hits Temp HP first.
- **Spell slots, abilities, hit dice** – tap a circle to mark it used, tap again to undo.
- **Sorcery Points** – use − / +, or **Create slot** to turn points into a spell slot.
- **Short rest** – roll hit dice to heal (Sorcerous Restoration is offered if you have it).
- **Long rest** – restores HP, slots, resources and hit dice.
- **Undo** – reverts your last change.

### Combat
- **Roll initiative** starts combat, **Next round** advances the round and resets Action / Bonus action / Reaction.
- **Effects** count down each round. Concentration spells are added automatically when cast.
- **Conditions** – toggle Blinded, Poisoned, Prone etc. The rules text is shown for each one. Exhaustion is tracked by level.
- **Roll death save** handles nat 20 and nat 1 for you.

### Dice
- d2 – d100, with **Advantage / Disadvantage** for d20.
- **Attacks** – *Hit* rolls to-hit, *Damage* rolls damage (a natural 20 doubles the dice on the next damage roll).
- Tap any ability or skill under **Stats** to roll it.

### Spells
- Tap a spell to see details. **Cast** uses a slot of that level (or higher) and rolls damage automatically.
- **Add spell** at the bottom of the list for anything new you learn.

### Level up
Press **Level up** in the top bar. The app adapts to your class and shows what changes before you confirm:
HP (average or roll), proficiency bonus, spell slots, class resources, new features, and Ability Score Improvements / feats.
Made a mistake? **Characters → Undo last level up**.

### Inventory & notes
Track items, coins (CP – PP) and free-form notes for NPCs, quests and loot.

### Characters menu
- **Save as a file** / **Load from file** / **Import PDF**
- **Color theme** – automatic by class, or pick your own
- **Add picture** – tap the portrait to use your own image
- **Close character** – back to the welcome screen
- **Forget** – remove a character from this device

### Language
Tap **EN / SV** in the top bar to switch between English and Swedish.

---

## Good to know

- Data is stored in your browser while you use it. Clearing browser data removes it, so **always keep your saved .json file**.
- The character file contains everything: stats, HP, slots, spells, level ups, inventory, notes, picture and theme. You can share it with your DM or a friend.
- AC is not recalculated automatically when you level up or raise DEX.
- Imported features show their names; full rules text is in the Player's Handbook / D&D Beyond.
- Animations turn off automatically if your device has *Reduce motion* enabled.

---

## Hosting (for the site owner)

This is a single static `index.html` served by GitHub Pages.

```bash
git add index.html README.md
git commit -m "Update tracker"
git push
```

- `CNAME` contains `dnd.akegauffin.com`.
- DNS (Porkbun): `CNAME` record, host `dnd` → `ake-gauffin.github.io`.
- GitHub → Settings → Pages: branch `main`, folder `/ (root)`, **Enforce HTTPS** on.
