# Flock camera locations


The Washington Post mapped locations of Flock Safety license-plate cameras in the United States, which is the data behind [We mapped all the Flock cameras across America. See the ones near you.
](https://wapo.st/4B6RPY4https://wapo.st/4B6RPY4).

The police jurisdiction boundaries are in a separate repository, [wapo-law-enforcment-jurisdictions](https://www.github.com/washingtonpost/data-law-enforcement-jurisdictions). Every camera here carries the FBI agency code (`ori`) of the jurisdiction it sits in, so you can join the two. Just because a camera sits in a jurisdiction doesn't mean it is operated by that municipality or police department; many cameras are operated by private organizations and businesses.

# How we did it

Flock Safety doesn’t publish a full list of where its cameras are, so The Post built one from three sources. 

The largest came from cybersecurity researcher Joshua Michael, who found that Flock’s website exposed a key that let anyone pull data from the company’s internal mapping system. We narrowed the data to license-plate-reading cameras marked as “in service” from March 2024 to December 2025, giving us about 121,000 cameras. 

A second source was data obtained by an unauthorized user, who in an online forum published files showing the locations of more than 24,000 cameras that read nearly 220,000 license plates over one month in the summer of 2024.

The third source was OpenStreetMap, a free map built by volunteers, where crowdsourced websites like DeFlock Maps direct people to report cameras they spot. When the Post accessed the data In September 2026, OpenStreetMap listed about 110,000 cameras made by Flock.

Many camera locations appeared in more than one of these sources. We counted any records within about 50 feet of each other as one camera. That left about 168,000 possible camera locations. 

# How we checked them

To verify that a camera was really there, we pulled four Google Street View images of each location. Using Google’s Gemini 3.6 Flash AI model via Vertex AI Batch Predictions, we checked each for a Flock camera, verifying cameras at about 59,000 locations. One limitation of this approach is that it can significantly undercount cameras: Street View images can be years old, so a camera that is there today may not appear in them.

To test the AI’s results, we checked 1,000 randomly selected Street View images by hand and reexamined cases where our initial review disagreed with the AI. We determined that the AI was correct in 984 of the 1,000 images overall. Based on that sample, we estimate that its accuracy across the images we analyzed was between 97 percent and 99.1 percent, with 99 percent confidence. The AI missed 14 of the 94 images in which we identified a camera, while incorrectly identifying a camera in two images where we found none.

Finally, we narrowed down our list of 168,000 cameras to 130,000 that were either confirmed in Street View, appeared in multiple datasets, or came from Flock’s own map or the leaked data. For all parts of our analysis, we left out about 38,000 cameras that appear only on OpenStreetMap. Those points remain in our dataset and interactive map, but are clearly marked.

**READ MORE ABOUT OUR METHODOLOGY [HERE](https://www.washingtonpost.com/technology/2026/12/22/how-we-measured-scope-impact-flock-cameras/)**

## What's here

```
README.md
LICENSE-cameras        ODbL 1.0 (data/cameras/, because it contains OpenStreetMap data)
LICENSE-data           CC BY 4.0 (everything else)
data/
  cameras/
    flock_cameras.csv                  every mapped camera, national (168,164 rows, 17 MB)
  agencies.csv                         agency info mapped to ori codes
```

## Cameras: `data/cameras/flock_cameras.csv` 
One row per camera location. A "camera" is a spot where one or more sources place a Flock camera.

Records from different sources within a short distance of each other were merged into one location.

| column | meaning |
|---|---|
| `camera_id` | stable ID for the merged location. The prefix only says which source the ID came from first. |
| `latitude`, `longitude` | degrees (NAD83, which matches WGS84 to within about a meter), rounded to 6 decimals. |
| `state` | two-letter state. |
| `county_geoid` | 5-digit Census county code (2026 TIGER/Line boundaries). |
| `place_geoid` | 7-digit Census code of the incorporated city, town or village (2026 TIGER/Line boundaries), blank if outside one. |
| `ori` | FBI agency code of the jurisdiction the camera sits in. This is where the camera *is*, not who owns it. Names are in `data/agencies.csv`. |
| `source_tier` | `a_confirmed`: seen in street-level imagery. `b_arcgis_or_leak`: in Flock's ArcGIS export and/or the leaked camera list, not visually confirmed. `c_osm_only`: only in OpenStreetMap, not visually confirmed, was not used in our analysis. |
| `visually_confirmed` | TRUE if a camera was seen at this spot in street-level imagery (tier a). FALSE means not yet confirmed, not that there is no camera. |
| `in_analysis` | TRUE for the 129,772 locations (tiers a and b) used in our analysis. The 38,392 OpenStreetMap-only locations are on our map but were left out of the analysis because no other source or imagery backs them up yet. |
| `in_arcgis`, `in_osm`, `in_leak` | which sources contain this location. |
| `jurisdiction_check` | TRUE (7,428 locations) means check the assigned agency (`ori`) before naming it. The camera is inside a city, town or township for which we found no local police department, so the land went by default to the county sheriff (or, in about 150 cases, the state police). That is often correct, but another department may cover the area. FALSE (160,736): no concern flagged. This says nothing about whether the camera or its coordinates are right. |

## Agencies: `data/agencies.csv`

One row per jurisdiction: `ori`, `agency_name`, `state`, `role` (`municipal`, `sheriff`,
`county_police`, `tribal`, `state_police`), and `operated_by_ori` / `operated_by_name` (the agency
that actually patrols, which differs for contract cities). The full lookup, Census crosswalk and
boundaries are in the [jurisdictions repository](https://www.github.com/washingtonpost/data-law-enforcement-jurisdictions).

## Sourcing

- **Flock ArcGIS export**: [flocksurveillance.org](https://flocksurveillance.org/)
- **Leaked Flock camera list**: Only an `in_leak` flag
- **OpenStreetMap** ALPR nodes (`surveillance:type=ALPR`). © OpenStreetMap contributors, under the [Open Database License](https://opendatacommons.org/licenses/odbl/).
- **Street-level imagery** was used only to confirm cameras. No imagery or image IDs are included.
- **U.S. Census Bureau**: 2020 P.L. 94-171 counts
- **Jacob Kaplan**, Uniform Crime Reporting Program Data (openICPSR), for 9-character ORIs.

## Licenses

- `data/cameras`: ODbL 1.0, because it contains and is partly derived from OpenStreetMap. Credit "© OpenStreetMap contributors" .
- Everything else: CC BY 4.0. FBI data is public domain;

## Caveats

- The camera list is not exhaustive and is a snapshot in time: a list of locations occupied by cameras in the past three years. More than 300 communities have now canceled their Flock contracts — most in the second half of 2026, according to data tracked by the Institute of Justice. Some cameras in our dataset may have since been removed or moved to another location.
- `ori` says whose land a camera is on, not who leases or operates it. Many cameras are owned by businesses, homeowners' associations or neighboring agencies.
- OpenStreetMap-only locations include more than 38,000 cameras added by volunteers as of September 2026. We have published them in this dataset and marked them as unconfirmed. We did not use these locations in our analysis.

## Contact 
Please reach out to [Andrew Ba Tran](mailto:andrew.tran@washpost.com) with any questions about the data, feedback, updated information or corrections. Before you do, take a moment to review the [Code of Conduct](CODE_OF_CONDUCT.MD)


