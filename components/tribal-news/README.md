# Tribal News

Displays published news articles with filtering by Category and Target Audience. Hover shows summary; click opens full article body in a modal.

## Features
- Article list showing Headline, Category, Target Audience
- Filter by Category (Council Update, Health, Culture, Education, Emergency)
- Filter by Target Audience (All Citizens, Elders 55+, Youth, Veterans)
- Hover popup shows article Summary
- Click opens full Article Body in a modal window
- Only shows articles with Status = "Published"

## Custom Object: `Tribal_News__c`
| Field | API Name | Type |
|-------|----------|------|
| Headline | `Headline__c` | Text(255) |
| Summary | `Summary__c` | Long Text Area |
| Article Body | `Body_Content__c` | Rich Text Area |
| Status | `Status__c` | Picklist (Draft, In Review, Published, Archived) |
| Category | `Category__c` | Picklist |
| Target Audience | `Audience_Tag__c` | Multi-Select Picklist |
| District | `District__c` | Picklist |

## Files
| File | Description |
|------|-------------|
| `TribalNews.cmp` | Component with filters, article list, and modal |
| `TribalNewsController.js` | Filter handlers, hover/click events |
| `TribalNewsHelper.js` | Server calls and data processing |
| `TribalNews.css` | Styling with hover tooltips and modal |
| `TribalNewsController.cls` | Apex — filtered article retrieval |
| `TribalNewsControllerTest.cls` | Test class (95%+ coverage) |

## Deploy
```bash
sf project deploy start --source-dir force-app -o YourOrg
```
