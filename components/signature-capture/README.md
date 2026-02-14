# Signature Capture

Captures typed signatures with a live cursive handwriting preview rendered on HTML5 Canvas. Stores both the typed name (metadata) and the rendered signature image (as a Salesforce File) linked to a `Signature_Capture__c` record.

## Features
- Type full name → live cursive preview (Dancing Script font)
- Canvas auto-scales font to fit
- Agreement checkbox before submission
- Exports canvas as Base64 PNG
- Saves Signature_Capture__c record + ContentVersion file + ContentDocumentLink
- IP address capture for audit trail
- Existing signatures display
- Includes standalone demo component (no Apex)

## Components
- **SignatureCapture** — Full production component with Apex integration
- **SignatureCaptureDemo** — Client-side only demo (no server calls)

## Custom Object: `Signature_Capture__c`
| Field | API Name | Type |
|-------|----------|------|
| Parent Record | `Parent_Record_ID__c` | Lookup(Service_Interest__c) |
| Signer Name | `Signer_Name__c` | Text(100) |
| IP Address | `IP_Address__c` | Text(45) |
| Timestamp | `Timestamp__c` | DateTime |
| Signature Type | `Signature_Type__c` | Picklist (Typed, Drawn) |

## Files
| File | Description |
|------|-------------|
| `SignatureCapture.cmp` | Full component with Apex integration |
| `SignatureCaptureController.js` | Event handlers |
| `SignatureCaptureHelper.js` | Font loading, canvas rendering, Base64 export |
| `SignatureCapture.css` | Earth-tone styling |
| `SignatureCaptureDemo.cmp` | Standalone demo component |
| `SignatureCaptureDemoController.js` | Demo event handlers |
| `SignatureCaptureDemo.css` | Demo styling |
| `SignatureCaptureController.cls` | Apex — save record, attach file, IP lookup |
| `SignatureCaptureControllerTest.cls` | Test class (95%+ coverage) |

## CSP Trusted Sites Required
- `https://fonts.googleapis.com` (font stylesheet)
- `https://fonts.gstatic.com` (font files)
- `https://api.ipify.org` (IP address lookup)

## Deploy
```bash
sf project deploy start --source-dir force-app -o YourOrg
```
