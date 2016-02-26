**Note all the browsable data exist in the MongoDB. 
Data path for mongo: /p/twitter8/mongodb 
You will never have to touch this**
***


## Crime related data from **all over the USA**

_Source: Crimespot, got permission from their customer support to use these data!_

_Original Data Path_: /p/twitter7/spot_crime_data/spot_crime_data

_Database Name_: spotcrime

_Collection(s)_: crimes

_number of documents_: 1071603 (from year 2007 to 2010)

Sample data looks like the following:
```
{
    "_id" : ObjectId("56d0a1cda14ac0088e7ef72e"),
    "description" : "INJURED PERSON\nCOMP INJURED ANKLE DURING PERFORMANCE OF DUTIES\nPremise:920 - APARTMENT",
    "latitude" : "32.71195000000000",
    "link" : "http://spotcrime.com/crime/501456-e35f7eeec78ae4f7049da0d7b53da93c",
    "address" : "1 S MURDEAU LN, DALLAS, TX",
    "date" : "2008-04-01 12:28 AM",
    "type" : "Other",
    "longitude " : "-96.69320500000000"
}
```

***

## Monroe County Feed Data

_Source: http://mcsafetyfeed.org/ This data is free!_

_Original Data Path_: /p/twitter7/mc_safety_feed

_Database_: mc_safety_feed

_Collection(s)_: safety_feed

Sample document:

```
{
    "_id" : ObjectId("56c382997c20cc2ec2d2ef8d"),
    "itemid" : "EROP130093596",
    "agencyname" : "East Rochester Police",
    "fulladdress" : "1, Upper Crescent, East Rochester Town, Monroe, New York, 14445, United States of America",
    "publishtime" : "23:53:00",
    "publishdate" : "2013-01-09",
    "lat" : "43.115829",
    "lng" : "-77.498204",
    "event" : "Dangerous condition"
}
```
***

## SNAP FIRE and 911 Emergency Data
Description: This docs contain the details about the 911 emergency data from Fire Departments, EMS and other agencies.

_Source_: this data set is collected from Bryx.

_Original Data Path_: /p/twitter7/bryx_data/

_Database Name_: bryx_fire

_Collection(s)_: fire_calls

Sample json document:

```
"_id" : ObjectId("56ce23cc5e88d11bcf89bea2"),
    "FIRST_COMP_NAME" : null,
    "INCIDENT_COMMANDER" : null,
    "ENROUTE_ID" : null,
    "CALL_ALIPHASE" : null,
    "ENTRY_OPER_ID" : "199830",
    "SEC_DISP_STGD" : 0,
    "EMS_ASSC_CALL_TYPE" : null,
    "LAST_COMP_PHONE" : null,
    "IN_PROGRESS_INDICATOR" : null,
    "CATCHUP" : "N",
    "CALL_STAGED_TIME" : null,
    "CALL_NO" : "E053190001",
    "PREMINF_08" : "N",
    "PREMINF_09" : "N",
    "CALL_GEOXCOORD" : null,
    "PREMINF_02" : "N",
    "PREMINF_03" : "N",
    "PREMINF_01" : "N",
    "PREMINF_06" : "N",
    "PREMINF_07" : "N",
    "PREMINF_04" : "N",
    "PREMINF_05" : "N",
    "CALL_USTAT5_DATE" : null,
    "ALARM_LEVEL" : null,
    "CALL_INBLDG_INT" : null,
    "CALL_USTAT2_INT" : 0,
    "CALL_ENROUTE_TIME" : null,
    "CALL_TYPE_ORIG_D" : "DRG OD/CPR/HE/CB",
    "CALL_USTAT2_TIME" : null,
    "CITY_NAME" : "Detroit",
    "CALL_ONSCENE_DATE" : null,
    "ENROUTE_WORKSTN" : null,
    "CALL_USTAT6_DATE" : null,
    "BEAT_OR_STATION" : null,
    "CALL_USTAT8_INT" : 0,
    "CALL_USTAT7_DATE" : null,
    "CALL_TYPE_ORIG" : "519010",
    "FIRE_ASSC_CALL_TYPE" : null,
    "LOCATION" : "3728 VAN DYKE ST,DET",
    "ATPATIENT_ID" : null,
    "CALL_USTAT7_INT" : 0,
    "CITY_CODE" : "DET",
    "OKAY_ID" : null,
    "HAZARD" : "N",
    "OVERRIDE_FLAG" : null,
    "PREMINF_28" : "N",
    "CALL_DISPATCH_TIME" : null,
    "PREMINF_24" : "N",
    "PREMINF_25" : "N",
    "PREMINF_26" : "N",
    "PREMINF_27" : "N",
    "PREMINF_20" : "N",
    "PREMINF_21" : "N",
    "PREMINF_22" : "N",
    "PREMINF_23" : "N",
    "CALL_USTAT8_TIME" : null,
    "AGENCY" : "DEMS",
    "CAD_CALLKEY" : "4379933B0A64BF0A",
    "EMS_ASSC_CALL_NO" : null,
    "CALL_CONTROL_DATE" : null,
    "OKAY_WORKSTN" : null,
    "PREMINF_29" : "N",
    "ATPATIENT_WORKSTN" : null,
    "CLOSE_ID" : "199830",
    "LOCATION_ADDRESS" : "3728 VAN DYKE ST,DET",
    "FIRST_COMP_CONTACT" : null,
    "CALL_CLOSE_TIME" : "030020",
    "CALL_STAGED_INT" : 0,
    "URGENCY" : null,
    "DISPOSITION" : "CANC",
    "CALL_USTAT1_INT" : 0,
    "CALL_ATPATIENT_TIME" : null,
    "SEC_ATPT_CLOS" : null,
    "CALL_ENROUTE_DATE" : null,
    "HOME_DGROUP" : null,
    "CALL_USTAT3_INT" : 0,
    "ONSCENE_ID" : null,
    "LAST_COMP_NAME" : null,
    "CALL_ENTRY_INT" : 1132041019,
    "DISPATCHER_ID" : null,
    "POLICE_ASSC_CALL_NO" : null,
    "CALL_USTAT4_TIME" : null,
    "FIRST_COMP_PHONE" : null,
    "SEC_ENRT_ONSC" : 0,
    "SEC_DISP_ONSC" : 0,
    "SEC_CRTD_CLOS" : 601,
    "CALL_INBLDG_DATE" : null,
    "COMP_NAME" : null,
    "SEC_STGD_ONSC" : 0,
    "CALL_CREATED_TIME" : "025019",
    "DISPATCH_WORKSTN" : null,
    "ON_VIEW" : "N",
    "TI_LOCATION_TYPE" : "S",
    "REPORT_NO" : null,
    "LOCATION_TYPE" : null,
    "CALL_STAGED_DATE" : null,
    "CALLKEY" : "EDEMSE053190001",
    "CURR_DGROUP" : "E3",
    "PRIORITY" : "E1",
    "SOURCE" : null,
    "CALL_USTAT2_DATE" : null,
    "CALL_INBLDG_TIME" : null,
    "CALL_DISPATCH_DATE" : null,
    "APARTMENT" : null,
    "POLICE_ASSC_CALL_TYPE" : null,
    "SEC_DISP_ENRT" : 0,
    "CALL_CLOSE_INT" : 1132041620,
    "CALL_USTAT4_INT" : 0,
    "SEC_ONSC_BLDG" : null,
    "ENTRY_WORKSTN" : "FD01",
    "FIRE_ASSC_CALL_NO" : null,
    "CALL_USTAT3_DATE" : null,
    "CALL_DISPATCH_INT" : 0,
    "PREMINF_19" : "N",
    "PREMINF_18" : "N",
    "PREMINF_11" : "N",
    "PREMINF_10" : "N",
    "PREMINF_13" : "N",
    "PREMINF_12" : "N",
    "PREMINF_15" : "N",
    "PREMINF_14" : "N",
    "PREMINF_17" : "N",
    "CALL_USTAT3_TIME" : null,
    "STAGED_ID" : null,
    "CALL_ONSCENE_TIME" : null,
    "REP_DIST" : "3",
    "CALL_USTAT5_INT" : 0,
    "CLOSE_WORKSTN" : "FD01",
    "CALL_USTAT6_INT" : 0,
    "OUT_OF_SERVICE" : "N",
    "COMP_ADDRESS" : null,
    "XCOORD" : "-83.006820",
    "CALL_ENTRY_DATE" : ISODate("2005-11-15T00:00:00.000Z"),
    "CALL_GEOYCOORD" : null,
    "CALL_ATPATIENT_INT" : null,
    "CALL_CREATED_DATE" : ISODate("2005-11-15T00:00:00.000Z"),
    "INBLDG_WORKSTN" : null,
    "SEC_BLDG_CLOS" : null,
    "SEC_CRTD_ENTR" : 0,
    "SEC_ONSC_CLOS" : 0,
    "SEC_ENTR_DISP" : 0,
    "CALL_ATPATIENT_DATE" : null,
    "CALL_USTAT8_DATE" : null,
    "SERVICE" : "E",
    "CALL_USTAT6_TIME" : null,
    "PREMINF_32" : "N",
    "PREMINF_31" : "N",
    "PREMINF_30" : "N",
    "SEC_DISP_CLOS" : 0,
    "GEOGRAPHIC_AREA" : "3",
    "STAGED_WORKSTN" : null,
    "YCOORD" : "42.367881",
    "PRIORS" : "N",
    "OS_FLAG" : null,
    "CALL_USTAT9_TIME" : null,
    "CALL_USTAT9_DATE" : null,
    "CALL_USTAT9_INT" : 0,
    "SEC_ENRT_STGD" : 0,
    "SEC_ONSC_ATPT" : null,
    "ONSCENE_WORKSTN" : null,
    "COMP_PHONE" : null,
    "MAP_PAGE" : null,
    "CALL_CONTROL_INT" : 0,
    "CALL_CONTROL_TIME" : null,
    "CALL_USTAT4_DATE" : null,
    "CALL_USTAT1_DATE" : null,
    "CALL_ENTRY_TIME" : "025019",
    "CALL_TYPE_FINAL" : "519010",
    "INBLDG_ID" : null,
    "CALL_ENROUTE_INT" : 0,
    "LOCATION_INFO" : null,
    "DUPLICATED_TO_CALL_NO" : null,
    "CALL_ONSCENE_INT" : 0,
    "LAST_COMP_CONTACT" : null,
    "CALL_USTAT5_TIME" : null,
    "CALL_CLOSE_DATE" : ISODate("2005-11-15T00:00:00.000Z"),
    "CALL_TYPE_FINAL_D" : "DRG OD/CPR/HE/CB",
    "CENSUS_TRACT" : null,
    "CALL_USTAT1_TIME" : null,
    "PREMINF_16" : "N",
    "PRIMARY_UNIT" : null,
    "JURISDICTION" : null,
    "LAST_COMP_ADDRESS" : null,
    "CALL_USTAT7_TIME" : null,
    "CITY" : "DET",
    "CALL_CREATED_INT" : 1132041019,
    "FIRST_COMP_ADDRESS" : null
}
```
***

