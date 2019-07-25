# Results section where you discuss the results.

I currently live in the Central Business District just a 16 minute walk from CenturyLink Plaza.  I don't have a car so I walk everywhere or take a bus or light rail as needed.  I am not surprised that Downtown Seattle won the best neighborhood contest.  I am surprised by the margin.  Seven times bigger than the next largest cluster.  Thanks to Amazon, growth in Seattle has been aggressive.  New high rise apartments being built all the time.  And as I mentioned in my introduction, high tech workers are a thirsty bunch.

Among my drinking friends, downtown is not their favorite place to hang out.  They prefer more divey bars.  So neighborhoods like Fremont, Greenwood, Ballard, or Georgetown are better for them.  I noticed on the Washington State Liquor database, the year the license was opened is one of the data fields.  It may be interesting to redo the analysis but give older establishments a heavier weighting.  

Also, some people prefer wine.  The Washington database specifies where wineries with tasting rooms are located.  Filtering for wine may give greater weight to Woodenville where several wineries are clustered.  

The initial goal of this exercise was to find the best neighborhood for drinkers.  If I were to expand the scope to create an app that would calculate the "drunk score" for any location a different methodology would be necessary.  Given a point, you would simply calculate the number of drinking establishments within a certain distance.  Whereas DBSCAN used Machine Learning to cluster locations.  If I were developing that app, I would normalize the data so CenturyLink Plaza was 100.  

Also, there is a ton of valuable information in the ESRI databases.  Probably ratings, cost ranges, cuisines, etc. The geocoding even showed what neighborhood the location was in. I saved all that information in COS so if I wanted to expand on this study, I could.  