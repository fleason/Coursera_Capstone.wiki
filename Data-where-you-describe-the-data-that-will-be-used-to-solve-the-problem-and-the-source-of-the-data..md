For the purposes of this study, Foresquare is not specific enough.  For example, there is a Starbucks next to me where they also serve craft beer and wine. Or a Whole Foods will have a beer or wine tasting bar.  I will get the information about locations from the respective state agencies:
1. [Washington State Liquor and Cannabis Board](https://lcb.wa.gov/)

![WAOnPrem](https://github.com/fleason/Coursera_Capstone/blob/master/WAOnPrem.PNG)

2. [Oregon Liquor Control Commission](https://www.oregon.gov/olcc/pages/index.aspx)

![ORLicenses](https://github.com/fleason/Coursera_Capstone/blob/master/OLCCLicenses.PNG)

It turns out both states have a downloadable excel file indicating the license holders.  Both these files have addresses but do not have latitude longitude.  I will need to convert that information.

Luckily, both states also provide neighborhood information as well. Seattle provides latitude longitude.  
![SeattleNeighborhoods](https://github.com/fleason/Coursera_Capstone/blob/master/SeattleNeighborhoods.PNG)

But Portland provides LAMBERT CONIC CONFORMAL which will need to be converted.  

![PortlandRegions](https://github.com/fleason/Coursera_Capstone/blob/master/PortlandRegions.PNG)

If I were generating an API similar to traditional Walk Score apps, I would be able to provide the model with the latitude longitude of a specific apartment building and generate a Drunk score.  But instead, I will use the location data of the center of the neighborhoods in order to come up with a neighborhood score.  

I will also need to make an assumption what is a drunken stumble distance. I will use a half mile for my initial analysis but may change that based on the results. 