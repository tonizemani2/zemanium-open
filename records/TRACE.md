# Research and historical room — claim trace

## Research release — 5 October 2026

The public Research hub is authored in `company/room/research.html`; its detailed
reference is `company/comms/src/04-technical-dossier.html`. The homepage introduces
the lab and links to Research. These are distinct reading depths, not competing
company presentations. `tools/build-public-release.py` builds all three without
replacing the unaffected founder-restored deck or other documents.

| Current claim | Source | Basis |
|---|---|---|
| $83.02 / $43.35 / $35.00 per MWh; 28.322 MW peak gross | `qa/capital-output-2026-10-05/result.json` | SIMULATED, unquoted packages; same physical trajectory, 25 years, 200 °C initial rock |
| Shift registered hot model: 6/48 broad-envelope passes | `qa/hardware-closure-shift-model-2026-10-05.json` | Uncalibrated simulation; 200 °C, 76 h development duty, not reliability |
| Shift conditional synthetic fit: 48/48 | `qa/hardware-closure-shift-analytic-fit-2026-10-05.json` | Numerical/model consistency, not experimental calibration |
| Flex FS-B01-B computational design; pressure release not authorized | `qa/hardware-closure-flex-2026-10-05.json` | MODEL; certified properties, metrology and facility review remain required |
| Flex short campaign: 1,000 strokes, 18.17 h excluding stabilization per temperature | same; `qa/hardware-closure-integrated-2026-10-05.json` | SIMULATED at 250/300/320 °C; not 25-year seal life |
| 14 intended positive/broken verdicts across seven gate families | `qa/hardware-closure-proof-2026-10-05.json` | Exercised software decisions, not physical campaign success |

The nominal CoolBrain result (2.23 °C corrected versus 9.63 °C uncorrected over
500 simulated hours at 450 °C) retains the corrected 30 September digital-furnace
basis, with waveform mismatch and physical calibration separate. The retained E7
timeline is a planned duty specification: 100 cycles between 500 and 150 °C at
30 MPa, followed by 500 hours hold—not completed exposure. New diagrams show
conceptual system architecture or these stated model results, not unfiled mechanisms.

Room campaign migration: `virtual_pushes.py` now constructs complete E7 specimen
and hold observations, uses the five-channel E9 example and registered Rev 1 task
set, and respects Q schema-first rejection and independent-authority boundaries.
A hotter declaration does not replace E7's registered duty. New outputs are dated
5 October and exclusively created; the 3 October records remain immutable.
The obsolete test requiring historical hashes to equal current source bytes was
removed rather than rewriting history. Behavioral gate/corner tests remain.

## Public artifact expansion · 5 October 2026

The Research hub now exposes the already-deployed Shift held/released states,
both build sheets, E7 specimen envelopes, flow cell and witness-coupon rack.
E7-SPC-A concept envelope illustrations retain their original revision;
E7-SPC-B is the later build sheet, not a relabeling of those illustrations.
The assembly campaign is planned. No drawing establishes pressure authorization,
manufacture or completed physical exposure.

Eight supporting graphics retain their 2–3 October boundaries: stroke,
deliverability, drilling-cost ranking, qualitative risks, proposed run order,
external IDDP-2 history, the earlier cost ladder and declared stress boxes.
Archived cost rows are different project definitions, not current prices or
additive savings. Risk positions and box fractions are not probabilities.
The old blanket certification-market graphic is not promoted as current fact.

Eight existing public JSON records are directly inspectable and downloadable.
The older E7, E9, Q and duty-corner verdicts used superseded checkers; their
positive results do not establish compliance with the 5 October contracts or
independently authenticate measurements. The current dossier remains authoritative.
No new mechanism-bearing record, raw CAD or private pressure-reaction drawing
was added to the public release.

## Historical content-model trace — 4 October 2026

The sections below trace `company/room/content.py`, still used by the historical
deck and retained copy consumers. They are not current Research price or hardware
headlines. Its numeric trace checks remain in `tools/build-room.py`.

---

## 1. Standing laws applied to this room

| # | Law | In this room |
|---|---|---|
| S1 | Declared-box fractions and stress draws are never probabilities | §04 stress draws |
| S2 | Assumed commercial structures are labeled assumed, never guarantees | §04 fixed capital |
| S3 | Every $/kW or capital quote states scope | §04 capital ceiling |
| S4 | Different project definitions are never summed or merged | §04 example vs sensitivities |
| S5 | Label vocabulary: source-derived · SIMULATED · proposed · unknown | every row below |
| S6 | Zero measured Zemanium hot-duty hours in this release | §00 stats, §13 |
| S7 | The stopped controller search is published, not tuned away | §05 |
| S8 | Structural numbers are identifiers (section IDs, record names, dates, case IDs), not claims | §9 register |

## 2. Field replay (source-derived, external)

| Quote in the room | Source (+ key) | Label | Caveat |
|---|---|---|---|
| `518` published depth rows | `qa/confidence-forge-profile-2026-10-04.json` → `profile` row count | source-derived (external) | SLB / Utah FORGE processed interpretation; not Zemanium sensor measurements |
| `12,074.384` surface-bpd total | same → `surface_total_bpd` | source-derived (external) | final workbook interpretation; surface barrels, not downhole barrels |
| `36.344%` unresolved deep aggregate | same → `unresolved_share` × 100 | source-derived (external) | aggregate below the attributed intervals, not one fracture; never inferred from deeper temperature samples |
| `GDR 1668` · `DOI 10.15121/2473673` · `CC BY 4.0` | dataset attribution carried in the record | verified (published) | attribution travels with every quotation of the numbers above |

## 3. Matched model cases and stress draws (SIMULATED)

| Quote | Source (+ key) | Label | Caveat |
|---|---|---|---|
| `24` matched independent model cases | `qa/confidence-geophires-2026-10-04/summary.json` → `cases` | SIMULATED | GEOPHIRES-X `3.18.3`, declared inputs |
| one depletion challenge (`25` cases total in the download) | `qa/confidence-geophires-2026-10-04/` case set, incl. `1.4e7` volume case | SIMULATED | the adverse case is retained, not dropped |
| `2,000` common financial stress draws | `qa/confidence-geophires-2026-10-04/financial-uncertainty.json` → `draw_count` | SIMULATED on `assumption` distributions | conditional computations, never geological probabilities or confidence intervals |

## 4. Cost boundary (SIMULATED; one selected example)

| Quote | Source (+ key) | Label | Caveat |
|---|---|---|---|
| `$68.40/MWh` selected example | `summary.json` case `t200-q294-d12-pi50-v1e+09` → `lcoe_usd_mwh` | SIMULATED | selected by exact case ID; incomplete pre-tax project-cost scope; never the hero and never a floor |
| `200 °C` assumed initial rock · `294 kg/s` · `12`-inch ID · `PI/II 50` · `25` simulated years · assumed `$107.5m` fixed capital | same case identity and inputs | assumption + SIMULATED | the complete boundary travels with the price |
| `1` km³ / `20` fractures / `900` m assumed geometry (decision-room boundary) | `qa/confidence-geophires-2026-10-04/summary.json` → boundary note | assumption | fixed capital across flows is a controlled comparison, not optimized sizing |
| `$30/MWh` mission and the `$1.292m` surface-capital ceiling retaining assumed `$37m` subsurface | same boundary arithmetic (`capital requirement` derivation on the selected case) | requirement (SIMULATED arithmetic) | design requirement, not an equipment offer or quotation |
| `zero pumping` sensitivity `$67.51/MWh` · `20%` lower capital + associated fixed O&M `$56.47/MWh` | same record's declared-trajectory sensitivities | SIMULATED counterfactual | not delivered savings |
| `240 °C` branch out-of-range ORC-correlation warning | `summary.json` case warnings (`correlations may not be valid above 200 °C`) | SIMULATED, warning retained | no unconditional cheap-power result |
| smaller-volume case (`0.014` km³, `1.4e7` m³ class) fails thermal/operating domain | depletion-challenge case record | SIMULATED, rejected | signed negative export (`−0.0684 PJ remaining` class output) stays in the record |

## 5. Controller campaign (SIMULATED, frozen, stopped)

| Quote | Source (+ key) | Label | Caveat |
|---|---|---|---|
| `0 of 12` development cases cleared the gate | `qa/reservoir-control-headroom-2026-10-04/summary.json` → `pairs[].passed` | SIMULATED | gate = ≥`25%` gain against **both** strong oracles (oracle-static and oracle-afcd) |
| `3.313%` median versus the stronger oracle | `qa/reservoir-control-delivery-corrected-2026-10-04/summary.json` → `comparisons.gain_distributions_pct.best_oracle.median` = 3.3128841802076536 | nondeployable perfect-information diagnostic | clairvoyant-only schedule; never a deployable controller result |
| `39.768%` versus the weaker passive abstraction | same → `passive-afcd.median` = 39.767997986278026 | SIMULATED diagnostic | recorded here only to forbid substitution; never quoted as the result |
| no causal candidate evaluated; candidate cost gate not evaluated | same → `candidate_evaluation_run=false`, `candidate_cost_gate=null` | fact | not FAIL and not PASS |
| `48` evaluation cases withheld | `software/reservoir-control/PLAN.md` frozen protocol | fact | the untouched evaluation set stays untouched |
| `2` percentage-point / `1%` numerical agreement gates, `6 of 12`, `≥20%` median, `p10 ≥0%`, `≥−2%` worst, `≥10%` cost reduction at the `$2m/8%` boundary, `p10` premium `≥$2m`, `≥3%` sensing-adaptive margin | `company/SOTA-CAMPAIGN.md` §1.2 items 5–6 | proposed promotion gates | minimum bar for any later simulated promotion |

## 6. Superhot campaign gates (proposed bench duty)

| Quote | Source | Label | Caveat |
|---|---|---|---|
| `500` operating hours at nominal `450 °C` gauge segment, five points within `±5 °C`, housing at or below `100 °C`, witnessed | `company/SOTA-CAMPAIGN.md` §2; `research-superhot/phase2/B-materialization/TEST-PLAN-500H-REV-B.md` | proposed | bench duty target, not a tool rating; atmospheric furnace envelope, never `≥22 MPa` downhole service |
| T0: `1,000` pulses per assembly, `≤2 ns` centered repeatability, `≥10 dB` isolation, α(f) over `0.1`–`2 MHz` | same | proposed | amplitude gate incomplete without matched-duty path references |
| T1: `3` calibration cycles through `25`/`100`/`200`/`300`/`375`/`425`/`450`/`500 °C`, `1` held-out sweep, residual SD `≤1.5 °C` | same | proposed | never fit to the held-out sweep |
| T1.5: `100 h` at nominal `450 °C`, fouling estimate within `±50%` of gravimetric truth | same | proposed | correction benefit only, never competitor SOTA |
| T2: `500` contiguous hours, checkpoints at `0 h`, every `24 h`, `500 h`, `≥1 Hz` reference data, deposit bound `±15 µm`, `3` post-plateau ramps `450↔250 °C`, `≥3` preconditioning cycles | same | proposed | missing checkpoints or signal loss prevents a complete pass |
| `2` serialized assemblies; `4` sweeps in T1 counting the held-out one | same | proposed | two specimens establish no reliability percentage and no `25`-year life |

## 7. Comparator matrix (fetched `2026-10-04`; vendor-stated unless noted)

| Quote | Source (+ URL) | Label | Caveat |
|---|---|---|---|
| Sentek NovaPT-D: up to `500 °C` custom, `0.5 °C` accuracy, up to `15` sensors, `1 Hz`, drift `<0.1 °C`/yr at `300 °C`, datasheet `R26.05.18` | sentekinstrument.com/dpt/ + NovaPT-D datasheet PDF | vendor-stated | no operating hours, attack record or witness evidence published → unknown, not zero capability |
| Kaldera PTS MAX: `300 °C` for up to `6 h`, `350 °C` for up to `4 h`, `±0.15 °C`, `8` samples/s | kalderasystems.com PTS MAX datasheet PDF | vendor-stated | duration-limited inside the rating |
| polyimide fiber class `+300 °C`; modeled `1` year at `+300 °C` in air (`15` years at `250 °C`, `1` month at `350 °C`) | Exail technical note PDF | vendor-stated / model lifetime | coating class, not a sensor duty record |
| Raman DTS study `Sensors 2019`: ROTDR to `450 °C`; cable `360 °C` for `7` days in a furnace | PMC6387110 | published study | demonstration, not a witnessed qualification |
| waveguide ultrasonics: mineral-oil laboratory test to `260 °C` (`SGW 2011`); X-Wave SBIR Phase I `2025`, `$206,500`, `DE-SC0025834` | pangea.stanford.edu SGW 2011 PDF; sbir.gov award 218911 | published record | nuclear/fusion diagnostics, not borehole service; no duty record |

## 8. Release structure

Section spine `00`–`13` (current evidence → lifetime output → superhot sensing →
the working replay → the cost boundary → the stopped campaign → what must
change → lifetime campaign → superhot campaign → competitive claims → capital
and buyer decision → technical ownership → reproduce and challenge → claim
boundaries) is navigation, not a claim. Release identifier
`2026-10-04-public-sota` names the curated evidence release, not a build date.

## 9. Numeric token register (current copy only)

Structural identifiers and quoted values that carry no independent row above;
enumerated so the zero-untraced-numbers law stays enforceable. This register
applies to the current `company/room/content.py` copy only and authorizes no
legacy headline.

| Token | Meaning |
|---|---|
| `0`–`8` | tier counts, gate counts, cycle counts, day/hour counts quoted in §5–§7 |
| `00` `01` `02` `03` `04` `05` `06` `07` `08` `09` `10` `11` `12` `13` | section IDs (navigation) |
| `15` | Sentek sensor-channel count (vendor-stated) |
| `20` | lifetime median-gate percent (proposed) |
| `22` | `≥22 MPa` pressure envelope held out of the furnace claim |
| `24` `25` | matched model cases; 25-year horizon and 25% gate |
| `30` `37` `50` | mission $/MWh; assumed subsurface $m; PI/II index |
| `48` | withheld evaluation cases |
| `0.1` `0.5` `0.15` `1.5` | α(f) band start (MHz); Sentek accuracy (°C); Kaldera accuracy (°C); calibration SD (°C) |
| `100` `200` `240` `250` `260` `294` `300` `350` `360` `450` `500` | temperatures (°C), durations (h), flow (kg/s), demonstration values per §4–§7 |
| `4.0` | CC BY 4.0 license |
| `518` | preserved field depth rows |
| `1668` `2011` `2019` `2025` `2026` | GDR id; SGW year; Sensors year; SBIR award year; dates |
| `1,000` | T0 pulses per assembly |
| `1.292` `107.5` `2,000` | surface-capital ceiling ($m); assumed fixed capital ($m); stress draws |
| `3.313` `56.47` `67.51` `68.40` | stronger-oracle median (%); sensitivity rows ($/MWh); selected example ($/MWh) |
| `3.18.3` | GEOPHIRES-X engine version |
| `36.344` `2473673` `10.15121` `26.05.18` `12,074.384` | unresolved share (%); DOI; DOI prefix; Sentek datasheet revision; surface-bpd total |
