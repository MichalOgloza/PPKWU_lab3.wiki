## Functionality:
This api returns calendar in ICS/iCal format for requested month and year. Calendar data source is http://www.weeia.p.lodz.pl/.
## Endpoints:
"/" - home page containing API description,<br/>
"/calendar/[year]/[month]" - returns ICS/iCal format calendar for requested month containing events form http://www.weeia.p.lodz.pl/ calendar.
## Example of use:
Typing: /calendar/2020/11 will return ICS/iCal format calendar for October 2020.
## Use case:
This api lets you easily use the WEEIA calendar in every app supporting ICS/iCal format.