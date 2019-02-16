Welcome to the PVDiagnose wiki!

# General Idea
* Simple App for small scale PV installation owners to check if their installation is healthy.
* Comparison Data is comes from http://api3.geo.admin.ch/ / https://www.uvek-gis.admin.ch/BFE/sonnendach/?lang=de

# MVP
* Enter address
* Enter PV size
* Capacity kWp
* Enter PV installation params
  * m2 (or kWp)
  * 12 months of production data
* Result
  * Location on map
  * Status: ok or not ok
  * Monthly comparison of actual vs. reference as a bar chart
 
# Screens
![](https://github.com/cype/PVDiagnose/blob/master/comparison.png)


# Links Misc
* [Map of PV installations](http://www.repowermap.org/index.php?ln=de#inhalttab)
* [PV Health check tool](https://pvwatts.nrel.gov/pvwatts.php)
* [List of PV installations](https://data.open-power-system-data.org/renewable_power_plants)
* [Rentability](https://www.energieschweiz.ch/page/de-ch/solarrechner/?SYSTEM=1&TECHNOLOGIE=1&POSTLEITZAHL=8953&X=251490&Y=673248&ADRESSE=Ueberlandstrasse%202d%20&NEIGUNG=0&AUSRICHTUNG=-180&BEDARF_WARMWASSER=48691&FLAECHE=282)
* [sonnenertrag](https://www.sonnenertrag.eu/)
* [vei](https://github.com/birdie82/vein)

# Data 
* Ueberlandstrasse 2d, 8953 Dietikon: [here](https://api3.geo.admin.ch//rest/services/api/MapServer/identify?geometryType=esriGeometryPoint&returnGeometry=true&layers=all:ch.bfe.solarenergie-eignung-daecher&geometry=673231.9176139832,251450.94975280762&mapExtent=673156.3032021042,251430.70816415633,673284.8032021042,251520.70816415633&imageDisplay=514,360,96&tolerance=1&order=distance&lang=de)
