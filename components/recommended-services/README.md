# Recommended Community Services

Displays personalized recommended community services for the logged-in citizen. Looks up the user's Contact via `Tribal_ID__c` and shows the `Recommended_Community_Services__c` field.

## Pipeline
```
Current User → Tribal_ID__c → Contact Record → Recommended_Community_Services__c
```

## Files
| File | Description |
|------|-------------|
| `RecommendedCommunityServices.cmp` | Simple display component |
| `RecommendedCommunityServicesController.js` | Init handler |
| `RecommendedCommunityServices.css` | Styling |
| `RecommendedServicesController.cls` | Apex — User → Contact lookup |
| `RecommendedServicesControllerTest.cls` | Test class |

## Custom Fields Required
- **User**: `Tribal_ID__c` (maps to Contact record ID)
- **Contact**: `Recommended_Community_Services__c`

## Deploy
```bash
sf project deploy start --source-dir force-app -o YourOrg
```
