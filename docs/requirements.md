# Requirements and phases

## Problem

1. Watering is manual, arduous and time consuming. The current soaker hoses overwater some areas and underwater others.
2. There is no way to know which planters need to be watered.
3. There is no good way to water only one planter at a time.

## Requirements

P2 is the highest priority in use and P5 the lowest.

| ID | Requirement | Impact | Effort | Priority | Phase 1 |
|---|---|---|---|---|---|
| R1 | Use the rain barrel already in the garden | High | Medium | P2 | Yes |
| R2 | Identify when planters need to be watered | High | High | P2 | Yes, with phone notifications |
| R3 | Water one or more planters independently of the others | High | High | P2 | Yes, with valves worked by hand |
| R4 | Be off grid and solar powered | Medium | Medium | P3 | In the garden; see the note below |
| R5 | Start and stop automatically | Medium | High | P5 | No, phase 2 |

**R4:** everything in the garden is to be solar powered. The Raspberry Pi is expected to sit at the garage and use garage power.

**R5:** P5 means phase 1 does not depend on it. It still comes before expansion, because Terrace 1 is the pilot.

Longevity and low price matter most when choosing how to meet R1. Sustained water pressure is the main concern.

## Research requirements

| ID | Requirement | Priority | Status |
|---|---|---|---|
| RR1 | Establish whether the barrel's water quality is suitable for the Terrace 1 crops | Not set | Not started |

**RR1: water quality.** The barrel collects water from the chicken coop roof. The research has to answer:

1. Is the barrel water safe to use on each Terrace 1 crop?
2. What testing or treatment would it need?
3. When is tap water the better choice?

*Suggestion, not a decision:* finish this before buying phase 1 parts, because the answer affects which beds the barrel can feed. What is known so far is in [Open questions](open-questions.md#coop-roof-water-on-food-crops).

## Phases

### Phase 1: Terrace 1, working by April 15, 2027

In scope:

- Soil monitoring and reporting
- A phone notification when planters need water
- Watering from the rain barrel, with valves opened and closed by hand
- A budget of about $350 or less

Out of scope: automatic valves, Terrace 2, the berry patch, blueberries and potatoes.

### Phase 2: automated start and stop on Terrace 1

Terrace 1 is the pilot. Its mix of crops makes it a good place to work out the bugs, so automation is added and proven there before the system expands to other areas.

**Milestone:** the first automated valve is working by July 1, 2027. The rest of phase 2 has no date yet.

### Later phases

Expansion starts only after the Terrace 1 pilot. Phases 3 and 4 have no dates yet.

| Phase | Scope |
|---|---|
| 3 | Terrace 2 and the berry patch: watering, monitoring and notifications |
| 4 | Blueberries and potatoes: water lines and sensors, which the garden drawing does not show yet |

## 2027 roadmap

| Stage | Start | End |
|---|---|---|
| Planning and research | January 4 | February 10 |
| Core feature MVP | February 9 | March 13 |
| Beta program | March 12 | May 10 |
| **Garden launch (phase 1 deadline)** | | **April 15** |
| Scale and optimization | April 16 | June 1 |
| **First automated valve (phase 2 milestone)** | | **July 1** |
