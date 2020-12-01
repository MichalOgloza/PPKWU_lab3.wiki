## Functionality:
This api returns calendar in ICS/iCal format for requested month and year. Calendar data source is http://www.weeia.p.lodz.pl/.
## Endpoints:
"/" - home page containing API description,<br/>
"/calendar/[year]/[month]" - returns ICS/iCal format calendar for requested month containing events form http://www.weeia.p.lodz.pl/ calendar,<br/>
"/calendar/current" - returns ICS/ICal format calendar for current month containing events from http://www.weeia.p.lodz.pl/ calendar.
## Example of use:
Typing: /calendar/2020/10 will return ICS/iCal format calendar for October 2020, like this:

BEGIN:VCALENDAR<br/>
VERSION:2.0<br/>
PRODID:ics.py - http://git.io/lLljaA<br/>
BEGIN:VEVENT<br/>
DTSTART;VALUE=DATE:20201008<br/>
DTSTAMP:20201201T135234Z<br/>
DESCRIPTION:https://www.facebook.com/events/381849316135778/?active_tab=discussion<br/>
SUMMARY:Wielka Integracja WIP<br/>
UID:08195d12-5dbf-482d-993f-6831753ad736@0819.org<br/>
END:VEVENT<br/>
BEGIN:VEVENT<br/>
DTSTART;VALUE=DATE:20201010<br/>
DTSTAMP:20201201T135234Z<br/>
DESCRIPTION:https://www.facebook.com/events/381849316135778/?active_tab=discussion<br/>
SUMMARY:Wielka Integracja WIP<br/>
UID:803a1d97-0b5f-4402-8a81-e3c2a40bc902@803a.org<br/>
END:VEVENT<br/>
BEGIN:VEVENT<br/>
DTSTART;VALUE=DATE:20201001<br/>
DTSTAMP:20201201T135234Z<br/>
DESCRIPTION:https://facebook.com/events/s/akcja-integracja-odkryj-z-nami/3041545625959235/?ti=as<br/>
SUMMARY:Akcja Integracja Online<br/>
UID:a13b1faf-2d10-4f0a-8b44-4d90b0bd8126@a13b.org<br/>
END:VEVENT<br/>
BEGIN:VEVENT<br/>
DTSTART;VALUE=DATE:20201009<br/>
DTSTAMP:20201201T135234Z<br/>
DESCRIPTION:https://www.facebook.com/events/381849316135778/?active_tab=discussion<br/>
SUMMARY:Wielka Integracja WIP<br/>
UID:39793965-bb10-4e59-8988-b95f905a812a@3979.org<br/>
END:VEVENT<br/>
END:VCALENDAR<br/>

You will achieve similar result by typing /calendar/current, but it will represent current month calendar and it's events
## Use case:
This api lets you easily import the WEEIA calendar events to every app supporting ICS/iCal format.