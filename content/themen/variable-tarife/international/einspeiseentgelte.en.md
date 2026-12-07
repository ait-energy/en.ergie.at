---
title: "Generation Charges"
topics: []
authors: [afischer]
showSummary: true
weight: 6
series: ["Variable Tariffs – International"]
series_order: 6
summary: "Location-dependent network charges for generators (injection charges) in Ireland, Great Britain and Romania."
---

<!-- more -->

{{< alert >}}
We are currently working on this article. Information may be incomplete or partly incorrect. You can report errors or
missing details directly via a [GitHub issue](https://github.com/ait-energy/en.ergie.at/issues).
Content as of November 2026.

This page is a machine translation of the
{{< original-url text="German original" >}}. Figures
are shown in their original language. In case of doubt, the German version applies.
{{< /alert >}}

## Ireland {#irland}

In Ireland, there is a network charge for generation plants \>5 MW in the transmission and distribution grid. The so-called GTUoS tariff (Generator Transmission Use of System tariff) consists of two components: a flat “postage stamp” share (at least 70%) and a location-dependent share (at most 30%). The flat share is distributed equally among all generators, while the location-dependent part is based on factors such as power flows, grid configurations, generation levels, planned grid investments and interconnector flows, which change annually. GTUoS tariffs tend to be higher in regions that are far from major load centres and in grid areas where a large number of generation plants have already been built or are being planned. This applies in particular to the north-west and south-west of Ireland.[^soni_gtuos]

In Ireland, generation plants with an installed capacity of less than 5 MW are exempt from network charges for feed-in. To avoid discrimination between generators of different sizes, this 5 MW allowance is in principle granted to all generation plants. Network charges are therefore only levied on the part of the installed capacity that exceeds 5 MW. A generation plant with an installed capacity of 7 MW, for example, is only charged for 2 MW (7 MW − 5 MW).[^acer_price_signals]

The introduction of the locational element goes back to the aim of making generators share the costs of the grid reinforcements they cause. The aim is to promote more efficient investment decisions when choosing a location. There are currently no plans to increase the variable share, as other instruments such as connection charges continue to be seen as the main source of locational signals.[^acer_price_signals]

An overview of the plant-specific GTUoS charges is published, most recently for 2025/2026.[^eirgrid_gtuos]

## Great Britain {#grossbritannien}

### Transmission Network Charges for Generators (TNUoS) {#tnuos}

In Great Britain, there is a network charge for generators in the transmission grid. The so-called Transmission Network Use of System charges (TNUoS) serve to finance the costs of building, operating and maintaining the transmission grid. The charges are levied by the National Energy System Operator (NESO) and differ depending on the location and grid use of the generation plant.

TNUoS charges are not levied on all generators across the board but depend on the type of connection and the contractually agreed Transmission Entry Capacity (TEC). Generation plants connected directly to the transmission grid with a Bilateral Connection Agreement (BCA) are generally liable to pay. For distributed (“embedded”) generation plants with a Bilateral Embedded Generation Agreement (BEGA), an exemption threshold of 100 MW TEC applies. Plants below this threshold do not pay TNUoS charges. Generation plants with a BELLA contract (Bilateral Embedded Licence Exempt Agreement) or without a direct contract with NESO also do not pay TNUoS charges.[^neso_tnuos] The British generation charging system is therefore aimed primarily at large generation plants. Small and medium-sized distributed plants, in particular typical household rooftop PV systems, are not subject to TNUoS charges.

The actual generation charges in the British TNUoS system consist of a combination of a geographically differentiated main component (“wider tariff”) and additional local grid cost components. The wider tariff component reflects the grid-related effects of the plant's location. For this purpose, Great Britain is divided into 27 generation zones, to which different tariffs are assigned. The level of the charge depends in particular on the location of the plant, the contractually agreed Transmission Entry Capacity (TEC) and partly on the generation technology. The aim is to set long-term locational signals and to allocate the costs of the transmission grid to generation plants according to the costs they cause. In addition, local grid costs are billed via Local Circuit Tariffs and Local Substation Tariffs, which reflect the use of the line and substation infrastructure actually used. All tariff components are calculated in £/kW on the basis of the contractually agreed Transmission Entry Capacity (TEC) and are levied together as an annual generation network charge.[^neso_tnuos] The final tariffs are then published.[^neso_tnuos_final]

![Figure 18 Overview of the 27 TNUoS generation zones in GB](/images/variable-tarife/international/abb-18.jpeg)

<span id="abb-18"></span>*Figure 18 Overview of the 27 TNUoS generation zones in GB[^ssen_charging]*

### Distribution Network Charges for Generators (DNUoS) {#dnuos}

For distribution network charges in Great Britain, a distinction is made between the CDCM (LV/HV connections) and the EDCM (EHV connections). These apply to both withdrawal and feed-in, but this page focuses only on the charges for feed-in. The calculation logic is set out in the Distribution Connection and Use of System Agreement (DCUSA).

#### CDCM (LV/HV Connections) {#cdcm}

CDCM (Schedule 16 DCUSA): the CDCM model assigns customers to specific customer categories (approx. 30). Each of these categories has its own network tariff. The assignment is based on common characteristics such as connection size, metering concept, voltage level and other technical properties. A network tariff can consist of up to seven different charge elements, although not every customer pays all of them. These charges include up to three energy charges (unit rates 1, 2 and 3) in pence per kilowatt hour (p/kWh), a fixed daily charge, a capacity charge based on the agreed connection capacity, a charge for exceeding the agreed capacity (exceeded capacity charge) and a reactive power charge in pence per kVArh. The three unit rates correspond to different time bands of distribution grid operation; not every tariff contains all possible elements.[^dcusa_cdcm] Since the calculation formula set out in DCUSA Schedule 16, paragraph 71[^dcusa_schedule16] for the unit rate component (p/kWh) of generation tariffs contains a negative factor, this tariff element is structurally designed as a credit (negative value) in every CDCM generation tariff. However, this only applies to the unit rate component – any fixed charge or reactive power components of generation tariffs can, independently of this, take positive (cost) values. Examples of the level of the credit for different DSOs, valid from 1 April 2025, are shown in [Table 10](#tab-10), assuming that the feed-in takes place in the customer category “LV Generation Aggregated”. In this customer category, no other tariff elements are levied by any of the DSOs shown, i.e. only the negative energy charge applies, which is static time-variable and divided into 3 time windows.

<span id="tab-10"></span>*Table 10 Overview of the CDCM tariff levels of various UK DSOs (tariff year 2025/26, valid from 1 April 2025)*

| DSO | Energy charge level |
|----|----|
| Northern Powergrid[^npg_charging] | Weekdays:<br>-6.763 p/kWh (16:00 - 19:30)<br>-1.124 p/kWh (08:00 - 16:00 and 19:30 - 22:00)<br>- 0.220 p/kWh (00:00 - 08:00 and 22:00 - 24:00)<br>Saturdays & Sundays:<br>- 0.220 p/kWh |
| Eastern Power Networks[^epn_charging]; Scottish & Southern Electricity Networks[^ssen_charging] | Weekdays:<br>-8.615 p/kWh (16:00 - 19:00)<br>-0.982 p/kWh (07:00 - 16:00 and 19:00 - 23:00)<br>-0.165 p/kWh (00:00 - 07:00 and 23:00 - 24:00)<br>Saturdays & Sundays:<br>-0.165 p/kWh |
| National Grid (South West)[^nged_charging] | Weekdays:<br>-16.000 p/kWh (17:00 - 19:00)<br>-1.048 p/kWh (07:30 - 17:00 and 19:00 - 21:30)<br>- 0.130 p/kWh (00:00 - 07:30 and 21:30 - 24:00)<br>Saturdays & Sundays:<br>-0.165 p/kWh |
| Electricity North West[^enwl_charging] | Weekdays:<br>- 11.359 p/kWh (16:00 - 19:00)<br>- 2.024 p/kWh (09:00 - 16:00 and 19:00 - 20:30)<br>- 0.088 p/kWh (00:00 - 09:00 and 20:30 - 24:00)<br>Saturdays & Sundays:<br>- 2.024 p/kWh (16:00 - 19:00)<br>- 0.088 p/kWh (00.00 - 16.00 and 19.00 - 24.00) |

#### EDCM (EHV Connections) {#edcm}

EDCM: unlike the CDCM, the EDCM does not form customer categories but calculates an individual (“bespoke”) tariff package for each customer connected to the EHV grid (voltages ≥22 kV or within the boundary of an HV substation), consisting of up to four charge components: a fixed charge (p/day), a capacity charge (p/kVA/day), an exceeded capacity charge (p/kVA/day) and a “super-red” unit rate (p/kWh, in certain hours, usually in the evening between November and February), each separately for withdrawal (“import”) and feed-in (“export”). To determine the cost-reflective, location-specific part of the charge (“Charge 1”), there are two alternative calculation methods set out in Schedule 17[^edcm_fcp] (Forward Cost Pricing, FCP) and Schedule 18[^edcm_lric] (Long Run Incremental Cost), which differ in only one calculation step, while all other tariff elements are determined identically. As with the CDCM generation tariffs, the unit rate (“super-red”) in the EDCM is also 0 or negative for all DSOs shown in [Table 10](#tab-10), but the other elements are additionally levied with positive costs. The exact values can be found in the documents linked in the footnotes of [Table 10](#tab-10).

## Romania {#rumaenien}

Since 2025, Romania has levied a network charge on generation plants with an installed capacity of more than 5 MW that are connected to the distribution grid. The background is that in individual regions with a high concentration of generation, considerable power flows into other grid areas occur, causing additional losses in the 110 kV distribution grid. The costs concerned were previously financed exclusively through the withdrawal charges of the respective grid areas.

Together with the distribution system operators (DSOs), the transmission system operator (TSO) and an external consultant, the Romanian regulatory authority ANRE developed a methodology for determining the grid losses caused by regional feed-in surpluses. It is based on a division of the country into eight geographical grid regions, which were defined independently of the DSOs' concession areas. The generation charge is levied only in those regions in which a significant surplus of generation over local consumption is found. When it was introduced in 2025, two of the eight grid regions were affected. The generation charges applicable there corresponded to 6% and 17% respectively of the withdrawal charges for grid use. According to ANRE, the measure was implemented after a lengthy consultation process with the generators concerned and was generally accepted by market participants.[^erra_anre]

[^soni_gtuos]: [2025/26 Proposed GTUoS Tariffs NI<br>(soni.ltd.uk)](https://cms.soni.ltd.uk/sites/default/files/publications/2526%20Proposed%20GTUoS%20Tariffs%20NI%20Final.pdf)
[^acer_price_signals]: [Getting price signals right: fair and cost-reflective electricity network tariffs<br>(acer.europa.eu)](https://www.acer.europa.eu/news/getting-price-signals-right-fair-and-cost-reflective-electricity-network-tariffs)
[^eirgrid_gtuos]: [2025/26 Approved GTUoS Tariffs IE<br>(eirgrid.ie)](https://cms.eirgrid.ie/sites/default/files/publications/2526_Approved_GTUoS_Tariffs_IE_v1.0.pdf)
[^neso_tnuos]: [TNUoS Charges – Guidance<br>(neso.energy)](https://www.neso.energy/document/138046/download)
[^neso_tnuos_final]: [Final TNUoS Tariffs<br>(neso.energy)](https://www.neso.energy/document/353086/download)
[^ssen_charging]: [SEPD Embedded Networks DUoS Charges 2025-2026<br>(ssen.co.uk)](https://www.ssen.co.uk/globalassets/library/charging-statements-sepd/202526/sepd-embedded-networks-duos-charges-2025-2026_v0.2.pdf)
[^dcusa_cdcm]: [CDCM Annual Review Pack v6 (chapter 2.3 ff.)<br>(dcusa.co.uk)](https://dcusa-cdn-1.s3.eu-west-2.amazonaws.com/wp-content/uploads/2024/10/25150956/CDCM-ARP_v6_20241025.pdf)
[^dcusa_schedule16]: [DCUSA Schedule 16<br>(dcusa.co.uk)](https://document.dcusa.co.uk/dcusa-document/150/635258?)
[^npg_charging]: [Northern Powergrid (Northeast) 2025-26 LC14 Charging Statement<br>(northernpowergrid.com)](https://www.northernpowergrid.com/sites/default/files/assets/Northern%20Powergrid%20(Northeast)%20-%20%202025-26%20LC14%20Charging%20Statement%20-%20v0.2.pdf)
[^epn_charging]: [Eastern Power Networks LC14 Statement 2025<br>(ukpowernetworks.co.uk)](https://media.umbraco.io/ukpn-cms/gqufhepd/eastern-power-networks-lc14-statement-2025-v1-7.pdf)
[^nged_charging]: [National Grid (South West) Charging Statement<br>(nationalgrid.co.uk)](https://commercial.nationalgrid.co.uk/downloads-view-reciteme/687752)
[^enwl_charging]: [ENWL LC14 Statement 2025<br>(enwl.co.uk)](https://www.enwl.co.uk/globalassets/about-us/regulatory-information/documents/current-charging-information/25-26/enwl-lc14-statement-2025_v1.0-final.pdf)
[^edcm_fcp]: [EDCM FCP v9 (Schedule 17)<br>(dcusa.co.uk)](https://dcusa-cdn-1.s3.eu-west-2.amazonaws.com/wp-content/uploads/2025/11/06124046/EDCM-FCP_v9_20251106.pdf)
[^edcm_lric]: [EDCM LRIC v9 (Schedule 18)<br>(dcusa.co.uk)](https://dcusa-cdn-1.s3.eu-west-2.amazonaws.com/wp-content/uploads/2025/11/06124039/EDCM-LRIC_v9_20251106.pdf)
[^erra_anre]: [Case study from ANRE Romania on injection charge for producers connected to distribution networks<br>(erranet.org)](https://erranet.org/case-study-from-anre-romania-on-injection-charge-for-producers-connected-to-distribution-networks-featured-in-erra-spring-newsletter-2025/)
