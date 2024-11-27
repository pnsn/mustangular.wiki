## General Information:
### Data Sources:

The metric information is from the [EarthScope MUSTANG metric service](https://service.earthscope.org/mustang/metrics/1).  
The station data is from the [EarthScope FDNSWS service](https://service.earthscope.org/fdsnws/station/1/).  
The measurements information is from the [EarthScope MUSTANG measurements service](https://service.earthscope.org/mustang/measurements/1).  

### Form: [Using the form](https://github.com/pnsn/mustangular/wiki/Form)

### Map: [Using the map](https://github.com/pnsn/mustangular/wiki/Map)

***

### URL Parameters:
The form and map view data can be altered with the url. Accepted URL parameters for selecting data are:
Comma separated lists and wild cards (* and ?) are allowed.

[More about accepted parameters](https://service.earthscope.org/mustang/measurements/1)

    net = networks
    sta = stations
    loc = locations
    cha = channels
    qua = quality
    metric = metrics

The map view can be altered and shared using URL parameters. Accepted URL parameters for changing the views are:

    binmax = # (float) : sets maximum binning value, defaults to 95th percentile
    binmin = # (float) : sets minimum binning value, defaults to 5th percentile
    bincount = # (int) : sets number of bins, defaults to 3
    displayValue = maximum | minimum | average | 5th_percentile | 95th_percentile (string) : sets the value calculated for each channel across the time span, defaults to average
    colocatedType = channel | aggregate: determines whether to use the channel priority or aggregate calculation to display a value for the station, defaults to channel
    aggregateValue = Minimum | Maximum | Most_Extreme: Display value for a station if colocatedType = aggregate, defaults to Minimum
    coloring = string : sets the display colors, defaults to red_to_green
    invert = boolean : if true, swaps the ends of the color scale, defaults to false
    channels = string : comma separated list of channel priorities, if colocatedType = channel
    absValue = boolean : if true, calculations will use the absolute value of measurement value

