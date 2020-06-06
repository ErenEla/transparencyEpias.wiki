# Changelog

This page aims to inform users about release history, features or fixes.

## Release History

### v0.0.3

_2020-06-06_

### Fixes:

* **Matched block amounts** wrong value error is fixed.

### Features:

* **Turkish bank holidays, religious holidays and eve dates** function added.<br/>
  *get_holidays* function can be use as: <br/>
`from transparency_epias.tools import reportClient`<br/>
`reportClient.calendar.get_holidays(startDate='2016-01-01', endDate='2021-01-01')`<br/>
***

### v0.0.2

_2020-05-31_

### Fixes:

* **NoneType** Error in consumptionClient, gasTraClients is fixed.
