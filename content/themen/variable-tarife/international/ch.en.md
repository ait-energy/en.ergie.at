---
title: "Switzerland"
topics: []
authors: [afischer]
showSummary: true
weight: 5
series: ["Variable Tariffs – International"]
series_order: 5
summary: "Dynamic network usage tariffs in Switzerland: legal framework since 2026 and practical examples from Groupe E and EKZ."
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

## Market Opening and Default Supply {#marktoeffnung}

The only partial opening of the electricity market is essential for understanding Swiss network tariffs. Households and other end consumers with an annual consumption of less than 100 MWh per consumption site are considered “captive end consumers” (feste Endverbraucher) (Art. 6 para. 2 of the Electricity Supply Act, StromVG)[^stromvg]. They have no right to grid access under Art. 13 para. 1 StromVG (Art. 6 para. 6 StromVG). Since the StromVG defines grid access as the “right to use the grid in order to obtain electricity from a supplier of one's choice” (Art. 4 para. 1 lit. d StromVG), captive end consumers in the status quo (likely to change with the electricity agreement with the EU – see next paragraph) have no right to choose their supplier freely. Default supply (Grundversorgung) applies to them: the distribution system operators (DSOs) must take the necessary measures so that they can supply the captive end consumers in their grid area with the desired quantity of electricity at reasonable tariffs at all times (Art. 6 para. 1 StromVG). To this end, they set a uniform electricity tariff for captive end consumers with similar consumption characteristics at the same voltage level, which must be published broken down by grid use, energy supply and levies and payments to public authorities (Art. 6 para. 3 StromVG). The network and energy components for these customers are therefore set by the same company. With regard to unbundling, the StromVG requires at least accounting separation of the distribution grid business from the other business areas (Art. 10 para. 3 StromVG); it explicitly prescribes legal unbundling only for the transmission grid business (Art. 33 para. 1 StromVG)[^scholl_stromvg]. At distribution grid level, grid operation and energy supply can therefore take place within the same legal entity.

With the electricity agreement with the EU, all customers are to be able to choose their electricity supplier freely in the future. For households and smaller companies with an annual consumption of less than 50 MWh per consumption site, the market opening is to be accompanied by a regulated default supply[^bundesrat_stromabkommen]. The agreement is not yet in force: the responsible committee of the Council of States requested its approval on 27 October 2026; the decision of the Council of States is pending[^urek_s_2026].

## Legal Framework for Dynamic Network Usage Tariffs {#rechtsrahmen}

Since 1 January 2026, network usage tariffs have also been legally required to “set incentives for stable and secure grid operation” (Art. 14 para. 3 lit. e StromVG). Also since 1 January 2026, the Electricity Supply Ordinance (StromVV) has laid down the following principles for dynamic network usage tariffs (Art. 18 para. 5 StromVV)[^stromvv_2025]:

- They must set incentives for grid-serving behaviour by setting the tariffs on the basis of the grid load values expected for the following day (lit. a).

- They can be differentiated locally based on the grid situation (lit. b).

- They must be designed in such a way that, for a standard load profile of a customer group, they are comparable with other tariffs of this customer group (lit. c).

- The savings for end consumers are based on the expected cost advantages for the system operator (lit. d).

- Their design must be transparent and comprehensible (lit. e).

### Tariff Models for the Basic Customer Group {#basiskundengruppe}

At low voltage, end consumers in properties used all year round with an annual consumption of less than 50 MWh form the basic customer group (Art. 18a para. 1 lit. a StromVV). For their standard tariff, system operators can choose between three models (Art. 18a para. 2 StromVV):

- \(a\) tariffs with a non-degressive energy component (Rp./kWh, does not decrease with increasing quantity) of at least 70% (meaning that at most 30% may be charged via other components such as a fixed charge or power charge),

- \(b\) dynamic tariffs,

- \(c\) tariffs with a non-degressive energy component of at least 50% and a variable power component (Rp./kW) whose level depends on grid loads and has at least four different values per day. The level must be based on time windows that are set for the entire tariff year on the basis of an estimate of the expected grid loads (Art. 18a para. 3 StromVV).

End consumers in this group who are not yet equipped with a smart metering system form a separate customer group, in which all tariffs must contain a non-degressive energy component of at least 70% (Art. 18a para. 1 lit. b and para. 4 StromVV). If a system operator sets a dynamic network usage tariff as the standard tariff, it must offer at least one optional tariff without a dynamic tariff component for the customer group concerned (Art. 18 para. 6 StromVV). For the basic customer group, which includes households in properties used all year round, the StromVV thus permits dynamic and locally differentiated network usage tariffs not only as an optional tariff but also as the standard tariff (Art. 18 para. 5 lit. b and Art. 18a para. 2 lit. b StromVV). In this case, however, a non-dynamic optional tariff must always be offered, so that customers can opt out of the dynamic tariff (opt-out, Art. 18 para. 6 StromVV).

## Practical Example Groupe E: Network Tariff “Vario” {#groupe-e}

A practical example is the “Vario” network tariff, which Groupe E introduced as an optional tariff on 1 January 2024, i.e. even before Art. 18 para. 5 StromVV entered into force[^cuony_2025]:

- The Vario network tariff is a dynamic day-ahead tariff that varies every 15 minutes and is calculated on the basis of the forecast grid load.

- The tariff for the following day is made available by 18:00 at the latest.

- It is scaled so that the theoretical daily revenue for a standard load profile corresponds to the revenue of the dual tariff.

- The energy dual tariff applies to the energy supply; only the network component is dynamic.

[Figure 16](#abb-16) shows the Groupe E tariffs for 20 February 2025 published on the previous day. The dual tariff (orange) switches between off-peak and peak tariff at fixed times. The dynamic network tariff (red) and the integrated Vario tariff (blue, shown in the figure with a static energy price), by contrast, follow the forecast grid load every quarter hour. They are highest in the morning and evening and lowest around midday, and the network tariff is temporarily negative.

![Figure 16 Example tariff information from Groupe E for 20 February 2025, published from 18:00 on the previous day: a) dynamic network tariff (red), integrated Vario tariff (blue) and integrated dual tariff with static peak and off-peak windows (orange); b) output at the machine interface](/images/variable-tarife/international/abb-16.png)

<span id="abb-16"></span>*Figure 16 Example tariff information from Groupe E for 20 February 2025, published from 18:00 on the previous day: a) dynamic network tariff (red), integrated Vario tariff (blue) and integrated dual tariff with static peak and off-peak windows (orange); b) output at the machine interface [^cuony_2025]*

## Practical Example EKZ: Dynamic Optional Tariff {#ekz}

Since the beginning of 2026, EKZ has offered dynamic electricity tariffs as an option[^srf_ekz]. The tariff consists of a dynamic grid usage charge and a dynamic energy tariff[^arm_2026]. The network component is based on the “squared grid load forecast of grid level 7 in the tariff area”, the energy component on the Swiss [day-ahead spot market price]({{< ref path="/wissen/markt-day-ahead/index.md" lang="de" >}}) (German). Both are published in 15-minute steps from 18:00 on the previous day for the following day, with the costs for the standard load profile being identical to those of the standard tariff[^ekz_technisch].

[Figure 17](#abb-17) shows the EKZ dynamic optional tariff for 2 March 2026. Unlike Vario, both the network component (dark blue) and the energy component (green) vary here. Only the levies and surcharges (grey) remain constant. On this day, both variable components reach their maximum in the early evening, so that the total tariff (light blue) peaks at 18:00.

![Figure 17 EKZ dynamic optional tariff in the EKZ grid area for 2 March 2026: total tariff (light blue), dynamic energy component (green), dynamic network component “EKZ Netz 400D” (dark blue) and levies and surcharges (grey), figures excluding VAT](/images/variable-tarife/international/abb-17.png)

<span id="abb-17"></span>*Figure 17 EKZ dynamic optional tariff in the EKZ grid area for 2 March 2026: total tariff (light blue), dynamic energy component (green), dynamic network component “EKZ Netz 400D” (dark blue) and levies and surcharges (grey), figures excluding VAT[^arm_2026]*

It is also relevant for energy communities that local electricity communities (lokale Elektrizitätsgemeinschaften, LEG) can be formed since 1 January 2026 (Art. 17d StromVG). Their participants can claim a reduced network usage tariff for drawing the electricity they generate themselves (Art. 17e para. 3 StromVG). The discount amounts to 40% of the network usage tariff; if a transformation is required for the LEG-internal exchange due to the grid topology, it is reduced to 20% (Art. 19h StromVV).

[^stromvg]: [Bundesgesetz über die Stromversorgung (StromVG), SR 734.7, Stand 13. August 2026<br>(fedlex.admin.ch)](https://www.fedlex.admin.ch/eli/cc/2007/418/de)
[^scholl_stromvg]: Scholl, P.: commentary on Art. 33 StromVG, margin no. 1 (at the “level of the distribution grid, merely accounting unbundling from the other business areas (Art. 10 para. 3 StromVG)”), [Kommentar zu Art. 33 StromVG<br>(baerkarrer.ch)](https://media.baerkarrer.ch/karmarun/image/upload/baer-karrer/33_StromVG_Scholl.pdf)
[^bundesrat_stromabkommen]: [Der Bundesrat: Faktenblatt Stromabkommen, 13. Juni 2025<br>(eda.admin.ch)](https://www.europa.eda.admin.ch/dam/de/sd-web/OM4QjNCwwDJs/012%20Faktenblatt%20Strom%20(DE).pdf)
[^urek_s_2026]: [UREK-S, Medienmitteilung vom 27. Oktober 2026<br>(parlament.ch)](https://www.parlament.ch/press-releases/Pages/mm-urek-s-2026-10-27.aspx?lang=1031)
[^stromvv_2025]: [Stromversorgungsverordnung (StromVV), Änderung vom 19. Februar 2025, AS 2025 139, in Kraft seit 1. Januar 2026<br>(fedlex.admin.ch)](https://www.fedlex.admin.ch/eli/oc/2025/139/de)
[^cuony_2025]: [Dynamischer Tarif in der Praxis. Funktionsweise und erste Erkenntnisse (Bulletin Electrosuisse 3/2025, S. 14–17)<br>(Cuony & Chanez, 2025)](https://www.bulletin.ch/sites/default/files/2025-04/2025_3_Cuony_Dynamischer_Tarif_in_der_Praxis.pdf)
[^srf_ekz]: [Dynamische Stromtarife – EKZ bieten dynamische Tarife an – viele andere Firmen noch nicht (31.12.2025)<br>(srf.ch)](https://www.srf.ch/news/schweiz/dynamische-stromtarife-ekz-bieten-dynamische-tarife-an-viele-andere-firmen-noch-nicht)
[^arm_2026]: [Dynamische Tarife: Von der Definition zur Umsetzung (bulletin.ch 3/2026)<br>(Arm et al., 2026)](https://www.bulletin.ch/sites/default/files/2026-04/2026_3_Arm_Dynamische_Tarife.pdf)
[^ekz_technisch]: [Dynamischer Tarif 2026, EKZ und EKZ Einsiedeln, Technischer Beschrieb, 28.08.2025<br>(ekz.ch)](https://www.ekz.ch/dam/ekz/privatkunden/strom/tarife-und-agb/Tarifdokumente/tarife-2026/EKZ_Dynamischer-Tarif-2026_technischer-Beschrieb.pdf)
