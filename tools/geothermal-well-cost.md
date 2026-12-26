Tool · [Toni Zemani](https://noumenaenergy.com/about#toni-zemani) · 8 December 2026

# Geothermal well cost calculator: what a power well costs to drill.

A geothermal power well costs $346 to $633 per foot to drill at Fervo Energy's Cape Station in Utah, by the National Laboratory of the Rockies' 2025 record of its first six wells. At the mean of those six, $433 a foot, a 13,500 foot well comes to $5.85 million and about 29 days on the rig. Enter your own depth and rate, or pick a US state and the calculator takes the depth at which its rock reaches 200 °C from our heat-flow model.

Cost per foot and feet per day are measured, quoted from NLR (formerly NREL), which worked from data Fervo supplied. Depths by state are Noumena Energy model results on the IHFC Global Heat Flow Database 2024, labelled [MODEL]. A cost built from a modelled depth and a measured rate is arithmetic at a flat rate per foot.

01 / Calculator

## Calculate the cost of a geothermal well. Drilling record to start from Cape Station, mean of the first six wells Cape Station, fastest well Cape Station, first well Project Red pilot, mean of two wells Your own numbers Depth from our heat-flow model, 200 °C at the state median [MODEL] Your own depth Nevada, 4.4 km Idaho, 5.0 km California, 5.9 km Oregon, 5.9 km Colorado, 6.1 km Utah, 6.1 km Arizona, 6.2 km Measured depth, feet of hole drilled Drilling cost, $ per foot Drilling rate, feet per day Completion, stimulation and testing per well, $ million Production wells Injection wells per production well Net power per production well, MW Drilling cost per well $5.85 million

Days on the rig

28.6

Per well with completion

$5.85 million

Wells in the field

10

Well field

$58.5 million

Field capacity

50 MW

Well field per kW

$1,169

Share of the power price

$14.34 per MWh

Change any field and the result updates. The power-price share spreads the well field over 25 years at a 7.7% discount rate and an 85% capacity factor, the midpoints of Lazard's 2026 geothermal inputs.

The calculator needs JavaScript. The formula below gives the same result by hand.

For a horizontal well, add the lateral to the depth: Cape Station's laterals ran about 4,700 feet. To turn the well field and the plant into a price for the power, carry the cost per kW into our [LCOE calculator](https://noumenaenergy.com/lcoe-calculator).

02 / Record

## What geothermal wells cost per foot, measured.

NLR's 2025 update of the US drilling cost curves publishes the days, depth and cost per foot of Fervo's two Project Red pilot wells in Nevada and its first six horizontal wells at Cape Station in Utah:

| Well | Total depth | Days | Feet per day | Cost per foot | Drilling cost |
|---|---|---|---|---|---|
| Project Red 1 | 11,220 ft | 71 | 158 | $994.62 | $11.2 million |
| Project Red 2 | 11,211 ft | 58 | 193 | $1,106.74 | $12.4 million |
| Cape Station 3 | 13,316 ft | 33.75 | 312 | $633.45 | $8.4 million |
| Cape Station 4 | 13,272 ft | 25.91 | 440 | $471.59 | $6.3 million |
| Cape Station 5 | 13,601 ft | 24.26 | 504 | $395.71 | $5.4 million |
| Cape Station 6 | 13,289 ft | 20.1 | 567 | $346.45 | $4.6 million |
| Cape Station 7 | 13,949 ft | 23.71 | 472 | $394.08 | $5.5 million |
| Cape Station 8 | 13,734 ft | 22.27 | 539 | $357.36 | $4.9 million |

Depth, days, feet per day and cost per foot are NLR's Table 1. The last column is depth times cost per foot. Across the six Cape Station wells the mean is $433 a foot and 472 feet a day, and the Project Red wells cost close to three times the Cape Station average, in NLR's words. Fervo itself reported its cost per well at Cape Station falling from $9.4 million to $4.8 million.

03 / By state

## What it costs to drill to 200 °C in seven US states.

How deep a well has to go depends on the heat flow under it. Our conduction model, run on the measured heat-flow values in each state, gives the depth at which rock reaches 200 °C, where flash power plants start. Priced at the Cape Station rates above, a vertical well to that depth costs:

| State | Depth to 200 °C | At $346 per foot | At $433 per foot | At $633 per foot | Days at 472 ft per day |
|---|---|---|---|---|---|
| [Nevada](https://noumenaenergy.com/geothermal/nevada) | 4.4 km (14,400 ft) | $5.0 million | $6.2 million | $9.1 million | 31 |
| [Idaho](https://noumenaenergy.com/geothermal/idaho) | 5.0 km (16,400 ft) | $5.7 million | $7.1 million | $10.4 million | 35 |
| [California](https://noumenaenergy.com/geothermal/california) | 5.9 km (19,400 ft) | $6.7 million | $8.4 million | $12.3 million | 41 |
| [Oregon](https://noumenaenergy.com/geothermal/oregon) | 5.9 km (19,400 ft) | $6.7 million | $8.4 million | $12.3 million | 41 |
| [Colorado](https://noumenaenergy.com/geothermal/colorado) | 6.1 km (20,000 ft) | $6.9 million | $8.7 million | $12.7 million | 42 |
| [Utah](https://noumenaenergy.com/geothermal/utah) | 6.1 km (20,000 ft) | $6.9 million | $8.7 million | $12.7 million | 42 |
| Arizona | 6.2 km (20,300 ft) | $7.0 million | $8.8 million | $12.9 million | 43 |

Depth [MODEL] on measured heat flow · rates measured at Cape Station · cost is arithmetic at a flat rate · 8 December 2026

These are depths at each state's median heat flow. Developers drill where the heat is shallower than the median: Cape Station's wells are 13,272 to 15,347 feet long including their laterals and met rock at 229 °C. The deepest of these depths, about 20,000 feet, is what Fervo reported drilling in 21 days at its Sawtooth 7 well in 2026 (19,448 feet of measured depth). The full table of 29 states, with the depth to 150 °C, is on our [geothermal map](https://noumenaenergy.com/guides/geothermal-map).

04 / Method

## How the cost of a well is calculated.

`drilling cost = measured depth (ft) x cost per foot`

`days on the rig = measured depth (ft) / feet per day`

`well field = (drilling cost + completion) x production wells x (1 + injection wells per production well)`

`well field per kW = well field / (production wells x MW per well x 1000)`

The default field is five production wells and five injection wells, one injector for each producer as in the Project Red pair. Ten megawatts per production well is ARPA-E's figure for today's enhanced geothermal wells, which commercial equipment limits to about 220 °C. At 13,500 feet and $433.11 a foot each well costs $5.85 million to drill, the ten wells cost $58.5 million, and 50 MW of capacity carries $1,169 of well field per kW.

The last line of the result turns that into dollars per megawatt-hour with the capital recovery factor of our [LCOE calculator](https://noumenaenergy.com/lcoe-calculator): $1,169 x 0.0913 / (8.76 x 0.85) = $14.34 per MWh. Lazard's 2026 range for a whole new geothermal plant is $5,135 to $6,635 per kW, and NLR puts drilling at 30% to 57% of a new plant's capital cost.

05 / Drivers

## What moves the cost of a geothermal well.

### Feet per day

A rig is paid by the day, so cost per foot falls as drilling speeds up. Between its first and sixth Cape Station wells Fervo went from 312 to 567 feet a day and from $633 to $346 a foot. NLR's 2025 cost curves take an average rate of penetration of 75 feet an hour, three times the 25 feet an hour of the 2017 GeoVision baseline, and land 12% to 24% below that baseline for vertical wells and 18% to 26% below it for horizontal wells.

### Casing and cement

The US Department of Energy puts casing and cementing materials and operations at around 30% to 40% or more of what a well costs. NLR's model now assumes casing runs into the hole at 800 feet an hour, up from 300, because casing running tools make up each joint by machine.

### Trouble time

Lost circulation, stuck pipe and rig repairs add days. NLR cut its allowance for them from 15% to 10% of well cost, and notes that the Cape Station wells together came in at about 84% of their authorised budget.

### Temperature

Hotter rock gives more power per well and asks more of the steel. ARPA-E puts wells above 375 °C at up to 30 to 50 MW each, three to five times today's 10. Our cost model prices a completed superhot well at $35 million on today's public inputs, $24.8 million in the plant that reaches $45 per MWh and $18 million in the one that reaches $31 ([MODEL], 20 November 2026). The [superhot cost guide](https://noumenaenergy.com/guides/what-superhot-geothermal-has-to-cost) shows each lever between those numbers.

Casing is our field. We are designing Durandal, a casing joint for wells at 450 to 500 °C. For a review of a well design or a drilling budget, write to [toni@noumenaenergy.com](mailto:toni@noumenaenergy.com).

06 / Heat pumps

## Heat pump boreholes are priced another way.

This page prices wells for power plants. A home or office geothermal heat pump uses holes about 4 inches across and 100 to 400 feet deep, according to the US Department of Energy, and makes no electricity. Our [guide to geothermal wells](https://noumenaenergy.com/guides/geothermal-wells) sets the two kinds side by side.

07 / Questions

## Common questions.

### How much does it cost to drill a geothermal well?

For a power plant, millions of dollars. Fervo Energy's first six Cape Station wells in Utah cost $4.6 million to $8.4 million each to drill, at $346 to $633 per foot for 13,272 to 13,949 feet, by NLR's 2025 record. Fervo reported its cost per well falling from $9.4 million to $4.8 million.

### What does geothermal drilling cost per foot?

$346 to $633 per foot across the first six wells at Cape Station, with a mean of $433, and $995 and $1,107 for the two Project Red pilot wells before them. All eight figures are in NLR's 2025 Geothermal Drilling Cost Curves Update.

### How much does it cost to drill a geothermal well to 200 °C in Nevada compared with Utah?

At the state median heat flow, 200 °C lies 4.4 km down in Nevada and 6.1 km down in Utah, by our model on the IHFC heat-flow database ([MODEL]). At Cape Station's mean rate of $433 a foot that is $6.2 million of drilling in Nevada and $8.7 million in Utah. Local hot spots sit shallower than the median, which is where projects are sited.

### How long does it take to drill a geothermal well?

Three to five weeks at Cape Station: the six wells took 20 to 34 days for about 13,500 feet, a mean of 472 feet a day. The Project Red wells took 58 and 71 days for about 11,200 feet. Fervo reported 19,448 feet in 21 days at its Sawtooth 7 well in 2026.

### How much do the wells add to the cost of geothermal electricity?

In the calculator's default field, ten wells at $5.85 million serve 50 MW, which is $1,169 of drilling per kW and $14.34 per MWh over 25 years at a 7.7% discount rate. Completion, stimulation and exploration come on top. NLR puts drilling at 30% to 57% of a new plant's capital cost.

### How much does a superhot geothermal well cost?

Our cost model prices a completed well into rock above 400 °C at $35 million on today's public inputs, and at $24.8 million and $18 million in the plants that reach $45 and $31 per MWh ([MODEL], 20 November 2026). ARPA-E puts such a well at up to 30 to 50 MW, against about 10 for today's enhanced geothermal wells.

### Does this calculator price a home geothermal well?

It prices wells for power plants: the eight wells in its record are 11,211 to 13,949 feet long. Heat pump boreholes are 100 to 400 feet deep, according to the US Department of Energy.

08 / Sources

## Sources.

1. Akindipe and Witter, [2025 Geothermal Drilling Cost Curves Update](https://docs.nlr.gov/docs/fy25osti/92793.pdf), NREL/CP-5700-92793, July 2025, read 8 December 2026 (Table 1, from El-Sadi and others 2024: days, depth, feet per day and cost per foot; Table 5: model assumptions; cost curves; Cape Station well lengths and budget).
2. Global Heat Flow Data Assessment Group and others, [The Global Heat Flow Database: Release 2024](https://doi.org/10.5880/fidgeo.2024.014), version 2026.03, GFZ Data Services, CC BY 4.0.
3. Noumena Energy, depth-to-temperature model on the IHFC database: conduction with k = 2.5 W/m/K, 1 µW/m³ of radiogenic heat in the top 10 km, surface 12 °C; registered and time-stamped before the run, 27 November 2026. [MODEL].
4. ARPA-E, [SUPERHOT program](https://arpa-e.energy.gov/programs-and-initiatives/view-all-programs/superhot), read 8 December 2026 (about 10 MW per production well at about 220 °C; 30 to 50 MW above 375 °C).
5. US Department of Energy, Office of Geothermal, [Enhanced geothermal systems](https://www.energy.gov/hgeo/geothermal/enhanced-geothermal-systems), read 8 December 2026 (casing and cementing share of well cost).
6. Journal of Petroleum Technology, [Hot prospects](https://jpt.spe.org/hot-prospects-good-news-keeps-flowing-for-these-four-geothermal-firms), 18 April 2024, read 8 December 2026 (Cape Station cost per well, company statement).
7. Fervo Energy, [third-generation well design release](https://fervoenergy.gcs-web.com/news-releases/news-release-details/fervo-energy-learning-curve-continues-3rd-generation-well-design), 8 July 2026. Company statement (Sawtooth 7).
8. Lazard, [Levelized Cost of Energy+, version 19.0](https://www.lazard.com/research-insights/levelized-cost-of-energyplus-lcoeplus/), 13 July 2026 (plant capital cost, discount rate, life and capacity factor midpoints).
9. US Department of Energy, [Geothermal heat pump basics](http://energy.gov/eere/energybasics/articles/geothermal-heat-pump-basics), read 27 November 2026 (borehole size and depth).
10. Noumena Energy, [cost authority record](https://noumenaenergy.com/guides/what-superhot-geothermal-has-to-cost), 20 November 2026. [MODEL].

Text and tables on this page are licensed [CC BY 4.0](https://creativecommons.org/licenses/by/4.0/); the calculator code is MIT. Cite as: Toni Zemani, "Geothermal well cost calculator", Noumena Energy, 8 December 2026. [All open models, records and drawings ](https://noumenaenergy.com/open/)

---
Source: https://noumenaenergy.com/geothermal-well-cost
Publisher: Noumena Energy (https://noumenaenergy.com/). Contact: toni@noumenaenergy.com
Licence: text and figures CC BY 4.0 (https://creativecommons.org/licenses/by/4.0/); code MIT.
