# W-9 Document Pipeline

Apex utility classes for locating, extracting, and analyzing W-9 documents attached to Contact records. Designed for use with Agentforce AI prompts in Flows.

## Classes

### W9DocumentRetriever
Finds W-9 files attached to a Contact via ContentDocumentLink/ContentVersion.
- `getW9DocumentId(contactId)` — Returns ContentDocument ID (cacheable)
- `getW9DocumentDetails(contactId)` — Returns full W9DocumentInfo wrapper

### W9ContentExtractor
Extracts text content from W-9 files for AI analysis. Invocable from Flows.
- Handles PDF (text layer), TXT, CSV
- Flags scanned PDFs needing OCR
- Returns clean text for prompt consumption

## Integration Pipeline
```
Contact → W9DocumentRetriever (find file)
       → W9ContentExtractor (extract text)
       → Agentforce Prompt (AI analysis)
       → Update Contact fields with results
```

## Output Fields (create on Contact)
- `W9_Summary__c` — Full AI analysis text
- `W9_Last_Analyzed__c` — DateTime
- `W9_Status__c` — Complete/Incomplete/Issues
- `W9_Has_Valid__c` — Checkbox

## Files
| File | Description |
|------|-------------|
| `W9DocumentRetriever.cls` | Find W-9 files on Contact |
| `W9DocumentRetrieverTest.cls` | Test class (100% coverage) |
| `W9ContentExtractor.cls` | Extract file content for AI |
| `W9ContentExtractorTest.cls` | Test class (100% coverage) |

## Deploy
```bash
sf project deploy start --source-dir force-app -o YourOrg
```
