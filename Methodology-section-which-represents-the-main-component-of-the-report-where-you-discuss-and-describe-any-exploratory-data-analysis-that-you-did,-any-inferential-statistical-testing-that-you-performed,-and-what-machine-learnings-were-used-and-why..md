# Overview of the Process
As mentioned earlier, I was going to do the analysis for both Seattle and Portland.  I had downloaded Portland Neighborhood shapefile and State of Oregon liquor licensing files.  But because of time and nuanced differences in the file structures I decided to limit my analysis for Seattle only.
I had created a [task list](https://github.com/fleason/Coursera_Capstone/wiki/Tasks) and from a high level kept to the sequence.  However as I proceeded, I realized that my initial plan for analysis was flawed.  I determined that DBSCAN was the best method to cluster drinking establishments.

`db = DBSCAN(eps=epsilon, min_samples=30, algorithm='ball_tree', metric='haversine').fit(np.radians(coords))`

whereas K-Means was not apropos.  Also after playing around with epsilon (distance) and min_samples, I got to 12 clusters that made sense given my understanding of the neighborhoods.  

## Technical Difficulties
Because both Washington and Oregon used ArcGIS as a repository for their neighborhood and liquor licensing files, and becuase IBM has a formal relationship with ESRI, I decided to use ESRI ArcGIS for my Geocoding.  I signed up for a developer account and used the service to geocode King County.  This was a steep learning curve.  And there were account issues that delayed my proceeding with the geocoding for a week or so.  

I also decided to use Geopandas and Geoplot for my data wrangling.  These were able to read the shape files and made maping easy.  However, these tools presented another steep learning curve.

Probably the most frustrating technical issue was getting ArcGIS and Geopandas to load in IBM Watson Studio Notebook.  Whereas the Coursera modules explained how to use `!conda` and `!pip` to load packages, Watson Studio provides custom environments where your modules are automatically loaded at initiation of the runtime.  Even then there was an open source conflict loading geopandas 0.5.1 and fiona 1.8.6 in Watson Studio.  After opening a case with IBM I was able to resolve the conflict by loading geopandas 0.5.1 via the custom environment and then using `!pip` to load fiona 1.8.6.  

> `channels: `
>
> `- conda-forge`
>
> `- defaults `
>
> `# Please add conda packages here `
>
> `dependencies: `
>
> `#- fiona=1.8.6`
>
> `- geopandas=0.5.1`
>
> `- geoplot=0.3.0 `
>
> `- pysal=1.14.4 `
>
> `- folium=0.7.0 `
>
> `- python=3.6.8 `
>
> `- nodejs=11.14.0`
>
> `- ipywidgets=7.5.0`
>
> `# Please add pip packages here `
>
> `# To add pip packages, please comment out the next line `
>
> `#- pip:`

As a result of these environment building issues, I had to figure out how to store results in Cloud Object Storage.  Another learning curve.



