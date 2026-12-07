---
title: "Germany"
topics: []
authors: [afischer]
showSummary: true
weight: 4
series: ["Variable Tariffs – International"]
series_order: 4
summary: "Time-variable network charges under § 14a EnWG Module 3 and the AgNes discussion proposal of the Federal Network Agency."
---

<!-- more -->

{{< alert >}}
We are currently working on this article. Information may be incomplete or partly incorrect. You can report errors or
missing details directly via a [GitHub issue](https://github.com/ait-energy/en.ergie.at/issues).
Content as of November 2026.

This page is a machine translation of the
{{< original-url text="German original" >}}. Figures are shown in
their original language. In case of doubt, the German version applies.
{{< /alert >}}

## Variable Network Charges in Module 3 of § 14a EnWG {#modul-3}

### Controllable Consumer Devices and Optional Modules {#steuve}

In Germany, the integration of controllable consumer devices (steuerbare Verbrauchseinrichtungen, SteuVE) is anchored in law by § 14a of the Energy Industry Act (EnWG)[^enwg_14a] and was specified by the Federal Network Agency's (BNetzA) determination BK6-22-300 of 27 November 2023, which has applied since 1 January 2024.[^bnetza_steuve] SteuVE include in particular heat pumps including auxiliary or emergency heating, non-public charging points for electric vehicles, room cooling systems and, with regard to grid withdrawal, battery storage, provided their connected load exceeds 4.2 kW and they are connected to the low-voltage grid.

The rule follows a regulatory trade-off logic: system operators may no longer delay or refuse the grid connection of such devices by referring to possible local overloading. In return, they may temporarily “dim” the power drawn by the devices concerned when grid overload is specifically imminent. A minimum power of 4.2 kW is always guaranteed, so that heat pumps, for example, can continue to operate and electric vehicles can continue to charge, while regular household consumption remains completely unaffected by the control.[^bnetza_steuve] In return for accepting this control, operators of SteuVE receive a reduced network charge, for which three modules are available: users must choose between Module 1 and Module 2, while Module 3, the time-variable network charge, is an optional addition to Module 1.

<span id="tab-8"></span>*Table 8 Overview of the three optional modules for reducing network charges under § 14a EnWG*

| Module 1 - Flat-rate reduction | Module 2 - Percentage reduction | Module 3 - Time-variable network charge |
|----|----|----|
| Flat rate per system operator determined according to nationwide rules: €110–190/year (as of 2023); independent of consumption. | Reduction of the network energy charge (ct/kWh) for withdrawal at the separate metering point of the SteuVE to 40% of the standard value in low voltage without power metering. In addition, no network fixed charge for consumption at the separate meter. | Several time windows with three price levels (HT/NT/ST) of the local network charge. Time windows and price levels are set for each calendar year and must be billed in at least two quarters per year. Available since April 2025. |
| No separate meter required. | Separate metering point for the SteuVE required. | Smart metering system required |
| Switching to Module 2 possible, but not retroactively. | Switching to Module 1 possible, but not retroactively. | Can only be chosen in combination with Module 1. Combination with Module 2 is not possible. |

### Time-Variable Network Charge (Module 3) {#zeitvariables-netzentgelt}

Since April 2025, system operators have been obliged to offer a time-variable network charge as defined in Module 3, which can only be chosen in combination with Module 1.[^bnetza_steuve] It provides for several time windows with three price levels (high tariff HT, standard tariff ST, low tariff NT), which are set for each calendar year, apply uniformly across the grid area and must be billed in at least two quarters of a year. The aim is to create an economic incentive to shift flexible consumption to times of low grid load without mandatory control interventions, and without disadvantaging customers whose consumption cannot be shifted.

Certain requirements apply to the tariff design of the DSOs, which the BDEW[^bdew_modul3] summarises as follows:

- High-load tariff (HT): at least 2 hours per day and a maximum surcharge of 100% on the ST

- Low-load tariff (NT): corridor between 10% and 40% of the ST.

- Standard tariff (ST): standard load profile (SLP) energy charge for low voltage

- Secondary condition: a consumer with the H0 profile for a household customer would be indifferent with regard to choosing Module 3, i.e. the network charge payable would not differ, if no energy is shifted.

### Design by the Distribution System Operators {#ausgestaltung-vnb}

How distribution system operators implement this framework in practice was examined in an analysis by the Forschungsstelle für Energiewirtschaft e.V. (FfE)[^ffe_14a]. [Figure 14](#abb-14) visualises the time windows chosen by selected DSOs, which cover a broad range of grid areas, including urban and rural grid areas.

![Figure 14 Overview of the periods chosen by DSOs for tariff windows under § 14a EnWG Module 3 from 2025](/images/variable-tarife/international/abb-14.png)

<span id="abb-14"></span>*Figure 14 Overview of the periods chosen by DSOs for tariff windows under § 14a EnWG Module 3 from 2025[^ffe_14a]*

In addition, [Figure 15](#abb-15) shows the price levels of the DSOs examined.

![Figure 15 Overview of the price levels of the DSOs' tariff windows under § 14a EnWG Module 3](/images/variable-tarife/international/abb-15.png)

<span id="abb-15"></span>*Figure 15 Overview of the price levels of the DSOs' tariff windows under § 14a EnWG Module 3[^ffe_14a_tarifstufen]*

The FfE analysis of the Module 3 tariffs of 12 DSOs shows an average standard tariff of 7.83 ct/kWh, a high tariff of 11.82 ct/kWh and a low tariff of 2.19 ct/kWh, with price spreads varying considerably between the DSOs (largest at MitNetz with +7.52/-6.69 ct/kWh, the cheapest low tariff at EWE Netz with 0.49 ct/kWh) and following no recognisable pattern by type of grid area or region. In terms of timing, the high-tariff window for most DSOs is in the evening (mostly between 17:00 and 21:00) and the low-tariff window at night. Individual DSOs additionally set a low-tariff window around midday to incentivise PV self-consumption. According to FfE, with price spreads above 10 ct/kWh (6 of the 12 DSOs), savings of around €6 compared with the standard tariff can be achieved, for example, by shifting the charging of an electric car (60 kWh). A smart metering system is always required. FfE also points to a possible overlap with dynamic energy prices and to additional optimisation through home energy management systems (HEMS). An analysis by itemsnet.de[^itemsnet_zeitvariabel] of the provisional price sheets of the 12 largest DSOs (around 45% market share) for the billing year 2026 finds minor deviations from the previous year: overall, high-tariff levels are lower in 2026; in a quarterly comparison, the high-tariff range fell from around 10–17 ct/kWh (2025) to around 8–13 ct/kWh (2026); and almost all DSOs now offer the three tariff levels all year round (only one DSO in 2025), while the chosen time windows remain highly inconsistent.[^itemsnet_zeitvariabel]

### Examples for 2026 {#beispiele-2026}

In addition to the information from 2025 presented above, [Table 9](#tab-9) shows a few randomly selected examples for 2026.

<span id="tab-9"></span>*Table 9 Overview of dynamic network charges under § 14a EnWG Module 3 for 2026*

| Distribution system operator | HT & NT period | HT time window | NT time window | ST (ct/kWh) | HT (ct/kWh) | NT (ct/kWh) |
|----|:--:|:--:|:--:|:--:|:--:|:--:|
| Westnetz[^westnetz_2026] | Q1–Q4 (all year) | 15:00–20:00 | 00:00–07:00 | 9.53 | 15.65 | 0.95 |
| Netze BW[^netze_bw_2026] | Q1–Q4 (all year) | 17:00–22:00 | 10:00–14:00 | 7.57 | 11.06 | 3.03 |
| WEMAG Netz[^wemag_2026] | Q1 & Q4 only (winter) | 07:00 - 11:00<br>17:00 - 20:00 | 00:00 - 06:00<br>21:00 - 00:00 | 5.13 | 7.70 | 1.95 |
| Stadtwerke Böblingen Netz[^sw_boeblingen_2026] | Q1 & Q4 only (winter) | 17:00 – 22:00 | 0:00 – 6:00 | 5.64 | 7.27 | 1.41 |
| Elektrizitätswerke Bad Hindelang[^ew_hindelang_2026] | Q1–Q4 (all year) | 17:00–20:00 | 23:00–05:00 | 9.83 | 14.75 | 3.69 |

**Legend:** ST = standard tariff · HT = high tariff · NT = low tariff · Module 3 = time-variable network tariff under § 14a EnWG

## AgNes Discussion Proposal {#agnes}

In the proceedings “Allgemeine Netzentgeltsystematik Strom” (General Electricity Network Charging System, AgNes), the German Federal Network Agency is revising the network charging system, after a ruling of the Court of Justice of the European Union (CJEU) of 2 September 2021 required more independent regulation of charges and the Electricity Network Charges Ordinance (StromNEV) and the Incentive Regulation Ordinance (ARegV) expire at the end of 2028. The framework determination is to be completed at the end of 2026, with application from 1 January 2029. Since the process has not yet been completed, the following information refers to the published interim status of May 2026[^bnetza_agnes_mai_2026], which can be interpreted as an advanced but not final stage of the discussion. A key core element is the separation into two complementary components that may be levied in parallel:

- **Network charges with a financing function:** are intended to ensure stable and predictable cost recovery while creating as few false incentives as possible. Their design varies by customer group and, in the proposal, distinguishes between households & prosumers, consumers from medium voltage upwards, generators, storage, electrolysers and possibly electricity-intensive industry.

- **Network charges with an incentive function:** are intended to specifically promote grid-serving behaviour and not primarily to generate revenue. Their exact design has not yet been determined; however, time-variable and location-variable designs were proposed in the process, and the concept is to be detailed in 2027. They are planned from 2029 at the earliest and initially for higher grid levels.

### Locational Differentiation {#oertliche-differenzierung}

With regard to the locational differentiation of network charges, a change is thus emerging in Germany: away from regional differences as a consequence of cost allocation, towards locational price signals as a targeted incentive instrument. Until the end of 2024, the determination of network charges per grid area meant that regions with a strong expansion of renewables had higher network charges. Mecklenburg-Western Pomerania, Brandenburg and Schleswig-Holstein, for example, which together account for around 9% of Germany's population, accounted for around 33% of the expansion of wind power and ground-mounted PV systems. The costs of expanding the grid to transport the electricity generated there were thus borne by local consumers, which a study commissioned by the German Environment Agency assessed as an unfair distribution of costs.[^uba_netzkosten] Since 1 January 2025, these additional costs have therefore been distributed via a nationwide surcharge on all electricity consumers, which has reduced the regional differences caused by the expansion of renewables.[^bnetza_netzkosten]

The locational differentiation proposed in AgNes, by contrast, follows a fundamentally different logic. As a separate incentive component, separate from the financing function, it is intended to specifically influence grid-serving behaviour in front of and behind grid bottlenecks. Local differences would thus no longer be determined by the cost structure of a grid area, but by the specific grid situation, with the aim of reducing system costs such as the [need for redispatch]({{< ref path="/wissen/redispatch/index.md" lang="de" >}}) (German).

### Status Quo: Network Charges with an Incentive Function {#anreizfunktion}

The overarching aim of the incentive component is to give market participants financial signals in situations that are critical for the grid, so that their behaviour does not put additional strain on the grid, or even relieves it. From the Federal Network Agency's point of view, the background is in particular the necessary reduction of redispatch requirements (the costs of redispatch and other congestion management measures of the transmission system operators already amounted to €3.06 billion in 2025, including the costs of keeping reserve power plants available), as well as the increasingly attractive use of low or negative prices (e.g. for charging storage) as volatility and price spreads increase, even though the grid cannot always transport the corresponding electricity to where it is needed (e.g. increased redispatch requirements when, during grid congestion between generation and consumption, electricity is fed in or withdrawn on the side that is disadvantageous for the grid because of electricity market signals).

The proposal for the design of network charges with an incentive function is evolving dynamically over the course of the AgNes process, i.e. it varies relatively strongly between the published interim versions. While the orientation paper of December 2025 still proposed a fairly concrete design, the current interim status of May 2026 points to a considerable need for analysis, in particular with regard to the repercussions on the wholesale electricity market and redispatch, possible redistribution effects between market participants and practical feasibility. A concrete concept is therefore only to be developed in 2027 and its effects examined. The proposal from the orientation paper of December 2025 could serve as a starting point for the discussion; it contained the following core elements:

- Temporally (15-minute) and spatially variable network charge with different price signals in front of and behind a bottleneck

- Symmetrical incentives with the appropriate sign: e.g. positive prices for withdrawal, negative prices (payouts) for feed-in

- Publication of the price signals daily before the day-ahead closure; if a short-term situational signal cannot yet be implemented, possibly a transitional solution with time-variable signals and a longer lead time

As already described, these specifications are no longer included in the current draft and are to be developed after in-depth analysis in 2027. Nevertheless, the BNetzA already describes a fairly concrete timeframe for the introduction in order to give the actors concerned planning certainty:

- Dynamic network charges for storage are to be introduced in 2030 at the earliest, but by 2033 if possible.

- For generators, introduction is planned from 2032 at the earliest, but by 2035 if possible; offshore wind turbines are an exception.

- In the low-voltage segment, work on the further development of the time-variable network charge for operators of home storage and electric cars is to continue swiftly and continuously; the inclusion of low-voltage consumers on an opt-in basis, to be introduced as early as technically possible, is conceivable.

- Dynamic network charges for electrolysers remain conceivable after a successful introduction for storage, as these consumers have a high flexibility potential and new electrolysers could benefit from them if they choose a suitable location; before introduction, however, there should be clarity about the necessary legal adjustments at European level.

- For large electricity consumers, their potential for the grid is embedded in the discussion on special network charges for industry.

- From 2027, work is also to begin on rules for construction cost contributions (Baukostenzuschüsse) for generators and for the implementation of flexible connection agreements (FCA) – both measures support the objectives pursued with AgNes and must therefore be taken into account in the assessment.

### Status Quo: Network Charges with a Financing Function for Low-Voltage Customers below 100,000 kWh {#finanzierungsfunktion}

Another relevant customer group is low-voltage customers with consumption below 100,000 kWh (typically households).

For this customer group, the discussion status of May 2026 provides for the following key points regarding network charges with a financing function:

- Mandatory fixed charge (€/a) and energy charge (€/kWh) as basic charge components.

- Prosumers additionally pay a surcharge on the fixed charge amounting to 70–90% of the regular fixed charge. Rationale: self-generation reduces grid withdrawal and thus the financing contributions made via the energy charge, but often does not reduce the actual grid costs to the same extent.

- The fixed charge including the prosumer surcharge is to cover 20–40% of the system operator's revenue from this customer group (does not apply to balcony power plants).

- Special charges for controllable consumer devices (§ 14a EnWG, see section “[Variable network charges in Module 3 of § 14a EnWG](#modul-3)”) remain in place and will be developed further.

[^enwg_14a]: [§ 14a EnWG<br>(gesetze-im-internet.de)](https://www.gesetze-im-internet.de/enwg_2005/__14a.html)
[^bnetza_steuve]: [Steuerbare Verbrauchseinrichtungen<br>(bundesnetzagentur.de)](https://www.bundesnetzagentur.de/DE/Vportal/Energie/SteuerbareVBE/start.html)
[^bdew_modul3]: [BDEW-Anwendungshilfe Modul 3 (V1.2, 17.07.2026)<br>(bdew.de)](https://www.bdew.de/media/documents/2026-07-17_BDEW-Anwendungshilfe_Modul-3_V1.2.pdf)
[^ffe_14a]: [Variable Netzentgelte als Option für steuerbare Verbrauchseinrichtungen nach §14a<br>(ffe.de)](https://www.ffe.de/veroeffentlichungen/variable-netzentgelte-als-option-fuer-steuerbare-verbrauchseinrichtungen-nach-%c2%a714a/)
[^ffe_14a_tarifstufen]: [Variable Netzentgelte als Option für steuerbare Verbrauchseinrichtungen nach §14a<br>(ffe.de)](https://www.ffe.de/veroeffentlichungen/variable-netzentgelte-als-option-fuer-steuerbare-verbrauchseinrichtungen-nach-%c2%a714a/), specific price levels are shown in a table here: [Übersicht der Tarifstufen<br>(ffe.de)](https://www.ffe.de/wp-content/uploads/2024/10/Uebersicht-der-Tarifstufen.pdf)
[^itemsnet_zeitvariabel]: [Zeitvariable Netzentgelte etablieren sich am Markt<br>(itemsnet.de)](https://itemsnet.de/itemsblogging/zeitvariable-netzentgelte-etablieren-sich-am-markt/)
[^westnetz_2026]: [Preisblätter Westnetz Strom 01.01.2026<br>(westnetz.de)](https://www.westnetz.de/content/dam/revu-global/westnetz/documents/ueber-westnetz/unser-netz/netzentgelte-strom/preisblaetter-westnetz-strom-01-01-2026.pdf)
[^netze_bw_2026]: [Netzentgelte Strom Netze BW GmbH 2026<br>(netze-bw.de)](https://assets.cdn.netze-bw.de/xytfb1vrn7of/7eQvxehZzn3ECbR9rALmyD/ecc795b9dcd666ce1f53d9d04362a321/netzentgelte-strom-netze-bw-gmbh-2026.pdf)
[^wemag_2026]: [Preisblatt Netzentgelte 2026<br>(wemag-netz.de)](https://www.wemag-netz.de/sites/default/files/2025-12/251208_wemag-netz-gmbh-preisblatt-netzentgelte-2026_0.pdf)
[^sw_boeblingen_2026]: [Preisblatt Strom 2026<br>(stadtwerke-boeblingen.de)](https://www.stadtwerke-boeblingen.de/files/public/133_Netze/Strom-Gasnetz/nnv_SW_B%C3%B6blingen_Preisblatt_Strom_2026_V2.pdf)
[^ew_hindelang_2026]: [Vorläufiges Preisblatt Netznutzung 2026<br>(ewhindelang.de)](https://www.ewhindelang.de/download/2026_nn-vorlaeufiges-preisblatt_hindelang_20251014.pdf)
[^bnetza_agnes_mai_2026]: [AgNes-Papier, Stand Mai 2026<br>(bundesnetzagentur.de)](https://www.bundesnetzagentur.de/SharedDocs/Pressemitteilungen/20260527_AgnesPapier.pdf?__blob=publicationFile&v=1)
[^uba_netzkosten]: [Studie im Auftrag des Umweltbundesamts<br>(openumwelt.de)](https://openumwelt.de/entities/publication/cfc01fb3-f549-4dec-99a3-6dbf84ed92fc)
[^bnetza_netzkosten]: [Verteilung von Netzkosten<br>(bundesnetzagentur.de)](https://www.bundesnetzagentur.de/DE/Fachthemen/ElektrizitaetundGas/Aktuelles/VerteilungNetzkosten/start.html)
