# ⚡ Salesforce Aura Components Collection

A comprehensive library of production-ready Aura components for Salesforce Experience Cloud portals, built for tribal community services, hospitality/casino operations, and general-purpose use.

---

## 📋 Component Inventory

### 🏛️ Tribal / Citizen Portal Components

| Component | Description | Custom Objects | Apex |
|-----------|-------------|----------------|------|
| [Tribal Profile](components/tribal-profile/) | Displays tribal member profile using Tribal_ID__c lookup | Contact (std) | ✅ |
| [Tribal Enrollment](components/tribal-enrollment/) | Multi-page enrollment wizard with progressive save | Account, Contact (std) | ✅ |
| [Tribal Events](components/tribal-events/) | Event listing with type filtering, hover descriptions, pagination | Tribal_Event__c | ✅ |
| [Tribal News](components/tribal-news/) | News articles with category/audience filtering, hover summary, click-to-read | Tribal_News__c | ✅ |
| [Community Services](components/community-services/) | Master-detail service browser with Apply/Inquire buttons | Community_Service__c | ✅ |
| [Recommended Services](components/recommended-services/) | Displays personalized recommended services for logged-in citizen | Contact (std) | ✅ |
| [Citizen Case Submission](components/citizen-case-submission/) | Minimal case submission form (Email, Subject, Description) | Case (std) | ✅ |
| [Family Tree](components/family-tree/) | Visual family hierarchy from Head of Household with expand/collapse | Contact (std) | ✅ |
| [Signature Capture](components/signature-capture/) | Typed signature with live cursive canvas preview, file storage | Signature_Capture__c | ✅ |
| [Citizen Scheduler](components/citizen-scheduler/) | 4-step appointment booking wizard + resource calendar view | CIT_Appointment__c, CIT_Resource__c | ✅ |

### 🎰 Hospitality / Casino Components

| Component | Description | Custom Objects | Apex |
|-----------|-------------|----------------|------|
| [Guest Service Request](components/guest-service-request/) | Department-based service request with dependent sub-categories | Guest_Service_Request__c | ✅ |
| [Loyalty Card](components/loyalty-card/) | Visual loyalty card display (Bronze/Silver/Gold/Platinum/Diamond) | — | — |
| [Weekly Events](components/weekly-events/) | Day-of-week event display with location filtering and day navigation | Weekly_Event__c | ✅ |

### 🔧 General / Reusable Components

| Component | Description | Custom Objects | Apex |
|-----------|-------------|----------------|------|
| [Hello World](components/hello-world/) | Starter component with configurable text input | — | — |
| [PDF Viewer](components/pdf-viewer/) | PDF.js-powered viewer for record-attached PDF files | — | ✅ |
| [Museum Carousel](components/museum-carousel/) | Auto-rotating 3-image carousel for museum artifacts | Museum_Artifact__c | ✅ |
| [Carousel](components/carousel/) | Configurable image carousel with sort order and active filtering | Carousel_Slide__c | ✅ |
| [LED Scrolling Display](components/led-scrolling-display/) | Casino-style LED ticker with configurable colors and speed | — | — |
| [Contact Info Panel](components/contact-info-panel/) | Contact details display for use in Flows | — | — |
| [Weather Forecast](components/weather-forecast/) | OpenWeather API integration via Salesforce Flow | — | ✅ |

### 🔩 Apex Utilities

| Component | Description |
|-----------|-------------|
| [W-9 Document Pipeline](components/w9-document-pipeline/) | W9DocumentRetriever + W9ContentExtractor for Agentforce AI analysis |

---

## 🚀 Getting Started

### Prerequisites

- Salesforce org with Experience Cloud enabled
- Salesforce CLI (sf or sfdx)
- VS Code with Salesforce Extensions (recommended)

### Deploying a Component

Each component is self-contained. Navigate to the component folder and deploy:

```bash
# Clone the repo
git clone https://github.com/YOUR_USERNAME/salesforce-aura-components.git
cd salesforce-aura-components

# Deploy a specific component
cd components/tribal-profile
sf project deploy start --source-dir force-app -o YourOrg

# Or deploy just the Apex classes first, then the component
sf project deploy start --source-dir force-app/main/default/classes -o YourOrg
sf project deploy start --source-dir force-app/main/default/aura -o YourOrg
```

### Adding to Experience Cloud

1. Open your Experience Cloud site in **Experience Builder**
2. Navigate to the desired page
3. Drag the component from the Components panel onto the page
4. Configure any design attributes in the properties panel
5. Publish the site

---

## 📁 Repository Structure

```
salesforce-aura-components/
├── README.md
├── .gitignore
├── LICENSE
├── components/
│   ├── tribal-profile/
│   │   ├── README.md
│   │   └── force-app/main/default/
│   │       ├── aura/TribalProfile/
│   │       │   ├── TribalProfile.cmp
│   │       │   ├── TribalProfileController.js
│   │       │   ├── TribalProfileHelper.js
│   │       │   ├── TribalProfile.css
│   │       │   └── TribalProfile.design
│   │       └── classes/
│   │           ├── TribalProfileController.cls
│   │           ├── TribalProfileController.cls-meta.xml
│   │           ├── TribalProfileControllerTest.cls
│   │           └── TribalProfileControllerTest.cls-meta.xml
│   ├── tribal-enrollment/
│   ├── tribal-events/
│   ├── tribal-news/
│   ├── ... (each component follows the same pattern)
```

---

## 🎨 Design Philosophy

- **Earth-tone styling** for tribal community portals (browns, golds, natural colors)
- **SLDS compliant** using Lightning Design System base classes
- **Experience Cloud first** with `forceCommunity:availableForAllPageTypes`
- **Comprehensive test coverage** (95%+ on all Apex classes)
- **Production-ready** with error handling, loading states, and empty states

---

## 🖥️ Platform Requirements

| Requirement | Version |
|-------------|---------|
| Salesforce API | 59.0+ |
| Experience Cloud | Any edition with portal licenses |
| Browser | Chrome, Firefox, Safari, Edge (latest) |

---

## 🤝 Contributing

1. Fork this repository
2. Create a feature branch (`git checkout -b component/new-component-name`)
3. Follow the existing folder structure and include:
   - Aura component bundle (`.cmp`, `.js`, `.css`, `.design`)
   - Apex controller + test class (if needed)
   - `README.md` with object requirements, settings, and deployment steps
4. Ensure 95%+ Apex test coverage
5. Submit a pull request

---

## 📄 License

This project is licensed under the MIT License - see the [LICENSE](LICENSE) file for details.
