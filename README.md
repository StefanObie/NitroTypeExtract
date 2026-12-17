# Nitro Type Race Logs Extraction

> **This project has been replaced (December 2026).** The live dashboard is at **<https://tik.stickholzer.co.za>** and updates itself. A browser script now collects the races through Nitro Type's own race log API, SQLite stores them, and Plotly draws the charts.
>
> The UiPath robot, CSV and Power BI report below are kept as they were and are no longer updated. How the API works is in [issue #3](https://github.com/StefanObie/NitroTypeExtract/issues/3).


```
Exporting race logs is only for gold members!
```

![Image showing the Export this log as CSV button](img/exportcsv.png)

The "Export this log as CSV" feature is blocked. 

## Extraction: UiPath
UiPath extract the data from all the pages and store it in [RaceLogs.csv](RaceLogs.csv). Only the race logs of the last 30 days are stored on Nitro Type, but older race logs can be stored in the CSV file. The race logs can be found on the [history](https://www.nitrotype.com/racelog/racelog) page. Duplicate logs are not saved in the csv file. 

## Presentation: Power BI
The [link](https://app.powerbi.com/links/DaLjYbphEZ?ctid=1bedeeba-8b6d-4e9b-b4a4-18bca8bcee90&pbi_source=linkShare) to the Power BI dashboard is only accessible with the company creditentials.

<!-- ![Power BI Dashboard](img/image.png) \
*Figure: Power BI Dashboard.* -->

![Power BI Dashboard - Page 1](img/image-1.png) \
*Figure: Power BI Dashboard - Page 1.*

![Power BI Dashboard - Page 2](img/image-2.png) \
*Figure: Power BI Dashboard - Page 2.*

## Presentation: Excel
The data is imported into Excel. The data is transformed, which include the removal of unwanted units and formatting of the date and time. Similar data transformation was used to import the data from the csv file to Power BI. The Excel presentation was replaced by the Power BI presentations, which looks significantly better.

<!-- ### Histogram
![Histogram](img/histogram.png)

### Scatterplot with a Trendline
![Scatterplot with a Trendline](img/scatter.png)

### Daily Speed Average with a Trendline
![Daily Speed Average with a Trendline](img/avgtrend.png) -->