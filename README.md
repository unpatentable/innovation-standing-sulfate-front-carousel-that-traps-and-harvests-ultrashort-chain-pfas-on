# Standing Sulfate-Front Carousel That Traps and Harvests Ultrashort-Chain PFAS on Commodity Resin

> **Note:** This README is an ultra-condensed summary of the research reports published by Unpatentable.org. To view the full innovation documentation and explore the complete research, use the links at the bottom of this document.

**Domain:** [Physical Sciences & Materials](https://unpatentable.org/innovation/?domain=physical-sciences-materials)
**Subdomain:** [Supramolecular Chemistry](https://unpatentable.org/innovation/?domain=physical-sciences-materials&subdomain=supramolecular-chemistry)

---

### Why We Invented This Technology
Water utilities and filter makers assume that ultrashort-chain PFAS (such as trifluoroacetic acid, TFA, and PFBA) are too small, too water-loving and too outnumbered by ordinary chloride, sulfate and nitrate to be captured selectively. The accepted options are therefore energy-hungry reverse osmosis, which only moves the PFAS into a brine, or doing nothing. Well over 100 million people in the US and Europe drink water with measurable PFAS (figures from memory, not checked for this run). TFA is rising in rain, groundwater and human blood, and activated carbon and standard ion-exchange resins let it through early. Nothing changes because short-chain compounds were long treated as the 'safe' replacements, no one owns the problem, and sorbent design is still based on hydrophobic adsorption rather than on purpose-built molecular recognition, even though supramolecular chemistry routinely achieves anion and fluorinated-guest selectivity in the lab. If this stays unquestioned, the cost is multi-billion-dollar utility retrofits that still miss the fastest-growing PFAS fraction, and small and rural systems and private-well households are left with no affordable protection.

### The Innovation
## Abstract
Ion-exchange operators fear chromatographic peaking, where sulfate pushes weakly held anions off the resin at above-feed concentration. This concept induces that failure deliberately and confines it. In a countercurrent carousel of commodity strong-base anion resin, native plus trimmed sulfate forms a standing displacement front. Trifluoroacetate (TFA) moves faster than the front behind it and slower ahead of it, so it accumulates there without needing high intrinsic selectivity. Every M resin passes, the front vessels are eluted into a brine estimated at about 0.03% of treated flow. A deliberately weakened canary column, fault-injected on a schedule fitted to operator routines, guards the trap margin. The central unknown is TFA's separation factor on candidate resins.

## Background & Prior Work
Activated carbon and single-use PFAS-selective resins hold long chains but pass TFA early. Reverse osmosis works but rejects 15–25% of the feed as concentrate. Scheurer et al. (2017) documented TFA's persistence through conventional treatment. Peaking is treated purely as a hazard: EPA's 2024 PFAS technology document defines it, and nitrate "dumping" behind sulfate is standard design lore. Kim and Benjamin (2004) modelled arsenate and nitrate peaking behind sulfate with brine recycle, the closest process analogue found. Displacement chromatography (Tiselius; Spedding's rare-earth trains) shows that traces focus at band boundaries, but it is practised as batch preparative separation with a dosed displacer. Continuous carousels (ISEP type) and Higgins loops exist for nitrate and perchlorate.

None of these uses a native-ion front as a standing trap for a trace contaminant, accumulates across many resin passes, or harvests only the front.

## Competitive Landscape & Strategic Edge
Resin vendors (Purolite, DuPont, Lanxess) compete on higher-affinity functional groups. Sorbent developers (Cyclopure, academic fluorogel and framework groups) pursue recognition chemistry. RO integrators accept the brine. Regenerable-resin systems elute everything into regenerant, then distil it. All share one blind spot: they demand equilibrium selectivity of 10⁴–10⁵ over chloride, which small hydrophilic anions cannot supply. A focusing process needs only that TFA's affinity lie between chloride and sulfate, an ordering rather than a magnitude. The edge is a process claim on certified commodity resin, softener-class hardware and salt regeneration, so it competes on operating practice rather than new chemistry, and it turns the sector's most-avoided failure into the concentrating step.

## Core Concept
**Focusing criterion.** Use the constant-separation-factor approximation with factors α_i relative to chloride. Q is resin capacity (eq/L bed), c_i are fluid concentrations (eq/L), X is the displacer (sulfate), and D = Σα_i·c_i over the weaker feed anions (Cl⁻, HCO₃⁻, NO₃⁻). Retentions in bed volumes (BV) are:
- **Front:** R_X = α_X·Q/(α_X·c_X + D).
- **Trace T behind the front:** R_a = α_T·Q/(α_X·c_X + D).
- **Trace T ahead of the front:** R_b = α_T·Q/(D + ᾱ·c_X), where ᾱ is the separation factor of the regenerant counter-ion the resin releases (1 for chloride form, about 0.27 for bicarbonate form).

T is trapped when R_a < R_X < R_b. That requires ᾱ < α_T < α_X and c_X > D(α_X − α_T)/[α_X(α_T − ᾱ)]. Three quantities govern the design:
- **Trap margin:** m = R_b/R_X − 1.
- **Residual:** the fraction of T left behind in sulfate-saturated resin is ρ = α_T/α_X.
- **Leakage:** for a linear trace with plate height H, the peak decays downstream with length H/(2m). Leakage through a guard length L_g is therefore about exp(−2·m·L_g/H) of peak concentration (estimate).

**Worked example (assumptions flagged).** Take a polystyrene Type I gel resin with Q = 1.3 eq/L. Handbook factors at 0.005–0.01 N (Clifford, recalled) are sulfate 9.1, nitrate 3.2 and bicarbonate 0.27. α_T = 3 is assumed, because no measured value was found. The feed is Cl⁻ 3.0, HCO₃⁻ 2.0, NO₃⁻ 0.16 and sulfate 1.5 meq/L, trimmed to 2.5 meq/L.

| Quantity | Value |
|---|---|
| D | 4.05 meq/L |
| R_X | 441 BV |
| R_a | 146 BV |
| R_b (chloride form) | 595 BV |
| m | 0.35 |
| ρ | 0.33 |
| Leakage at H = 2 cm, L_g = 0.6 m | about e⁻²¹ |

Bicarbonate-form regeneration lowers the sulfate threshold and avoids adding chloride. If α_T were 1.5, chloride form would need about 6.8 meq/L sulfate, while bicarbonate form would need about 2.8.

**Carousel.** Eight to sixteen softener-class vessels (0.4–0.6 m bed depth, uniform 0.3–0.6 mm beads, 10–20 BV/h) run in series on motorized multiport valves or a rotary ISEP-type valve. They index countercurrent to flow once per R_X vessel-volumes, so the sulfate front stands still in the plant frame. There are four zones:
1. **Guard:** two or three regenerated vessels at the product end.
2. **Front:** the vessels holding the sulfate front and the focused band.
3. **Strip:** saturated lead vessels receive 15–25% of product water, dosed with Na₂SO₄ or MgSO₄ to 4–6 meq/L, for at least 1.2·R_strip (about 90 BV in the example). This sweeps the residual ρ back to the front. The strip effluent joins the feed, so the same sulfate supplies the trim.
4. **Regeneration:** stripped vessels get 2–3 BV of 8–10% NaCl, or a NaCl/NaHCO₃ blend, at 120–160 g/L resin. This brine is TFA-depleted and follows existing nitrate-plant brine routes.

**Beacon and harvest.** TFA cannot be sensed inline at ng/L. Nitrate rolls up ahead of the sulfate front (known dumping), so a 220 nm UV photometer at inter-vessel ports sees a nitrate step exactly at the front. It needs roughly ≥1 mg/L nitrate; otherwise indexing is timed on integrated sulfate load. Because TFA rides the front from vessel to vessel while resin passes through, inventory accumulates over M index steps. At harvest, the front vessel and one neighbour on each side are valved out and eluted with 2 BV of 1.5 N NaCl each. This is efficient because R_T is only about α_T·Q/C ≈ 2.6 BV in brine. The concentration factor is about R_X·M/6. For M = 50 that is about 3,700×, in a band brine of about 0.03% of flow (estimates). The band brine is evaporated and sent to existing PFAS destruction services.

**Chaos layer.** A "weakened twin" canary column (same resin, 10–15 cm bed) takes a slipstream deliberately degraded by 15% sulfate dilution, so it fails before the plant does. A scheduler injects faults into the canary only: sulfate dropout, NaCl surge, 2× flow and temperature steps. The steady-state hypothesis is that the canary's beacon step arrives within ±10% of the predicted R_X. Deviations update D and m. The control rules are:
- If m < 0.2, raise sulfate trim.
- If m < 0.1, harvest immediately.
- Cap M so that a fully released band, retarded by the guard's R_b, gives at least one index period of response time (the blast radius).

Monthly composite LC-MS/MS samples of canary and product effluent verify TFA directly.

**Practice-fitted operation.** Before commissioning, a digital-ethnographic study collects consented practice traces: logbooks, alarm-acknowledgement timestamps, messaging-group threads and salt-delivery schedules. These set three things. M and brine pickup follow existing visit and delivery rhythms. Fault-injection game days fall only when someone is routinely on site. Alarms are limited to states operators already act on. Because anions with α above α_X (probably PFBA and longer on polystyrene) lag the front, a conventional PFAS-selective lead vessel upstream removes them.

## Physics & Logical Feasibility
The trap is ordinary multicomponent ion-exchange wave theory. A trace whose velocity exceeds the front's upstream and falls below it downstream has a stable accumulation point. Nitrate dumping is the same phenomenon for a non-trace ion. Mass balance closes: at 1 µg/L feed, 50 steps load under 1% of local resin capacity, so the trace stays linear. No free energy is created. Concentration is paid for by sulfate uptake and regenerant salt. Sulfate never reaches the product, since it is exchanged ahead of the guard.

The critical assumptions are:
- ᾱ < α_T < α_X on the chosen resin at feed normality.
- Sulfate's separation factor is concentration dependent (electroselectivity), so the formulas are design estimates that the canary corrects with measured retentions.
- Natural organic matter does not blind the resin faster than regeneration restores it.
- Product nitrate averages roughly feed level, so feed nitrate must sit well below its limit.

## Implementation Readiness & Key Constraints
The roadmap has three phases:
1. **Months 0–6:** measure binary isotherms for TFA, PFPrA and PFBA against chloride, nitrate and sulfate at 2–10 meq/L on four to six NSF/ANSI 61 resins (polystyrene Type I and II, polyacrylic). Select for low ρ within achievable sulfate trim.
2. **Months 6–18:** run an eight-column bench merry-go-round with UV beacons. Validate m, ρ and the leakage law against LC-MS/MS.
3. **Months 18–36:** pilot a 5–20 m³/h skid at a TFA-impacted utility with brine evaporation and third-party destruction, in parallel with the practice-trace study.

The estimated programme cost is $10–20 million, far below the ceiling. Every component exists: resins, tanks, multiport valves, UV nitrate photometers, PLCs and dosing pumps. Dependencies are access to ng/L TFA analytics, brine discharge permits, and corrosion-control review, because chloride-form operation raises the chloride-to-sulfate mass ratio.

## Utility & Purpose
The system gives small utilities a way to remove TFA, and possibly PFPrA, at an estimated total reject near 0.7% of flow, against 15–25% for reverse osmosis. Only about 0.03% carries the PFAS, at mg/L levels suited to destruction rather than landfill. The rest is ordinary regeneration brine. Operators keep familiar routines: salt deliveries, softener-style valves and scheduled brine haulage. Beneficiaries are communities downstream of fluorochemical, refrigerant-degradation and pesticide sources, groundwater systems with rising TFA, and regulators needing a credible non-RO option. Immediate use cases are wellhead treatment at 5–200 m³/h and polishing after existing PFAS resin or carbon.

## Potential Applications & Impact
Beyond municipal wellheads, the same standing-front logic applies to industrial effluents where TFA is a process by-product. It also suits bottled-water and beverage intake polishing, and pre-concentration ahead of electrochemical or hydrothermal destruction units that are uneconomic at µg/L. A household variant is possible as an optional embodiment: a softener-style tank with a gated tail cartridge returned through dealer exchange routes. Without a strip zone it captures only about (1 − ρ) of the load, so it should be offered only where measured ρ is at most 0.1.

More broadly, the concept reframes trace-contaminant removal from affinity magnitude to affinity ordering. Other trace anions bracketed by major ions, such as perchlorate, chlorate or bromate on suitably chosen resins, could be screened with the same criterion. The weakened-twin canary is transferable to any fixed-bed process with a silent failure mode.

## Market/Adoption Feasibility (If Applicable)
Capital resembles a nitrate ion-exchange plant with more, smaller vessels and extra valves. Salt demand is estimated at about 0.3 kg/m³ and sulfate trim at tens of grams per m³, giving consumables of roughly $0.03–0.08/m³ (estimate; local prices vary). Barriers are brine discharge restrictions in chloride-sensitive catchments, operator unfamiliarity with indexing carousels, and the need for jurisdiction-specific acceptance of a process whose key contaminant is verified by periodic laboratory samples rather than inline. Enablers are tightening European TFA guidance values, existing certified resins, established nitrate-plant brine practice, and the growing regenerant-handling and destruction service sector built for longer-chain PFAS.

## Risk & Counterarguments
- **Unmeasured separation factor.** α_T may fall outside the window. If TFA is not preferred over the regenerant counter-ion, or is preferred over sulfate at feed normality, no focusing occurs.
- **Band dump.** A sulfate dip or chloride surge could release an M-fold inventory. The guard's retention makes this slow, but harvest caps and canary rules are safety-critical.
- **Corrosion.** Chloride-form operation raises the chloride-to-sulfate ratio, a known lead-corrosion driver. Bicarbonate blending mitigates at higher regenerant cost.
- **Fouling.** Organic fouling degrades polystyrene resins.
- **Nitrate.** It is not removed and may transiently exceed feed level.
- **Longer chains.** They bypass the trap into the main brine unless pre-removed.
- **Chemical addition.** Regulators may resist deliberate sulfate dosing.

## Open Questions & Future Research Directions
- What are the separation factors of TFA, PFPrA and PFBA on commodity resins as a function of normality and temperature?
- Does a polyacrylic resin, with its stronger sulfate preference, widen the focusing window to include C3–C4 acids and shrink ρ enough to drop the strip zone?
- Is the plate-height leakage law quantitatively correct under film-diffusion control at ng/L?
- Can gypsum contactors replace metered sulfate?
- Can nanofiltration or sulfate precipitation close the main brine loop?
- Can a second standing front in a smaller carousel re-concentrate diluted band brine?
- Which destruction routes mineralize TFA efficiently in a nitrate-rich chloride matrix?
- How do practice-trace findings generalize across utilities of different size?

## Novelty Threshold Justification
**Medium Novelty.** The underlying wave physics is established. Peaking is documented by [EPA (2024)](https://www.epa.gov/system/files/documents/2024-04/2024-pfas-tech-cost_final-508.pdf) and modelled for arsenate and nitrate by [Kim and Benjamin (2004)](https://www.sciencedirect.com/science/article/abs/pii/S0043135404000296), and displacement focusing and carousels are textbook. What is new relative to these is the combination:
- a native-ion standing front used as a trap for a trace contaminant;
- accumulation over many resin passes with front-only harvest;
- an explicit trap criterion that includes the regenerant counter-ion;
- a sulfate-dosed strip zone that removes the residual;
- a nitrate optical beacon standing in for an unmeasurable analyte;
- a weakened-twin canary under scheduled fault injection.

Three searches found no use of peaking as a concentration step for PFAS. That is absence of evidence from a limited search, not proof of novelty.

## References & Prior Art Checks
From recall (no URL verified):
- Scheurer et al., 2017, Water Research, "Small, mobile, persistent: Trifluoroacetate in the water cycle".
- McCleaf et al., 2017, Water Research, PFAS column tests on carbon and anion exchange.
- Clifford, ion-exchange chapter, AWWA Water Quality & Treatment.
- Calgon Carbon ISEP continuous ion exchange.

Found by search:
- [EPA 2024 PFAS technologies and cost document](https://www.epa.gov/system/files/documents/2024-04/2024-pfas-tech-cost_final-508.pdf)
- [Kim & Benjamin 2004](https://www.sciencedirect.com/science/article/abs/pii/S0043135404000296)
- [Water Technology, nitrate dumping](https://www.watertechonline.com/home/article/15529483/removing-nitrates-with-ion-exchange)
- [MDPI Water TFA analytical review](https://www.mdpi.com/2073-4441/18/19/2385)
- [US 4,479,877, tributylamine nitrate resin](https://image-ppubs.uspto.gov/dirsearch-public/print/downloadPdf/4479877)

**Prior art searched:**
1. "trifluoroacetate anion exchange resin selectivity nitrate sulfate displacement chromatographic peaking TFA breakthrough bed volumes drinking water". Used the Water Technology article, Kim & Benjamin, the MDPI review and the tributylamine patent. No TFA separation factors were found.
2. "ultrashort-chain PFAS ion exchange "chromatographic peaking" OR "roll-up" deliberately concentrate displacement front sulfate carousel merry-go-round harvest band". It returned only analytical LC-MS/MS methods. Nothing was used.
3. "TFA PFBA anion exchange resin drinking water sulfate nitrate displacement effluent exceeds influent peaking exploited to concentrate regenerable brine". Used the EPA 2024 document and its reference to McCleaf et al. No deliberate-peaking process was found.

---

### About the Reports
Each innovation on Unpatentable.org is published as a three-part open documentation set:
- **Innovation Report** – the master blueprint describing the first principals concept, mechanism, and rationale behind the invention.
- **Implementation Guide** – a step-by-step, practical manual detailing how to build or prototype the innovation. Includes estimated cost breakdown.
- **Industry Impact Report** – an analytical overview exploring the potential economic, industrial, and societal effects of the innovation.

Together, these documents form a complete public disclosure package — enabling researchers, developers, and policymakers to understand, replicate, and build upon each invention.

---

### Explore this Innovation
- [Innovation Report](https://unpatentable.org/innovation/standing-sulfate-front-carousel-that-traps-and-harvests-ultrashort-chain-pfas-on-commodity-resin)
- [Implementation Guide](https://unpatentable.org/innovation/implementation-guide-standing-sulfate-front-carousel-that-traps-and-harvests-ultrashort-chain-pfas-on-commodity-resin)
- [Industry Impact Report](https://unpatentable.org/innovation/industry-impact-report-standing-sulfate-front-carousel-that-traps-and-harvests-ultrashort-chain-pfas-on-commodity-resin)

### Download PDFs
- [Innovation Report (PDF)](https://unpatentable.org/wp-content/uploads/2026/12/Standing-Sulfate-Front-Carousel-That-Traps-and-Harvests-Ultrashort-Chain-PFAS-on-Commodity-Resin.pdf)
- [Implementation Guide (PDF)](https://unpatentable.org/wp-content/uploads/2026/12/Implementation-Guide-Standing-Sulfate-Front-Carousel-That-Traps-and-Harvests-Ultrashort-Cha.pdf)
- [Industry Impact Report (PDF)](https://unpatentable.org/wp-content/uploads/2026/12/Industry-Impact-Report-Standing-Sulfate-Front-Carousel-That-Traps-and-Harvests-Ultrashort-C.pdf)

---

**Timestamps:**
- [View Main Innovation Report on Arweave](https://arweave.net/B4AbbqQB6ZXscnYY-xxJE_G0AO3wuRWkmbxcje872ek)
- [View Implementation Guide on Arweave](https://arweave.net/8ISOD6snbxvtFAcUSMixX0Lp3Kdt9Ud2a9VW3VBDO5M)

**Suggested Citation:**
> Unpatentable.org (2026). *Standing Sulfate-Front Carousel That Traps and Harvests Ultrashort-Chain PFAS on Commodity Resin.* Defensive Publication Series.
> https://unpatentable.org/innovation/standing-sulfate-front-carousel-that-traps-and-harvests-ultrashort-chain-pfas-on-commodity-resin

---

```json
{
  "domain": "Physical Sciences & Materials",
  "subdomain": "Supramolecular Chemistry",
  "published": "2026-12-06",
  "arweave_main_tx": "B4AbbqQB6ZXscnYY-xxJE_G0AO3wuRWkmbxcje872ek",
  "license": "CC BY 4.0",
  "arweave_implementation_tx": "8ISOD6snbxvtFAcUSMixX0Lp3Kdt9Ud2a9VW3VBDO5M",
  "value_unlocked": "$20B"
}
```

Unpatentable.org is a public library of timestamped defensive publications —
open innovations released into the commons to prevent monopolization, democratize knowledge, and accelerate human progress.

License: CC BY 4.0
