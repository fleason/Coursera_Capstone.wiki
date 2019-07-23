1. Download Seattle liquor license database.
1. Limit to King county.
1. Download Seattle shapefile with neighborhood information.
1. Save in Cloud Object Storage.
1. Geocode lat long for each drinking establishment.
* Sign up for paid queries.
* Split df into chunks of 150.
* Re-index
* Eliminate duplicates
* Extract a list of addresses to be passed to ArcGIS
* Run in succession
* Restore duplicates
* Merge results back into df fragments
* Save all fields
* Rejoin fragments
* Reduce Columns
* Convert to geopandas with point description. 
* Save in Cloud Object Storage
1. Use DBSCAN to cluster drinking establishments. 
* Play around with minimum number and distance to come up with a reasonable shortlist of drinking centers.
* Determine the centroid of the drinking centers.
* Determine the neighborhood of the centroid of the largest cluster from DBSCAN.    