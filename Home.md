## General Information:
### Data Sources:

The metric information is from the [IRIS MUSTANG metric service](https://service.iris.edu/mustang/metrics/1).  
The station data is from the [IRIS FDNSWS service](https://service.iris.edu/fdsnws/station/1/).  
The measurements information is from the [IRIS MUSTANG measurements service](https://service.iris.edu/mustang/measurements/1).  

### Form: [More about form](https://github.com/pnsn/mustangular/wiki/Form)

### Map: [More about map](https://github.com/pnsn/mustangular/wiki/Map)

***

### URL Parameters:
The form and map view data can be altered with the url. Accepted URL parameters for selecting data are:
Comma separated lists and wild cards (* and ?) are allowed.

[More about accepted parameters](https://service.iris.edu/mustang/measurements/1)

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
    view = maximum | minimum | average | 5th_percentile | 95th_percentile (string) : sets the display value for the station, defaults to average
    coloring = string : sets the display colors
    channels = string : comma separated list of channel priorities
