---
title: "Summary and Comparison of the Practical Examples"
topics: []
authors: [afischer]
showSummary: true
weight: 7
series: ["Variable Tariffs – International"]
series_order: 7
showTableOfContents: false
---

The following overview compares the practical examples described using the five [design dimensions]({{< ref "themen/variable-tarife/grundlagen.md#gestaltungsdimensionen" >}}).

<!-- more -->

{{< alert >}}
We are currently working on this article. Information may be incomplete or partly incorrect. You can report errors or
missing details directly via a [GitHub issue](https://github.com/ait-energy/en.ergie.at/issues).
Content as of November 2026.

This page is a machine translation of the
{{< original-url text="German original" >}}. The abbreviations
were translated as well. In case of doubt, the German version applies.
{{< /alert >}}

<span id="tab-11"></span>*Table 11 Dimensions and abbreviations of the overview table*

| Dimension | Abbreviations |
|----|----|
| Block + direction | “En-Con”: energy price, consumption;<br>“En-Feed”: energy price, feed-in;<br>“NC-Con”: network charge, consumption;<br>“NC-Feed”: network charge, feed-in;<br>“Lev-Con”: levies, consumption;<br>“Lev-Feed”: levies, feed-in |
| Type of differentiation | “Stat-TV”: static time-variable;<br>“Dyn-TV”: dynamic time-variable;<br>“Stat-LV”: static location-variable;<br>“Dyn-LV”: dynamic location-variable<br>“None”: no dynamics |
| Component | “EC”: energy charge;<br>“PC”: power charge (measured);<br>“CC”: capacity charge (contracted);<br>“FC”: fixed charge;<br>“Conn”: connection charge;<br>“-VT” added to EC/PC: with volume threshold (suffix, e.g. EC-VT) |
| Primary effect | “PLR”: peak load reduction;<br>“LS”: load shifting;<br>“II”: investment incentive; “–”: no incentive (cost recovery) |
| Access (user's perspective) | “Mand”: mandatory;<br>“Opt”: free choice / opt-in;<br>“Opt-C”: optional, linked to a consideration (e.g. § 14a EnWG) |

<span id="tab-12"></span>*Table 12 Overview of the variable and dynamic tariffs examined*

| Country | Mechanism | Block + direction | Type | Compo-nent | Effect | Access | Note |
|----|----|----|----|----|----|----|----|
| [ES]({{< ref "themen/variable-tarife/international/es.md" >}}) | Network tariff 2.0 TD – energy charge (\< 15 kW) | NC-Con | Stat-TV | EC | LS | Mand | Three time zones fixed all year round (Valle / Llano / Punta). |
| [ES]({{< ref "themen/variable-tarife/international/es.md" >}}) | Network tariff 2.0 TD – power component | NC-Con | Stat-TV | CC | PLR | Mand | Two time zones; contracted capacity freely selectable per time window, limited by a circuit breaker. |
| [ES]({{< ref "themen/variable-tarife/international/es.md" >}}) | Network tariff 3.0 TD – energy charge (low voltage \> 15 kW) | NC-Con | Stat-TV | EC | LS | Mand | Six time zones (P1–P6), seasonally varying time windows. |
| [ES]({{< ref "themen/variable-tarife/international/es.md" >}}) | Network tariff 3.0 TD – power component | NC-Con | Stat-TV | CC | PLR | Mand | Same six time zones as the energy charge. |
| [ES]({{< ref "themen/variable-tarife/international/es.md" >}}) | PVPC – energy component (\< 10 kW) | En-Con | Dyn-TV | EC | LS | Opt | Quarter-hourly according to day-ahead/intraday, dampened by a forward market share (2026: 55%); network charge (2.0 TD, static time-variable) and cargos added. |
| [FR]({{< ref "themen/variable-tarife/international/fr.md" >}}) | TURPE 7 – fixed withdrawal component (CSF) | NC-Con | None | CC | PLR | Mand | €/kVA/year, without temporal differentiation. |
| [FR]({{< ref "themen/variable-tarife/international/fr.md" >}}) | TURPE 7 – variable withdrawal component (CSV) | NC-Con | Stat-TV | EC | LS | Mand | Four time windows from two seasons × HP/HC; 8 off-peak hours per day, at least 5 of them at night. |
| [FR]({{< ref "themen/variable-tarife/international/fr.md" >}}) | TURPE 7 – storage option (from 08/2026) | NC-Con + NC-Feed | Stat-TV + Stat-LV | EC | LS | Opt | Charges for withdrawal and feed-in, depending on the grid node (feed-in- or consumption-dominated) and time window; can also be negative (credit only offsets costs, no payout). Initially HTA, HTB1, HTB2. |
| [NO]({{< ref "themen/variable-tarife/international/no.md" >}}) | Capacity component (fastledd) | NC-Con | None | PC | PLR | Mand | Steps based on the average of the three highest daily load peaks in a month |
| [NO]({{< ref "themen/variable-tarife/international/no.md" >}}) | Energy charge (energiledd) | NC-Con | Stat-TV | EC | LS | Mand | Day vs. night/weekend; differentiation permitted by regulation, design and level are up to the DSO. |
| [DE]({{< ref "themen/variable-tarife/international/de.md" >}}) | § 14a EnWG – Module 1 (flat-rate reduction) | NC-Con | None | FC | – | Opt-C | Fixed amount of €110–190/a as compensation for accepting control; no price signal effect of its own. |
| [DE]({{< ref "themen/variable-tarife/international/de.md" >}}) | § 14a EnWG – Module 2 (percentage reduction) | NC-Con | None | EC | – | Opt-C | Energy charge reduced to 40% at the separate metering point, no fixed charge; the reduction is not differentiated over time. |
| [DE]({{< ref "themen/variable-tarife/international/de.md" >}}) | § 14a EnWG – Module 3 (time-variable network charge) | NC-Con | Stat-TV | EC | LS | Opt-C | Three price levels (HT/ST/NT), set per calendar year and uniformly across the grid area; only in combination with Module 1; smart metering system required. |
| [DE]({{< ref "themen/variable-tarife/international/de.md" >}}) | AgNes – network charges with an incentive function (concept only, not adopted) | NC-Con + NC-Feed | Dyn-TV + Dyn-LV | EC | LS | Opt / Mand | Not yet adopted: proposal from the orientation paper of Dec. 2025, no longer specified in the interim status of May 2026. Like the Swiss examples, dynamic as [defined]({{< ref "themen/variable-tarife/grundlagen.md#zeitliche-differenzierung" >}}), additionally differentiated by location: every 15 minutes, spatially differentiated in front of/behind a bottleneck, symmetrical with the appropriate sign, published before the day-ahead closure. Specification postponed to 2027; introduction in 2030 at the earliest (storage) or 2032 (generators). |
| [DE]({{< ref "themen/variable-tarife/international/de.md" >}}) | AgNes – financing function, low voltage (\< 100,000 kWh, discussion status, not adopted) | NC-Con | None | FC | – | Mand | Discussion status May 2026: mandatory fixed charge and energy charge; prosumers pay a surcharge of 70–90% on the fixed charge, as self-generation reduces their financing contribution, but often not the grid costs to the same extent. |
| [CH]({{< ref "themen/variable-tarife/international/ch.md" >}}) | Groupe E “Vario” – dynamic network tariff (optional tariff) | NC-Con | Dyn-TV | EC | LS | Opt | Quarter-hourly according to the forecast grid load, published by 18:00 on the previous day; revenue-neutral to the dual tariff for the standard load profile; energy remains on the dual tariff. Since 2024. |
| [CH]({{< ref "themen/variable-tarife/international/ch.md" >}}) | EKZ – dynamic optional tariff (network + energy) | NC-Con + En-Con | Dyn-TV | EC | LS | Opt | Network component based on the squared grid load forecast of grid level 7, energy component based on the day-ahead spot price; every 15 minutes, published from 18:00 on the previous day. Since 2026. Legal framework: since 2026, dynamic tariffs are also permitted as the standard tariff, in which case a non-dynamic optional tariff must be offered (Art. 18 paras. 5 and 6 StromVV). |
| [IE]({{< ref "themen/variable-tarife/international/einspeiseentgelte.md#irland" >}}) | GTUoS – network charge for generators (\> 5 MW) | NC-Feed | Stat-LV | CC | II | Mand | Flat share ≥ 70%, location-dependent share ≤ 30%, adjusted annually; 5 MW allowance for all generators. Aim: more efficient choice of location. |
| [UK]({{< ref "themen/variable-tarife/international/einspeiseentgelte.md#grossbritannien" >}}) | TNUoS – network charge for generators (transmission grid) | NC-Feed | Stat-LV | CC | II | Mand | 27 generation zones (wider tariff) plus local components, £/kW based on the contracted TEC; exemption thresholds exclude small distributed plants. |
| [UK]({{< ref "themen/variable-tarife/international/einspeiseentgelte.md#grossbritannien" >}}) | CDCM – distribution network charge for feed-in (LV Generation Aggregated) | NC-Feed | Stat-TV | EC | LS | Mand | Negative energy charge (credit) in three time windows, highest on weekdays in the late afternoon/evening; level set by each DSO. No other tariff elements in this customer category. |
| [RO]({{< ref "themen/variable-tarife/international/einspeiseentgelte.md#rumaenien" >}}) | Network charge for generators (\> 5 MW, distribution grid) | NC-Feed | Stat-LV | EC | II | Mand | Eight grid regions, levied only in regions with a generation surplus (2025: two out of eight), amounting to 6% and 17% of the respective withdrawal charges. |
| [AT]({{< ref "themen/variable-tarife/oesterreich.md" >}}) | [SNAP / WiNAP]({{< ref "themen/variable-tarife/oesterreich/netzentgelte.md#zeitvariable-nne" >}}) | NC-Con | Stat-TV | EC | LS | Mand | SNAP (since 2026): 1 Apr–30 Sep, 10:00–16:00; WiNAP (from 1 Oct 2027): 1 Oct–31 Mar, 23:00–05:00; level set in the tariff ordinance from 2027 (2026: 80% of the base value). Also applies to shared energy use in the vicinity (exclusion from the draft dropped). Right to choose under § 128 (4) ElWG not specifically regulated in the SNE-G-V. |
| [AT]({{< ref "themen/variable-tarife/oesterreich.md" >}}) | [Reduced grid usage charge in the vicinity]({{< ref "themen/variable-tarife/oesterreich/netzentgelte.md#nahebereich" >}}) | NC-Con | Stat-LV | EC | II | Mand | For energy communities: reduction of the energy charge staggered by local and regional area – locational differentiation without a temporal component. |
