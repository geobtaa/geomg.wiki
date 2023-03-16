## About

**What is it?**

: [GEOMG](https://github.com/geobtaa/geomg) is a custom tool that functions as a backend metadata editor and manager for the GeoBlacklight application. 

**Who uses it?**

: BTAA-GIN [Operations technical staff](https://sites.google.com/umn.edu/btaa-gdp/about/community#h.gtto9fewuh3z) at the University of Minnesota

**Who developed it?**

: The BTAA Geoportal Lead Developer, Eric Larson, created GEOMG, with direction from the BTAA-GIN. It is based upon the [Kithe framework.](https://github.com/sciencehistory/kithe)

**Can other GeoBlacklight projects adopt it?**

We are currently working on offering this tool as a plugin for GeoBlacklight.

In the meantime, this presentation describes the motivation for building the tool and a few screencasts showing how it works:

<iframe src="https://docs.google.com/presentation/d/e/2PACX-1vQAlzzbZxoS__W9ZoLQ1A3GbiwEE9lkvPzTw_VLrlY_7dkPrc8k5ApappPv35-1IjyIM1--Rh0UO28j/embed?start=false&loop=false&delayms=3000" frameborder="0" width="400" height="400" allowfullscreen="true" mozallowfullscreen="true" webkitallowfullscreen="true"></iframe>

----------------------

## Layout


### Dashboard (Home page)

The Dashboard shows a list of all records in the index. These can be selected or filtered. The search functionality mimics the GeoBlacklight interface:

* a search bar at the top for text searches
* a list of facets on the left to filter records
* a Date Range filter above the facets to select items by Date Created (when they were first added to GEOMG).

![](images/geomg-dashboard.png)


----------
### Form view

This page is where new records can be manually created and existing records can be edited.

![](images/formView.png)

!!! tip
	Click on the button "View in Geoportal" to open a new tab with the record in the Geoportal. Note: the record is still viewable in the Geoportal via this button, even if it is a Draft or Unpublished.

------------
### Notifications

Notifications is where the exported files can be found.

![](images/notifications.png)

------------
### Admin Tools

The Admin Tools is a dropdown menu item that contains links to the various actions.

![](images/adminTools.png)