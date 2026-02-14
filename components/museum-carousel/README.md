# Museum Carousel

Auto-rotating carousel displaying museum artifacts with their images. Shows 3 artifacts at a time, rotating every 10 seconds. Images sourced from Salesforce Files linked to records.

## Features
- Displays 3 artifacts simultaneously
- Auto-rotates every 10 seconds (right to left)
- Shows artifact Title and Category
- Images from newest ContentVersion file attached to each record
- Handles artifacts with multiple files (picks newest)

## Custom Object: `Museum_Artifact__c`
| Field | API Name | Type |
|-------|----------|------|
| Title | `Title__c` | Text |
| Category | `Category__c` | Picklist |
| (Images via Salesforce Files linked to record) |

## Deploy
```bash
sf project deploy start --source-dir force-app -o YourOrg
```
