---
title: "Norway"
topics: []
authors: [afischer, cmonsberger]
showSummary: true
weight: 3
series: ["Variable Tariffs – International"]
series_order: 3
---

Since 1 July 2022, all Norwegian distribution system operators have had to apply a capacity-based network tariff for households. The aim of the reform was to create incentives for [reducing load peaks]({{< ref path="/wissen/peakshaving/index.md" lang="de" >}}) (German) and thus to make grid expansion more efficient[^nve_tariffs].

<!-- more -->

{{< alert >}}
We are currently working on this article. Information may be incomplete or partly incorrect. You can report errors or
missing details directly via a [GitHub issue](https://github.com/ait-energy/en.ergie.at/issues).
Content as of November 2026.

This page is a machine translation of the
{{< original-url text="German original" >}}. In case of doubt, the
German version applies.
{{< /alert >}}

A household network tariff typically consists of two components:

1.  **Power component (capacity charge / fastledd)**

    - The monthly fee depends on the average power of the three highest daily load peaks (in each case the highest hourly power of a day) within a month.

    - This results in an assignment to a capacity step, for which a fixed monthly amount is paid.

2.  **Energy charge (energiledd)**

    - In addition, an energy charge in NOK/kWh is billed.

    - Many DSOs distinguish between

      - day (weekdays 06:00–22:00) and

      - night & weekend.

      As a result, a lower energy charge applies at night and at weekends. However, this is not a nationally uniform tariff level but is set by the respective DSO. The regulation allows temporal differentiation; the specific design is up to the system operator.

## Example: Elvia (Norway's Largest DSO, Valid from 1 July 2026) {#elvia}

<span id="tab-7"></span>*Table 7: Power charges (gross) of the distribution system operator Elvia for residential customers in Norway 2026 [^elvia_2026].*

| Average of the three highest daily maxima | Monthly charge (capacity step) |
|:--:|:--:|
| 0–2 kW | NOK 150/month (approx. €12.8/month) |
| 2–5 kW | NOK 250/month (approx. €21.2/month) |
| 5–10 kW | NOK 420/month (approx. €35.7/month) |
| 10–15 kW | NOK 585/month (approx. €49.7/month) |
| 15–20 kW | NOK 755/month (approx. €64.2/month) |

**In addition, a time-dependent energy charge applies:**

- Day (06:00–22:00): 46.60 øre/kWh (approx. 4.0 €ct/kWh)

- Night & weekend: 31.40 øre/kWh (approx. 2.7 €ct/kWh)[^elvia_abgaben]

The assignment to the capacity step is based on the average of the three highest hourly loads on three different days within a month[^elvia_leistungsstufe].

[^nve_tariffs]: [Network tariffs<br>(nve.no)](https://www.nve.no/norwegian-energy-regulatory-authority/network-regulation/network-tariffs/), [Grid rent prices for private customers<br>(elvia.no)](https://www.elvia.no/english/grid-rent-prices-for-private-customers/), [arXiv:2307.07580<br>(arxiv.org)](https://arxiv.org/abs/2307.07580)
[^elvia_2026]: [Ny pris for privatkunder fra 1. juli 2026<br>(elvia.no)](https://www.elvia.no/nettleie/alt-om-nettleiepriser/ny-pris-for-privatkunder-fra-1.-juli-2026)
[^elvia_abgaben]: The tariffs include all levies: statutory contribution to the Energy Fund (Enova): 1.0 øre/kWh, electricity tax (elavgift): 7.13 øre/kWh and 25% VAT.
[^elvia_leistungsstufe]: [Grid rent prices for private customers<br>(elvia.no)](https://www.elvia.no/english/grid-rent-prices-for-private-customers/), [Ny pris for privatkunder fra 1. juli 2026<br>(elvia.no)](https://www.elvia.no/nettleie/alt-om-nettleiepriser/ny-pris-for-privatkunder-fra-1.-juli-2026)
