
# Deglaciation in the Venedigergruppe 

![Project overview image](../assets/images/Venedigergruppe.png)

## Overview

Using Google Earth Engine's Landsat imagery, we compared Normalized Difference Snow Indecies (NDSI) from 1985 - 2025 as well as created a supervised Random Forest hard classification for glacier and non-glacier surfaces to find the total area of glacial land cover lost over the time period in two locations: Glacier National Park in Montana USA, and a portion of the Venedigergruppe glacial range in the Austrian Alps. 

**Study Area:** Venedigergruppe; Tirol, Salzburg, und Süd Tirol  
**Duration:** Summer Months, 1985-2025 
**Role:** Eastern Alpine Glacier Lead 
**Status:** Completed 

---

## Methods & Tools

**Data Sources**

- Gletschermonitor from | [alpenvereinösterreich][def1] |for ground validation and 1969 glacial outline
- Landsat (5 & 8, collections 2, level 2, tier 1) Surface Relectance images from Google Earth Engine 

[def1]: https://www.alpenverein.at/gletschermonitor/gletscher/Venediger-K/

**Processing Steps**

1. Data Collection - summer months of 1985-2025 with less than 10% cloud cover and contiguous glaciar over 0.1 km^2. Mask it to the study area.
2. Random Forest Classification - using the NDSI along with bands 1-4 in Landsat5/7 and bands 2-5 in Landsat8 in the training image to reduce cloud confusion. Create glacier and non-glacier points, merge the training data, partition training into testing (80% training, 20% testing), then train the classifier using the training set. 
3. Check the validity using a Confusion Matrix, Overall Accuracy, Users Accuracy, and Producers Accuracy 
4. calculate resulting glacial area from the model for each year and calculate loss
5. Map it using GEE and ArcGIS

**Tools Used**

| Tool | Purpose |
|------|---------|
| Random Forest Hard Classification | to create a train a pixel recognition tool that would indicate glacial vs non-glacial pixels from our remote sensed data |
| Random Forest Accuracy Assessment  | Confusion Matrix, Overall Accuracy, Users Accuracy, and Producers Accuracy to assess the validity of our model |

---
## Key Findings

- Average yearly rate of deglaciation was found to be around 0.156 km^2 from 1985-2025
- Overall Random Forest Accuracy was between 94-100%
- While 23.1 km^2 were lost during this time frame, 21.1 km^2 was also gained mostly on southern facing slopes while the northern slopes faced the most glacial loss

---
## Map

Glacial Change in Venedigergruppe from 1985-2025
![Processing Steps](../assets/images/85-25Change.png)

---

## Links

[View Story Map](https://storymaps.arcgis.com/stories/0b2e34eb99c54cd4aa70b94950aa87e2){ .md-button }
[View GEE Code](https://code.earthengine.google.com/faa8839d20d0906685389b9b8ec14647){ .md-button }
