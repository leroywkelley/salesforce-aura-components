# Weekly Events

Displays hotel/casino/spa events for the current day of the week with arrow navigation to browse other days. Includes location filtering and hover descriptions.

## Features
- Shows events for current day of week (auto-detected)
- Day navigation with << >> arrows
- Event details: Title, Start Time, Duration, Location
- Hover tooltip shows event Description
- Filter by Location (Hotel, Spa, Casino, Theatre, Golf)
- Only shows active events (`Is_Active__c = true`)
- Time-sorted display

## Custom Object: `Weekly_Event__c`
| Field | API Name | Type |
|-------|----------|------|
| Event Title | `Name` | Text(80) |
| Day of Week | `Day_of_Week__c` | Picklist (Mon–Sun) |
| Start Time | `Start_Time__c` | Time |
| End Time | `End_Time__c` | Time |
| Location | `Location__c` | Picklist |
| Description | `Description__c` | Long Text Area |
| Active | `Is_Active__c` | Checkbox |
| Duration | `Duration_Hours__c` | Number (formula) |

## Deploy
```bash
sf project deploy start --source-dir force-app -o YourOrg
```
