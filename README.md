# My CLMT5405 Final Project

# North Atlantic Hurricane Activity Since 1970: Trends in Frequency, Intensity, and Seasonality

## Group Members

- Chenyu Liu
- Kuan Wei

## Research Question

How has North Atlantic hurricane activity changed since 1970 in terms of storm frequency, wind intensity, and seasonal timing?

## Hypothesis

North Atlantic hurricane activity has varied significantly from year to year since 1970, with some years showing much higher activity than the long-term average. I expect that unusually active years will stand out clearly when comparing annual storm counts, maximum wind speed, and daily hurricane-season activity. I also expect the seasonal pattern of activity to peak during the main Atlantic hurricane season.

## Dataset

This project will use the NOAA International Best Track Archive for Climate Stewardship (IBTrACS), Version 4.01. IBTrACS provides location and intensity records for global tropical cyclones, including storm ID, storm name, season, basin, time, latitude, longitude, maximum sustained wind speed, and minimum central pressure. For this project, I will focus on North Atlantic storms from 1970 onward.

Dataset page: [NOAA IBTrACS Dataset Page](https://www.ncei.noaa.gov/products/international-best-track-archive)

Direct CSV access: https://www.ncei.noaa.gov/data/international-best-track-archive-for-climate-stewardship-ibtracs/v04r00/access/csv/ibtracs.ALL.list.v04r00.csv

## Planned Analysis

This project will use Pandas to load the IBTrACS CSV file directly from the NOAA data URL, clean key columns such as time, basin, wind speed, pressure, latitude, and longitude, and filter the dataset to North Atlantic storms from 1970 onward. The analysis will group and aggregate the data by year, storm ID, and day of year to examine changes in storm frequency, maximum wind intensity, and seasonal activity patterns. The final notebook will include clear visualizations such as annual storm counts, yearly maximum wind speed, hurricane-season climatology, annual activity anomalies, and selected storm-track plots for active seasons such as 2005 or 2020.