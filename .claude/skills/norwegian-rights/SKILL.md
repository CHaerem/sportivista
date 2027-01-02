---
name: norwegian-rights
description: Norwegian broadcast rights map — which broadcaster/streamer shows each sport/competition in Norway. Use whenever filling in or verifying the streaming field on an event ("hvor kan jeg se det"). Entries carry confidence; verify low-confidence entries per event and correct the map when rights move.
---

# Playbook: Norwegian broadcast rights (seeded 2026-07-03)

The single most important user-facing field after the start time is **where to
watch in Norway**. This map is the prior; `docs/data/tv-listings.json`
(tvkampen.com ground truth, football) and per-event verification override it.

Confidence key: `[solid]` = well-established, `[verify]` = check before relying on it.

## Streaming URL (the tappable deep link in `streaming[].url`)
The dashboard makes each streaming option's `url` tappable — "open where to watch".
A URL on the broadcaster's own domain *may* open its app (iOS Universal Links /
Android App Links) if installed; a deep per-event URL is both likelier to open the
app AND lands on the actual broadcast, not the home screen. Fill it with the most
specific *safe* URL — one you actually reached, never an invented path:
- **NRK — go deep.** NRK's programme/live URLs are stable and reliably deep-linkable:
  use the real `https://tv.nrk.no/serie/…`, `/program/…`, or `/direkte/…` page for
  THIS broadcast when you find it. This is the gold standard.
- **Football:** `docs/data/tv-listings.json` carries a per-match `url` (the tvkampen
  match page listing every Norwegian broadcaster for THAT match). `build-events` now
  applies this automatically — it points TV 2 / Viaplay football options at the
  tvkampen match page (their per-match app URLs 404), keeps NRK football on its own
  `tv.nrk.no` URL (opens the app), and makes the shared/tentative "NRK / TV 2" chip
  link to the tvkampen guide (the ONLY safe link when the broadcaster is unresolved).
  You don't need to set football URLs by hand — but do deep-link NRK per the point above.
- **TV 2 Play / Viaplay & the rest:** do NOT invent per-match paths
  (`play.tv2.no/…/<match>`) — they 404 (auth-gated). Use the service's **sport-section
  landing** (the map's fallback: `play.tv2.no/sport`, `tv.nrk.no/direkte`, `viaplay.no`),
  or a real per-event page only if you genuinely land on one.

A deep `url` you set **survives rebuilds** — build-events keeps the most specific
known URL per broadcaster and won't clobber it with the generic landing.

## Football
- Premier League → **Viaplay** [solid] (Viaplay Group holds ALL 380 PL-kamper eksklusivt i Norge 2026/27, avtale t.o.m. 2027/28; TV 2 sender ikke lenger PL. Verifisert 2026-09-14 mot allente.no/bytt.no/vg.no/nettavisen.no/strim.no. Speiler `scripts/lib/norwegian-rights.js` (~linje 174) + `authority.json` football:premier-league, som ble rettet i #461 — den gamle TV 2-mappingen klobbet den korrekte Viaplay-kanalen på hver statiske rebuild)
- La Liga → **TV 2 Play** [solid] (TV 2 renewed the Norwegian rights through summer 2030 — NTB press release kommunikasjon.ntb.no/pressemelding/18978442; the Disney+/ESPN shift is DK/SE/FI/IS only, not Norway; verified 2026-07-18)
- Champions League → **TV 2 Play** [solid]
- Europa League + Conference League → **Viaplay** [solid] (UEFA-klubbrettighetene i Norge t.o.m. 2030/31: kun CL er TV 2s — presse.viaplaygroup.no + tvkampen.com; verifisert 2026-07-27. Viaplay/TV 2-fellesavtalen gjør enkeltkamper også tilgjengelige på TV 2 Play, og norske klubbers tidlige kvalikkamper kan ha egne fri-sublisenser, f.eks. VG TV. Speiler `scripts/lib/norwegian-rights.js`, som ble rettet i #417)
- OBOS-ligaen + Eliteserien → **TV 2 Play** [solid]
- Serie A → **VG+ Sport** [verify] (Schibsted holds the Nordic Serie A rights — TV4 in Sweden, VG+ in Norway; established across prior research runs against VG's own announcement + tvkampen, and the «Paramount+» hit is the US rightsholder, a market mix-up. Corroborated 2026-12-30: sportbusiness.com/sportcal confirm Schibsted's **TV4 retains Serie A exclusively in Sweden** (after losing LaLiga) — same Nordic rightsholder group as VG+ in Norway, consistent with the VG+ Sport mapping; still no 2026-12 Norwegian-source press release so it stays `[verify per match]`. NB: a 2026-12-21 independent fact-check could NOT re-confirm the Norwegian holder from any Norwegian source; the coverage-critic once suggested the alternative TV 2 Play / Max. **tvkampen mis-channeling quirk (observed 2026-12-30 on the 2 Jan 2027 nyttårsrunden — Genoa–Cagliari etc.):** the static tvkampen enrichment stamps these Serie A matches as **`Viaplay` + `Eurosport Norge`**, which contradicts both VG+ Sport AND the research summaries on the same events — a recurring summary↔streaming mismatch (validate-events warning). tvkampen's channel assignment for Serie A is NOT trustworthy; `[verify per match]` against VG+'s own guide, and flag for improve/self-repair to map Serie A → VG+ Sport in `scripts/lib/norwegian-rights.js` so it overrides tvkampen on each static rebuild — same clobber pattern as PL #461/Europa League #417.)
- Bundesliga → **Viaplay** [solid] (Viaplay Group holds the Norwegian Bundesliga rights t.o.m. 2028/29 — Viaplay's own press release; single matches also surface on TV 2 Play «Mer fotball», TV 2 secondary. Used on the boarded Bundesliga ai-research events.)
- FIFA World Cup 2026 → **NRK + TV 2** (shared, per-match split) [verify per match]
- FA Cup (engelsk) → **Viaplay + TV 2 Play share, split per match** [verify per match] (added 2027-01-02 when boarding the 3rd-round ties for followed clubs). Viaplay and TV 2 jointly hold the Norwegian FA Cup rights — NTB press release kommunikasjon.ntb.no/pressemelding/18377092 ("den engelske FA-cupen" among shared rights) + Viaplay's own Norwegian rights page (commercial.viaplaygroup.com/partners/norway/sportsrights) + the FA's international where-to-watch sheet (Norway = Viaplay / V Sport). **Viaplay is the better-evidenced default/primary; TV 2 Play is the shared-rights secondary.** The per-match allocation (which of the two carries a given tie) is NOT published in advance — list both (landing URLs; their per-match deep links 404) and `[verify per match]` against a Norwegian TV guide near kickoff. NB: UK channel (BBC/TNT Sports/HBO Max) is NOT the Norwegian broadcaster.
- Cross-check every football entry against `docs/data/tv-listings.json` when present.

## Golf
Rights are **tiered for 2026** — the old "all golf → Viaplay" is WRONG and caused the
Corales Puntacana revert-war (verify kept amending the channel to HBO Max, the fetcher
map kept reverting it to Viaplay). Warner Bros. Discovery took ordinary PGA Tour +
two majors; Viaplay keeps the other two majors + DP World Tour. Verified 2026-07-18.
- Ordinary **PGA Tour** (incl. opposite-field events, e.g. Corales Puntacana) → **HBO Max (Sport) / Eurosport Norge** (WBD) [solid] — hbomax.com/no lists Corales/3M Open/Rocket Classic. Viaplay LOST PGA Tour for 2026.
- **The Open Championship** + **US Open** → **Viaplay** [solid]
- **DP World Tour** → **Viaplay** [verify] (golferen.no: Viaplay holds parts of DP World Tour)
- **Ryder Cup** → **Viaplay** [verify]
- **The Masters** → **Discovery+ / Max** (WBD) [solid] — WBD press release (presse.warnerbrosdiscovery.no)
- **PGA Championship** → **Discovery+ / Max** (WBD) [verify]

## Motorsport
- Formula 1 (all sessions) → **Viaplay** [solid]

## Tennis
- Roland-Garros → **Discovery+/Eurosport** [solid]
- Australian Open → **Discovery+/Eurosport** [solid]
- Wimbledon → **Max (WBD/Eurosport)** [verify] (changed from Viaplay 2026-07-03: tvkampen.com rights page lists Discovery Networks, tvtilbud.no says Max Sport carries all Grand Slams incl. Wimbledon 2026; no 2026-specific press release found)
- **ATP Tour** (incl. ALL nine ATP Masters 1000 — e.g. Rolex Paris Masters) → **TV 2 Play** [solid] (TV 2 Norge holds the ATP Tour rights in Norway 2024–2026; verified 2026-10-26 against sportcal.com during the Rolex Paris Masters check, logged in `calibration-ledger.jsonl`. WBD's pan-European ATP deal and the French Paris package (Max/Eurosport) do NOT apply to Norway, where TV 2 holds the sub-licence — do NOT map an ATP event to Max/Eurosport.)
- WTA tour events → [verify per event] (the ATP 2024–2026 TV 2 deal above does NOT cover WTA — confirm the channel per event)

## Winter sports
- Biathlon (IBU World Cup/WCH) → **NRK + TV 2 share, split per weekend** [verify per weekend] (changed from the old "NRK [solid]": NRK and TV 2 jointly hold Norwegian biathlon rights **through 2030**, dividing the World Cup weekend-by-weekend — both on free channels, NRK radio carries everything. Confirmed 2026-11-14 against NRK's own 2026/27 winter-sport program + langrenn.com + sportsidioten.no + NTB press release kommunikasjon.ntb.no/pressemelding/17879914. **Viaplay is NOT in biathlon.** Known 2026/27 split: Kontiolahti (season-opening VC, ~26.–29. nov) + Holmenkollen finale → **TV 2 / TV 2 Play**; Hochfilzen, Pokljuka, Antholz, Östersund → **NRK**; Annecy, Ruhpolding, Oberhof → TV 2. Always `[verify per weekend]` — check the specific stop against NRK's and TV 2's own program before trusting a race's channel.)
- Cross-country, ski jumping, nordic combined (FIS World Cup) → **NRK** [solid] through 2025/26; from season 2026/27 **TV 2 + Viaplay** share FIS World Cup rights [verify] (NTB press release Dec 2025, kommunikasjon.ntb.no/pressemelding/18377092; noted 2026-07-03). **The split is not wholesale: the Norwegian season-opening weekend stays on NRK.** TV 2's own 2026/27 winter press release (kommunikasjon.ntb.no/pressemelding/19113452, "Slik blir vinteren på TV 2") lists "hopp fra Lillehammer og sesongåpning langrenn fra Beitostølen (NRK)" — so the **Lillehammer ski-jump World Cup opener and the Beitostølen cross-country opener (~20–23 Nov 2026) are on NRK**, not TV 2/Viaplay. Verified 2026-11-21. Always `[verify per weekend]` for the rest of the season — the TV2/Viaplay share applies to the overseas rounds. **The static map now mirrors this: with the Norwegian-venue openers past, `scripts/lib/norwegian-rights.js` DECLINES to guess for cross-country/ski-jump/nordic (returns `[]`, like biathlon/alpine) rather than defaulting to NRK, so an overseas round's researched TV 2 Play/Viaplay channel is no longer clobbered to NRK on each rebuild — set the channel per weekend when you board the event.** Known 2026/27 cross-country splits (verify per weekend): **Trondheim/Granåsen (~4–6 Dec, Norwegian venue) → NRK**; **Davos (~11–13 Dec) → TV 2 / TV 2 Play**; **Wisła ski-jump (~4–6 Dec) → Viaplay (incl. V Sport)**. One Norwegian source notes the cross-country World Cup has three rights-holders this season (NRK / TV 2 / Viaplay). Verified 2026-12-05 (sportsidioten.no + FIS Wisła preview).
- Alpine (FIS World Cup) → **split per race from 2026/27** [verify per race] — the old "Alpine → Viaplay" is now too coarse. From season 2026/27 **TV 2 Play and Viaplay share the overseas World Cup races (per-race split), and races held IN NORWAY go to NRK**. Confirmed against TV 2's own season press release (kommunikasjon.ntb.no/pressemelding/19113452, "Slik blir vinteren på TV 2") and telenor.no/streamix's per-race table (updated 2026-10-22):
  - **TV 2 Play**: Levi, St. Moritz, Val Gardena, Alta Badia, Chamonix, Kranjska Gora, Saalbach, Garmisch, Soldeu (verified 2026-11-13: Levi women 14.11 + men 15.11 both on TV 2 Play), **Val d'Isère** (verified 2026-12-07: men's GS 12.12 + SL 13.12 on **TV 2 Sport 2 / TV 2 Direkte** per tvguide.vg.no, 1. omg. sending fra 09.55 — NB: Swedish sources (etusuora/hurbra) list Viaplay for Val d'Isère, but that is the SWEDISH rights; Norway is TV 2), **Beaver Creek** (verified 2026-12-07: women's speed weekend 11.–13.12 boarded on TV 2 Play — channel per-race, verify)
  - **Viaplay**: Sölden, Gurgl, Madonna di Campiglio, Courchevel, Bormio, Gosau, Sun Valley (verified 2026-11-12: Gurgl slalom 21–22.11 on Viaplay — board was wrongly on NRK and was corrected)
  - **NRK**: races in Norway (Kvitfjell Mar 2027) + the Alpine World Championships (Crans-Montana, 1–14 Feb 2027)
  - Always `[verify per race]`: the split is per-race, so check the specific stop against the two broadcaster schedules before trusting a race's channel.

## Athletics (friidrett)
- Wanda Diamond League (incl. Bislett Games) → **NRK** [solid] — NRK holds the rights 2025–2029 (14 meets/season + Bislett), acquired from Infront; NTB press release kommunikasjon.ntb.no/pressemelding/18535635 (announced 2025-05-22, verified 2026-07-18). NRK also has friidretts-EM 2026, VM t.o.m. 2029, and OL t.o.m. 2032.

## Cycling
- Tour de France → **TV 2 Play** [solid] (TV 2 deal covers 2026–2030 per NTB press release; hjelp.tv2.no confirms TV 2 Direkte + TV 2 Play; Eurosport Norge reportedly shares 2026 rights per cyclingweekly.com [verify]; confirmed 2026-07-03). **Owner preference: show TV 2 Play only** for the Tour — don't re-add Max/Eurosport as a "+1" even though WBD carries the opening hour (they follow it on TV 2 Play).
- Arctic Race of Norway → **TV 2 / TV 2 Play** [solid] (all stages live on TV 2 Direkte + Play — TV2 Sykkel's own announcement; also Eurosport Norge/Max internationally; verified 2026-07-18)
- PostNord Tour of Denmark (Danmark Rundt) → **Norwegian broadcaster NOT confirmed for 2026** [verify] (historically Eurosport Norge/Max; DR/DRTV is the Danish holder). Leave `streaming` empty with an honest note until confirmed.
- Other UCI races → [verify per event]

## Handball
- **NM-cupen (Norgesmesterskapet), senior finals** → **TV 2 (TV 2 Direkte / TV 2 Play)** [solid] (Norges Håndballforbunds eget finaleoppslag oppgir at begge seniorfinalene sendes på TV 2 Direkte; junior­finalene på TV 2 Sport 2. Bekreftet 2026-12-22 for NM-finalene i Oslo Spektrum 28.12.2026 (Byåsen–Sola kvinner kl 16.00, Bergen–Elverum menn kl 19.00). NHF/TV 2/MyGame samarbeider om produksjon og visning.)
- EHF EURO (EM) + IHF World Championship (VM), women & men → **TV 2 / TV 2 Play and Viaplay / TV3 share, split per match** [verify per match] (from December 2026 TV 2 and Viaplay jointly hold the Norwegian EM/VM handball rights, dividing the championship day-by-day / match-by-match; NRK carries it on radio only. Confirmed 2026-11-28 against VG's official sendeskjema + tvkampen.com + allente.no for Women's EHF EURO 2026. Known split for Norway's women's group B opener: **Norge–Romania 4 Dec → Viaplay (linear TV3)**, **Norge–Sveits 6 Dec → TV 2**, **Nord-Makedonia–Norge 8 Dec → Viaplay/TV3**; the final → TV 2. Always `[verify per match]` — the TV2/Viaplay allocation is per fixture, so check VG's schedule or tvkampen per match before trusting a channel.)

## Chess
- Norway Chess, Carlsen events → often **NRK** or **TV 2**, plus free official streams (chess24/chess.com/YouTube) [verify per event]

## Esports (CS2)
- Official tournament streams (Twitch/YouTube) — free [solid]

## Maintenance
Rights move between seasons. When a verified event contradicts this map, or a
rights change is announced (X/broadcaster accounts are usually first — see the
`x-sources` skill), update the relevant line **in the same commit** and
date-stamp the change. Never leave a known-wrong entry standing.
