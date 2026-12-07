---
title: "Spain"
topics: []
authors: [afischer]
showSummary: true
weight: 1
series: ["Variable Tariffs – International"]
series_order: 1
---

On this page, Spain serves as one of several European examples of tariff structures that stagger both the energy component and the power component over time on the energy and network sides. Depending on the contracted connection capacity, different network tariffs apply (2.0 TD up to 15 kW (see “[Tariff 2.0 TD](#tarif-2-0-td)”), 3.0 TD for low voltage above 15 kW (see “[Tariff 3.0 TD](#tarif-3-0-td)”), 6.XTD for connections above 1 kV) with different time windows. In addition, the state-regulated PVPC offers small consumers a dynamic total electricity price that combines energy price, network charges and levies.

<!-- more -->

{{< alert >}}
We are currently working on this article. Information may be incomplete or partly incorrect. You can report errors or
missing details directly via a [GitHub issue](https://github.com/ait-energy/en.ergie.at/issues).
Content as of November 2026.

This page is a machine translation of the
{{< original-url text="German original" >}}. Figures are shown in
their original language. In case of doubt, the German version applies.
{{< /alert >}}

## Spanish Network Tariff up to 15 kW (Tariff 2.0 TD) {#tarif-2-0-td}

The tarifa de acceso 2.0 TD is the regulated Spanish network tariff (peaje de acceso) for low-voltage connections with a contracted capacity of up to 15 kW and only sets the charge for grid use. It was created on 1 June 2021 by merging the previously existing access tariffs into a uniform structure and applies regardless of the chosen energy pricing model.[^ide_tarif_2_0_td]

The 2.0 TD is divided into two different components, an energy charge and a power component, for each of which different time windows are defined. The network charge share of the energy charge is divided into three consumption time zones that are fixed all year round: Valle (valley), Llano (off-peak) and Punta (peak), which are shown in [Figure 11](#abb-11).

![Figure 11 Overview of the time windows of the 2.0 TD tariff for the energy charge component](/images/variable-tarife/international/abb-11.png)

<span id="abb-11"></span>*Figure 11 Overview of the time windows of the 2.0 TD tariff for the energy charge component*

There are also two power charge time zones (Punta-Llano and Valle), which are shown in [Table 2](#tab-2). Power is priced on the basis of a contracted capacity and, for low-voltage customers, is normally limited by a power control switch (PCM), which trips when the contracted capacity is exceeded and cuts off the power supply.[^voltiva_potencia] For the power component, customers can contract different connection capacities for each time window in order to adapt the fixed costs to their own load profile.

<span id="tab-2"></span>*Table 2 Overview of the time windows of the power charge of the 2.0 TD tariff in Spain*

| Power time zone | Period |
|:---|:---|
| Punta-Llano (peak & off-peak)<br>-\> higher power charges | Weekdays 08:00–24:00 |
| Valle (valley)<br>-\> lower power charges | Weekdays 00:00–08:00 as well as weekends and public holidays |

The state-regulated total electricity price model PVPC (see “[PVPC](#pvpc)”) adopts the 2.0 TD unchanged as its network charge component and adds it to the dynamic energy price and the system charges (cargos).

## Spanish Network Tariff for Low Voltage above 15 kW (3.0 TD) {#tarif-3-0-td}

The 3.0 TD tariff is the Spanish network tariff for low-voltage connections (up to 1 kV) with a contracted capacity of more than 15 kW in at least one period[^cnmc_factura] and is therefore the most common structure for SMEs, hotels, supermarkets and commercial businesses. Unlike the 2.0 TD, it divides both the energy charge and the power charge into six periods (P1 to P6). P1 is the most expensive and P6 the cheapest period. The assignment of time windows to periods varies across four seasons and is shown in [Table 3](#tab-3).

<span id="tab-3"></span>*Table 3 Time windows of the Spanish network tariff 3.0 TD for energy and power charges (mainland)[^cnmc_circular_3_2020]*

| Time zone | High season<br>(Jan, Feb, Jul, Dec) | Medium-high<br>(Mar, Nov) | Medium<br>(Jun, Aug, Sep) | Low season<br>(Apr, May, Oct) | Weekends and public holidays<br>(all year) |
|----|----|----|----|----|----|
| P1<br>(most expensive) | 09:00 to 14:00<br>18:00 to 22:00 |  |  |  |  |
| P2 | 08:00 to 09:00<br>14:00 to 18:00<br>22:00 to 24:00 | 09:00 to 14:00<br>18:00 to 22:00 |  |  |  |
| P3 |  | 08:00 to 09:00<br>14:00 to 18:00<br>22:00 to 24:00 | 09:00 to 14:00<br>18:00 to 22:00 |  |  |
| P4 |  |  | 08:00 to 09:00<br>14:00 to 18:00<br>22:00 to 24:00 | 09:00 to 14:00<br>18:00 to 22:00 |  |
| P5 |  |  |  | 08:00 to 09:00<br>14:00 to 18:00<br>22:00 to 24:00 |  |
| P6<br>(cheapest) | 00:00 to 08:00 | 00:00 to 08:00 | 00:00 to 08:00 | 00:00 to 08:00 | 00:00 to 24:00 |

For connections with a voltage above 1 kV, there is also the 6.XTD tariff group, which is aimed at large consumers, heavy industry and companies with high energy demand and, depending on the voltage level, comprises the sub-tariffs 6.1TD to 6.4TD.[^eleia_tarifas_2026]

## State-Regulated Total Electricity Price Model for Small Consumers \<10 kW (PVPC) {#pvpc}

The PVPC (Precio Voluntario para el Pequeño Consumidor) is an optional state-regulated Spanish electricity tariff for small consumers (households and micro-enterprises with a low-voltage connection) with a contracted capacity of up to 10 kW. In addition to the energy component, the PVPC additively includes the regulated network charges (peajes de acceso) and system charges (cargos), as well as a share for distribution costs. It is therefore a combination of different price components (network, energy & levies) that sends the end customer a single price signal made up of the individual components described. The tariff is dynamic: the price moves within defined corridors and, within these, follows the [day-ahead]({{< ref path="/wissen/markt-day-ahead/index.md" lang="de" >}}) (German) and [intraday wholesale market]({{< ref path="/wissen/markt-intraday/index.md" lang="de" >}}) (German) on an hourly basis (quarter-hourly since September 2025). Since 2024, forward market prices have also been included with increasing weight (2024: 25%, 2025: 40%, 2026: 55%) in order to dampen volatility.[^comparadorluz_pvpc] Prices are published daily.[^esios_pvpc]

[^ide_tarif_2_0_td]: [Access tariff 2.0 TD<br>(i-de.es)](https://www.i-de.es/electric-distribution/access-tariff-2-0-td)
[^voltiva_potencia]: [Penalización por exceso de potencia eléctrica<br>(voltiva.energy)](https://voltiva.energy/penalizacion-por-exceso-de-potencia-electrica-que-es-y-cuando-se-da/)
[^cnmc_factura]: [La nueva factura de la luz: 8 preguntas frecuentes<br>(cnmc.es)](https://cnmc.es/file/304523/download)
[^cnmc_circular_3_2020]: [Circular 3/2020 de la CNMC (Peajes de transporte y distribución de electricidad)<br>(boe.es)](https://www.boe.es/buscar/act.php?id=BOE-A-2020-1066)
[^eleia_tarifas_2026]: [Tarifas de luz para empresas en España 2026<br>(eleiaenergia.com)](https://eleiaenergia.com/tarifas-luz-empresas-espana-2026/)
[^comparadorluz_pvpc]: [Tarifa PVPC<br>(comparadorluz.com)](https://comparadorluz.com/tarifas/pvpc)
[^esios_pvpc]: [PVPC<br>(esios.ree.es)](https://www.esios.ree.es/en/pvpc)
