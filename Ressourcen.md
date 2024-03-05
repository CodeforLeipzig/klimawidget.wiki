## API
* Klimadashboard API: https://klimadashboard.danielgerber.eu/admin/docs
* Daten für Ausbau für Photovoltaik: https://klimadashboard.danielgerber.eu/kommunen/14713000/Leipzig
* Example API Call: 
  * Insgesamt: https://klimadashboard.danielgerber.eu/api/mastr-units/state/statistics-for-interval?interval=YEAR&property=GROSS_POWER&energySource=SOLAR_POWER&aggregateFunction=SUM
  * nur für Leipzig: https://klimadashboard.danielgerber.eu/api/mastr-units/14713000/statistics-for-interval?interval=YEAR&property=GROSS_POWER&energySource=SOLAR_POWER&aggregateFunction=SUM

Insgesamt:

<details>
  <summary>Aufklappen</summary>
  
```
{
  "results": [
    {
      "count": 59,
      "date": "2000",
      "aggregate": 190.97000000000003
    },
    {
      "count": 282,
      "date": "2001",
      "aggregate": 1310.623
    },
    {
      "count": 185,
      "date": "2002",
      "aggregate": 917.3380000000002
    },
    {
      "count": 168,
      "date": "2003",
      "aggregate": 669.5829999999999
    },
    {
      "count": 627,
      "date": "2004",
      "aggregate": 11607.814999999997
    },
    {
      "count": 1156,
      "date": "2005",
      "aggregate": 20806.476999999995
    },
    {
      "count": 1245,
      "date": "2006",
      "aggregate": 16772.05199999999
    },
    {
      "count": 1653,
      "date": "2007",
      "aggregate": 45950.46999999999
    },
    {
      "count": 2749,
      "date": "2008",
      "aggregate": 86245.52599999998
    },
    {
      "count": 3665,
      "date": "2009",
      "aggregate": 135297.57700000008
    },
    {
      "count": 5156,
      "date": "2010",
      "aggregate": 257007.4429999997
    },
    {
      "count": 5546,
      "date": "2011",
      "aggregate": 364627.79000000027
    },
    {
      "count": 4291,
      "date": "2012",
      "aggregate": 411176.78100000037
    },
    {
      "count": 3265,
      "date": "2013",
      "aggregate": 143515.013
    },
    {
      "count": 2402,
      "date": "2014",
      "aggregate": 68046.79000000002
    },
    {
      "count": 1720,
      "date": "2015",
      "aggregate": 52408.973
    },
    {
      "count": 1725,
      "date": "2016",
      "aggregate": 69478.69699999999
    },
    {
      "count": 2226,
      "date": "2017",
      "aggregate": 63484.74400000002
    },
    {
      "count": 2781,
      "date": "2018",
      "aggregate": 191309.227
    },
    {
      "count": 4089,
      "date": "2019",
      "aggregate": 242678.02299999964
    },
    {
      "count": 7092,
      "date": "2020",
      "aggregate": 247715.67099999945
    },
    {
      "count": 8341,
      "date": "2021",
      "aggregate": 198487.58600000013
    },
    {
      "count": 15761,
      "date": "2022",
      "aggregate": 250677.35800000158
    },
    {
      "count": 49412,
      "date": "2023",
      "aggregate": 636245.5320000157
    },
    {
      "count": 4177,
      "date": "2024",
      "aggregate": 435425.80299999646
    }
  ],
  "ags": null,
  "aggregateFunction": "SUM",
  "intervalFormat": "YEAR",
  "propertyName": "GROSS_POWER",
  "energySource": "SOLAR_POWER",
  "millis": 167
}
```
</details>


Nur für Leipzig:
<details>
  <summary>Aufklappen</summary>

```
{
  "results": [
    {
      "count": 4,
      "date": "2000",
      "aggregate": 9.620000000000001
    },
    {
      "count": 16,
      "date": "2001",
      "aggregate": 42.64
    },
    {
      "count": 14,
      "date": "2002",
      "aggregate": 52.349
    },
    {
      "count": 8,
      "date": "2003",
      "aggregate": 25.005000000000003
    },
    {
      "count": 32,
      "date": "2004",
      "aggregate": 145.67499999999998
    },
    {
      "count": 29,
      "date": "2005",
      "aggregate": 273.967
    },
    {
      "count": 59,
      "date": "2006",
      "aggregate": 409.658
    },
    {
      "count": 57,
      "date": "2007",
      "aggregate": 380.15
    },
    {
      "count": 91,
      "date": "2008",
      "aggregate": 786.2059999999999
    },
    {
      "count": 149,
      "date": "2009",
      "aggregate": 2257.5769999999993
    },
    {
      "count": 211,
      "date": "2010",
      "aggregate": 8482.929999999997
    },
    {
      "count": 275,
      "date": "2011",
      "aggregate": 17981.873000000007
    },
    {
      "count": 234,
      "date": "2012",
      "aggregate": 8575.164000000002
    },
    {
      "count": 208,
      "date": "2013",
      "aggregate": 4542.180000000001
    },
    {
      "count": 177,
      "date": "2014",
      "aggregate": 6834.767
    },
    {
      "count": 117,
      "date": "2015",
      "aggregate": 1731.488
    },
    {
      "count": 145,
      "date": "2016",
      "aggregate": 7505.976000000001
    },
    {
      "count": 145,
      "date": "2017",
      "aggregate": 5218.228
    },
    {
      "count": 180,
      "date": "2018",
      "aggregate": 5228.709000000001
    },
    {
      "count": 250,
      "date": "2019",
      "aggregate": 10129.983
    },
    {
      "count": 449,
      "date": "2020",
      "aggregate": 6752.390000000001
    },
    {
      "count": 498,
      "date": "2021",
      "aggregate": 6683.718999999997
    },
    {
      "count": 1095,
      "date": "2022",
      "aggregate": 13194.865000000013
    },
    {
      "count": 3171,
      "date": "2023",
      "aggregate": 32283.391000000018
    },
    {
      "count": 264,
      "date": "2024",
      "aggregate": 1864.1219999999996
    }
  ],
  "ags": "14713000",
  "aggregateFunction": "SUM",
  "intervalFormat": "YEAR",
  "propertyName": "GROSS_POWER",
  "energySource": "SOLAR_POWER",
  "millis": 166
}
```
</details>

## Wordpress Plugin
* Wordpress Entwicklungsumgebung aufsetzen: https://unsere-schule.org/wordpress/wordpress-entwicklungsumgebung-einrichten/https://unsere-schule.org/wordpress/wordpress-entwicklungsumgebung-einrichten/

Unser Widget ist als Plugin automatisch verfügbar:
![image](https://github.com/CodeforLeipzig/klimawidget/assets/994131/ad4335ff-e830-4cd1-844b-5e5f41fe1103)

Unser Widget-Plugin in Wordpress-Seite einfügen:
![image](https://github.com/CodeforLeipzig/klimawidget/assets/994131/807fb488-5d4d-426a-98b1-d1f1472295a7)

Widget konfigurieren:
![image](https://github.com/CodeforLeipzig/klimawidget/assets/994131/5dfb914d-1a5a-4919-b3fd-5564c39f1ee8)

Wordpress-Seite veröffentlichen:
![image](https://github.com/CodeforLeipzig/klimawidget/assets/994131/dd57517d-3e1a-4a93-a874-1eaae5ca60ba)


## Visualisierungs-Bibliotheken Alternativen
* https://www.chartjs.org/
* https://plotly.com/
* https://d3js.org

## Visualisierungs-Frameworks (als Inspirationsquelle für Diagramme zusammenklicken)
* https://grafana.com/
* https://carto.com/
* https://www.datawrapper.de/

### Grafana
![image](https://github.com/CodeforLeipzig/klimawidget/assets/994131/9fc93c83-30f8-4b78-9fae-0a0cbf213228)

## Parametrisierung
### Daten
* **Region:** Insgesamt, Stadt
* **Zeitaggregation (interval):** Jahr, Monat, Woche
  * YEAR
  * MONTH
  * WEEK
  * source: https://gitlab.com/gerbsen/climate-dashboard/-/blob/develop/src/main/webapp/app/entities/models/mastr-unit-for-interval-statistics.model.ts?ref_type=heads
* **Energiequelle (energySource):** 
  * WIND
  * SOLAR_POWER
  * OTHER_GASES
  * MINERAL_OIL_PRODUCTS
  * STORAGE
  * WATER
  * SLUDGE
  * BIOMASS
  * SOLAR_POWER
  * NATURAL_GAS
  * WIND
  * GEOTHERMICS
  * MINE_GAS
  * SOLAR_THERMICS
  * LIGNITE_COAL
  * NONE_BIOGENIC_WASTE
  * HEAT
  * source: https://gitlab.com/gerbsen/climate-dashboard/-/blob/develop/src/main/webapp/app/entities/models/mastr-unit-for-interval-statistics.model.ts?ref_type=heads
* **Messwert (property):** 
  * GROSS_POWER
  * NUMBER_OF_SOLAR_MODULES
  * HUB_HEIGHT_WINDTURBINE
  * ROTOR_DIAMETER_WINDTURBINE
  * NET_NOMINAL_CAPACITY
  * USEABLE_STORAGE_CAPACITY
  * source: https://gitlab.com/gerbsen/climate-dashboard/-/blob/develop/src/main/webapp/app/entities/models/mastr-unit-for-interval-statistics.model.ts?ref_type=heads
* **Aggregation (aggregateFunction)**:
  * SUM
  * MIN
  * MAX
  * AVG
  * source: https://gitlab.com/gerbsen/climate-dashboard/-/blob/develop/src/main/webapp/app/entities/models/mastr-unit-for-interval-statistics.model.ts?ref_type=heads
* **Einschränkung Jahresspanne:** 2000 - 2024, 2020 - 2024 (Filter auf "date" in Datensatz)
  * Von-Jahr
  * Bis-Jahr
### Diagramm-Visualisierung
* **Diagrammart:**
  * Punktdiagramm 
  * Liniendiagramm

## Debugging
* VSCode --> Ausführen --> Konfiguration hinzufügen
* .vscode/launch.json 
```
{
    "version": "0.2.0",
    "configurations": [
        {
            "type": "node-terminal",
            "request": "launch",
            "name": "Programm starten",
            "command": "npm run start"
        }
    ]
}
```
* Ausführen --> Debugging starten