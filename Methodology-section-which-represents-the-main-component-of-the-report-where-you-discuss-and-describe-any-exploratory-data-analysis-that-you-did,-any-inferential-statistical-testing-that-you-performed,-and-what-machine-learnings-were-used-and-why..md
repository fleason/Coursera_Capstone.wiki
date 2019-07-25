# Overview of the Process
As mentioned earlier, I was going to do the analysis for both Seattle and Portland.  I had downloaded Portland Neighborhood shapefile and State of Oregon liquor licensing files.  But because of time and nuanced differences in the file structures I decided to limit my analysis for Seattle only.
I had created a [task list](https://github.com/fleason/Coursera_Capstone/wiki/Tasks) and from a high level kept to the sequence.  However as I proceeded, I realized that my initial plan for analysis was flawed.  I determined that DBSCAN was the best method to cluster drinking establishments.

`db = DBSCAN(eps=epsilon, min_samples=30, algorithm='ball_tree', metric='haversine').fit(np.radians(coords))`

whereas K-Means was not apropos.  Also after playing around with epsilon (distance) and min_samples, I got to 12 clusters that made sense given my understanding of the neighborhoods.  

Of note, I have created many notebooks where I do some work and then write the results to Cloud Object Storage (COS.)  I then read those files into other notebooks.  So there is not one notebook which runs straight through.  Also, because of fits and starts, some of the relevant notebooks have abandoned, duplicated, or repetitively re-used code that does not flow sequentially from top to bottom.  I have provided links to the code.  And have highlighted key code and results in this discussion.  But I have not completely commented the code itself.  

## Technical Difficulties
Because both Washington and Oregon used ArcGIS as a repository for their neighborhood and liquor licensing files, and becuase IBM has a formal relationship with ESRI, I decided to use ESRI ArcGIS for my Geocoding.  I signed up for a developer account and used the service to geocode King County.  This was a steep learning curve.  And there were account issues that delayed my proceeding with the geocoding for a week or so.  

I also decided to use Geopandas and Geoplot for my data wrangling.  These were able to read the shape files and made maping easy.  However, these tools presented another steep learning curve.

Probably the most frustrating technical issue was getting ArcGIS and Geopandas to load in IBM Watson Studio Notebook.  Whereas the Coursera modules explained how to use `!conda` and `!pip` to load packages, Watson Studio provides custom environments where your modules are automatically loaded at initiation of the runtime.  Even then there was an open source conflict loading geopandas 0.5.1 and fiona 1.8.6 in Watson Studio.  After opening a case with IBM I was able to resolve the conflict by loading geopandas 0.5.1 via the custom environment and then using `!pip` to load fiona 1.8.6.  

```
channels:
- conda-forge
- defaults
# Please add conda packages here
dependencies:
#- fiona=1.8.6
- geopandas=0.5.1
- geoplot=0.3.0
- pysal=1.14.4
- folium=0.7.0
- python=3.6.8
- nodejs=11.14.0
- ipywidgets=7.5.0
# Please add pip packages here
# To add pip packages, please comment out the next line
#- pip:
```

As a result of these environment building issues, I had to figure out how to store results in Cloud Object Storage.  Another learning curve.  

# Process

## Downloading from liquor licensing public records
### [Notebook](https://github.com/fleason/Coursera_Capstone/blob/master/Notebook%20to%20COS.ipynb)

`!wget -O OnPremise.xls https://lcb.wa.gov/sites/default/files/publications/Public_Records/2019/On%20Premise.xls`

Created Pandas Dataframe.  Eliminated unnecessary columns.  Reduced the file to King County only.  And then created a column called "Premises" which concatenated the address fields which will be used for geocoding:

```
WA_KING['Premises'] = WA_KING['Loc Address'].astype(str) + ' , ' +  WA_KING['Loc City'] + ' , ' + WA_KING['Loc St']
WA_KING.head()
```

![King County Drinking Establishments](https://github.com/fleason/Coursera_Capstone/blob/master/WA_KING.PNG)

After re-indexing, create csv and upload to COS.

## Geocoding locations
### [Notebook](https://github.com/fleason/Coursera_Capstone/blob/master/ArcGIS.ipynb)

Download WA_KING.csv and create Dataframe.  Then extract a list of only the Premises addresses and eliminate duplicates (because geocoding costs money.)

```
PremisesList = WA_KING['Premises'].tolist()
PremisesList = list(set(PremisesList))
```

ESRI ArcGIS allows for bulk geocoding.  They recommend about 150 requests at a time.  So the list needs to be broken into chunks of 150.  I created an array of 24 lists:

```
# How many elements each 
# list should have 
n = 150

# using list comprehension 
PremisesListChunk = [PremisesList[i * n:(i + 1) * n] for i in range((len(PremisesList) + n - 1) // n )] 
```

Then by hand I fed each of the 24 lists to ArcGIS.  An initial attempt with the Portland data made me exceed my monthly allocation.  So it took some correspondence with customer service to fix the problem.  I spend about $12 of my own money getting this done.  The ArcGIS returns json so I used json_normalize to convert back to a Dataframe.  After defining my credentials this is the code that called the ArcGIS API:

```
results = batch_geocode(PremisesListChunk[24])
jresult = json_normalize(results)
```

ArcGIS returns 62 columns of stuff.  After eliminating information irrelevant to this analysis I need to concatenate the original query from the list so I can do a merge with the Drinking Establishment dataframe.  

```
PremisesDFChunk = pd.DataFrame(PremisesListChunk[24])
frames = [PremisesDFChunk, jresult]
dfsplitconcat = pd.concat(frames, axis=1)
```

This created 24 dataframes which I then concatenated into one.  

```
WA_Locations = pd.concat([WA_0,WA_1,WA_1,WA_2,WA_3,WA_4,WA_5,WA_6,WA_7,WA_8,WA_9,WA_10,WA_11,WA_12,WA_13,WA_14,WA_15,WA_16,WA_17,WA_18,WA_19,WA_20,WA_21,WA_22,WA_23,WA_24])
```

Next, I needed to merge the geocoded information with the original Drinking Establishment dataframe.  This will restore the duplicates that were eliminated for geocoding.  3834 geocoded locations were merged with 4152 drinking establishments.  (I made the assumption that if a drinking establishment had more than one license at a location both licenses should count.  As a drinker, having more options at a location is a benefit.)

`WA_KING_merge = WA_KING.merge(WA_Locations, left_on='Premises', right_on='0')`

I uploaded the merged file to COS as a csv.

# Reviewing Geocoded Data
## [Notebook](https://github.com/fleason/Coursera_Capstone/blob/master/GeoPandas.ipynb)

You wouldn't expect all the geocoded information form ArcGIS to be accurate.  

![Merged Locations](https://github.com/fleason/Coursera_Capstone/blob/master/Merged.PNG)

First I convert the dataframe to a geodataframe using Geopandas.  This converts the `long` and `lat` columns to location objects.  The `crs` provides the spacial reference to actual locations on earth.   

```
geometry = [Point(xy) for xy in zip(WA_KING_merge["long"],WA_KING_merge["lat"] )]
crs = {'init': 'epsg:2285'} #http://www.spatialreference.org/ref/epsg/2285/
WA_gdf = GeoDataFrame(WA_KING_merge,crs=crs, geometry=geometry)
```

Then I look to see that a `long` and `lat` was assigned to each location.

```
missing_data = WA_gdf.isnull()
for column in missing_data.columns.values.tolist():
    print(column)
    print (missing_data[column].value_counts())
    print("")
```
```
long
False    4152
Name: long, dtype: int64

lat
False    4152
Name: lat, dtype: int64
```

So I'm good there.  Then I did some analysis of the range of `long` and `lat`.  I used the box plot.  It turns out there were some extreme outliers so I eliminated all the entries that were outside the reasonable range of King County.  Here is some sample code:

```
sns.boxplot(x=WA_gdf_1['lat'])
```
![Boxplot](https://github.com/fleason/Coursera_Capstone/blob/master/boxplot.PNG)

```
WA_gdf_1 = WA_gdf_1.drop(WA_gdf_1[(WA_gdf_1['lat'] >= 48.0) | (WA_gdf_1['lat'] <= 47.0) | (WA_gdf_1['long'] >= -121.6)].index)
```

And then eliminate any entry that ArcGIS did not flag as "King County."

```
WA_gdf_1 = WA_gdf.drop(WA_gdf[(WA_gdf['attributes.Subregion'] != 'King County')].index)
```

Finally I wanted to save my geodataframe to COS.  I needed to save it as JSON file.  GeoJSON retains the geocoded object.

```
WA_gdf_1.to_file("WA_gdf_1.geojson", driver="GeoJSON")
```

# GeoPlot and Clustering
## [Notebook](https://github.com/fleason/Coursera_Capstone/blob/master/GeoPandas%20with%20ArcGIS.ipynb)

Now that the Drinking Establishment information is cleaned up, it's time to see what we're working with.  First I need to download the neighborhoods file from King County.  I used the ArcGIS API.  It turns out that this was kept in ESRIJSON driver which is supported by fiona 1.8.6.  Geopandas loads 1.8.4 by default.  So I had to install fiona via `!pip` after the environment was built.  Here is the download:

```
url = "https://gisdata.kingcounty.gov/arcgis/rest/services/OpenDataPortal/transportation___base/MapServer/384/query?where=1%3D1&outFields=*&outSR=4326&f=json"
data = requests.get(url)
b = bytes(data.content)
with fiona.BytesCollection(b) as f:
    crs = f.crs
    df_SEA = geopandas.GeoDataFrame.from_features(f, crs=crs)
    print(df_SEA.head())
```

```
       NEIGHBORHOOD_NAME  NEIGH_NUM  OBJECTID    SHAPE_Area  SHAPE_Length  \
0    University District         37         1  4.948493e+07  40436.205860   
1            Wallingford         38         2  4.210762e+07  32080.778300   
2               Interbay        101         3  3.372042e+07  59930.630161   
3  West Campus - Fed Way        227         4  6.639272e+07  36341.429112   
4         Berkshire Glen        245         5  7.048653e+06  10597.297569   

                                            geometry  
0  POLYGON ((-122.3189590288485 47.67250069638226...  
1  POLYGON ((-122.346114180476 47.66505276831814,...  
2  POLYGON ((-122.397942744914 47.66481700558359,...  
3  POLYGON ((-122.348030734308 47.3151893486264, ...  
4  POLYGON ((-122.1764963769378 47.32992973688438...  
```

Here I created a scatter plot of all the locations and the neighborhoods:

```
fig = plt.figure(figsize=(60,36))
plt.rcParams['figure.figsize'] = (60,36)
ax1 = plt.subplot(121, projection=gcrs.AlbersEqualArea(central_latitude=47.5, central_longitude=-122.1))
geoplot.polyplot(df_SEA, ax=ax1, projection=gcrs.AlbersEqualArea())
geoplot.pointplot(WA_gdf_1, projection=gcrs.AlbersEqualArea(),
               edgecolor='white', linewidth=0.5, zorder=10,
               ax=ax1)
plt.title("Drinking Establishments in King County")
plt.savefig("King_County_Dist.png", bbox_inches='tight', pad_inches=0)
```

![Distribution](https://github.com/fleason/Coursera_Capstone/blob/master/King_County_Dist.png)

Some initial observations:

* Not all the drinking establishments are located in defined Neighborhoods.  So the King County Neighborhood file is not comprehensive of the entire geography.
* Only a few neighborhoods or locations have a significant number of drinking establishments within walking distance.  

