# RadarPort

Explore a decade of ship traffic across **15 ports and chokepoints**. RadarPort uses Sentinel-1 satellite radar to detect vessels, compare anchorages across dates and show where ships gathered during major disruptions.

**[Open the map](https://radarport.maritime-sar.workers.dev/)** · **[Take the 25-second Singapore tour](https://radarport.maritime-sar.workers.dev/?view=sg-peak&twin=1&tour=1)** · [Download the recording](https://raw.githubusercontent.com/noelEOS/RadarPort/main/assets/singapore-tour.mp4)

[![Short preview of the Singapore 3D twin moving from the container terminal to vessel positions and the historical chart](assets/singapore-preview.webp)](https://radarport.maritime-sar.workers.dev/?view=sg-peak&twin=1&tour=1)

*Singapore Strait, July 6, 2020. One radar pass picked up 380 vessels in the East Johor anchorage areas. The preview above is sped up.*

## What can you see in the 3D twin?

| View | Try it |
| --- | --- |
| **Harbor** | Orbit the [Pasir Panjang terminal](assets/singapore.jpg). The cranes and terminal activity illustrate how a port works. |
| **Fleet** | Select a group of detections, turn on **SAR image** and choose a vessel. Compare its position with the bright return on the radar image. |
| **History** | Pick a point on the chart to see the detections from that satellite pass. |

The radar provides positions and length estimates. The 3D hulls and headings are illustrative. A detection alone cannot identify a ship or establish why it was there.

[![Suez fleet view with individual vessel length estimates over the original radar image](assets/fleet.jpg)](https://radarport.maritime-sar.workers.dev/?view=suez-ever-given&twin=1)

## How did the Ever Given backlog change?

[Open the Gulf of Suez](https://radarport.maritime-sar.workers.dev/?view=suez-ever-given) and select **Trend**. Find the March 2021 spike, then step through the surrounding passes. Between March 19 and March 31, the count rose from 58 to 183. Twelve days later, it was down to 70.

| Sentinel-1 pass in 2021 | Mar 13 | Mar 19 | Mar 25 | Mar 31 | Apr 6 | Apr 12 |
| --- | ---: | ---: | ---: | ---: | ---: | ---: |
| Gulf of Suez detections | 67 | 58 | 127 | **183** | 108 | 70 |

[![RadarPort comparison slider over the Gulf of Suez, with the line of detections extending southeast from the canal](assets/suez.jpg)](https://radarport.maritime-sar.workers.dev/?view=suez-ever-given&compare=1)

*The [swipe comparison](https://radarport.maritime-sar.workers.dev/?view=suez-ever-given&compare=1) uses November 25, 2019 as a reference for March 31, 2021. The table shows six consecutive passes around the disruption.*

## How closely do the counts track a reported queue?

At [Los Angeles and Long Beach](https://radarport.maritime-sar.workers.dev/?view=la-peak), open **Verified → LA / Long Beach**. RadarPort compares vessel detections within 40 nautical miles with the Marine Exchange’s reported waiting ships.

[![RadarPort validation panel comparing radar counts with reported waiting ships across 16 matched observations](assets/los-angeles.jpg)](assets/los-angeles.jpg)

The two counts rose and fell together across **16 matched passes** in 2020–2022 (Pearson’s *r* ≈ 0.97). The fitted line has an intercept of about 35 vessels. Radar also picks up berthed ships and other vessel types, so the number of detections is not a direct count of waiting container ships.

For a different check, choose **Savannah** or **Galveston** in the same panel to compare detections with NOAA Automatic Identification System (AIS) records.

## About this repository

This public showcase contains documentation, screenshots and a recording of the hosted application. The application source code and model weights are not included.

Imagery and map credits include Copernicus Sentinel-1, [OpenStreetMap contributors](https://www.openstreetmap.org/copyright) and [CARTO](https://carto.com/about-carto/). See the interactive views for additional layer credits.

[Noel Ivan Ulloa](https://github.com/noelEOS) · [Suggest a port or report a problem](https://github.com/noelEOS/RadarPort/issues)
