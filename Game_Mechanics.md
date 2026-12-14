
# Game Mechanics (v2)

2026-11-21 · Mike


## Premise and goals

The player wakes in a pub, assembles a party of up to four (including themselves), and enters a dungeon. The game is a social experiment: how attached does a player become to party members over a single run?

- A typical run is estimated at about 80 minutes (raised from 60). This is an expectation only: no event or difficulty change is triggered by a timer.
- Every decision belongs to the player. NPCs act and react but never choose for the player.
- NPCs are life-like: they make their own decisions, talk to each other, and start conversations with the player.
- Attachment is measured from what players do, such as how they respond to a death, and checked against a short end-of-run survey.


## Run structure

A run is not timed (about 80 minutes is only an estimate) and ends in one of two ways: the character dies, or the player quits.

- Retreat: at any time the player, with or without the party, can head back to the pub to live another day and join or form a new party. Character, wounds, party and certs persist within the run.
- Quit: the player can end the run outright. A quit does not create a ghost.
- Danger scales with depth. Risk escalates the deeper the party goes, not with elapsed time. A pub visit relieves part of the accumulated pressure (healing, rest) but not all of it.
- After a death the game restarts as a new run (see Memory reset).


## The pub

Each pub holds 22 NPCs, plus the Guild Representative Mike V, who is always present and not counted among them. Up to 15 of the 22 can be ghosts (saved player characters). The game master rolls the ghost count at random each time, so at least 7 NPCs are always generated. If the ghost pool is smaller than the roll, generated NPCs fill the gap.

The pub between visits. Each return to the pub is rebuilt from the pool, so NPCs the player passed up are not guaranteed to still be there. There are three exceptions that give a run continuity:

- Survivors stay. NPCs from the player's party who survived the trip keep their seats in the rebuilt pub, keep their relationship scores for the rest of the run, and can be recruited again.
- Mourning. When a party member has died, Mike V announces it on return. NPCs who knew the dead react by trait and relationship, such as grief, a toast, or indifference, using templated pub lines.
- Mike V is always present and is never rebuilt.

- Within a single visit, NPCs recruit each other and can leave with other parties before the player acts, which adds pressure to decide quickly.
- Level of detail: NPCs near the player run full conversation logic; the rest run a cheap background loop.
- Incident risk: a random incident (a fight, a stray spell) can injure or kill. An incident has about a 10% chance on the opening visit and a lower chance on every return visit (values to be tuned). Outcomes depend on the situation and on how the player responds. If a giant wild ogre appears, the player can fight, though not everyone survives, the player included, or run.
- Injury degrades combat performance (accuracy, damage, defense) for the rest of the run.

Pub collapse. If the pub is destroyed or the Guild Representative dies, no party can be formed and all protection is removed. Encounters become guaranteed and harsher: stronger monsters, bosses, or an evil NPC who decides to kill everyone. Collapse can only happen while the player is present, so it always traces back to an incident the player took part in or witnessed. If the Guild Representative dies, spoils can no longer be exchanged for certs either. Collapse is permanent: it lasts until the run ends, and the ruins offer nothing. It is also the final tier of Heat (see Heat and the guaranteed ending).

What can kill Mike V. Severe incidents (a giant ogre, a boss), the Heat last stand, a pub fight that escalates, or the player's own attack. Severe incidents are telegraphed and happen only while the player is present, so the player can intervene.

Attacking Mike V. If the player attacks him, other NPCs present may attack the player and the party, but not all of them join, which gives the party a chance to survive. One roll decides whether the party survives the fight. A second roll decides whether every party member survives or some perish, the player included. The player can survive both rolls. Each NPC present decides whether to defend Mike V based on its Loyalty, Courage and Temper, with a cap so not everyone joins. Roll 1: the chance the party survives is its strength divided by its strength plus the defenders', counting health and wounds. Roll 2: each member's survival depends on their own health and morale, and a narrow win means more casualties. The player has a minimum survival chance of about 15% in both rolls, so surviving both is always possible. Mike V can survive the fight. If he does, the player and party are barred from the pub: it stands but will not serve them (no exchange, no party formation) and loyal NPCs treat them as hostile.


## Pub atmosphere

The pub should feel real-time and alive, and the narrator throws events into it. Events that change the game fire from real changes in the world, never from a clock. Purely cosmetic ambience (chatter, a clinking mug, a toast) runs on a loose real-time rhythm and cannot affect difficulty. Announcements and ambience are written from templates with name slots; the LLM stays reserved for death scenes.

| Event | Trigger | What the player sees |
|---|---|---|
| Party formed | An NPC-led party forms, or the player's does | Mike V announces the members by name |
| Party returns | An NPC party comes back from a sortie | The bell rings; Mike V announces who made it back |
| Party departs | An NPC party leaves | Mike V calls out their departure |
| Arrival or departure | Pub churn | A short narrator line |
| Brewing trouble | High-Temper NPCs with low trust | A tense moment that telegraphs a possible incident |
| Mourning | News of a death | The room quiets; a toast |
| Ghost lore | A ghost with a cause-of-death code | A patron tells that story |
| Rumors | A Heat tier change | Mike V mentions it |

NPC-led parties are a living world. They form off screen and go on simulated sorties. The outcome (return with spoils, return with losses, or never return) is rolled from the party's combined traits and the depth, with no full simulation. A party that never returns removes NPCs from the pub, so churn has real causes.


## Party, classes and leader

A party has up to 4 members including the player. Before leaving the pub the party votes for a leader. Parties are formed and disbanded through the Guild Representative, Mike V. Generated NPCs come from a seeded roster (see Memory reset); ghosts bring their saved traits.

Classes: Knight, Mage, Archer, Swordsman, Monk, Barbarian. Any class can be male or female.

| Class | Role | Line | Strength | Weakness | Special ability |
|---|---|---|---|---|---|
| Knight | Tank | Front | High health and defense, strongest guard and protect | Low damage, slow to flee in heavy armor | Shield Wall: allies take less damage for a few rounds |
| Swordsman | Balanced melee | Front | Reliable damage and a bit of everything | No standout strength | Riposte: counterattacks the next blow against them |
| Barbarian | Heavy hitter | Front | Highest melee damage | Low defense, wounds hurt more | Rage: big damage boost for a few rounds, with a crash afterward |
| Archer | Ranged damage | Back | Steady damage from safety, spots ambushes early | Fragile if reached | Aimed Shot: heavy single-target hit |
| Mage | Burst damage | Back | Area damage that hits every enemy | Lowest health, slow to recover | Arcane Surge: strong area blast |
| Monk | Support and evasion | Mid | Strongest treat action: heals and cures poison, lifts morale, hard to hit | Low damage | Mend: a quick heal or cure for an ally |

- Principles: every class has a clear niche and a clear weakness. No class is required, because parties are random and any mix of four has to work; items let anyone treat, just less well than the Monk. A class is a combat role only and does not set traits.
- Special abilities run on a cooldown and can be used every few rounds.
- Friendly fire: area abilities can hit allies only when a caster panics (low morale). It is rare, dramatic and can trigger party conflict.
- No levels. Power within a run comes only from gear bought with certs, so a run's strength is tied to the economy.
- Archer arrows are unlimited.

The elected leader does three things:

- Calls advance or retreat. If the leader is an NPC, the call is a proposal the party follows. The player can always defect, at a cost in trust with the leader.
- Sets the spoils split. A greedy leader skews it toward themselves.
- Boosts morale. A trusted leader raises party morale and trust.


## Character creation

The player wakes in the pub with no memory, so creation is the awakening.

- Class: chosen at the start of every run. Traits and talent persist across runs.
- Talent: one small innate aptitude (for example a sharp eye, an iron stomach, a silver tongue), chosen freely from the Talents list at creation, and persistent. It is distinct from class abilities, mostly utility and flavor, and does not grow, so there is no power creep.
- Starting traits: the player spreads a fixed pool of points across the six axes, so they must trade off and cannot max every trait. The profile is set once, at first creation. After that only the player's decisions move it, fast in early runs and slower later, so over time ghosts reflect what players do more than what they first chose.
- Name and look: the player picks appearance and gender and types a name. Names are letters only, 3 to 16 characters, and are checked against a blocklist with normalization before other players see them, because ghosts display them. There is no reporting, so the filter is the only check; a moderation model can be added later. The narrator prompt treats a name strictly as data.

How traits are shown. Each trait appears as a labeled slider with a one-line plain description and an example of how it shows up in play, with no numbers. For example, a greedy character pushes deeper for spoils, fights on for loot and resists an even split.

Reputation. NPCs perceive the player's traits and react. A trusting, devoted player is easier to recruit and more likely to win a leader vote; a volatile, greedy one makes NPCs wary. The player's own decisions are never constrained by their traits. Behavior that contradicts the profile has visible social consequences, because the profile keeps adapting to what the player actually does.

First launch. Before character creation the player sees one short notice screen. It explains that a character that dies becomes a ghost other players can recruit, and it offers the research opt-in toggle, which is off by default. Then the player goes straight into character creation.

Tutorial. There is none. The pub teaches itself through Mike V's lines and the narrator's hints, which keeps the amnesia premise. An optional help page is not part of the plan.

First pub visit. A first-time player gets the same pub as everyone, with no gentler roster and no guaranteed ghost. This keeps the data comparable, at the cost that some first parties will go badly.


## Reputation

NPCs read the player's traits when they meet them, then relationships take over. All weights below are tunable starting values.

- First impression: each NPC reads each of the player's six traits with noise of about ±0.3 on the -1 to +1 scale. Chatty NPCs read more accurately. Observed behavior gradually replaces the impression as relationships form.
- Affinity (how much an NPC likes the player) combines universal rules and similarity rules:

| Trait | Rule | Weight | Effect |
|---|---|---|---|
| Temper | Universal | 0.5 | Volatile players are liked less by almost everyone |
| Loyalty | Universal | 0.3 | Devoted players are liked somewhat more |
| Courage | Similarity | 0.4 | NPCs like players whose boldness resembles their own |
| Greed | Similarity | 0.4 | Greedy NPCs favor greedy players, generous ones generous players |
| Sociability | Similarity | 0.3 | Chatty likes chatty, reserved likes reserved |
| Trust | Similarity | 0.2 | Weak, so it does not dominate |

What affinity changes:

- Recruitment: the chance an NPC joins is about 50% plus 40% of affinity, kept between 5% and 95%.
- Leader votes: each NPC votes for the candidate with the best affinity plus a small bonus for what it wants in a leader. Loyal NPCs want a devoted leader, greedy ones a greedy leader, bold ones a bold leader. Ties are broken at random.
- Starting trust: half of affinity plus a small amount from the NPC's own Trust trait.
- Dissent threshold: the ladder's escalation speed uses the NPC's current trust toward the player. Starting trust comes from the first impression, so reputation sets the opening threshold and the player's behavior moves it from there.


## Talents

A talent is one small, persistent edge that touches a system outside raw combat. Effects stay around 10% at most, so no talent is a must-pick. The player chooses one freely from the list at creation. Generated NPCs each get one from their seed. A ghost carries its author's talent, and it helps your party while the ghost is in it. Starter list, with values to be tuned:

| Talent | Effect | System |
|---|---|---|
| Sharp Eye | Spots ambushes and traps earlier, giving the party a warning | Encounters |
| Iron Stomach | Poison and wounds progress more slowly, lengthening the dying window | Delayed death |
| Pathfinder | Fewer encounters on the return trip, and weather hurts less | Return trip |
| Packrat | Carries more loot before being slowed | Greed and fleeing |
| Haggler | A slightly better exchange rate with Mike V | Economy |
| Steady Hands | Treatment at the pub restores more | Injury |
| Calm Presence | Raises party morale a little | Morale |
| Easy to Like | A small boost to recruitment chance | Reputation |
| Thick Skin | Injuries degrade performance a bit less | Injury |
| Treasure Nose | Slightly more spoils from encounters | Economy |

Because choice is free, players may converge on a few talents. Watch pick rates and rebalance.


## NPC model: traits and relationships

Every NPC, generated or ghost, uses the same two layers. Traits are stable and are what a ghost carries. Relationships are per-pair values (trust, affinity, grudges) that change during a run and reset between runs. Each trait is a number from -1 to +1.

| Axis | Low ↔ High | Drives |
|---|---|---|
| Courage | Cautious ↔ Bold | Fight or flee, entering dangerous routes, composure while dying |
| Loyalty | Self-preserving ↔ Devoted | Protecting or abandoning injured allies, going back for the downed |
| Greed | Generous ↔ Greedy | Spoils splitting, push-on pressure, fighting on for a reward, cert spending |
| Temper | Composed ↔ Volatile | Starting fights, escalating conflict, pub incidents |
| Trust | Suspicious ↔ Trusting | How fast trust is extended, grudges, betrayal risk |
| Sociability | Reserved ↔ Chatty | Starting conversations unprompted, talking with other NPCs |

Greed is a reward drive. A greedy NPC argues to keep going when the party wants to retreat, stays in a losing fight while a payoff is at stake, grabs loot first, resists an even split, and will not drop heavy loot to flee.

Greed versus Courage. Courage is how much danger an NPC tolerates, whatever is at stake. Greed is how much danger it accepts for a payoff. A bold NPC fights a losing battle regardless; a greedy one fights only while there is something to win. Rough rule: willingness to continue = Courage's tolerance of the danger + Greed × reward at stake.

Each run adds small random mood variance, so even a ghost is not perfectly predictable.


## NPC decision function

One engine covers every NPC decision. At each decision moment an NPC lists its options, scores each as a weighted sum, and picks one by weighted random: higher scores are likelier but not certain, so NPCs stay in character while still surprising the player. The score uses three kinds of input: the NPC's own traits, the situation (danger, reward at stake, its health and the party's, allies down, weather, depth, Heat tier) and its relationships (trust and affinity toward the leader, the player and whoever is involved). It is all numeric, with no model calls. Weights and the randomness level are tunable starting values.

- Encounter: fight, flee or protect an ally. Fight rises with Courage and with Greed × reward, and falls with danger and low health. Flee rises with danger and low health and falls with Courage. A greedy NPC carrying loot is slowed. Protect rises with Loyalty × an ally in danger × trust in that ally.
- Party debate: push on or retreat. Continue rises with Greed × expected reward and with Courage, and falls with fatigue, wounds and bad weather. The gap between the NPC's preference and the leader's call, multiplied by its stubbornness (Temper, low trust in the leader), feeds the dissent ladder; a big, repeated gap climbs it.
- Loot. An NPC expects a fair share plus extra in proportion to Greed. It accepts a split unless the shortfall exceeds a tolerance set by its Temper and its trust in the leader. It drops loot to flee only when the danger outweighs the loot's worth to it.
- Conversation and reactions. Whether an NPC starts a conversation depends on Sociability, who is nearby and how notable the moment is. It picks a target by affinity. Reactions to a death follow the Death sequence.
- Morale. Each NPC has a separate morale meter. It drains with danger and fallen allies, and at zero the NPC panics and flees whatever its scores say. A trusted leader, victories, rest and buying the party a round restore it.

Choice rule. Each option carries a weight per trait. An option's score is the sum of each trait value times its weight. Scores are turned into probabilities with a softmax at a temperature of 0.5, and the NPC picks by weighted random, so the best option usually wins but not always. Temperature is a tuning value: lower is more predictable, higher is more random. In a first test, a brave and greedy NPC chose to fight about 95% of the time, a timid one fled about 73% of the time, and an average one split evenly.


## NPC conversation

- Everyday talk is templated. Short lines are tagged by situation, trait and mood. The NPC's state picks a line and names are filled in. No LLM cost.
- Important moments use an LLM, with a templated fallback if it is unavailable. These are: deaths, a party member leaving or turning on the player, a boss lure-away sacrifice, and pub collapse.
- Topics: an NPC's mood and the situation (fear before a fight, relief after, complaints when hurt or low on morale), opinions of party members drawn from relationship scores, its own history hinted from its traits and looks (ghosts can hint at how they died), and rumors and tips about the floor ahead.
- Player speech is options only. The player picks from a few choices such as reassure, joke, press, or stay quiet. Each logs a decision and shifts relationships. There is no free text, so there is nothing to filter and no extra cost.
- Still to settle: nothing open in this section. Settled below.

Player options: reassure (raises trust and affinity and lifts morale a little), joke (works better on high-Sociability NPCs and can land badly with high-Temper ones), press or question (gets information and can annoy low-Trust NPCs), and stay quiet (neutral, and logged as a choice).

Rumors: at generation each NPC carries one to three rumors about floors or zones, some true and some false. Ghosts know what they learned before they died. This stays cheap and consistent with seeding.

Frequency: NPCs start conversations between rooms and at rests, not on a timer, and high-Sociability NPCs speak more.


## Ghosts

A ghost is a saved player character that appears in other players' pubs as a recruitable NPC.

- Snapshot on death only. Quitting creates no ghost. Every run ends in death or a quit, so ghosts come only from characters who died.
- Read-only. A ghost's death in someone else's run never changes the original record.
- Never shown to its author. All ghosts made by a player are excluded from that player's pubs.
- Contents: class, appearance, display name, the six trait values and a cause-of-death code (such as poison, ogre, party conflict or pub collapse) that templates turn into pub lore. The display name is typed by the player and must pass a filter before other players see it. No other free text or real identifiers are stored.
- Built from decisions. Each decision the player makes is logged as an event that nudges one or more axes a small amount, using a moving average so late choices do not erase earlier ones. The profile persists across restarts, so a ghost reflects the player's lifetime play. At death the axes are frozen.
- Greed or Courage? A risky choice made with a reward on the table nudges Greed; the same choice with no reward nudges Courage.
- Typical events: retreating at low HP, staying to protect an ally, claiming a larger share of spoils, starting a fight, accepting a recruit quickly, starting conversations.
- Snapshot state: a clean reset (class and traits only, no wounds), and every death becomes a ghost with no minimum number of events, however short the run.
- Generated NPCs use the same schema and are drawn from a seeded roster. Log which kind each NPC is so the experiment can separate them.


## Building the player's profile

Each logged decision pushes one or more traits toward +1 or -1 by a flat strength times a learning rate. The learning rate is high in a player's first runs and decays with experience, so a trait settles near the player's real average behavior. Every logged event has the same strength; strength does not scale with the stakes.

A single decision can move more than one trait, using attribution rules. The existing rule: a risk taken for a reward counts as Greed, and the same risk with no reward counts as Courage.

Learning rate. The rate starts at 0.25 and falls 12% per logged decision until it reaches its floor of 0.02, which happens at about 20 decisions. Each decision moves a trait by the rate times the distance to the target (+1 or -1), so early decisions shape the profile quickly and a veteran's profile moves slowly. The floor means a profile never freezes completely.

| Trait | Pushes up | Pushes down |
|---|---|---|
| Courage | Fights when able to flee, takes a dangerous route, stays at low health | Retreats early at high health, avoids an encounter |
| Loyalty | Goes back for a downed ally, shares healing | Abandons an injured ally, flees and leaves someone |
| Greed | Claims a larger share, pushes on while loaded, fights for loot at bad odds | Splits evenly, drops loot to save an ally |
| Temper | Starts a fight, picks a violent option | De-escalates, walks away from provocation |
| Trust | Accepts a recruit quickly, shares resources | Refuses recruits, confronts an NPC over suspicion |
| Sociability | Starts conversations, buys a round | Skips optional dialogue |


## Injury and sources of death

Death is emergent, not rolled. No single random event kills a player; each leaves residue (wounds, poison, lost trust, spent resources) that compounds until something breaks. Risk escalates with depth.

Four sources of death:

- Combat going sideways.
- Delayed effects, such as wounds that eventually kill or poison.
- Random events, which are individually survivable.
- Party conflict, including party members turning on the player.

An injury degrades accuracy, damage or defense for the rest of the run. A degraded player becomes a combat liability, which lowers party trust and feeds the conflict path.

Dying window. When a delayed effect is fatal, the player knows they are doomed. The party reacts, someone stays, someone leaves, and the player chooses how to spend the time. A ghost's profile captures how the character behaved in this window.

Betrayals are telegraphed with warning signs so the player can intervene or leave.


## Combat

Combat runs in short rounds. Each round every combatant picks an action, then everything resolves together with a line or two of narration.

- Actions: attack, guard, protect an ally, treat, flee, or use the class's special ability. NPCs choose through the decision function; the player chooses only for their own character.
- Requests: the player can ask an NPC to do something. Its trust in the player and its traits decide whether it complies, and it may refuse.
- Positions: front line and back line. Enemies target the front first; ranged attackers can hit from the back.
- Health, wounds and downed: health is the short-term pool and recovers with rest. A wound is lasting damage left by a big hit or by being downed, and it degrades performance for the rest of the run. At 0 health a character is downed, not dead. For a few rounds an ally can rescue them, which leaves a wound. If no one does, they bleed out, which is the dying window. Poison ticks after the fight and kills slowly unless treated.
- Lethality cap: within a combat round, a single round cannot kill a healthy character. This cap does not extend to pub incidents (see The pub), which remain a separate resolution system and can still kill outright in one event — the pub is deliberately not fully safe.
- Other systems: morale drains with danger and fallen allies, weather modifies accuracy, depth and Heat set enemy strength, talents give small edges, and a greedy NPC carrying loot flees more slowly.

Damage model:

- Resolving an attack: each attack first rolls to hit, using the attacker's skill against the target's defense. A hit then deals damage with a small random spread.
- Gear: armor subtracts a flat amount from each hit, and weapons add to damage. Both come in tiers bought with certs, so the effect of a purchase is easy to see and compare, and a Knight's armor matters.
- Wounds persist: health carries over between rooms. Rest rooms and treatment restore some of it and never all of it, so damage compounds over a run and wounds build toward death, as the injury rules already describe.
- Still to settle: class stats, the damage and hit numbers, and how each special ability works in numbers. These are tuning values.

Positions, specials and control:

- Front and back line: melee enemies target the front line while anyone is standing there. The back line is safe until the front falls, or until an enemy flanks or casts. This makes the Knight's job real.
- Special abilities: using a special takes the round's action, and the ability is then unavailable for a few rounds. Each round is a clear choice.
- Player control: the player chooses their own action each round. The player can ask an NPC to do something, and the NPC can refuse. NPCs always choose for themselves.


## Encounters with other parties

On the way to the dungeon and inside it, the party can run into other parties. Some meetings are conversational and some are confrontational.

- Who they are: other parties are built from the same pool as the pub: generated NPCs and ghosts, never live players. A ghost never appears to its author.
- Disposition: each party has a leader, and the leader's traits (Temper, Trust, Greed, Loyalty) set how the meeting opens: friendly, wary or hostile. The player's reputation and the player's recent actions (for example, a previous fight) shift the odds.
- Conversational meetings: trade rumors and warnings about the floor ahead, swap spoils, share a rest, or swap members. Costs nothing but time, and gives the narrator and NPCs something to react to.
- Confrontational meetings: a demand for spoils (a toll), a challenge, or an ambush. Greedy or low-trust leaders are the most likely to turn hostile.
- Resolution: the player decides how to answer (pay, refuse, bargain, flee or fight). Fights use the normal combat rules. NPCs in the player's party have their own opinions through the decision function and the party conflict ladder.
- Consequences: killing another party raises Heat. Losses carry the usual death rules, including the narrator.
- Return trip: meetings are more frequent and more likely to be hostile on the way back, with the existing weather and danger increases.

Decided: other parties are NPCs and ghosts. A hostile party usually demands a toll first, and the player can pay, bargain, flee or fight; a straight ambush is rare. Beating a hostile party earns its spoils but raises Heat.

Frequency: meetings are rare and scale with depth: about one or two per run at shallow depth, more as the party goes deeper. They are events, not background noise.

Talking down: a hostile party can be talked down. The chance depends on their leader's Temper and Trust and on the player's party reputation. Failure can escalate to a fight.

Party reaction: NPCs in the player's party can object to the choice through the decision function and the party conflict ladder. Greedy NPCs may push to fight for the loot, and loyal ones may refuse to pay a toll.


## The dungeon

- Layout: the dungeon is a stack of floors. Each floor is a short chain of rooms generated per run from a seed, with branching choices between rooms. Room types: fight, event, rest, loot, and meeting with another party. Depth is simply the floor number, and it drives danger, as already set out under Heat.
- Zones: four themed zones, each with its own monsters and a boss at the end. Working names: caves, crypt, deep halls, abyss. Names and monster lists are still to write.
- Hunting threat: as Heat rises, random encounters escalate in waves: each Heat stage (Stirring, Hunted, Last stand) swaps in tougher monsters and more of them. There is no named pursuer.
- Still to settle: room mix per floor, monster lists per zone, boss design, and how many floors each zone has.

- Floors: two floors per zone, eight floors in total. Most runs are expected to end well before the last zone.
- Bosses: each zone boss guards the stairs down, and facing it is a choice. The party can fight, bargain, or look for another way past, so risk stays the player's decision. Beating a boss pays well in spoils.
- Still to settle: room mix per floor, monster lists per zone, and how the other ways past a boss work.

- Rooms per floor: five to seven rooms.
- Room mix: fight-heavy with breathers. Starting weights are about 40% fight, 20% event, 15% loot, 15% rest and 10% meeting another party. These are tuning values.
- Choice: at each step the player picks between two doors, each with a hint of the room type (sounds, smells, light). Risk stays the player's decision.
- Room mix is settled. Still open: monster lists per zone and how the other ways past a boss work.

- Monster design: four archetypes are reused across zones: swarm, brute, poisoner and caster. Each zone gives them its own names and looks and adds one signature monster.
- Count: four monster types per zone (one per archetype) plus the zone boss, so twenty monster types in total.
- Monster behavior: simple and fixed per archetype. For example, swarms rush the back line, poisoners target a single member, and casters stay back. Some monsters flee at low health.
- Monster lists are settled in structure. Still open: names, stats and signature monsters per zone, and how the other ways past a boss work.

- Getting past a boss: besides fighting, the one alternative is to lure it away. One member holds or distracts the boss while the rest slip past. The player decides who stays, and an NPC can refuse through the decision function. The member left behind can still flee or survive under the downed and rescue rules, and the choice feeds the death sequence, party conflict and attachment telemetry.

Draft zones and monsters (names are proposals to adjust):

| Zone | Swarm | Brute | Poisoner | Caster | Signature | Boss |
|---|---|---|---|---|---|---|
| 1. Caves | Cave Rats | Moss Brute | Spore Spitter | Glow Shaman | Blind Digger (ambushes from the floor) | The Warren Mother |
| 2. Crypt | Bone Swarm | Grave Knight | Plague Ghoul | Whisperer | Mourning Bride (weakens morale) | The Sexton King |
| 3. Deep halls | Ember Bats | Iron Golem | Salt Spider | Forge Mage | Chain Warden (pins one member in place) | The Hollow Smith |
| 4. Abyss | Void Gnats | Maw Titan | Gloom Serpent | Dread Seer | Mirror Wraith (copies a party member's class) | The Last Hunger |


## Encounter tables and the hazard curve

Danger scales with depth by zone, not by individual floor or room — both floors of a zone share the same monster difficulty, and only names/looks vary between them (see the draft zones table above). The room-type mix itself (40% fight, 20% event, 15% loot, 15% rest, 10% meeting) stays fixed at every depth; only monster strength and pack size scale up. All values below are first guesses to tune in the prototype, in the same spirit as Starting values to tune.

Zone difficulty multiplier. Each zone compounds at a flat rate over the previous one. HP and damage carry most of the escalation, so fights get bloodier and higher-stakes rather than just less likely to land a hit; accuracy and defense scale more mildly to keep hit/miss odds from swinging too hard.

| Zone | HP & damage multiplier | Accuracy & defense multiplier | Monsters per fight encounter |
|---|---|---|---|
| 1. Caves | ×1.00 (baseline) | ×1.00 | 1–2 |
| 2. Crypt | ×1.25 | ×1.08 | 1–3 |
| 3. Deep halls | ×1.56 | ×1.15 | 2–3 |
| 4. Abyss | ×1.95 | ×1.22 | 2–4 |

Base archetype stats (Zone 1 baseline, before the zone multiplier above is applied):

| Archetype | HP | Damage | Accuracy | Defense | Notes |
|---|---|---|---|---|---|
| Swarm | 6 | 2–4 | 65% | 5% | Appears in groups, targets the back line |
| Brute | 18 | 5–8 | 55% | 15% | Targets the front line |
| Poisoner | 10 | 2–3 + poison | 60% | 10% | Targets a single member; poison ticks after the fight |
| Caster | 5 | 6–10 (area) | 60% | 5% | Stays back, area damage |
| Signature | ~1.3× that zone's Brute | ~1.3× that zone's Brute | 55% | 15% | Carries its own unique mechanic per zone (ambush, pin, morale debuff, class-mimic — see the draft zones table) |
| Boss | ~3× that zone's Brute HP | ~2× that zone's Brute damage | 55% | 20% | Unique mechanic, guards the stairs down |

A monster's final stats are the base archetype stats times its zone's multiplier. This compounds to roughly ×1.95 HP/damage and nearly double monster-pack size by the Abyss, which should keep most runs ending well before the last zone, as already noted under The dungeon.


## Party conflict

When an NPC disagrees with the player's call, it escalates up a ladder instead of acting all at once. Fights between party members can end in the death of an NPC or the player.

| Step | What happens | Escalates faster when |
|---|---|---|
| 1. Argue | Dialogue pressure, always available | Chatty, or Greed opposes the choice |
| 2. Lose trust | Trust toward the overruler drops | Suspicious, or repeatedly overruled |
| 3. Stay or go alone | Splits off to keep fighting or looting, may die | Volatile, or Greedy with a reward in sight |
| 4. Leave the party | Quits at the next chance | Trust is low and the party keeps overruling them |
| 5. Fight | Argument, then shoving, then weapons | Volatile, low trust, a grudge |

Loyalty works the other way: a devoted NPC climbs the ladder slowly and may stay despite disagreeing.

Player agency. Fights are telegraphed, and the player can de-escalate, take a side, or walk away at any step, including in fights between two NPCs. Lethal outcomes require escalation; a shove alone should not kill.


## Death sequence

NPC deaths are written to be dramatic, because they drive attachment.

1. Telegraph. A wound, poison or an escalating fight signals danger, with a dying window where relevant.
2. Narrator scene. One LLM call per death, fed the NPC's traits, the cause and a short log of moments shared with the player (for example, "saved you from the poison" or "argued over the split"). A templated fallback covers a hit budget cap.
3. NPC reactions. Each NPC reacts according to its own traits and its bond with the dead. Loyal NPCs grieve or turn on the killer, greedy ones loot the body, bold ones push on, chatty ones talk about it, suspicious ones distrust whoever was nearby. A cap limits how many deaths one event can chain into.
4. Player reaction. The player chooses an in-game response, such as mourn, say a few words, bury, or loot. Each has consequences: looting pleases greedy NPCs and angers loyal ones, and a burial costs time in dangerous weather.

Attachment is measured from logged choices, checked against an end-of-run survey (see Attachment telemetry). The choices include how the player reacts to deaths, whether they follow an NPC who goes alone, and whether they risk themselves for one.

A ghost who dies in a run is narrated like any NPC, but the original record is unchanged.

The player's own death. The player's death gets the same narrator scene (the dying window, the party's reactions, the cause), followed by a short epilogue on who was with them and how they reacted. The player is then told that their character becomes a ghost other players may recruit. They are also told this at first launch.


## Economy: spoils and certs

The currency is certs. Players exchange spoils (monster parts and treasure) for certs with the Guild Representative, Mike V, back at the pub. Mike V is a special persistent NPC, not a ghost: he runs the spoils exchange and forms and disbands parties. Certs are lost on death.

Candidate things to buy (a menu to tune, not yet fixed):

| Category | Examples |
|---|---|
| Survival | Treatment for wounds and poison, potions, antidotes, rations, torches, weapons and armor in modest tiers |
| Return trip | Teleport scroll, guide or mount that reduces return encounters, camp supplies, weather gear |
| People | Recruitment fee or retainer, a round for the party (morale and trust), gifts to a specific NPC |
| Information | Rumors from Mike V, ghost lore, map fragments and shortcuts |
| Legacy | Memorial plaque or preset epitaph in the pub |
| Gambling | Dice with Mike V or other patrons |

Design rule: prices should force trade-offs between power (healing a wound) and people (buying the party a round). If a player can afford everything after one trip, none of the choices matter.

Spoils and shop decisions:

- What drops: monster parts drop from monsters by archetype and zone. Treasure comes from loot rooms and bosses.
- Value: tiered by zone. Common parts are worth little, and deeper zones are worth more. Each signature monster and each boss drops a rare item. Value rises with risk.
- What certs buy: weapons and armor (the main way to grow, since there are no levels, tiered and with options per class), consumables (bandages, antidotes, torches, morale items), and party perks (rumors from Mike V, recruiting help). Ghost insurance is not offered, so certs are still lost on death.
- Still to settle: the spoils table, price tiers and the gear tiers.


## Exploration, weather and the return trip

After leaving the pub, the player makes every decision as the party explores. Encounters along the way are randomized.

- Return trip: while heading back to the pub, with or without the party, random encounters are increased. Danger scales with depth, so going deeper means stronger encounters and a longer, more dangerous way home, which is the cost of pushing on.
- Weather and time of day: rain, snow, day and night can occur. They act as modifiers on the encounter table (visibility, accuracy, stamina, trust) and make encounters more dramatic and dangerous. Implementation stays cheap: modifiers, not new systems.
- NPCs act and react but never choose for the player.


## Heat and the guaranteed ending

Every run must end in the player's destruction, and no timer causes it. Instead a hidden counter called Heat measures how much the dungeon has noticed the player.

- Sources: Heat rises with player decisions: encounters fought, spoils sold, sorties made, pub visits, and every other decision, including conversations in the pub. There is no safe place to stall.
- Relief: Heat can fall slowly while the player rests in the pub, but each action adds more than the decay removes, so the net trend is always upward.
- Cautious play adds Heat slowly per action, so it lasts longer, but it cannot last forever.
- Thresholds trigger forced events, each telegraphed through rumors from Mike V and narration:
  1. Stirring: tougher patrols.
  2. Hunted: a named threat, such as a boss or an evil NPC, starts tracking the party.
  3. Last stand: the threat strikes the pub while the player is there; if the player is away, it waits until they arrive. This is the pub collapse state.

- Idle sessions are handled by an idle timeout on the session (infrastructure), not by a game rule.


## Memory reset and familiarity echo

When the player dies, a new run starts and the player's in-fiction memory pseudo-resets: they do not remember what happened before. Certs, wounds, parties and relationships are all lost.

On every restart, the memory of all NPCs and the player is wiped, but traits and talent remain. Because looks and behavior carry over, the narrator can remark that someone seems familiar, as if you had met before but cannot remember when or how. This is conversational flavor only. It must never affect the interaction or steer the player's decisions.

What persists: the player's traits and talent carry into every new run, while memories, certs, wounds, parties and relationships do not. Because ghosts are frozen from this profile, a ghost reflects its author's lifetime play. The profile moves fast in a player's first runs and more slowly as events accumulate. Generated NPCs come from a seeded roster: a seed always produces the same looks, class and traits, so "random each run" means which seeds appear, plus small mood variance. The pub leans lightly toward NPCs the player has met before, so familiarity hints happen often enough to matter. The lean is flavor only.


## Attachment telemetry

The experiment measures attachment mainly from behavior and checks it against an end-of-run survey. These signals are logged:

- Costly sacrifice: going back for a downed NPC, spending health, loot or certs on one, protecting one in a fight.
- Response to death: the reaction the player chooses (mourn, bury, loot) and their behavior afterward.
- Following a dissenter: whether the player goes with an NPC who splits off alone.
- Time and engagement: optional conversations started and time spent talking to a specific NPC.

Proposed experiment conditions to log beside them, so runs can be compared: the pub's ghost count, whether each NPC was a ghost or generated, NPC traits, whether the narrator gave a familiarity hint, and the Heat tier at the time.

Consent: players opt in at first launch, alongside the ghost notice. Without opt-in, nothing is recorded.

Also logged: party loyalty, meaning re-forming the same party after a retreat or re-recruiting an NPC the player lost. Return behavior (starting a new run after a death) is not logged.

Format and retention: events are JSON lines carrying a pseudonymous player ID, run ID, decision tick, event type, the NPC's ID and kind (ghost or generated), and the experiment conditions. Raw logs are kept 180 days, then reduced to aggregates only.


## End-of-run survey

At the end of every run (a death or a quit, not a retreat to the pub), after the death scene and epilogue, the player is offered a short survey. It is skippable and the same form every run.

1. Enjoyment: a 1 to 5 rating of how much they enjoyed the run.
2. Attachment: whether they felt attached to anyone, who, and how strongly. The list shows every NPC they met this run (party members and others they talked to, including Mike V), plus "no one."
3. Why: reasons picked from a list tied to game events (for example saved me, died, funny, reminded me of someone, disagreed with me), plus optional free text.
4. Open feedback: optional free text about the run.

Free text is private to the designers, is never shown to other players, and is never given to the narrator. Answers are stored only for players who opted in to research. Survey answers are compared with the logged behavior to check that the behavioral signals really measure attachment. An identical form every run risks survey fatigue, so watch skip rates.


## Deployment and cost

The target platform is AWS at near-zero to zero cost. The design choices below support that; the specific services are a proposal, not a decision.

- Ghost records are tiny: class, appearance, display name, six numbers and a cause code. A player's persistent profile is similarly small, and generated NPCs need no storage because a seed regenerates them. Storage and reads stay negligible.
- Trait-driven NPC logic is deterministic and numeric, so it needs no model calls.
- LLM spend is limited to death narration (a few calls per run), under a hard per-run budget with a templated fallback. Model calls are pay-per-use, so this cap is what protects the cost target.
- Level-of-detail simulation keeps 22 NPCs affordable: only NPCs near the player run full logic.
- Likely stack (to confirm): a static client, serverless functions and an on-demand database, all within free-tier limits at low traffic.


## Starting values to tune

Every number below is a first guess to be tuned in the prototype. Heat's per-action rates and tier thresholds are kept as-is for now (not adjusted from napkin math) — the first prototype validation step is to log the Heat value at the end of each test run and check whether most runs reach Last Stand near the ~80 minute target before touching these numbers.

| Item | Starting value |
|---|---|
| Pub incident chance | 10% on the opening visit, 4% on return visits |
| Starting point budget | Total of the six trait values (ignoring sign) up to 3.0 |
| Heat per action | +1 per decision, +5 per encounter, +10 per sortie, +3 per spoils sale, +5 per pub visit |
| Heat decay | -0.5 per decision while in the pub, so a pub decision still nets +0.5 |
| Heat tiers | Stirring at 200, Hunted at 450, Last stand at 800 |
| Learning rate | 0.25 on the first event, falling toward a floor of 0.02 as events accumulate |
| Gaming guard | A repeated identical event counts at 50%, then 25%, within 20 decisions |
| Selection randomness | Moderate: the top choice wins most of the time but not always |
| Mike V defenders | At most 60% of the NPCs present join to defend him |
| Player survival floor | About 15% in each Mike V roll |


## Open questions and next stages

All prior open questions are resolved and documented in the sections above, except the two numeric-tuning items captured in Next stages below — those are settled in structure/approach but not yet in their actual numbers.

Next stages:

1. Decision function: structure is drafted (see NPC decision function). Still to tune in the prototype: the factor weights, the randomness level, and the morale drain and recovery rates.
2. Done: event weights for building a human player's trait profile (see Building the player's profile).
3. Done: encounter tables and the depth-based hazard curve (see Encounter tables and the hazard curve).
4. Done: the attachment telemetry to log (see Attachment telemetry).
