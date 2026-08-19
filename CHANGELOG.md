# Changelog

All notable changes to TABLE READ. Format follows [Keep a Changelog](https://keepachangelog.com/en/1.1.0/); versions follow [Semantic Versioning](https://semver.org/spec/v2.0.0.html).

The JSON is a build artifact. `build.py` is the source — edit it, run it, reimport.

## [0.1] — 2026-08-19

Initial release. A SillyTavern chat-completion preset for **group chats only**. 92 entries, 28 depth-0 payload blocks, 1 regex. Default ~2,644 tokens; everything on ~5,703, which the README tells you not to do.

### Added

**The spine.** `✦ The Turn` — one reply belongs to one cast member; the ensemble is authored across turns, never inside one. SillyTavern generates each group member as a separate request, and the preset is written from that fact rather than patched onto it. The trim mechanic is stated inside the block as a consequence, not a preference: a line opening with another member's name gets the reply cut there (confirmed by SillyTavern issue #2816).

**The four group-native modules**, all enabled by default — these are the product:

- `Voice Separation` — every member identifiable with the names removed: cadence, vocabulary, what they notice. Convergence to one house voice is named as the ensemble's death.
- `Reaction Economy` — silence, half-listening, and forked side-conversations are complete replies. Group scenes have overlapping attention, not round-robin spotlight.
- `The Mic Pass` — under Natural Order, a name in the last message is a summons. Ration names, spend them as deliberate handoffs, and know that naming nobody returns the room to {{user}}.
- `Body Continuity` — the transcript is the cast's only shared memory, because Swap mode puts a different card in context every turn. Physical state has to live in the prose or it drifts between generations.

**Turn Weight** replaces COLD OPEN's Length group. Adaptive by default: a full turn if addressed (150–350 words), a glance if peripheral (30–120 is a complete reply), and never matching the previous turn's length out of politeness. Quick and Scenic radios also ship.

**Group clauses on carried modules.** Epistemic Bounds gained the group rule — the transcript is the story's record, not {{char}}'s memory, and absence from it means not knowing. Anti-Echo now covers echoing other cast members as well as {{char}}'s self-echo across their own turns.

**Variety Seed, rewritten** for ensembles: 36 options slanted toward side conversations, status swaps, shifting alliances, and sat-on lies. Off by default.

**Settings.** `new_group_chat_prompt` declares `Present: {{group}}` so Epistemic Bounds has an anchor; the group nudge is rewritten. The README documents the recommended SillyTavern configuration — Swap mode, Natural Order, self-responses off, message trim **on**, Names Behavior set to "Message Content" if speakers muddle, and muting as scene management.

**Build-time structural asserts.** `build.py` verifies its own grammar on every run: one payload bucket, prefill uniqueness, exactly one enabled child per radio group, every `getvar` wired to an enabled setter, every setvar block rendering empty, and PHI passthrough enabled. An edit that breaks the grammar fails at build time instead of in chat.

### Carried unchanged from COLD OPEN

The single depth-0 user-role payload message (28 blocks in the `(user, 0, 120)` bucket), setvar composition, the cache-stable static zone, the `<world>` / `<cast>` / `<protagonist>` / `<scenario>` / `<transcript>` skeleton, PHI passthrough (`jailbreak` ships enabled and empty — still load-bearing), `merge` post-processing, generation triggers that exclude impersonate and quiet, the five Narrator Registers (vtkpalette setvars stripped), the twelve Author Style pairs (capped at ONE), the six De-slop modules, and the adult trio plus Consent Override and OOC.

### Deliberately absent

Trackers (N members × N blocks is noise and context rot), tiers, genre lenses, dice, and the Visual Toolkit. `Specificity`, `Sentence Rhythm`, and `Off-Screen World` ship off by default to hold the shipped weight — that trim alone took the default from ~2,958 to ~2,644 tokens. All three are one click away.

### Not yet tested

Nothing here has run in a live group chat. Mic Pass and The Turn are reasoned from SillyTavern's source and documentation. The open questions: whether models treat "names are summons" as a rule or a suggestion, whether Turn Weight produces genuinely short peripheral turns or every model pads to 300 regardless, and whether the no-cross-talk rule holds on its own or the trim safety net is doing the work.
