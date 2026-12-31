# Socio-economic segmentation of neighbourhoods in England and Wales

This visual analytics project compares education, housing tenure, occupation and industry across the 2011 and 2021 censuses. It reconciles changing Middle Layer Super Output Area (MSOA) boundaries before comparing neighbourhoods. The [analysis notebook](data_projection.ipynb) contains the data preparation, plots and interpretation.

## What the segmentation shows

The notebook scales percentage indicators, retains three principal components (about 58% of the variance) and uses K-means to form six groups. The [exported table](census_data_final.csv) contains **7,264 distinct neighbourhood codes**. The names describe patterns in area-level indicators. The source indicators describe neighbourhoods. Age and income in the group names are inferences from those indicators.

| Group label in the export | Neighbourhoods |
| --- | ---: |
| Senior owners | 2,196 |
| High income owners | 1,846 |
| Low income tenants | 1,365 |
| Youth tenants | 658 |
| Professional tenants | 602 |
| Middle income owners | 597 |

## Explore the files

- Open the [notebook](data_projection.ipynb) for the PCA biplot, t-SNE projection and cluster profiles. It also documents how 2011 counts are apportioned when neighbourhood boundaries split or merge.
- Use the [CSV](census_data_final.csv) to filter by local authority, compare year-specific indicators or inspect the cluster assignments and projection coordinates.
- The [Tableau workbook](tableau/census-neighbourhoods.twbx) contains five interactive dashboards, with maps that drill down from region to local authority and neighbourhood.

To rebuild the export, run the notebook from the repository root with the eight source census tables and the MSOA geography lookup under `tables/`. The input cells give the exact filenames. These raw tables need to be supplied separately. The existing export can be analysed directly.
