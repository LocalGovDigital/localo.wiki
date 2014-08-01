User needs are being captured on this [Trello board](https://trello.com/b/ldWjcVF8/localo-waste).

# Performance dashboard

Sollihull have worked with GDS to create a prototype missed bin reporting dashboard:

https://www.gov.uk/performance/experimental/solihull-local-authority

More information about the [project](https://gdsdata.blog.gov.uk/2014/04/10/a-local-authority-dashboard/) and the [performance dashboard docs](http://alphagov.github.io/performanceplatform-documentation/) describing how to create new dashboards and add data.

# Examples

**Guildford**

Example per UPRN:

https://www2.guildford.gov.uk/Services/CustomerPoint/Cleansing/Property/100061403569/ActiveCollections

# Schema Proposals

### WasteItem
An item that can or cannot be collected as recycling or waste

#### Properties
  * Name: tissue
  * Recycle: false
  * Refuse: true

### WasteType
A grouping for items to be identified as waste

#### Properties
  * Name: garden waste
  * Recycling: true / false
  * Allowed Items: [list, of, items]
  * Disallowed Items: [list, of, items]

### Schedule
A repeatable event

#### Properties
* Day: "SU" / "MO" / "TU" / "WE" / "TH" / "FR" / "SA"
* Hour: 0-23
* Minute: 0-59
* Frequency: "SECONDLY" / "MINUTELY" / "HOURLY" / "DAILY" / "WEEKLY" / "MONTHLY" / "YEARLY"
* Interval: 1 / 2 / 3 / 4 

### WasteContainer
A container is a physical thing that holds a waste type

#### Properties

* WasteType
* Size: (in litres)
* Color: (common name)
* Type: (bin / bag / box / 'caddie' *cough* )

### WasteCollection
A collection describes what waste is collected and when

#### Properties
* Container (what)
* Schedule (when)