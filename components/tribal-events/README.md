# Tribal Events

Displays upcoming tribal events with type-based filtering, hover descriptions, and pagination (3 events per page).

## Features
- Event list with Name, Date, Start Time, Event Type, Location
- Filter by Event Type (Cultural, Government, Health, Youth, Elders)
- Hover tooltip shows full event description
- Pagination — 3 events per page with Previous/Next
- Color-coded event type badges
- Earth-tone culturally appropriate styling

## Custom Object: `Tribal_Event__c`
| Field | API Name | Type |
|-------|----------|------|
| Event Name | `Name` | Text(80) |
| Event Date | `Event_Date__c` | Date |
| Start Time | `Start_Time__c` | Time |
| Description | `Description__c` | Long Text Area |
| Location | `Location__c` | Text(100) |
| Event Type | `Event_Type__c` | Picklist |

**Event Type Values:** Cultural, Government, Health, Youth, Elders

## Files
| File | Description |
|------|-------------|
| `TribalEvents.cmp` | Component markup with filter and event cards |
| `TribalEventsController.js` | Client-side controller |
| `TribalEventsHelper.js` | Server calls, time formatting, pagination |
| `TribalEvents.css` | Earth-tone styling with color-coded badges |
| `TribalEventsController.cls` | Apex — event retrieval with optional type filter |
| `TribalEventsControllerTest.cls` | Test class (100% coverage) |

## Deploy
```bash
sf project deploy start --source-dir force-app -o YourOrg
```
