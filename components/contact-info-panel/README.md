# Contact Info Panel

Contact details display component designed for use in Salesforce Flows. Accepts contact fields as input parameters and renders a formatted info card.

## Flow Input Parameters
- Name, Title, Department, Description, Email, Phone, MobilePhone, PhotoUrl

## Features
- Displays only fields that have values
- Works in Screen Flows, Record-Triggered Flows
- Compatible with Experience Cloud pages
- Flow can manipulate data before displaying

## Files
| File | Description |
|------|-------------|
| `ContactInfoPanel.cmp` | Display card with conditional field rendering |
| `ContactInfoPanel.design` | Flow input attribute definitions |

## No Apex required — receives data from Flow.

## Deploy
```bash
sf project deploy start --source-dir force-app -o YourOrg
```
