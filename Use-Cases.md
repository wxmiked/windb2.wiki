# Ideal Use Cases

## Wind resource assessment
 * Storing many years of WRF winds at various heights over a wind farm or region. WinDB2 includes the ability to interpolate WRF wind fields to arbitrary heights.
 * Storing many years of WRF wind data in a single database, with the ability to write simple SQL queries for analysis that can span years of data.
 * Ability to store various types observational data to easily create validation time series.
 * Easily perform quality control on years of WRF runs to identify gaps in the data.

## Remote supercomputer, remote or local database
 * Often your WRF data exists remotely but you want to analyze it locally. By running a simple Python script where your WRF data resides, you can easily populate your PostgreSQL/WinDB2 database anywhere on the Internet.
 * You can even set up an Amazon Web Services database instance if you don't want to run your own local PostgreSQL server or deal with the networking hassles.
 * If your colleagues want their own local copy of the data, you can easily upload to their WinDB2 also.

## Long-term archival
 * Often you only care about a small subset of the WRF output. WinDB2 allows you to specify a masked area via a Shapefile and only stores your data at locations you care about the most (e.g. a wind farm, field site, observation locations, over water/land, etc...).
 * You can keep years of WRF data online with only GBs of storage by storing only the heights and locations you care about the most. SailTactics.com been keeping daily, 1000 m and 200 m resolution WRF forecasts for San Francisco Bay online since January 2014 (2.5 years) with only 60 GB of storage.