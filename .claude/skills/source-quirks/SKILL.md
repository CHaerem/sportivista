---
name: source-quirks
description: Known structural failure modes of specific data sources (e.g. ESPN mis-dating F1 weekends) and how to compensate. Read before trusting a source's dates/status/coverage for the current round; append a new entry when you confirm a repeated, mechanistic quirk. Use during verification, coverage audits, and research.
---

# Playbook: source quirks — how our sources lie, and how to compensate

Some sources are not just occasionally wrong — they are wrong in a **specific,
repeatable, mechanistic way**. That structural knowledge is different from the
calibration ledger:

- **`calibration.json`** answers *how much* to trust a source (a percentage, from
  `verify`'s per-check ledger). Quantitative.
- **This skill** answers *how* a source fails and *what to do about it*. Qualitative,
  mechanistic, actionable. It tells an agent to compensate **before** the failure
  reaches the board — a percentage can't do that.

**Read this** before trusting any single source's dates, status, or coverage for the
current/imminent round — especially for API-fed sports (football, golf, tennis, F1)
where a silent mis-date looks like correct data.

## The bar for adding an entry (keep this skill sharp, not noisy)

Only add an entry when ALL of these hold:
1. **Structural, not a one-off.** There is a mechanism (a source dates events to the
   wrong session; a feed omits a category; an API marks things FINAL early). A single
   wrong value is a calibration-ledger data point, not a quirk — record it there.
2. **Observed ≥2×, or the mechanism is unambiguous** from one clear case.
3. **You can state the compensation** — what a future agent should DO to avoid it.
4. **Dated + evidenced.** Include the date you confirmed it and a source URL.

If a quirk stops reproducing (the source fixed it), mark the entry `RESOLVED <date>`
rather than deleting it — the history is useful.

## Entry format

```
### <Source> — <scope> (<severity>)
- **Quirk:** what the source does wrong, mechanistically.
- **Symptom on the board:** how it shows up in our data / to the user.
- **Compensate:** the concrete action to take instead.
- **Observed:** <date(s)>, <count>. **Evidence:** <url>.
```

---

## Known quirks

### ESPN F1 scoreboard — race weekends (high)
- **Quirk:** ESPN stamps a Grand Prix weekend at the **Friday** practice session and
  can mark it `STATUS_FINAL` before the race is run. Our `f1.js` adapter fetches the
  whole season and the base adapter filters `date > now − 4h`, so the weekend that is
  *happening right now* is dated to Friday and **drops off the board by Saturday**,
  while future races (dated to their own Fridays) survive.
- **Symptom on the board:** during a race weekend, the current Grand Prix is missing
  while later ones are present — the board looks "covered" (2+ future F1 races) but
  *this weekend's* race is gone.
- **Compensate:** for F1 in season, do **not** trust ESPN's date/status for the
  current or next weekend. Confirm each against `formula1.com` (or the official F1
  calendar) directly, and treat the race day (Sunday) + session times from there as
  ground truth. The coverage-critic must check this every run.
- **Observed:** 2026-07-05 (British Grand Prix, Silverstone, race Sun 5 Jul — absent
  from the board; only Belgian 17 Jul + Hungarian 24 Jul present).
  **Evidence:** https://www.formula1.com/en/racing/2026

### cyclingstage.com — Grand Tour / stage-race times (medium)
- **Quirk:** the times cyclingstage.com lists are the **on-road stage schedule**
  (roll-out / départ réel / expected finish), NOT the **Norwegian broadcast start**.
  For a Tour de France stage that is often 1–3 h apart: the racing starts around
  midday while TV 2 Play joins later. The two time semantics look identical (both a
  "start time"), so a naive lift puts the wrong clock on the board.
- **Symptom on the board:** the event's `time` disagrees with what verify sees from
  the broadcaster — `calibration.json` shows cyclingstage.com's `time` field agreeing
  on only **3 of 11 checks** (reliability ~0.38) while its `existence` field agrees
  2/2. The source is right about WHAT is happening and roughly WHEN it races, but
  wrong about when a Norwegian viewer should tune in.
- **Compensate:** the board's contract is **broadcast times** (when can I watch on
  TV 2 Play). Take the start time + streaming from **letour.fr / the TV 2 Play guide**
  (or the official race site), and use cyclingstage.com only for **stage facts** —
  stage number, route, distance, start/finish towns, flat/mountain/ITT profile. Never
  copy its clock onto `time` for a Norwegian audience without a broadcaster cross-check.
- **Observed:** 2026-07 Tour de France window, 11 time checks (3 agreed) in
  `calibration.json`; corrections logged with no field disagreement on existence.
  **Evidence:** https://www.letour.fr/en/ · https://play.tv2.no/

### Ski jumping World Cup / Four Hills — afternoon competition-round times (medium)
- **Quirk:** a ski-jumping World Cup event has a **trial round (prøveomgang)** ~1.5 h
  *before* the **competition round (konkurranseomgang)** — the one the user actually
  watches. Schedule previews and provisional venue "cannon slots" tend to surface the
  earlier trial/qualification time, so a naive estimate lands **1–2.5 h too early**.
  For the Four Hills (Vierschanzentournee) men's events the competition round is
  consistently **≈16:30 CET** (trial ~15:00 CET); the women's Four Hills events run the
  **day before** the men's at the same venue, on the same afternoon pattern.
- **Symptom on the board:** the event's `time` is an hour or two earlier than when the
  jumping the user cares about actually starts — they'd tune in during warm-up/trials,
  or `verify` quietly pushes the time later a day out (e.g. 2026-12-28 amended Innsbruck
  Bergisel HS128 men from a provisional 14:00 CET to 16:30 CET, +2.5 h).
- **Compensate:** for ski-jumping World Cup / Four Hills events, board the
  **competition-round** start from the broadcaster's sendeskjema (ran.joyn for the
  German legs; NRK / TV 2 Play / Viaplay for the Norwegian channel) or the official
  **FIS start list**, NOT a provisional venue slot or the trial-round time. Men's Four
  Hills main round ≈16:30 CET is the working prior until the FIS start list is published.
- **Observed:** 2026-12-27 (Oberstdorf/Garmisch men's rounds) + 2026-12-28 (Innsbruck
  Bergisel HS128 men, 14:00→16:30 CET amendment) — the afternoon estimate was
  systematically ~1–2.5 h too early across both verify runs.
  **Evidence:** https://www.vierschanzentournee.com/ · https://ran.joyn.de/ · https://www.fis-ski.com/

### bundesliga.com (English `/en/` site) — kickoff times shown in GMT/UK, not CET (high)
- **Quirk:** the DFL's own `bundesliga.com/en/...` matchday pages render kickoff times
  in **GMT/UK local time**, NOT in German local (CET/CEST) despite being the organizer's
  site. The numbers land **exactly 1 h below** the real German kickoff in winter (GMT =
  CET−1) and **2 h below** in summer (BST = CEST−2). The page states no time zone, so a
  naive lift treats the displayed number as CET and stores the event **1 (winter) / 2
  (summer) hours too early**. A quick tell: the canonical Bundesliga slots are Fri
  **20:30**, Sat **15:30 / 18:30**, Sun **15:30 / 17:30** CET — if `/en/` shows 19:30,
  14:30/17:30, 14:30/16:30, it is showing GMT.
- **Symptom on the board:** every Bundesliga event in a matchday is 1 h early (winter);
  when ESPN's `ger.1` static feed later arrives with the correct UTC time, the same game
  appears twice at two times (e.g. 2027-01-08 Dortmund–Mainz: ai-research 18:30 UTC vs
  static 19:30 UTC — static was right).
- **Compensate:** treat `bundesliga.com/en` numbers as **GMT/UTC in winter** (so they ARE
  the UTC time directly, Nov–Mar) and **BST in summer** (subtract 1 from the number for
  UTC). Cross-confirm the real CET kickoff against a German source (ran.joyn.de,
  kicker.de) or the canonical slot list before storing. Provenance `time` stays `primary`
  (it IS the organizer) but the conversion, not the raw number, is the fact.
- **Observed:** 2027-01-02 (Bundesliga Spieltag 15, 8–10 Jan 2027 — the whole matchday
  boarded 1 h early on 2026-12-24; Dortmund–Mainz confirmed 20:30 CET = 19:30 UTC by
  ran.joyn.de, exposing the GMT render). **Evidence:** https://www.bundesliga.com/en/bundesliga/matchday/2026-2027/15 · https://ran.joyn.de/
