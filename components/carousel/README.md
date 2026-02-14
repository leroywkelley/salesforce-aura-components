# Carousel

Configurable image carousel for Experience Cloud sites. Displays 200x200 images with titles, hover descriptions, and click-through destination URLs with configurable target behavior.

## Features
- Images capped at 200×200
- Title displayed below each image
- Hover shows Description
- Click opens Destination URL (respects _self / _blank target)
- Sort order via `Sort_Order__c`
- Active filtering via `Is_Active__c`

## Custom Object: `Carousel_Slide__c`
| Field | API Name | Type |
|-------|----------|------|
| Display Title | `Display_Title__c` | Text(100) |
| Description | `Description__c` | Short Text Area |
| Image URL | `Image_URL__c` | URL |
| Destination URL | `Destination_URL__c` | URL |
| Target Behavior | `Open_In__c` | Picklist (_self, _blank) |
| Sort Order | `Sort_Order__c` | Number |
| Active | `Is_Active__c` | Checkbox |
| Alt Text | `Alt_Text__c` | Text(100) |

## Deploy
```bash
sf project deploy start --source-dir force-app -o YourOrg
```
