---
title: "France"
topics: []
authors: [afischer]
showSummary: true
weight: 2
series: ["Variable Tariffs – International"]
series_order: 2
summary: "The French network tariff TURPE 7 with seasonal peak and off-peak hours as well as optional time- and location-dependent network charges for storage."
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

## TURPE 7 {#turpe-7}

### Components {#komponenten}

The TURPE 7 network tariff entered into force on 1 August 2025 for a period of four years and was validated by CRE Deliberation No. 2025-78[^cre_turpe7_deliberation] of 13 March 2025. It regulates the network tariffs that compensate the costs of the transmission and distribution system operators. The tariff consists of four components, which are shown in [Table 4](#tab-4) using the example of a typical residential customer[^fournisseurs_turpe]. The variable component (CSV) is explained in more detail further down this page.

<span id="tab-4"></span>*Table 4 Overview of the components of the TURPE 7 network tariff and example amounts for a typical residential customer (as of 1 August 2025) [^fournisseurs_turpe]*

| Component | Amount |
|----|----|
| Management charge (Composante de Gestion, CG) | €16.80/year |
| Metering charge (Composante de Comptage, CC) | €22.00/year |
| Fixed withdrawal component (Composante de Soutirage Fixe, CSF) | €10.11/kVA/year (tariff customer group CU4) |
| Variable withdrawal component (Composante de Soutirage Variable, CSV) | Depends on consumption in time windows (see [Table 6](#tab-6)) |

### Time Windows and Price Coefficients {#zeitfenster}

Since 1 August 2024, the variable withdrawal component has been divided into four time windows, which result from the combination of two seasons with two load periods each (peak/off-peak). [Table 5](#tab-5) below shows this structure.

<span id="tab-5"></span>*Table 5 Overview of the tariff windows in TURPE 7*

|  | High season / Saison Haute (H)<br>1 Nov – 31 Mar | Low season / Saison Basse (B)<br>1 Apr – 31 Oct |
|----|:--:|:--:|
| Peak hours / Heures Pleines (HP) | HPH | HPB |
| Off-peak hours / Heures Creuses (HC) | HCH | HCB |

In line with this split, the local distribution system operator designates two peak and off-peak windows, which differ seasonally in the tariff level and whose position during the day can differ between summer and winter since the reform of off-peak hours (gradual changeover from November 2025 to the end of 2027).[^cre_faq_hp_hc] Each day has 8 off-peak hours (5 of which must be at night) and 16 peak hours, which, as defined by the French regulatory authority CRE, can be distributed within the periods shown in [Figure 12](#abb-12).

![Figure 12 Overview of possible time windows for off-peak network charges in France (translated from CRE)](/images/variable-tarife/international/abb-12.png)

<span id="abb-12"></span>*Figure 12 Overview of possible time windows for off-peak network charges in France (translated from [^cre_faq_hp_hc])*

The level of the network charges in the corresponding periods is set centrally by the regulatory authority. [Table 6](#tab-6) shows the respective price coefficients.

<span id="tab-6"></span>*Table 6 Overview of the TURPE 7 coefficients per tariff customer group (FTA) (translated and adapted from [^fournisseurs_turpe])*

| FTA | Description | CSF (€/<br>kVA/a) | HPH<br>peak winter<br>\[ct/kWh\] | HCH<br>off-peak winter<br>\[ct/kWh\] | HPB<br>peak summer<br>\[ct/kWh\] | HCB<br>off-peak summer<br>\[ct/kWh\] |
|----|----|:--:|:--:|:--:|:--:|:--:|
| CU4 | Short use (≤ 36 kVA) | 10.11 | 7.49 | 3.97 | 1.66 | 1.16 |
| MU4 | Medium use (≤ 36 kVA) | 12.12 | 7.00 | 3.73 | 1.61 | 1.11 |
| LU | Long use (≤ 36 kVA), without temporal differentiation | 93.13 | 1.25 | 1.25 | 1.25 | 1.25 |

<small>FTA: “Formule Tarifaire d'Acheminement” is a tariff customer group assigned by the system operator</small>

Customers in the high- and extra-high-voltage grid (HTA/HTB) are subject to an additional peak load time window called “Pointe Fixe/mobile” – from the beginning of December to the end of February – which supplements and tightens the HPH and HCH tariffs.[^bet_netzentgelte_europa]

The tariff customer group (CU4, MU4 or LU) is not chosen by the end customer but by the supplier for each delivery point.[^cre_4_plages] The supplier decides itself how it passes on the network charges in the end-customer price. In the vast majority of cases, suppliers replicate the structure of the regulated tariff (TRVE) and offer Base or HP/HC offers.[^cre_rapport_trve_2024] In the TRVE itself, the TURPE is priced in as the average of the TURPE options with the lowest cost for the respective customer category (“TURPE optimisé”).[^cre_trve_2025_annexe] The seasonal differentiation of the four time windows therefore usually does not reach households directly but is included as an average in the Base or HP/HC prices.

## Optional Time-Variable Network Charges for Storage in France {#speicher}

France provides a clear example of targeted incentives for storage in a network charging system with the reform of its charging regime “TURPE 7”[^cre_turpe7_deliberation], which takes effect in August 2026[^modo_turpe7]. It newly introduces an optional, location- and time-dependent tariff component through which battery storage is rewarded for grid-serving behaviour. The basis of this regulatory logic is the identification of those grid areas that are structurally affected by feed-in or consumption peaks. An overview of the categorised grid nodes is shown in [Figure 13](#abb-13). For example, in regions with high solar generation, incentives are set for storage to absorb energy around midday, while in regions with high demand, conversely, there are incentives to feed in during winter load peaks. Since storage facilities thus incur network charges both when feeding in and when consuming, a corresponding steering signal is created. The network charges can also take negative values (= credit), although it is defined that the annual bill does not result in a payout; credits can only offset costs.[^enedis_speicher] These time- and location-dependent charge signals are intended to enable battery storage to contribute specifically to relieving local grid congestion and to facilitate the integration of renewable energy[^modo_turpe7]. Initially, storage on the HTA, HTB1 and HTB2 grid levels is affected. HTA is the medium-voltage distribution level at around 20 kV, HTB1 the high-voltage sub-transmission level at 63/90 kV and HTB2 the regional high-voltage transmission level at 150/225 kV.[^energy_storage_news_fr]

![Figure 13 Overview of feed-in- or consumption-dominated grid nodes under the TURPE 7 network charges for storage in France](/images/variable-tarife/international/abb-13.png)

<span id="abb-13"></span>*Figure 13 Overview of feed-in- or consumption-dominated grid nodes under the TURPE 7 network charges for storage in France*

[^cre_turpe7_deliberation]: [Délibération n° 2025-78 – TURPE 7 HTA-BT<br>(cre.fr)](https://www.cre.fr/fileadmin/Documents/Deliberations/2025/250313_2025-78_Post-CSE_TURPE_7_HTA-BT.pdf)
[^fournisseurs_turpe]: [TURPE : tout savoir sur le tarif d'utilisation des réseaux<br>(fournisseurs-electricite.com)](https://www.fournisseurs-electricite.com/contrat-electricite/prix/turpe)
[^cre_faq_hp_hc]: [FAQ Heures pleines / Heures creuses<br>(cre.fr)](https://www.cre.fr/fileadmin/Documents/Communiques_de_presse/2025/250206_FAQ_HP-HC.pdf)
[^bet_netzentgelte_europa]: [Vergleich der Netzentgelte und Netzentgeltsystematiken in Europa für Strom<br>(bet-consulting.de)](https://www.bet-consulting.de/fileadmin/redaktion/PDF/Studien_und_Gutachten/Gutachten_Vergleich_der_Netzentgelte_und_Netzentgeltsystematiken_in_Europa_f%C3%BCr_Strom.pdf)
[^cre_4_plages]: [Délibération n° 2024-08 – Généralisation des options tarifaires à 4 plages temporelles (TURPE HTA-BT)<br>(cre.fr)](https://www.cre.fr/fileadmin/Documents/Deliberations/import/240118_2024-08_Generalisation_options_tarif_4_plages_tempo_turpe_HTA-BT.pdf)
[^cre_rapport_trve_2024]: [Rapport sur les tarifs réglementés de vente d'électricité 2024<br>(cre.fr)](https://www.cre.fr/fileadmin/Documents/Rapports_et_etudes/2024/241107_Rapport_TRVE_2024.pdf)
[^cre_trve_2025_annexe]: [Délibération n° 2025-10 – TRVE, Annexe A<br>(cre.fr)](https://www.cre.fr/fileadmin/Documents/Deliberations/2025/250115_2025-10_TRVE_inf_36_annexe_A.pdf)
[^modo_turpe7]: [France grid tariff fee for batteries (TURPE 7)<br>(modoenergy.com)](https://modoenergy.com/research/en/france-grid-tariff-fee-battery-turpe)
[^enedis_speicher]: [Enedis document (PDF)<br>(enedis.fr)](https://www.enedis.fr/media/4774/download)
[^energy_storage_news_fr]: [France introduces grid tariff reforms for energy storage<br>(energy-storage.news)](https://www.energy-storage.news/france-introduces-grid-tariff-reforms-for-energy-storage/)
