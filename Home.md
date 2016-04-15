**Welcome to the issuemap wiki!**

_First Git-based installation 15-4-16_
_v0.4.2:_
* Implements Jonathan's 'Other' menu item - selects everything not included in the previous categories
+ More parameters: baselayer.
+ Fixed non-operating menu on Android devices.

_Pending:_
* Legend box should go in front of map attribution string on narrower map
* 'Stale' definition stil not dealing correctly with Issues without threads
* Improve the parameter documentation, more examples
* Add a log of the URLs used to invoke the map (for subsequent research/stats)
* Implement Jonathan's 'don't show menu items without tag hits'
* Consider implementing Jonathan's colour parameter option

* Add a feature to enable direct access to the map from within Cyclescape:
 * - a Cyclescape group optionally has associated Issue Map configuration
 * - a link or meno item is available to the cyclescape user open the map of the group he is in 

* Add more colours to the colourtable
* Provide GPX download
* start using http://leaflet-extras.github.io/leaflet-providers for map urls
* Wait for all the scripts to load before starting the program
* When a borough is selected scroll and zoom map to its location
* Report error when admin boundaries aren't available
* Should have permalinks that record the menu selections.
* Disable scroll wheel zoom?
* Stop clicks and touches passing through the overlaid boxes (half-fixed by disabling double-click zoom)
