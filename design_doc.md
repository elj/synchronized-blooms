# Synchronized Blooms — Design Doc

**Status:** Early. Core loop defined; ready for a first prototype. Much of the surrounding design is still open.
**Last updated:** 2026-08-11 (rev 20)

**How to read this doc:**

- **§0 is the current ruleset** — everything settled, stated once, in build order. Read this to implement.
- **§1 onward is the reasoning** — the discussion, alternatives, and open questions behind each rule.
- Empty sections are intentional; they mark territory not yet explored.

Conventions:

- `?` — an open question, sitting in the section it belongs to
- 🅿 — **parked**: deliberately set aside for possible future complexity, not part of the current design
- ⚠ — a flagged tension or unresolved conflict between decisions

---

# §0. Current Ruleset (v0)

*Everything below is settled. Placeholder values are marked. This section is the spec — the rest of the doc explains why.*

## 0.1 Time

- Turn-based. **One day = one turn.**
- The player ends the day manually, when finished acting.
- **Ending the day is a commit point** — it cannot be undone.
- **Nothing progresses during a day.** All growth, bloom, and decline resolve at end of day.

## 0.2 Locations

A plant occupies exactly **one location** at a time.

| Location | Available | Capacity | Effect on schedule |
|---|---|---|---|
| **Nursery pot** | From the start | **1** at the start, expandable | None |
| **Display location** | From the start | Set by the pattern | None |
| **Hothouse slot** | Unlockable | TBD | Accelerates |
| **Cold house slot** | Unlockable | TBD | Decelerates |

- Hothouse and cold house are **mutually exclusive** — one location, not two states.
- **Moving a plant out of the nursery frees its pot.** The nursery is a throughput limit, not a cap on total plants.
- **Only plants in a display location are scored.**

## 0.3 Plant lifecycle

```
seed → [nursery pot] → sprouted → (movable) → blooming → declining
```

- **Seeds may only be planted in the nursery.** Never directly into the display.
- **A newly planted seed must be watered on the day it is planted.** Planting does not water it. An unwatered seed makes no progress on its first day.
- A plant **cannot be moved until it has sprouted** *(placeholder gate stage)*.
- Once sprouted, a plant may be moved to any location — including the display, **before it blooms**.
- Movement is **bidirectional**; plants can be moved back out of the display.

## 0.4 Plant attributes

Per flower species:

- Days to sprout
- Days to bloom *(the blooming schedule)*
- Baseline bloom duration *(the de-blooming schedule)*
- Watering interval

## 0.5 The two schedules

Sequential, not parallel. The de-blooming schedule **does not start until the plant blooms.**

| Phase | Watered on cadence | Watering missed |
|---|---|---|
| **Pre-bloom** | Normal progress toward bloom | Decelerates — bloom arrives later |
| **In bloom** | Blooms for its full baseline duration | Accelerates — bloom ends sooner |

Baseline bloom duration is **earned by correct watering, not guaranteed.**

**The cadence starts at planting, not at sprouting.** Planting is a dry action; the first watering is a separate one. This means every planting day carries at least two actions per seed, and a seed left unwatered on day one is already behind.

## 0.6 Player actions (unlimited per day)

1. **Plant a seed** — nursery only.
2. **Water a plant** — once per day, free, unlimited.
3. **Fertilize a plant** — once per day, consumes a limited resource.
4. **Move a plant** — between locations, once sprouted.

**There is no action budget.** The day is a staging phase: arrange plants into positions and states, then commit.

## 0.7 States

- **Placement states** (hothouse / cold house) — derived from location, mutually exclusive.
- **Applied states** (watered / fertilized) — set on the plant, **once per day each**.
- **States stack additively** *(starting simplification)*.
- Levers cannot be spammed: a state is either set at end of day or it isn't. Repeat actions are no-ops.

| | Availability | Role |
|---|---|---|
| **Watering** | Free, unlimited | **Maintains** the schedule |
| **Fertilizer** | Limited resource | **Accelerates** the schedule |

**Plants require watering in every location, including the display.**

## 0.8 The challenge

- **The unit of play is a challenge**, spanning multiple days.
- A challenge is **always active** — there are no free-growing days.
- Each challenge provides a **display plot**: a paint-by-numbers area with a fixed number of locations.
- The plot **shows what is expected at each location** from the start. Specificity varies — a named species, or something looser like a colour.
- Patterns call for **specimens, not species** — the same type may be required in many locations.

### No dead days

**Every day of a challenge must offer the player a decision.** A day whose only available actions are watering and "end day" is a dead day — a design failure, not a rest beat.

**Watering does not count.** It is upkeep, not a decision: the correct play is always to water whatever is thirsty. The decisions are **planting, moving, and fertilizing**. A day is live only if at least one of those is both available and *useful* — a planting the pattern still needs and that can still bloom in time, a move into a slot the plant belongs in, a fertilizing that rescues a plant which is actually behind.

- Species timings and challenge length are **tuned together** so that plantings, moves, and waterings land on different days.
- A challenge is **too long** if the back half is only waiting. If the pattern is fully staged before the target day, the challenge should have been shorter.
- **The first challenge runs 6–7 days.** Short enough that every day is loaded, long enough to stagger three plantings.
- ⚠ This constrains species design: bloom schedules must be short enough that a plant's whole life is a handful of days. Long-schedule species need a *longer pattern to fill*, not just more days.

## 0.9 Scoring

Measured against the target pattern on the target day.

| Condition | Result |
|---|---|
| Every location filled, correct plant, all blooming on the target day | Top score |
| Location empty | Deduction |
| Plant in the wrong location | Deduction |
| Plant in the correct location but not blooming | Deduction |

- **There is no failure state.** A bad run scores lower.
- Some challenges may carry a score minimum or star rating.

## 0.10 Progression

- Points earned by passing challenges.
- **Confirmed sinks:** seeds, nursery pots, hothouse unlock, cold house unlock.

## 0.11 Explicitly out of scope for v0

- Propagation by cuttings (🅿 parked, §4)
- Light exposure as a modifier
- Decorative items, tiered plots, floral clocks
- Player-authored displays and sharing
- Indoor/outdoor climates
- Narrative framing

---

# Reasoning & Open Questions

## 1. Concept

A video game about **synchronized blooming**: the gardening practice of planting different flowers at different times and shepherding them along so they all bloom simultaneously, forming displays — decorative flower beds, pictures, letters.

**Origin:** Emerged from research for the Conservatory project, into behind-the-scenes work at parks and conservatories, specifically in the 1930s. Synchronized blooming was more fashionable then. That project is finished; this is a completely separate effort with no shared world or continuity.

- `?` What is the one-sentence pitch?
- `?` What genre shelf does this sit on (management sim, puzzle, cozy/decorating, something else)?
- `?` What is the player fantasy — being a skilled craftsperson, an artist, a planner, a caretaker?

## 2. Setting & Narrative

All synchronized blooming activity should fit into a narrative. There should be a reason beyond prettiness to make these displays.

Candidate framings raised so far:

- Displays for people in your community
- Attracting visitors to a run-down conservatory
- Creating magic in the world

- `?` Which framing, or something else?
- `?` Is the setting historical (1930s), historical-adjacent, or unmoored from period?
- `?` Is there a player character? Named NPCs? A community that reacts?
- `?` How much narrative delivery is there, and in what form?
- `?` Research material exists (`history_of_synchronized_blooming.md`, `synchronized_blooming_summary.md`). How much real history should surface, and in what form?

## 3. Time & Turn Structure

*Rules: §0.1, §0.6*

**The unit of a play session is a challenge**, made up of multiple days. One day is one turn, ended manually by the player. This deliberately avoids real-time clocks and midnight edge cases.

**Nothing progresses within a day.** This makes the day a **staging phase**: the player arranges plants into positions and states, then commits. Actions within a day are freely reversible precisely because nothing has happened yet — and irreversible the moment the day ends.

**No action budget.** Because nothing progresses mid-day, the constraint is on *what state the world is in when the day ends*, not on how many things the player touches.

- `?` Is there a confirmation step, given that end-of-day is irreversible?
- `?` Does the player see a projection of what end-of-day will do before committing?
- `?` Is there challenge-level restart/replay, even though there's no day-level undo?
- `?` Does a new challenge begin immediately when one ends? Do plants or seeds carry across the boundary?
- `?` No warm-up period means the first turn is already consequential. Is there a tutorial challenge, or does the first real challenge teach by being forgiving?

## 4. Plants & Growing Systems

*Rules: §0.3, §0.4, §0.5*

### Flower design

Made-up flowers, possibly inspired by real ones — chosen over real flowers for more room for creativity and discovery.

- `?` How many flower types at launch? At the start of the game?
- `?` What attributes define a flower beyond the four in §0.4?
- `?` Is there variation/randomness within a type, or is every specimen identical?
- `?` "Discovery" was named as a benefit of fictional flowers — discovered how? By whom, the player or the character?

### Growth stages

A plant passes through named stages: **seed → sprouted → … → blooming → declining.** "Sprouted" gates movement; "blooming" gates scoring.

- `?` What stages exist between sprouted and blooming — bud, or nothing?
- `?` Is sprouting a fixed number of days, or per-species?
- `?` Do the schedule levers affect time-to-sprout, or only time-to-bloom?
- `?` Is stage visually legible at a glance, so the player can read the nursery without inspecting each plant?

### The two schedules

Each plant runs a **blooming schedule** (progress toward and into bloom) and a **de-blooming schedule** (progress out of bloom). They run sequentially — de-blooming does not begin until the plant blooms.

**This makes watering mean opposite things at different times.** Neglecting a pre-bloom plant delays it. Neglecting a blooming plant cuts the display short. Same action, different phase, different consequence — the player has to know which phase each plant is in.

- `?` **Pre-bloom neglect looks free.** Since de-blooming hasn't started, skipping water before bloom costs nothing but time — the exact thing the player often wants. Does that make withheld water strictly better than the cold house, which costs space and money? If so, the cold house needs a reason to exist.
- `?` Is the pre-bloom delay recoverable — does resuming the correct cadence restore normal progress, or is there lasting damage?
- `?` Is the in-bloom penalty proportional (one missed day = one lost bloom day) or punitive?
- `?` Can bloom duration be *extended* beyond baseline by any means, or is baseline the ceiling?
- `?` Does the player see remaining bloom days, or must they track it?

### Knowledge & notes

The player starts with "some notes about the flower blooming time perhaps."

- `?` Is bloom timing known up front, or learned through play?
- `?` Is there an in-game notebook/almanac that fills in as you observe?
- `?` If timings are hidden, is the uncertainty the core puzzle, or an early-game phase you graduate from?
- `?` If display instructions are colour-based, does flower knowledge become a resource — knowing which species can fill which slot?

### Propagation — 🅿 parked

**Out of scope. Plants are grown from seeds.** Tagged as a possibility for future complexity.

Real nurseries grow plants from cuttings as well as seeds: multiple cuttings taken from a mature plant, placed in a special rooting mixture. One plant can provide multiple cuttings; growing them requires special conditions.

Worth keeping on the list because patterns call for **multiple copies of the same type** — a system that turns one mature plant into several of the same species maps neatly onto the core problem. If the game later needs another supply lever, this is the obvious candidate.

### Growth modifiers

- Hothouse — accelerates *(unlockable)*
- Cold house — decelerates *(unlockable)*
- Fertilizer — accelerates, limited resource
- 🅿 Light exposure — raised in the original notes, not yet designed

> **Balance model finding — the levers swing further than the plants live.** Days from planting to first bloom under each combination:
>
> | Species | Cold house | Normal | Hothouse | Hothouse + fertilizer | Swing |
> |---|---|---|---|---|---|
> | Ember Pink | 8d | 4d | 2d | 2d | 6 days |
> | Gold Vesper | 10d | 5d | 3d | 2d | 8 days |
> | Slow Violet | 12d | 6d | 3d | 2d | **10 days** |
>
> ⚠ **Slow Violet's whole natural life to bloom is 6 days, and the levers move it by 10.** Fully stacked, all three species converge on 2 days — the palette's differences are erased. If the player can access these freely, timing stops being a puzzle and becomes a slider.
>
> **The limit cannot come from the arithmetic; it has to come from scarcity** — fertilizer charges and hot/cold slot counts. That makes slot capacity a balance-critical number rather than a convenience.

- `?` Given the swing, should hothouse and fertilizer stack at all, or should they be alternatives?
- `?` Are modifiers binary or continuous dials?
- `?` Do they carry risk or cost, or are they strictly beneficial?
- `?` How much control does the player ultimately get over timing? Too much control removes the puzzle.
- `?` Is fertilizer available from the start, or also an unlock? If locked, the opening game has **no acceleration tools at all** — timing would be set entirely by choosing what to plant and when.
- `?` Does additive stacking let the player trivially max out timing by combining every lever? If so, the limit has to come from resource constraints rather than the math.
- `?` What's the practical ceiling — how many days can a plant be shifted by stacking everything?

## 5. Watering

*Rules: §0.5, §0.7*

Watering is **cadence-based maintenance**, not acceleration. A watering lasts several days; the correct interval varies by species. Watered off-cadence, it doesn't help — whether it actively hurts is undecided.

The distinction from fertilizer is **cost and magnitude**: watering is free, unlimited, and merely preserves normal progress; fertilizer is scarce and actively accelerates.

> **⚠ Open design tension — does watering earn its place?**
>
> Watering is not necessarily fun. In games with a lot of plants it can become a real grind. At scale — say 50+ plants — the player probably doesn't want to spend their time on something boring.
>
> **The cadence design cuts both ways.** Per-plant intervals make watering more interesting per-plant and more tedious per-garden.
>
> **The two-schedule model helps.** Skipping water is a real trade-off rather than pure neglect, so watering is a decision, not just an obligation.
>
> **But sequencing weakens that.** With de-blooming starting only at bloom, pre-bloom watering has no trade-off attached — it's just delay-or-don't. The interesting tension lives almost entirely in the in-bloom phase, a smaller slice of each plant's life.
>
> **And the scaling problem is untouched.** It's still one decision per plant per day, growing linearly with garden size. A good decision made 50 times is still 50 clicks. Worse, **progression amplifies it**: more pots means more plants means more upkeep, so the reward for succeeding is more chores.
>
> **The live question is less "should watering exist" and more "how does it survive contact with scale."** This is the most likely thing for a prototype to answer.

**Planting does not water.** A new seed starts dry and must be watered the day it goes in. This is partly realism and partly pacing: it makes planting a two-step act, puts a floor under how much there is to do on a planting day, and creates an early mistake that is cheap to make and easy to learn from.

> **Prototype finding (rev 20 prototype, 6-slot pattern, 18-day challenge):** watering was **~85% of all player actions at every plant count tested** — 6, 12, 24 and 48 plants alike. The scaling worry in the box above is real but it is not the whole problem: watering already dominates interaction at *six* plants. Whatever else watering is, it is currently the game's primary verb by volume.

- `?` Does watering stay fully manual, get partly abstracted, or get bounded by keeping plant counts low?
- `?` If watering is 85% of actions, is it carrying 85% of the interest? If not, what should the other verbs be doing more of?

> **⚠ Short schedules make a single missed watering catastrophic.**
>
> Tightening species to fit a short challenge had a side effect. With bloom durations of 2–3 days, a perfect run scored 60/60 but the *same plan* with each seed left unwatered on its planting day scored **−22/60**. One missed day shifts a plant one day late, and with a bloom window that narrow, one day late means it misses the target entirely.
>
> **Bloom duration is the forgiveness dial.** Lengthening durations to 5–7 days took the same mistake from −22/60 to **15/60** — still a heavy loss, no longer a wipeout. Duration is doing double duty: it is both how long a display lasts and how much slack a planting day has, and the second job is the one that decides whether the game is punishing.

- `?` Is the day-one watering meant to be a real trap, or a tutorialised one the game reminds you about?
- `?` Should bloom durations be *longer* relative to challenge length, so a one-day slip costs points rather than everything?
- `?` Is there a recovery lever — is this what fertilizer is for, buying back a lost day?
- `?` Is there a plant count at which this design is clearly fine? Clearly not fine? Finding the break point may be more useful than solving it in the abstract.
- `?` Does off-cadence watering hurt, or is it merely neutral? Neutral means the safe play is still to water everything constantly.
- `?` Is watering interval shown up front or learned?
- `?` Does the same cadence logic apply to fertilizer, or is fertilizer strictly one-shot?
- `?` Does the concern generalize to any per-plant daily action, fertilizer included?

## 6. Space & Movement

*Rules: §0.2, §0.3*

The nursery and the display plot are distinct locations with separate capacities. Nursery capacity limits what can be **in progress**; display capacity is set by the challenge's pattern.

**Moving a plant out of the nursery frees its pot**, which makes the nursery a **pipeline rather than a cap**. The player grows 4, moves them on, grows 4 more. Total plants in play is the sum of all location capacities — so the game is about **throughput and staggering**, not a hard ceiling on garden size.

**The sprouting gate creates the real throughput limit.** Every plant occupies a pot for its first several days, so pot capacity is properly measured in **pot-days**, not plants. A species that takes two days to sprout costs twice the nursery time of one that takes a day, regardless of how long either takes to bloom.

**The game starts with a single pot.** The opening pipeline is strictly serial: plant, wait for it to sprout, move it out, plant the next. Nothing can be parallelised, so the whole opening puzzle is the *order* of plantings and how far ahead each one has to start.

> **Balance model finding — pot-days set the challenge length, not flower speed.** A 6-slot pattern of 2 Violet + 2 Vesper + 2 Ember costs 8 pot-days.
>
> | Pots | Earliest solvable target day | Valid planting plans at that day |
> |---|---|---|
> | 1 | d12 | 9 |
> | 2 | d8 | 3 |
> | 3 | d7 | **1** |
> | 4 | d7 | 10 |
>
> The flowers did not change. This makes the first pot purchase the most legible upgrade in the game — the same display, four days sooner.
>
> **But pots stop helping at d7**, a floor set by the slowest flower in the pattern (Slow Violet, 6 days seed-to-bloom). No amount of nursery space makes a plant arrive sooner than its own schedule. Past that floor the only lever is the hothouse — which is a clean argument for what the hothouse unlock is *for*, and for why it should arrive after the player has already bought pots and hit the wall.
>
> Note also that the number of valid plans is **not** monotonic in pots: 1 pot has 9 solutions, 2 pots has 3, and 3 pots at d7 has exactly **one**. Squeezing a challenge to its minimum length collapses the solution space to a single forced line. **Challenge length, not plot size, is what controls whether a puzzle has one answer or many.**

### Seen vs. adjusted

Because the display plot is itself a location, **a plant on display cannot be in the hothouse or cold house.** Being seen and being adjusted are mutually exclusive; time on display is time not spent being pushed or held back. Movement is reversible, but the plant is absent from the display while it's being adjusted.

> **⚠ Is there ever a reason *not* to move a plant to the display as soon as it sprouts?**
>
> Early game: apparently not. It frees a pot, costs nothing, and the plant matures identically on display. Watering applies either way, so that's not a differentiator.
>
> Later game the choice becomes real — moving early surrenders schedule control. **The seen-vs-adjusted tension only bites once the hothouse and cold house exist.**
>
> Worth checking in prototype whether the early game is missing a reason to hesitate, or whether that simplicity is correct for a tutorial phase.

> **⚠ The hothouse and cold house do double duty.**
>
> They're schedule tools, but because they free a pot they're also **storage**. A player may park a plant in the cold house purely to reclaim nursery space — and for a plant that's ready too early, the slowdown is something they actively want.
>
> That may be a happy accident: "hold this back while I grow the next batch" is coherent and thematic. But their capacity is under pressure from two directions at once, and sizing them does two jobs.

- `?` What is hothouse / cold house capacity, and does it scale with nursery size?
- `?` Is there a cost or risk to moving a plant, or is movement free apart from display time lost?
- `?` Does moving a blooming plant out of the display and back disturb it, or is the de-blooming clock indifferent to location?
- `?` Is there a neutral/default location, or is every location special?
- `?` What size is the first challenge's pattern, relative to 4 pots?
- `?` **How many plants total, at the top end?** This sets the ceiling on how much per-plant interaction the game can support — see §5.

## 7. Displays & Patterns

*Rules: §0.8, §0.9*

### Structure

The display plot is a **paint-by-numbers area** with a fixed number of plant locations. Each location is a designated slot, and the plot **shows what is expected there from the start**. The challenge is execution, not deduction.

Scoring is fidelity to the pattern on the target day. The player is solving for three things at once: **the right plants, in the right places, blooming at the right time.** A plant can satisfy two of the three and still cost points.

> **Note on the original wording.** The initial notes said "points based on the number of *different* flowers blooming on the same day," which reads like an open-ended diversity score. That was a loose description of the pattern-fidelity idea, not a different design.

### Repetition, not just variety

**A pattern calls for specimens, not species.** A plot might contain only two flower types but need many copies of each — forty locations from a palette of two.

- **Duplicates are essential, not insurance.** The player grows batches, not one of each.
- **Species count and location count are independent difficulty dials.** Wide-and-simple (many locations, few types) and small-and-varied are different kinds of hard.
- Getting many specimens of *one* type to bloom together is a different problem from reconciling *different* types — same-species plants share a schedule, so the challenge shifts to staggering plantings and managing supply.

- `?` Which is harder, and which should the early game lead with?
- `?` Since same-species plants share a schedule, is planting them all on one day a trivially correct solution? If so, what makes batch-growing interesting — limited pots, limited seeds, staggered acquisition?
- `?` Are the three deduction types weighted equally? A wrong-location plant is arguably worse than an empty spot — or better, since it's at least colour on the board.
- `?` Does a misplaced plant cost twice (wrong here, missing there)?
- `?` If a pattern repeats a type, is one copy interchangeable with another, so only type-per-location matters?
- `?` Is bloom binary, or is there partial credit for nearly-blooming?
> **⚠ Balance model finding — plot size has a hard ceiling, and challenge length cannot raise it.**
>
> Every planting window is measured *backwards* from the target day, so when the target moves, all the windows slide with it. Their union therefore spans a **fixed** number of days — 9, for the current palette — no matter how long the challenge runs. That makes `pots × 9` a hard pot-day budget.
>
> | Pots | Pot-day budget | Max display locations | Pot-days used |
> |---|---|---|---|
> | 1 | 9 | **7** | 9 |
> | 2 | 18 | 14 | 18 |
> | 3 | 27 | 20 | 26 |
> | 4 | 36 | 27 | 36 |
> | 6 | 54 | 41 | 54 |
>
> Pot-days used equals the budget exactly, so this is a real ceiling rather than an estimate. A 15-location pattern is infeasible on 2 pots at *every* target day from 1 to 60 — not "hard", impossible.
>
> ⚠ **The ceiling holds only with no fertilizer.** A charge spent during sprouting cuts Slow Violet's pot cost from 2 pot-days to 1, so fertilizer buys nursery throughput as well as timing. The ceiling is real but it is a *floor on the ceiling* — enough charges push it up.
>
> **Plot size therefore grows in only three ways:** buying pots, widening bloom durations, or spreading the palette's speeds further apart. Never by making the challenge longer. That is a strong argument for pots as the backbone of progression, and it means **pattern size and pot count cannot be authored independently.**
>
> Worth noting the opening challenge (1 pot, 6 locations) sits at 6 of a maximum 7 — right at the edge of what a single pot can ever do, which is why its minimum target day is as late as d12.

- `?` Does location count grow over the game? That's the most direct difficulty dial — and it collides with the watering-at-scale concern in §5.
- `?` Should plot size be presented to the player as *unlocked by pots*, given it is literally gated by them?

### Instruction specificity

Deliberately variable. Some locations may name a species; others may be looser — a colour, or vaguer still.

- **Prescriptive** ("this species here") — a precise logistics puzzle. Clear, solvable, less room for expression.
- **Open** ("something yellow here") — a constraint the player satisfies however they can. More forgiving, more room for personality, and it makes flower knowledge into a resource.

- `?` Does specificity vary *within* a pattern, *between* patterns, or both?
- `?` What are the levels of vagueness? Species → colour → what else? Height, shape, "anything blooming"?
- `?` Does openness serve difficulty (looser = easier) or expression (looser = more authorship)? These pull differently.

### Authorship — later

Paint-by-numbers is where the game **starts**. Players who like decorating games want to share custom creations, which pulls toward player-designed displays. **Variable specificity is a partial bridge** — loose requirements give real authorship inside a scoreable frame.

- `?` Does the game move toward fully player-authored displays, or is "open slots within a prescribed pattern" the ceiling?
- `?` If displays become player-designed, what does scoring mean? Fidelity only works when someone else set the pattern.
- `?` Is there a mode split — prescribed challenges for scoring, free-build for expression?
- `?` Is sharing/export a design goal, and does it shape visual presentation?

## 8. Challenges & Progression

*Rules: §0.8, §0.9, §0.10*

Challenge types sketched:

- **Simple:** as many blooms as possible on one specific day.
- **Complex:** as many blooms as possible across a number of days — which may require swapping shorter-blooming plants out partway through.

### Pacing: no dead days

*Rule: §0.8*

**A challenge should not outlive its own decisions.** Once every slot is staged and every plant is on schedule, the remaining days are pure upkeep — the player is clicking "end day" to watch a timer run out.

> **Prototype finding.** With species totalling 8–14 days and an 18-day target, the challenge was effectively **over on day 10**: all six plants were placed and correctly scheduled, and the last eight days were end-day plus the occasional watering. The fix is not to add busywork but to **shorten the challenge to the length of its actual decisions.**

The lever is species timing, not day count. Short schedules mean a plant's entire life is legible inside one challenge, which also makes the planning view readable and keeps the backwards-planning puzzle in the player's head rather than on a long timeline.

> **⚠ Every single-target-day challenge ends in a dead tail — and one number sets its length.**
>
> Counting only decisions (not watering), the dead days in a challenge are not scattered. They form a **tail at the end**. Once the last plant is placed, there is nothing to decide; the player waters and ends the day until the target arrives.
>
> The tail does not shrink with more pots, and it does not shrink by making the challenge longer or shorter. It is set entirely by **the fastest flower in the palette**, because the last useful planting is `target − (time from seed to bloom)`, and the last move is one day after that:
>
> **dead tail = (fastest species' seed-to-bloom time) − 2**
>
> | Fastest species | Dead tail | 1 pot | 2 pots |
> |---|---|---|---|
> | 2 days | **0** | `###########·` | `###########·` |
> | 3 days | 1 | `##########··` | `##########··` |
> | 4 days *(current)* | 2 | `#·#######···` | `#########···` |
> | 5 days | 3 | unsolvable | `########····` |
>
> **A fast species also fixes the one-pot opening.** At the current 4-day minimum, one pot has an extra dead day on day 2 — the single pot is occupied by a slow seed and nothing else can be started. Introduce a 2-day flower and that day becomes live too, because there is always something short enough to slot in.
>
> So "no dead days" is not really a pacing rule. **It is a constraint on the flower palette:** the palette must contain something fast enough to plant late.

- `?` Should the palette always include a "filler" species fast enough to keep the last days live? That makes one flower structurally load-bearing rather than merely different.
- `?` Or does the tail want a *different verb* instead — something that acts on plants already blooming in the display?
- `?` Is this what §8's **complex challenge** (blooms across several days, swapping declining plants out) is actually for? That converts the tail into the most interesting part of the challenge rather than the emptiest.
- `?` Is a quiet final day or two before the reveal actually desirable — anticipation rather than emptiness?
- `?` Do later challenges get longer, or just wider? Wider keeps every day loaded; longer risks reintroducing dead days.
- `?` Is there ever a legitimate quiet day — a deliberate breather — or is that always a tuning failure?
- `?` If the player finishes staging early, is that a *mistake* (they over-planted, wasted seed) or a sign the challenge was mis-tuned? These want different responses.

**Passing challenges earns points; points buy capacity and unlocks.** Progress means a wider pipeline and more schedule control, which makes larger and more demanding patterns solvable.

**Unlock order matters.** Hothouse-first and cold-house-first are different games — one teaches "make it happen sooner," the other "hold it back." Which arrives first shapes how the player learns to think about timing.

- `?` Which unlocks first, or are they a pair?
- `?` Do unlocks arrive on a fixed schedule or by purchase?
- `?` Are challenges ever gated behind specific unlocks — does a pattern ever *require* a hothouse?
- `?` Are pots bought individually, or in tiers?
- `?` Once unlocked, do hothouse/cold house slots expand, or are they fixed? If patterns grow but their capacity doesn't, the bottleneck simply moves.
- `?` Is expansion optional (pots *or* something else) or automatic? Optional makes it a decision; automatic makes it pacing.
- `?` Are challenges authored, procedural, or player-set?
- `?` Is progression linear, or does the player choose what to pursue?
- `?` What's the arc — how long is the game, and what does mastery look like?
> **Balance model finding — the solution space is the difficulty dial.** Number of valid planting plans for the same 6-slot pattern:
>
> | Pots | d8 | d9 | d10 | d11 | d12 | d13+ |
> |---|---|---|---|---|---|---|
> | 1 | — | — | — | — | 9 | 60 |
> | 2 | 3 | 84 | 468 | 1,588 | 2,678 | 4,238 |
> | 3 | 67 | 549 | 1,645 | 3,877 | 5,650 | 7,764 |
>
> Difficulty here is **how close the target day sits to the minimum**, not how many slots the plot has. Two pots at d8 gives the player 3 possible plans — effectively one right answer, a logistics lock. The same two pots at d13 gives 4,238 — room for style. And the count plateaus once the challenge is long enough that windows stop overlapping, so there is a natural ceiling on looseness.
>
> This is a more precise difficulty dial than "more locations", and it does not collide with the watering-at-scale problem in §5, because it adds no plants.
>
> **⚠ Fertilizer changes these counts by orders of magnitude.** The planner now spends a fertilizer budget; the hothouse and cold house remain excluded from it.
>
> | Pots | Charges | Earliest target day | Plans at d12 | Dead tail |
> |---|---|---|---|---|
> | 1 | 0 | d12 | 9 | 2 |
> | 1 | 2 | d10 | 1,867 | 2 |
> | 1 | 4 | d9 | 28,324 | **0** |
> | 1 | 6 | d8 | 119,000+ | 0 |
> | 2 | 0 | d8 | 2,678 | 2 |
> | 2 | 4 | d7 | 134,000+ | 0 |
>
> Two charges take the solution space from 9 plans to 1,867. **Fertilizer charges are the most powerful single number in the game** — six charges on one pot make the same pattern solvable four days sooner and in effectively unlimited ways. §4's warning about lever scarcity is now measurable rather than a worry.
>
> **Fertilizer also closes the dead tail.** At four charges the tail reaches zero, for two reasons: charges let a plant be planted later and catch up, and spending a charge is itself a decision (§0.7), so the feeding days are live. That is a third answer to the §8 dead-tail question, alongside a fast filler species and multi-day scoring — and unlike those, it needs no new content.

- `?` Does difficulty come from tighter timing, more flower types, less information, or scarcer resources?
- `?` What does a score minimum gate — progression, rewards, both?
- `?` Stars and score minimums are two systems. One, both, or per-challenge?
- `?` For multi-day challenges, is score a sum, a peak, or an average?
- `?` Does the "different flowers all *starting* bloom on the same day" bonus from the original notes survive as a separate bonus?

## 9. Economy

*Rules: §0.10*

Points earned from displays; spent on seeds, pots, and unlocks.

**Limited resources:** seed inventory, flower types available, nursery pots, hothouse/cold house slots, fertilizer. Watering is the only free, unlimited input.

- `?` Are points and money the same currency or two things?
- `?` Which constraints are per-challenge vs. carried across the whole game?
- `?` What else is a sink — fertilizer, decorative items, new flower types?
- `?` Is there tension between spending on consumables (seeds, fertilizer) and permanent capacity (pots)? That's a classic, readable economic decision if so.
- `?` If a challenge is the unit of play, what persists between challenges?

## 10. Interface

A schedule/planning display showing current goal, progress, and time remaining.

- `?` What does the planning view actually show? A timeline? A calendar? Bloom bars?
- `?` How does the player reason about future overlaps — does the game project bloom windows forward, or must they work it out?
- `?` **This may be the most important screen in the game.** The core skill is planning backwards from a target day; the interface either supports that or makes it tedious. What does it look like?
- `?` How does the player see, at a glance, which plants need water today?

## 11. Art & Tone

- `?` Visual style?
- `?` Period-appropriate or not?
- `?` Tone — cozy, contemplative, brisk, whimsical?
- `?` Audio?

## 12. Platform & Scope

- `?` Platform(s)?
- `?` Solo project or team? Engine?
- `?` Target scope — jam-sized, small commercial, larger?
- `?` Is there a version of this that is small enough to finish?

---

## Changelog

- **2026-08-12 (rev 28)** — Baseline numbers adopted as the default in both tools (setup **79e5**): all three species sprout in a day; Ember 1/3, lasts 4 · Vesper 1/4, lasts 3 · Violet 1/6, lasts 7; one pot, six locations, target day 9, two fertilizer charges. Notable property: **the opening challenge cannot be won without spending fertilizer** — six plants need six distinct planting days and only five are reachable unaided, so a charge is what makes the sixth fit. 13 valid plans at those settings.
- **2026-08-11 (rev 27)** — Fertilizer built into the balance model's planner: a plan now assigns each specimen both a planting day and a number of charges from a shared budget. Previously all counts assumed zero fertilizer. Findings: charges are the most powerful number in the game (§8), fertilizer buys nursery throughput as well as timing by cutting pot-days (§6), and **four charges close the dead tail entirely** (§8). Hothouse and cold house remain outside the planner.
- **2026-08-11 (rev 26)** — Display plot size added as a first-class input to the balance model. Revealed a **hard ceiling on plot size** set by `pots × window-union span`, which no challenge length can raise (§7). Opening challenge noted as sitting at 6 of a maximum 7 locations for one pot.
- **2026-08-11 (rev 25)** — Balance model rebuilt as an interactive page (`balance_model.html`) with an editable palette; the Node script is kept in sync. **Correction:** earlier solution counts were inflated by the product of the species factorials, because swapping two identical specimens between planting days was counted as two distinct plans. All counts in §6 and §8 restated. Minimum target days and the dead-tail findings are unaffected.
- **2026-08-11 (rev 24)** — Balance model (`balance_model.js`) built as a standalone numbers sweep, independent of the playable prototype. Findings logged: pots stop helping at a floor set by the slowest flower (§6); the solution-space size is a cleaner difficulty dial than plot size (§8); the growth levers swing a bloom further than the plant's whole natural life, so scarcity must do the limiting (§4).
- **2026-08-11 (rev 23)** — **Dead day defined precisely:** watering does not count as something to do; only planting, moving and fertilizing are decisions (§0.8). Re-measured under that definition, which revealed that dead days form a **tail at the end of every single-target-day challenge**, with length set by the fastest species in the palette rather than by pots or challenge length (§8).
- **2026-08-11 (rev 22)** — Starting nursery capacity set to **1 pot** (§0.2). Nursery capacity reframed as **pot-days** rather than plants (§6). Bloom durations lengthened to 5–7 days, identified as the forgiveness dial (§5). Logged the exhaustive-search finding that **one pot and "no dead days" cannot both hold** in the opening challenge (§8).
- **2026-08-11 (rev 21)** — Newly planted seeds must be watered on the day they are planted; planting is a dry action. Added the **no dead days** rule (§0.8): every day of a challenge must require action, and the first challenge runs 6–7 days. Species timings tightened accordingly. Both changes prompted by the first playable prototype, whose findings are logged in §5 and §8.
- **2026-08-11 (rev 20)** — Restructured for prototyping. Added §0, a consolidated ruleset stating every settled decision once, in build order. Reorganized the reasoning sections around it: watering and space/movement split into their own sections, duplicated and orphaned content merged, out-of-scope items listed explicitly. No design changes.
- **2026-08-06 (rev 19)** — Movement gated on reaching a minimum growth stage (placeholder: sprouted). Plants on display still require watering. Growth stages introduced as a concept.
- **2026-08-06 (rev 18)** — Plants may enter the display before blooming; seeds can only be planted in the nursery. Lifecycle is directional (seed → pot → [hot/cold] → display); display doubles as the early-game buffer.
- **2026-08-06 (rev 17)** — Hothouse and cold house confirmed as unlocks, not starting locations. Opening game runs nursery → display with no buffer.
- **2026-08-06 (rev 16)** — Nursery pots expandable with points earned by passing challenges. First confirmed sink beyond seeds. Flagged that progression amplifies the watering-at-scale problem.
- **2026-08-06 (rev 15)** — Moving a plant out of the nursery frees its pot; nursery is a pipeline, not a cap. Four location types with separate capacities. Display instructions confirmed as variable in specificity (species → open).
- **2026-08-06 (rev 14)** — Starting state defined: seed inventory, Nursery with 4 pots, a target challenge from day one (no free-growing days). Display plot shows expected plant/colour per location. Logged the nursery-capacity vs. pattern-size tension.
- **2026-08-06 (rev 13)** — Propagation/cuttings parked as future complexity; seeds only for now. Added 🅿 / ⚠ conventions.
- **2026-08-06 (rev 12)** — Display plot defined as paint-by-numbers with fixed locations; scoring is fidelity to the target pattern (deductions for missing, misplaced, and non-blooming). Patterns call for multiple copies of the same type — specimens, not species. Clarifies rather than replaces the original scoring note.
- **2026-08-06 (rev 11)** — Display plot confirmed as a location; plants can be moved out as well as in; only plants in the display plot are scored. Establishes the "seen vs. adjusted" tension.
- **2026-08-06 (rev 10)** — States stack additively as a starting simplification, with room for more complex interactions later. Placement states are mutually exclusive (a plant is in one location).
- **2026-08-06 (rev 9)** — Schedules confirmed sequential: de-blooming starts only at bloom. Bloom duration is a baseline earned by correct watering, reduced by missed waterings.
- **2026-08-06 (rev 8)** — Two-schedule model added: every plant has a blooming and a de-blooming schedule. Neglect decelerates blooming and accelerates de-blooming, making withheld water a trade rather than a stall.
- **2026-08-06 (rev 7)** — End of day confirmed as a commit point. Watering reframed as maintenance: on-cadence keeps the plant on schedule, missing it stalls progress. Supersedes "small accelerator."
- **2026-08-06 (rev 6)** — Logged the watering-as-grind tension; "should watering exist at all" now an open question. Plant count flagged as load-bearing.
- **2026-08-06 (rev 5)** — Watering sketched as cadence-based: lasts several days, interval varies per plant, off-cadence watering doesn't help. Watering interval added as a candidate flower attribute.
- **2026-08-06 (rev 4)** — Levers generalized to states: placement states (hothouse/cold house) and applied states (fertilized/watered, once per day each). Watering settled as free/small-effect; fertilizer as limited/large-effect.
- **2026-08-06 (rev 3)** — Turn model locked: one day = one turn, player-ended, progression resolves between days, no action budget, levers resolve on placement at end of day.
- **2026-08-06 (rev 2)** — Session structure, turn model, daily actions, scoring/no-fail, resource constraints, and watering direction filled in. Conservatory relationship resolved.
- **2026-08-06** — Initial structure created from `original synch blooms thoughts.txt`. No new design content added; all sections reflect existing notes plus open questions.
