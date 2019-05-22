1. For each Seattle and Portland, download liquor license database.
1. Limit to King and Multnomah counties, respectively.
1. For each Seattle and Portland, download shapefile with neighborhood information.
1. Identify centroid for each neighborhood.
1. Geocode lat long for each drinking establishment.
1. With a starting point of each geographical centroid, optimize the distance to the most drinking establishments.  K-Means
1. Verify that the clustered centroid is still within the neighborhood boundaries. If it is not, then the clustering had drawn the centroid outside the neighborhood boundary and that neighborhood would not be considered a good place to live.
1. The surviving neighborhoods can then be rank ordered based on some measure that comes from the tool.  
1. Alternatively, we can use the DBSCAN method on each city. Let the clusters form unguided. And then map those centroids to the respective neighborhoods.  This will identify top neighborhoods within each city.  