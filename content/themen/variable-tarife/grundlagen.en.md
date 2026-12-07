---
title: "Basics: Terms and Components of the Electricity Price"
topics: []
authors: [afischer]
showSummary: true
linkTitle: "Basics"
summary: "What “variable” and “dynamic” mean, what the electricity price consists of and which design options tariffs have."
---

<!-- more -->

{{< alert >}}
We are currently working on this article. Information may be incomplete or partly incorrect. You can report errors or
missing details directly via a [GitHub issue](https://github.com/ait-energy/en.ergie.at/issues).
Content as of November 2026.

This page is a machine translation of the
{{< original-url text="German original" >}}. Figures are shown in their
original language. In case of doubt, the German version applies.
{{< /alert >}}

## Scope {#betrachtungsfokus}

The project [DyTEG](https://projekte.ffg.at/projekt/008a523e-f36b-1410-864f-00d3c07d99bb) investigates how dynamic tariff and price components affect [energy communities]({{< ref path="/wissen/energiegemeinschaften/index.md" lang="de" >}}) (German) (ECs) and their participants. This defines the scope of these pages: the focus is on end customers connected to the [low-voltage grid (grid level 7)]({{< ref path="/wissen/stromnetz/index.md" lang="de" >}}) (German), in particular households. Prosumers with a PV system and households with flexible appliances or storage (e.g. heat pump, electric vehicle, home battery) are explicitly included, as this group is particularly relevant in the context of variable price signals. Smaller commercial businesses and municipalities are also considered, as they are typical EC participants as well. Since EC participants often both consume and feed in electricity, the consumption side and the feed-in side are considered equally.

## Definitions {#begriffe}

### Temporal Differentiation (Dynamic vs. Variable) {#zeitliche-differenzierung}

The terms “dynamic”, “variable” and “time-variable” are often used synonymously or without clear distinction in public debate and partly also in the scientific literature. To ensure a consistent and precise terminology, the following terms are defined:

- **Static time-variable (“time-variable” for short)** refers to components whose energy charge (possibly also power charge) is differentiated according to time windows that are fixed in advance and usually announced long-term (seasonally, annually) (e.g. peak/off-peak periods by time of day, day of the week or season), but remains constant within these time windows. The time windows and price levels are based on anticipated, typical patterns (e.g. of grid load or feed-in in the case of network charges, or of average wholesale prices in the case of the energy component) and are not adjusted at short notice to the actual system situation. This definition follows the usage of the BNetzA (German Federal Network Agency) in the AgNes process.[^bnetza_agnes_dynamisierung]

- **Dynamic time-variable (“dynamic” for short)** refers to components whose price profile is set at short notice, with a lead time of at most a few days down to intraday or near-real-time adjustment, based on the actual or imminent situation (e.g. local or regional grid load or wholesale prices). Unlike (static) time-variable components, the time and/or price profile is not fixed long in advance but responds promptly to actual events (e.g. the load on transformers or line sections in a specific grid area).

A dena[^dena_dynamische_tarife] study additionally describes dynamic tariffs as a subset of time-variable tariffs (a dynamic tariff is therefore always also time-variable, with “dynamic” merely being a more precise characterisation). Although this definition is formally correct, the two terms are used here as clearly distinct in order to avoid misunderstandings: as described above, the actual distinguishing criterion is when, or how short a time before actual consumption, the price is set. For this reason, both “time-variable” and “dynamic” carry exclusively the separate meanings defined above.

It should also be noted that, in addition to temporal differentiation, a locational (geographical) differentiation is also possible. This can be designed either as a structural, cost-based regional differentiation (e.g. different levels of network charges due to different costs in the individual Austrian federal states) or as a targeted, incentive-oriented locational differentiation used as a steering instrument (as proposed in the AgNes process in Germany, see section “[AgNes discussion proposal]({{< ref "themen/variable-tarife/international/de.md#agnes" >}})”), in which different tariff levels are intended to achieve a desired behaviour of users. For the interaction of variable tariffs with energy communities, however, temporal differentiation is particularly relevant, which is why the following considerations focus mainly on it.

### Tariffs vs. Prices {#tarife-vs-preise}

As described in section “[Temporal differentiation](#zeitliche-differenzierung)”, temporal differentiation is a central issue on both the network side and the energy side. The legal language itself already uses different but similar-sounding terms for the two sides: while the Electricity Industry Act (ElWG) speaks of “time-variable grid usage charges” (zeitvariable Netznutzungsentgelte) on the network side (§ 128 (3) and (4) ElWG), it defines the “supply contract with dynamic energy prices” on the energy side. In general usage, however, both constructs are often grouped together under the umbrella term “(dynamic) tariff”.

When comparing the two sides, this creates a real risk of misunderstanding: without further specification, the wording “tariff” or “price” alone does not reveal whether the network component or the energy component is meant. This is also due to the general meaning of the words themselves: a “tariff” usually refers to the overall charging structure of an offer, which typically consists of several components such as fixed, energy and/or power charges, whereas a “price” refers to the specific amount of one of these components. This general meaning allows use in both contexts and therefore does not create clarity by itself.

To rule out this risk, the two terms are consistently distinguished here:

- **(Network) tariff** is used on these pages mainly in the network context and refers to the charging structure for the grid. “Network tariff” is used synonymously with the term “network charge” (Netzentgelt) used in § 127 (2) ElWG.

- **(Energy) price** is used on these pages mainly in the context of energy prices on the energy side. The term “tariff” is avoided on the energy side to prevent misunderstandings. Several such price components together form the pricing model of the respective supply contract.

This convention serves solely to ensure unambiguity within these pages, with the aim of creating clarity and avoiding misunderstandings.

## Overview of the General Components of the Electricity Price {#bestandteile}

The electricity price paid by end customers consists of several components that are determined differently from a regulatory and economic perspective and differ fundamentally in price formation, controllability and regulatory responsibility:

| Block | Price formation | Responsibility | Can the customer influence it? |
|----|----|----|----|
| Energy price | Market (competition) | Supplier | Yes - by choosing the supplier and pricing model |
| Network charges | Regulated (SNE-VO under ElWOG, in future SNE-G-V and SNE-T-V under ElWG) | [System operator]({{< ref path="/wissen/akteure/index.md" lang="de" >}}) (German) (location-bound) | No - no free choice of system operator (natural monopoly) |
| Taxes & levies | Set by the state | Federal government / municipality | No |

Structurally, each block accounted for roughly one third of the total price in the past (especially before 2022). This ratio fluctuates considerably with the wholesale price level of the energy component, which had a higher share particularly in the energy crisis years 2022/2023 due to high wholesale prices. A typical breakdown for a household in Austria is shown in [Figure 1](#abb-1).

![Figure 1 Overview of the percentage breakdown of the end-customer price for a household in Austria 2026](/images/variable-tarife/grundlagen/abb-01.jpeg)

<span id="abb-1"></span>*Figure 1 Overview of the percentage breakdown of the end-customer price for a household in Austria 2026[^econtrol_preise]*

This three-way split is a central starting point for analysing dynamisation, because the energy side and the network side in particular follow different logics and involve different actors.

## Basic Design Options for Tariff Components {#tarifkomponenten}

The price blocks described in section “[Overview of the general components of the electricity price](#bestandteile)” (energy price, network charges and government levies) are not monolithic quantities themselves, but consist of tariff components with different charging bases and billing logics. Understanding these basic components is a prerequisite for analysing dynamisation options, because not every component can be dynamised equally well (or should be dynamised at all), and the type of charging basis largely determines which incentives a tariff creates and is intended to create.

In principle, types of tariff components can be distinguished by their charging basis, billing logic and the behavioural effects they create:

| Charge type | Charging basis | Unit | Billing logic |
|----|----|----|----|
| Energy charge | Energy withdrawn / fed in | ct/kWh | Billing based on the energy actually consumed or fed in (volume-based) |
| Power charge | Actually measured power (e.g. peak power) | €/kW | Billing based on defined power values (e.g. daily, monthly/annual peak, average peak values or peak loads in high-load periods) |
| Capacity charge | Power contractually agreed in advance | €/kW | Power-based billing over the booking period; exceedances lead to penalties or adjustment; possibly stepped or connection-related capacity |
| Fixed charge | Flat fixed amount (independent of use) | €/a (with annual billing) | Charged daily, monthly or annually; independent of grid use |

Source: AIT-BMWET storage study[^bmwet_stromspeicher]

**Consumption-based components (energy charge)** are based on the energy actually withdrawn or fed in, in kWh. They create direct volume incentives: whoever consumes less, or at cheaper times, pays less. This makes them generally well suited as carriers of dynamic price signals. A temporal variation of the energy charge directly creates financial incentives for load shifting or consumption reduction.

**Power- and capacity-based components (power charge, capacity charge)**, by contrast, are not based on the quantity consumed but on the power used or contracted in advance, in kW. Their economic justification lies in the fact that the grid infrastructure has to be designed for the maximum simultaneous load. Providing capacity causes fixed costs regardless of the actual duration of use. Power-based charges internalise this relationship directly and, compared with a fixed charge that is independent of power, create an incentive for [peak load reduction]({{< ref path="/wissen/peakshaving/index.md" lang="de" >}}) (German). Dynamising these components, for example through time-variable power charges or through the selection of the billing-relevant power value within a period, is not widespread in practice, but can structurally set precise and effective incentives for peak load reduction.

**Fixed basic charges** cover administrative and connection-related basic costs and ensure stable cost recovery regardless of usage behaviour. They do not create consumption- or power-related behavioural incentives, but ensure an appropriate basic contribution from grid users. Fixed charges are a common component especially in the household sector and in countries where smart meters have not yet been rolled out across the board.

In practice, these components are not used in isolation but in combinations that vary depending on the regulatory objective, consumer segment and available metering technology. For the following analysis, the key point is: each of the basic components described can in principle be subject to temporal or spatial variation, and they differ in their requirements for metering technology, regulatory framework and the incentive effects they create.

## Summary: Design Dimensions of Tariff and Charge Components {#gestaltungsdimensionen}

The previous sections result in a multidimensional design space that can be described along five basic dimensions, summarised below:

1.  **Type of differentiation**: the distinction introduced in section “[Temporal differentiation](#zeitliche-differenzierung)” between temporal and locational as well as between static and dynamic design. This results in four possible basic forms (static or dynamic time-variable, static or dynamic location-variable).

2.  **Price block and direction of flow**: as shown in section “[Overview of the general components of the electricity price](#bestandteile)”, the end-customer price is divided into energy price, network charges and taxes & levies. In theory, each of these blocks can apply to both the consumption side and the feed-in side, although in practice it has so far mainly been the consumption side.

3.  **Tariff component**: the components described in section “[Basic design options for tariff components](#tarifkomponenten)”: energy, power and capacity charge, fixed charge and connection charge, whereby energy and power charges can additionally include a volume threshold logic (price change above a defined consumption or power value).

4.  **Primary effect** of a component: it can aim at peak load reduction or load shifting, set a longer-term investment incentive or, as is the case in particular with classic fixed charges, primarily serve cost recovery and thus be free of incentives.

5.  **Access from the user's perspective**: mandatory, voluntary (opt-in) or optional in exchange for a consideration, as for example under § 14a EnWG (German Energy Industry Act).

The five dimensions are not completely independent of each other, and not every theoretically possible combination is practically relevant or even meaningful (a one-off connection charge, for example, cannot be designed as dynamic time-variable).

The coding described is used in section “[Summary and comparison of the practical examples]({{< ref "themen/variable-tarife/international/vergleich.md" >}})” to summarise the tariffs collected in the following section “[International examples of variable network charges]({{< ref "themen/variable-tarife/international.md" >}})” in a structured and clear way. This overview shows which combinations of dimensions are predominantly used in international practice and which have so far rarely or never occurred, and forms the basis for analysing likely dynamisation in Austria.

[^bnetza_agnes_dynamisierung]: [AgNes – Orientierungspunkte Dynamisierung (Kap. 5.1)<br>(bundesnetzagentur.de)](https://www.bundesnetzagentur.de/DE/Beschlusskammern/GBK/GBK_Termine/Downloads/2026/01_2026/14_01/AgNes_Orientierungspunkte_Dynamisierung.pdf?__blob=publicationFile&v=4)
[^dena_dynamische_tarife]: [Was sind dynamische Stromtarife?<br>(dena.de)](https://www.dena.de/fileadmin/dena/Publikationen/PDFs/2024/Was_sind_dynamische_Stromtarife.pdf)
[^econtrol_preise]: [Strom- und Gaspreise<br>(e-control.at)](https://www.e-control.at/konsumenten/strom-gas-preise)
[^bmwet_stromspeicher]: [Studie zur Weiterentwicklung der Stromspeicherlandschaft in Österreich<br>(bmwet.gv.at)](https://www.bmwet.gv.at/Services/Publikationen/publikationen-energie/stromspeicher.html)
