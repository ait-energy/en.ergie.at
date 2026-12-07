---
title: "Energy Prices for End Customers"
topics: []
authors: [afischer]
showSummary: true
weight: 1
series: ["Variable Tariffs – Austria"]
series_order: 1
summary: "How energy prices for end customers are designed, how widespread dynamic energy prices are in Austria and how wholesale prices have developed."
---

<!-- more -->

{{< alert >}}
We are currently working on this article. Information may be incomplete or partly incorrect. You can report errors or
missing details directly via a [GitHub issue](https://github.com/ait-energy/en.ergie.at/issues).
Content as of November 2026.

This page is a machine translation of the
{{< original-url text="German original" >}}. Figures are
shown in their original language. In case of doubt, the German version applies.
{{< /alert >}}

## Composition and Design {#zusammensetzung}

The energy price is the price for the electricity itself and the only block whose price is formed through competition. The electricity supplier can generate the electricity itself or procure it externally (typically via wholesale markets). While the supplier pays the market price of the respective market interval on the power exchanges (currently quarter-hourly on the spot market), it has wide latitude in passing it on to end customers. The supplier calculates the end-customer price in such a way that, in addition to energy procurement costs, all other cost components are fully covered (including fixed costs, margin, a risk premium for price fluctuations and balancing energy costs). In the status quo, static pricing models predominate in the end-customer segment.

§ 22 of the Electricity Industry Act (ElWG) obliges suppliers with more than 25,000 metering points to offer a supply contract with dynamic energy prices. The prices must reflect developments on the spot markets – at least on the [day-ahead market]({{< ref path="/wissen/markt-day-ahead/index.md" lang="de" >}}) (German) – in the respective hourly or quarter-hourly settlement intervals.

The following overview shows the typical concepts for the energy-related part of supply contracts, which are often supplemented by further elements such as a standing fee.

<span id="tab-1"></span>*Table 1 Overview of the energy-related part of the energy component*

| Type | Description |
|----|----|
| Fixed electricity price | The end customer pays a fixed, constant price per kilowatt hour consumed over the contract period. The customer bears no market price risk and benefits from maximum planning certainty. |
| Linked to the electricity market | The energy price is directly based on the wholesale spot market or futures market. The temporal granularity of the price adjustment can be freely designed, from very short intervals up to seasonal periods, and allows customers to benefit from cheaper price windows by shifting load:<br>• Quarter-hourly / hourly: prices follow the day-ahead market<br>• Daily / weekly: e.g. via peak/off-peak periods or defined times of day[^evn_garant_sonnenstrom]<br>• Monthly: based on the previous month's prices or exchange futures (e.g. EEX month futures)[^evn_aktiv_strom]<br>• Seasonal / annual: price adjustment based on longer-term market developments / expectations |
| Other designs | • Electricity tariffs with volume thresholds, e.g. heat pump tariffs, in which the price falls above a consumption threshold (e.g. 3,500[^kelag_vorteilstarife] or 4,000[^esteiermark_waerme] kWh)<br>• Spot-market-linked electricity tariffs with risk hedging: electricity tariffs in which price signals are dynamic, but risk-hedging components such as a price cap (e.g. 60 ct/kWh[^salzburgag_flexspot]) are defined<br>• Other designs are possible |

The energy price components described can be applied both on the consumption side and on the feed-in side.

## Uptake of Dynamic Energy Prices {#verbreitung}

Under § 22 ElWG, suppliers with more than 25,000 metering points are obliged to offer a supply contract with dynamic energy prices (see “[Composition and design](#zusammensetzung)”). However, how many households actually use this offer at present is not precisely documented for Austria. A past data point is provided by the ACER Market Monitoring Report 2024, as shown in [Figure 2](#abb-2), with 6% for dynamic tariffs and 11% for monthly time-variable tariffs[^acer_mmr_retail_2024], placing Austria in the upper midfield in a country comparison. A representative survey for Austria on awareness of and attitudes towards dynamic energy prices is provided by El Gohary et al., based on an online survey from November 2023 (n = 1,067).[^el_gohary_2026] As [Figure 4](#abb-4) (left) shows, 5.2% stated that they already had a dynamic contract, which is broadly in line with the ACER report.

![Figure 2 Share of household electricity price contracts in the EU Member States and the EEA members Norway and GB](/images/variable-tarife/oesterreich/abb-02.png)

<span id="abb-2"></span>*Figure 2 Share of household electricity price contracts in the EU Member States and the EEA members Norway and GB[^acer_mmr_retail_2024]*

### Awareness of Dynamic Prices {#bekanntheit}

The study by El Gohary et al. also provides insights into the Austrian population and topics related to dynamic tariffs (dynamic as defined in section “[Temporal differentiation]({{< ref "themen/variable-tarife/grundlagen.md#zeitliche-differenzierung" >}})”, i.e. time-variable tariffs are not included[^befragung_definition]). As [Figure 3](#abb-3) shows, 47.3% of respondents had never heard of dynamic prices, a further 40.1% had heard of them but did not feel well informed, and only 12.6% considered themselves well informed. This suggests that a lack of awareness is a significant barrier to the uptake of these dynamic tariffs.[^el_gohary_2026]

![Figure 3 Awareness of dynamic prices in Austria, survey November 2023 (n = 1,067)](/images/variable-tarife/oesterreich/abb-03.png)

<span id="abb-3"></span>*Figure 3 Awareness of dynamic prices in Austria, survey November 2023 (n = 1,067)[^el_gohary_2026]*

### Attitudes Towards Dynamic Prices {#haltung}

[Figure 4](#abb-4) (left) shows: in addition to the 5.2% who already have a dynamic contract, a further 2.8% were planning to switch soon, 6.2% would like to conclude a dynamic contract but had no smart meter, and 22.6% stated that they would consider it in the future. The largest group, at 45.1%, are respondents who, by their own account, have too little information to make a decision. For 16.0%, a dynamic contract is out of the question. In summary ([Figure 4](#abb-4), right), 14.3% of respondents have a positive attitude towards dynamic prices and 16.5% a negative one, while 69.1% are ambivalent.

![Figure 4 Attitude (left) and basic stance (right) towards dynamic prices in Austria, survey November 2023 (n = 1,067)](/images/variable-tarife/oesterreich/abb-04.png)

<span id="abb-4"></span>*Figure 4 Attitude (left) and basic stance (right) towards dynamic prices in Austria, survey November 2023 (n = 1,067)[^el_gohary_2026]*

As [Figure 5](#abb-5) shows, the attitude towards dynamic prices depends clearly on the level of information. As awareness increases, the share of undecided respondents decreases: from 82.5% among people who have never heard of them, to 64.5% among the poorly informed, to 34.1% among the well informed. The ratio of approval to rejection remains similar in all three groups, with a slight predominance of a negative attitude.

![Figure 5 Basic stance towards dynamic prices by level of awareness, survey November 2023 (n = 1,046)](/images/variable-tarife/oesterreich/abb-05.png)

<span id="abb-5"></span>*Figure 5 Basic stance towards dynamic prices by level of awareness, survey November 2023 (n = 1,046)[^el_gohary_2026]*

### Assessment {#einordnung}

From this it can be concluded that, according to the available data, dynamic energy prices in Austria have so far been a niche product and a large part of the population is not very familiar with them. Since the share of supporters increases with awareness, it can be assumed that greater awareness also tends to contribute to a wider uptake of dynamic tariffs, even though rejection increases at the same time. For energy communities, it can be assumed that awareness of energy issues and the ability to respond to price signals are higher among people who actively decide to participate than in the average population. As a result, dynamic energy prices could potentially be more widespread among energy community participants than on average, which could strengthen the relevance of dynamic tariffs for energy communities, but this was not considered in the studies mentioned.

## Development of Wholesale Market Prices {#grosshandel}

As described in section “[Composition and design](#zusammensetzung)”, time-variable and dynamic energy pricing models are generally linked to developments on the wholesale markets. Their development over recent years is therefore presented below. In addition to the influence of the expansion of renewables, geopolitical events in particular, such as the full-scale Russian invasion of Ukraine from 2022 and the Iran war in 2026, have caused considerable turmoil on the energy markets: they led to a structurally higher price level of the fossil power plants that often [set the price]({{< ref path="/wissen/merit order/index.md" lang="de" >}}) (German), as well as to increased price volatility, which is also directly reflected in time-variable and dynamic pricing models.

### Price Level and Price Spreads {#preisniveau}

[Figure 6](#abb-6) shows the annual distribution of day-ahead prices in Austria (EPEX Spot) and illustrates the described increase in the price level and price dispersion since 2021.

![Figure 6 Distribution of day-ahead prices in Austria (EPEX Spot)](/images/variable-tarife/oesterreich/abb-06.svg)

<span id="abb-6"></span>*Figure 6 Distribution of day-ahead prices in Austria (EPEX Spot)*

In addition, [Figure 7](#abb-7) shows the distribution of daily day-ahead spreads (difference between the daily maximum and minimum price) and confirms significantly higher price spreads since 2021, at an overall noticeably higher level than in previous years.

![Figure 7 Distribution of day-ahead spreads (difference between daily max/min)](/images/variable-tarife/oesterreich/abb-07.png)

<span id="abb-7"></span>*Figure 7 Distribution of day-ahead spreads (difference between daily max/min)*

### Negative Prices {#negative-preise}

[Figure 8](#abb-8) shows the number of hours with negative prices in a year-on-year comparison: after an increase already observed between 2017 and 2020, there was initially a decline during the geopolitically driven energy crisis years 2021/2022, before the number rose significantly again from 2022 onwards.

![Figure 8 Number of hours with negative prices – annual comparison](/images/variable-tarife/oesterreich/abb-08.png)

<span id="abb-8"></span>*Figure 8 Number of hours with negative prices – annual comparison*

[Figure 9](#abb-9) also shows that negative prices occur mainly in the summer months, which suggests that they are primarily caused by high PV feed-in.

![Figure 9 Number of hours with negative prices – monthly comparison](/images/variable-tarife/oesterreich/abb-09.png)

<span id="abb-9"></span>*Figure 9 Number of hours with negative prices – monthly comparison*

### Relevance for Energy Communities {#bedeutung-eg}

The low-price hours with strongly negative or near-zero wholesale prices in particular are thus in direct competition with the EC-internal settlement price: for members of an [energy community]({{< ref path="/wissen/energiegemeinschaften/index.md" lang="de" >}}) (German), purchasing on the open market can be cheaper than the internal tariff in these hours, which requires coordination between wholesale price developments and EC-internal tariff design (see section “[Energy communities and internal tariffs]({{< ref "themen/variable-tarife/oesterreich/energiegemeinschaften.md" >}})”). This is particularly the case if a time-variable or dynamic network tariff is additionally applied that favours potential grid withdrawal in these hours, which is why the network component is examined in more detail in the following section “[Network charges]({{< ref "themen/variable-tarife/oesterreich/netzentgelte.md" >}})”.

[^evn_garant_sonnenstrom]: E.g. [Optima Garant Sonnenstrom<br>(evn.at)](https://www.evn.at/home/strom/optimagarantsonnestrom)
[^evn_aktiv_strom]: E.g. [Optima Aktiv Strom<br>(evn.at)](https://www.evn.at/home/strom/optimaaktivstrom)
[^kelag_vorteilstarife]: [Neue, günstigere Vorteilstarife für Kelag-Kunden in Kärnten ab 1. April 2024<br>(kelag.at)](https://presse.kelag.at/news-neue-guenstigere-vorteilstarife-fuer-kelag-kunden-in-kaernten-ab-1-april-2024?id=192970&l=deutsch&menueid=27565)
[^esteiermark_waerme]: [Tarifblatt Privatkunden SteirerStrom Wärme<br>(e-steiermark.com)](https://www.e-steiermark.com/fileadmin/user_upload/downloads/E-Steiermark_Tarifblatt_Privatkunden_SteirerStrom_Waerme.pdf)
[^salzburgag_flexspot]: [Strom FlexSpot<br>(salzburg-ag.at)](https://www.salzburg-ag.at/strom/privat/stromprodukte/strom-flexspot.html)
[^acer_mmr_retail_2024]: [ACER-CEER Market Monitoring Report 2024 – Retail<br>(acer.europa.eu)](https://www.acer.europa.eu/sites/default/files/documents/Publications/ACER-CEER_2024_MMR_Retail.pdf)
[^el_gohary_2026]: [Reluctant to respond: Public attitudes towards dynamic pricing in Austria<br>(El Gohary et al., 2026)](https://doi.org/10.1016/j.enpol.2026.115328)
[^befragung_definition]: For the question on attitudes towards dynamic prices, these were described to respondents as prices that can change hourly or quarter-hourly; this corresponds to the definition of “dynamic” in section “[Temporal differentiation]({{< ref "themen/variable-tarife/grundlagen.md#zeitliche-differenzierung" >}})”; static time-variable models are not covered by this description.
