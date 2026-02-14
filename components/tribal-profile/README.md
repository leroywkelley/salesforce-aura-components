# Tribal Profile

Displays the logged-in tribal member's profile information by looking up their Contact record via the User's `Tribal_ID__c` field.

## Pipeline
```
Current User → Tribal_ID__c → Contact Record → Display Profile Card
```

## Fields Displayed
- Tribal ID, First & Last Name, Enrollment Status, Clan, Date of Birth, Household Role

## Styling
- Blue gradient background with white text

## Files
| File | Description |
|------|-------------|
| `TribalProfile.cmp` | Component markup with profile card layout |
| `TribalProfileController.js` | Client-side controller |
| `TribalProfileHelper.js` | Server call helper |
| `TribalProfile.css` | Blue gradient styling |
| `TribalProfile.design` | Experience Builder configuration |
| `TribalProfileController.cls` | Apex — User → Contact lookup via Tribal_ID__c |
| `TribalProfileControllerTest.cls` | Test class (95%+ coverage) |

## Custom Fields Required
- **User object**: `Tribal_ID__c` (Text) — maps to Contact record ID
- **Contact object**: `Tribal_ID__c`, `Enrollment_Status__c`, `Clan__c`, `Date_of_Birth__c`, `Household_Role__c`

## Deploy
```bash
sf project deploy start --source-dir force-app -o YourOrg
```
