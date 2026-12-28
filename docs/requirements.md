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
| R5 | Start and stop automatically | Medium | High | P5 | No, later phase |

**R4:** everything in the garden is to be solar powered. The Raspberry Pi is expected to sit at the garage and use garage power.

Longevity and low price matter most when choosing how to meet R1. Sustained water pressure is the main concern.

## Phases

### Phase 1: Terrace 1, working by April 15, 2027

In scope:

- Soil monitoring and reporting
- A phone notification when planters need water
- Watering from the rain barrel, with valves opened and closed by hand
- A budget of about $350 or less

Out of scope: automatic valves, Terrace 2, the berry patch, blueberries and potatoes.

### Later phases

The order below is a proposal, not a decision, and has no dates. What is settled is that blueberries and potatoes come after phase 1, and that automated start and stop is the lowest priority.

| Proposed phase | Scope |
|---|---|
| 2 | Terrace 2 and the berry patch: watering, monitoring and notifications |
| 3 | Blueberries and potatoes: water lines and sensors, which the garden drawing does not show yet |
| 4 | Automated start and stop |

## 2027 roadmap

| Stage | Start | End |
|---|---|---|
| Planning and research | January 4 | February 10 |
| Core feature MVP | February 9 | March 13 |
| Beta program | March 12 | May 10 |
| **Garden launch (phase 1 deadline)** | | **April 15** |
| Scale and optimization | April 16 | June 1 |
