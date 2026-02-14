# Citizen Scheduler

Two-component scheduling system: a 4-step appointment booking wizard for citizens and a weekly calendar view for resources/staff.

## Components

### CIT_SchedulerWizard (Citizen Portal)
4-step appointment booking:
1. **Select Date Range** — Choose preferred dates and time of day
2. **Select Time Slot** — Visual slot cards with available times
3. **Your Information** — Citizen details intake
4. **Confirmation** — Reference number and summary

### CIT_ResourceCalendar (Resource/Staff Page)
- Monday–Friday weekly calendar grid
- Color-coded appointments by meeting type
- Week navigation with Today button
- Click appointment for detail modal

## Custom Objects
- `CIT_Appointment__c` — Appointment records
- `CIT_Resource__c` — Schedulable resources

## Files
| File | Description |
|------|-------------|
| `CIT_SchedulerWizard.cmp` | 4-step booking wizard |
| `CIT_SchedulerWizardController.js` | Step navigation, slot selection |
| `CIT_SchedulerWizardHelper.js` | Server calls, slot generation |
| `CIT_SchedulerWizard.css` | Wizard styling |
| `CIT_ResourceCalendar.cmp` | Weekly calendar grid |
| `CIT_ResourceCalendarController.js` | Week navigation, modal |
| `CIT_ResourceCalendarHelper.js` | Appointment loading |
| `CIT_ResourceCalendar.css` | Calendar grid styling |
| `CIT_SchedulerController.cls` | Apex — slot availability, booking |
| `CIT_SchedulerControllerTest.cls` | Test class |
| `CIT_ResourceCalendarController.cls` | Apex — calendar data retrieval |
| `CIT_ResourceCalendarControllerTest.cls` | Test class |

## Design Attributes
- `maxAppointmentsPerDay` — Max slots per resource per day
- `workStartHour` / `workEndHour` — Business hours (24hr format)
- `brandColor` — Theme color for calendar

## Deploy
```bash
sf project deploy start --source-dir force-app -o YourOrg
```
