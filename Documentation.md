# Description
## What are the Suspicious Code in Dashboard?
The piece of code which was marked external and should not have made it way into the dashboard. In simple words, the external code or external objects should not have been analysed and must not contribute to the FP.

## In what situation should you install this extension?
If you would like to know the completeness of your dashboard, You see too many some inconsistencies in you FP count due to the large number of external objects, You should install this extension and look at the objects that were marked external and have still made their way into the dashboard.

## How does it connect?
This are now re written as a User Community Extension and will run automatically if the extension has been installed.

## How to Operate?
Installing the extension on your schema was run this report and the executioner report will be available in the reports section of the AIP

## AIP versions supported?
8.3 and above

## Dependencies with other extensions
This extension does not have any dependency on any other extension

## Detailed Description
This report gives out a list of objects that were marked external but were analysed and made their way into the dashboard. The technique used here is to query the local to identify the list of External Objects, from this list, which has the id of local base, we must find its corresponding id from central base. There is a table in central dss_translation_table which is mapping table of id of object in central vs id of object in local. After obtaining the id of object in central that was marked external, we can query the dss_objects to find the list of objects that made its way into the dashboard.

### Query Used:
set search_path = schema_central;
select * from dss_objects where object_id in 
(select object_id from dss_translation_table where site_object_id in 
(
select object_id from schema_local.cdt_objects where object_id in (select object_id from schema_local.ctt_object_applications where properties=1) 
)
)
