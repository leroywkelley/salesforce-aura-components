# Community Services

Master-detail layout displaying available community services. Left panel (30%) shows service list; right panel (70%) shows full details when selected. Only displays Active services.

## Features
- Two-column master-detail layout (30/70 split)
- Left column: Service Name and Description
- Right column: Full Service Details (`Service_Details__c`)
- Apply/Inquire button with label driven by `Button_Name__c` picklist
- Only shows services where `Status__c` = "Active"

## Custom Object: `Community_Service__c`
| Field | API Name | Type |
|-------|----------|------|
| Service Name | `Name` | Text(80) |
| Description | `Description__c` | Text Area(255) |
| Service Details | `Service_Details__c` | Long Text Area(32768) |
| Status | `Status__c` | Picklist (Active, Inactive) |
| Button Name | `Button_Name__c` | Picklist (Apply, Inquire) |

## Files
| File | Description |
|------|-------------|
| `CommunityServices.cmp` | Master-detail layout |
| `CommunityServicesController.js` | Selection handling |
| `CommunityServicesHelper.js` | Server calls |
| `CommunityServices.css` | Two-column styling |
| `CommunityServicesController.cls` | Apex — active services query |
| `CommunityServicesControllerTest.cls` | Test class |

## Deploy
```bash
sf project deploy start --source-dir force-app -o YourOrg
```
