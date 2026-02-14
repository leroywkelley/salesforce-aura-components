# Guest Service Request

Allows hotel/casino guests to submit service requests through the Experience Cloud portal. Uses department-based categorization with dependent sub-category picklists.

## Features
- Department selection (Valet, Front Desk, Maintenance, Housekeeping, Casino, Spa, Golf)
- Dependent Sub-Category picklist based on Department
- Details text area for specific notes
- Auto-sets Status = "New", Priority = "Standard"
- Confirmation with Request ID for tracking

## Department → Sub-Category Matrix
- **Valet**: Vehicle Retrieval, Valet Parking, Car Wash/Detail, Shuttle Request
- **Front Desk**: Check-In/Check-Out, Room Move, Wake-Up Call, Luggage Assistance, Key/Access
- **Maintenance**: HVAC, Plumbing, Electrical/Lighting, TV/Internet, Furniture/Fixtures
- **Housekeeping**: Extra Amenities, Room Cleaning, Turndown Service, Bio-Hazard/Spill

## Custom Object: `Guest_Service_Request__c`
| Field | API Name | Type |
|-------|----------|------|
| Request ID | `Name` | Auto Number (REQ-{0000}) |
| Department | `Department__c` | Picklist (controlling) |
| Sub-Category | `Sub_Category__c` | Picklist (dependent) |
| Details | `Details__c` | Long Text Area |
| Status | `Status__c` | Picklist |
| Priority | `Priority__c` | Picklist |

## Deploy
```bash
sf project deploy start --source-dir force-app -o YourOrg
```
