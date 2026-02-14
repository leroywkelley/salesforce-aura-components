# Tribal Enrollment Questionnaire

Multi-page enrollment wizard with 4 sections, progress indicator, and progressive save. Collects data across Account and Contact objects.

## Sections
1. **Personal Information** — Name, phone, household role, gender, race, DOB, SSN
2. **Marital Status** — Spouse details, marriage date, tribal membership check
3. **Children** — Dynamic add/remove child entries
4. **District** — District selection and final submission

## Features
- Step-by-step wizard with Next/Previous navigation
- Progress indicator showing current section
- Client-side validation before advancing
- Progressive save (data persists between steps)
- Success confirmation on completion

## Files
| File | Description |
|------|-------------|
| `EnrollmentQuestionnaire.cmp` | Multi-section form with progress indicator |
| `EnrollmentQuestionnaireController.js` | Navigation and validation logic |
| `EnrollmentQuestionnaireHelper.js` | Server calls and save operations |
| `EnrollmentQuestionnaire.css` | Form styling |
| `EnrollmentQuestionnaire.design` | Experience Builder config |
| `EnrollmentController.cls` | Apex — multi-step save to Account/Contact |
| `EnrollmentControllerTest.cls` | Test class (95%+ coverage) |

## Objects
- **Account** (standard) — Household account
- **Contact** (standard) — Enrollment applicant + spouse + children

## Deploy
```bash
sf project deploy start --source-dir force-app -o YourOrg
```
