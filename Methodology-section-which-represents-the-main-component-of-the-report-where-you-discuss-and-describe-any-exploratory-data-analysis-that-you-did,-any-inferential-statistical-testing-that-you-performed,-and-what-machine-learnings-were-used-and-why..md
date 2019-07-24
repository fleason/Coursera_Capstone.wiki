# Overview of the Process
As mentioned earlier, I was going to do the analysis for both Seattle and Portland.  I had downloaded Portland Neighborhood shapefile and State of Oregon liquor licensing files.  But because of time and nuanced differences in the file structures I decided to limit my analysis for Seattle only.
I had created a [task list](https://github.com/fleason/Coursera_Capstone/wiki/Tasks) and from a high level kept to the sequence.  However as I proceeded, I realized that my initial plan for analysis was flawed.  I determined that DBSCAN was the best method to cluster drinking establishments.

`db = DBSCAN(eps=epsilon, min_samples=30, algorithm='ball_tree', metric='haversine').fit(np.radians(coords))`

whereas K-Means was not apropos.  Also after playing around with epsilon (distance) and min_samples, I got to 12 clusters that made sense given my understanding of the neighborhoods.  