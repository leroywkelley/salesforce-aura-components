# Citizen Case Submission

Minimal-footprint Aura component for citizens to submit support cases. Uses the standard Case object with Email, Subject, and Description fields.

## Features
- Compact form: Email, Subject, Description
- Auto-sets Status = "New" and Case Origin = "Web"
- Success confirmation with Case Number
- Minimal footprint design

## Object
- **Case** (standard) — No custom objects needed

## Files
| File | Description |
|------|-------------|
| `CitizenCaseSubmit.cmp` | Compact case submission form |
| `CitizenCaseSubmitController.js` | Form submission handling |
| `CitizenCaseSubmitHelper.js` | Server call |
| `CitizenCaseSubmit.css` | Minimal styling |
| `CitizenCaseSubmitController.cls` | Apex — Case insert |
| `CitizenCaseSubmitControllerTest.cls` | Test class |

## Deploy
```bash
sf project deploy start --source-dir force-app -o YourOrg
```
