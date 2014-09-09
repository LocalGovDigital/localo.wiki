## Local government open data schema

[Planning applications](http://schemas.opendata.esd.org.uk/PlanningApplications) 

[API implementation](https://github.com/AstunTechnology/planning-hub) (see also the [API documentation](http://hub-dev.astun.co.uk/)).

### Example

```
{

    "geometry": {
        "type": "Point",
        "coordinates": [
            -0.71911780460062,
            51.3364312681828
        ]
    },
    "type": "Feature",
    "properties": {
        "caseurl": "http://isharemaps.surreyheath.gov.uk/custom/planning/default.aspx?casefullref=11/0918",
        "status": "Live",
        "publicconsultationstartdate": null,
        "responsesfor": null,
        "locationtext": "8 & 9 BURGOYNE ROAD, CAMBERLEY, GU15 1LS",
        "agent": null,
        "appealref": null,
        "gsscode": "E07000214",
        "statuscode": "live",
        "geoy": 51.3364312681828,
        "geox": -0.71911780460062,
        "decisiontargetdate": null,
        "responsesagainst": null,
        "geoareauri": "http://statistics.data.gov.uk/id/statistical-geography/E05007386",
        "organisationlabel": "Surrey Heath Borough Council",
        "decision": null,
        "servicetypeuri": "http://id.esd.org.uk/service/487",
        "classificationlabel": "Q18 Minor all other minor developments",
        "casereference": "11/0918",
        "decisiontype": null,
        "geopointlicensingurl": "http://www.ordnancesurvey.co.uk/business-and-government/public-sector/mapping-agreements/end-user-licence.html",
        "casetext": "Formation of an access road.",
        "extractdate": "2014-09-04",
        "publisherlabel": "Surrey Heath Borough Council",
        "publicconsultationenddate": null,
        "servicetypelabel": "Full planning application",
        "organisationuri": "http://opendatacommunities.org/id/district-council/surrey-heath",
        "uprn": "100061544492",
        "publisheruri": "http://opendatacommunities.org/id/district-council/surrey-heath",
        "statusdesc": "in the process of being decided",
        "appealdecision": null,
        "classificationuri": "http://opendatacommunities.org/def/concept/planning/application/6000/6012",
        "coordinatereferencesystem": "WGS84",
        "casedate": "2011-12-22",
        "groundarea": "4291",
        "geoarealabel": "St Pauls Ward",
        "decisionnoticedate": null,
        "decisiondate": null
    }

}
```
## Other resources

OpenlyLocal scrape data for a number of councils and provide that as HTML, XML, JSON:

http://openlylocal.com/councils/12/planning_applications.html


http://www.planningfinder.co.uk/

## Ideas
http://dataunlocked.co.uk/a-modest-proposal-for-an-api-to-query-planning-data/