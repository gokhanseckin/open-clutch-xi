# TikTok LIVE football league

This design describes a proposed broadcast mode for Open Clutch XI. Two AI teams play 11v11 with the default camera and existing footballer models. Viewers use TikTok comments, likes and gifts to join and influence matches. The first release uses simulated audience inputs on a Mac.

## Season and broadcast

- Eighteen clubs play each other home and away over seven days. Each club plays 34 fixtures, for 306 in total. Publish the weekly fixture list in advance.
- Run one match at a time, from 14:00 until 01:00 the following morning in `Europe/Istanbul`. Schedule 44 fixtures on five days and 43 on two days. Give popular clubs priority in prime time from 18:00 to 01:00.
- Galatasaray, Fenerbahçe, Beşiktaş, Trabzonspor and Amedspor play 20 derbies across the season. Schedule three per day on six days and two on the remaining day. Use the 19:00, 20:30 and 22:00 slots.
- Each 15-minute block has a five-minute first half, 90 seconds of halftime, a five-minute second half and a 3-minute 30-second transition. The transition opens recruitment for the next fixture.
- As pilot defaults, use the two spare slots for league recaps and use 19:00 and 22:00 on the two-derby day. Award three points for a win and one for a draw. Break ties by goal difference, then goals scored. Use the stable club ID as a final display order.

### Halftime

For the first 70 seconds, split the screen. Show match statistics and featured supporters above. Show formation voting, open positions and joining instructions below. Voting and recruitment run at the same time.

Close formation voting for the final 20 seconds and show the selected formations, current lineups and countdown. Free joins and valid position gifts still update the lineup immediately. A formation change preserves every occupant and existing position purchase.

For the pilot, offer a short list of supported formations. Count each supporter's latest valid vote for their club and retain the current formation if the vote ties. Map stable lineup slots to the closest roles in the new formation.

## Audience rules

**Club and free entry.** A comment with a club's initials sets a viewer's club until they change it. Before kickoff, during either half and throughout halftime, a comment can claim the first vacant viewer slot on their club in this order: striker, other forwards, midfielders, defenders, goalkeeper. Viewers remain supporters when the lineup is full. AI controls every position, and a seated viewer's perks affect their footballer.

**Position gift.** A single gift type automatically assigns the first purchasable slot in the same order. It can claim a vacancy or displace a free occupant, who remains a supporter. Each slot can be purchased once per fixture. After a club sells all 11 slots, extra position gifts increase its strength in that fixture.

**Likes and off-fixture support.** A supporter's attributed likes increase the strength of their club during its fixture. If the club is playing in neither side of the current fixture, its supporter's likes and gifts count only toward the broadcast. Room-wide and unattributed likes also count only toward the broadcast.

**Club changes.** As pilot defaults, a club change releases the old slot at once and applies the regular free-entry rule to the new club. A prior purchase remains recorded against the old slot for the fixture. Repeated joins by the same viewer do not create another player.

### Goalkeeper protection

- Each club has three activations per half. A gift activates protection for the sender's club immediately or joins that club's queue if protection is active. Gifts beyond the three used or reserved activations add team strength in the current fixture.
- The goal changes appearance immediately and displays a 20-second countdown. The timer starts when the opponent takes the ball into the protected club's half, then runs continuously even if the ball goes back across midfield. The goalkeeper saves every shot during the protection window.
- At halftime, active protection ends. Convert the seconds remaining into team strength for the second half. Carry queued gifts over in order, with each reserving one of that club's three second-half activations. With eight seconds left and two queued gifts, the club gets eight seconds' worth of strength and retains one activation for a new gift.

### Team strength and AI

All clubs start with the same `Medium` AI profile. When a fixture opens for recruitment, both clubs start at zero audience strength. Accumulate strength separately for each club, cap it at 100 and carry it through halftime. The next fixture starts with fresh strength totals.

| Source | Strength awarded in the pilot |
| --- | --- |
| Attributed likes from the club's supporters during its fixture | 1 point per 25 likes, counted cumulatively for the club |
| Position gift once the club has sold all 11 slots | 10 points per extra gift |
| Goalkeeper gift once all three activations for the half are used or reserved | 10 points per extra gift |
| Active goalkeeper protection at halftime | 1 point per full second remaining |

Run the headless match with `aiOnly: true` and give each side its own copy of the base profile. For strength `S` from 0 to 100, multiply the base pass aim error by `1 - 0.30 × S / 100` and the base shot aim error by `1 - 0.20 × S / 100`. At 60 strength, a club has 18% less pass aim error and 12% less shot aim error. At 20 strength, those reductions are 6% and 4%. These percentages reduce how far kicks can stray from their intended aim. Opponents, positioning and ball physics determine what happens on the pitch. [AI profiles](../../src/sim/config.ts) · [Kick physics](../../src/sim/world.ts)

Record the starting state, pinned engine and rules versions, and a fresh seed for each fixture. Apply each accepted input at its recorded simulation tick in the match service's recorded order. Replaying the same starting state and ordered inputs with the same seed and versions reproduces the fixture. [Match engine](../../src/sim/match.ts) · [Seeded random generator](../../src/core/rng.ts)

## Architecture

| Component | Responsibility |
| --- | --- |
| Match service | A Node.js and TypeScript process owns the clock, simulation, lineups, effects and results. Run the existing fixed-step simulation with AI commands for both sides, including set pieces. |
| Scheduler | Generate the season, validate fixture counts and derby slots, and drive match phases from the published schedule. Store kickoffs in UTC and display them in Türkiye time. |
| Input adapters | Normalize keyboard, test form and future TikTok events into the same format. Track event and sender IDs, source and payload. The match service assigns an event order and simulation tick. |
| Storage | Use local SQLite for stable IDs, memberships, fixture entries, votes, purchases, results and recovery. Serialize inputs through one writer. Commit each event's effect and processed ID together. Enforce unique purchases by fixture, club and slot. |
| Broadcast view | Use Vite and Three.js with the existing camera and models. Fetch an initial snapshot over HTTP and receive match snapshots and events over WebSocket. Start at 20 snapshots per second and interpolate in the browser. The display reconnects to the current fixture without interrupting play. |

Pin the upstream engine revision. Store periodic checkpoints alongside the seed, engine version, rules version and ordered inputs. After a short service interruption, restore and replay events at their original ticks. Finalize results once. After an outage that crosses fixture slots, flag affected fixtures for rescheduling and resume at the next published kickoff. [Upstream architecture](README.md)

The private operator page maps `A` and `B` to team likes, provides one comment field per team with simulated identities, and puts team gift icons on the left and right. The broadcast page displays the match and its audience effects. Keep the operator route private when making the broadcast view available on the local network.

## Delivery and verification

A headless prototype reproduced the score, goal log, match statistics and final ball position on replay with the same seed and strengths. A second replay also reproduced those values after four scripted strength changes during play. Across 16 seeds with the max-strength boost tested on each side in turn, the boosted club won 13 of 32 matches, drew 12 and lost 7. These tests cover the accuracy formula and scripted strength changes. Calibrate the like and gift rates during the audience pilot.

1. Prove both AI teams can take kickoffs and set pieces, score, finish both halves and advance to the next fixture. Reload the viewer mid-match and check that it rejoins the current score and clock.
2. Exercise comments, club switching, off-fixture support, concurrent gifts, formation votes, and protection at halftime using local inputs. Replay the inputs and compare the resulting score, lineup and purchases.
3. Validate an accelerated season and run an 11-hour rehearsal. Check all 306 fixtures, derby times and standings. Disconnect the display, force a service restart, and verify that results and gift effects are applied once. Check memory use, input backlog, clock drift and database restore.
4. Run the pilot on a local Mac under `launchd`, with a pinned release and an SQLite backup. Move to a dedicated Mac when ready. If Mobile Gaming screen sharing is available on the account, test the read-only browser view and audio on the iPhone from a second viewer device. Consider a TestFlight viewer if the browser trial reveals a device issue. A hosted Mac is an option, and the headless match service can also run on Linux if rendering stays on the phone.
5. Before connecting actual TikTok interactions, verify account broadcast eligibility, creator participation requirements, identifiable audience events, retries and gift streak handling. [TikTok mobile broadcasting](https://www.tiktok.com/live/studio/help/article/1023/how-to-go-live-in-tiktok_en-US) · [Interactive Games](https://cp-game.tiktok.com/interactive-game-registration) · [LIVE monetization guidance](https://www.tiktok.com/live/creators/en-US/rules_and_guidance/live_monetization_guidelines)

## Later versions

A player website can store profiles, training, subscriptions and perk entitlements in PostgreSQL. Verify how Login Kit identities map to LIVE sender IDs before attaching perks. If a comment challenge is needed, bind a short-lived, single-use token to the expected account. Send a versioned set of perks to the match when a viewer takes a slot. Spectators participate through TikTok.

AI commentary and a future presenter can subscribe to match events independently of the simulation, so audio delays leave the match clock running.
