# UI Design Prompt

Prompt for feeding into a design AI tool, based on the mechanics and decisions documented in `Game Mechanics.md` and `Decisions.md`.

---

Design the UI for **a text-based dungeon crawler RPG web app**, playable in ~1 hour per session. The core premise: the player wakes up in a tavern and must recruit (or be recruited into) a party of up to 4 adventurers before voting for a party leader and heading into a dungeon. The game is also a social-experiment study of how attached players get to randomly-generated NPC party members, who can die, get injured, and carry faint "familiarity" traces across playthroughs after the player dies and restarts.

**Visual direction:** Dark fantasy, moody, atmospheric — torchlit tavern interiors, muted earth tones (deep browns, iron grays, dim amber firelight) against near-black backgrounds. The tone should feel a little grim and tense, reflecting permadeath and injury mechanics, not cartoonish or whimsical. Typography should stay highly legible against the dark palette — don't sacrifice readability for mood.

**Platform:** Fully responsive — must work well at both desktop width and mobile/phone width (~400px).

**Screens to design:**
1. **Login / Sign-up** — email + password fields, a "verify your email" state, and an SSO button for Google (the current build scope; design the layout so Login with Amazon, Facebook, and GitHub/Discord can slot in as additional buttons later without a redesign).
2. **Tavern / Party Formation** — class selection (Knight, Mage, Archer, Swordsman, Monk, Barbarian — each can be male or female), a roster of recruitable NPCs with randomly generated personalities, a party panel showing up to 4 members, and a leader-voting interface before departure.
3. **Dungeon / Main Game Screen** — a scrolling narrative text log (player actions, NPC dialogue with each other and with the player, encounter descriptions), a decision/choice input area for the player's actions, and a persistent party sidebar showing each member's class icon, HP bar, injury status, and current leader indicator.
4. **Party Member Card (component)** — needs states for: healthy, injured (visibly degraded, affecting combat), dead, and "familiar" (a subtle visual cue — not a full recognition — when the player re-encounters an NPC from a prior run).
5. **Death / Restart Screen** — signals the run has ended, memory is pseudo-resetting, but hints that faint familiarity may carry forward.
6. **End-of-run Summary** — a lightweight results screen (party outcome, key decisions made).

**Deliverables:** A component style guide (color palette, typography scale, iconography direction for the 6 classes and their male/female variants), plus mockups of each screen above in both desktop and mobile widths.
