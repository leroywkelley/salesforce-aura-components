# PDF Viewer

PDF.js-powered viewer for displaying PDF files attached to any Salesforce record. Auto-discovers all PDFs, allows selection, and renders in an iframe.

## Features
- Auto-discovers all PDF files attached to the record
- File list with name, size, and metadata
- First PDF auto-loads on init
- PDF.js rendering in iframe
- Works on any object with file attachments

## Files
| File | Description |
|------|-------------|
| `PDFViewer.cmp` | File list + iframe viewer |
| `PDFViewerController.js` | File selection handling |
| `PDFViewerHelper.js` | Server calls, URL construction |
| `PDFViewer.css` | Viewer layout styling |
| `PDFViewerController.cls` | Apex — ContentDocumentLink query |
| `PDFViewerControllerTest.cls` | Test class (90%+ coverage) |

## Deploy
```bash
sf project deploy start --source-dir force-app -o YourOrg
```
