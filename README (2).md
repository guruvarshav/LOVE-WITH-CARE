# Love With Care

### One Website. Many Connected Healthcare Services.

**Love With Care** is an all-in-one healthcare web platform that connects patients, families, hospitals and healthcare services in one place. It simplifies access to healthcare, improves hospital coordination and makes essential medical services easier to reach, combining everyday healthcare tools with emergency communication and hospital operations support.

> **Tagline:** *Every Second Matters. Every Patient Deserves Care.*

---

## Table of Contents

- [Overview](#overview)
- [Key Features](#key-features)
- [What Makes It Special](#what-makes-love-with-care-special)
- [Tech Stack](#tech-stack)
- [Getting Started](#getting-started)
- [Usage Guide](#usage-guide)
- [Data and Storage](#data-and-storage)
- [Project Status and Disclaimer](#project-status-and-disclaimer)
- [Future Enhancements](#future-enhancements)
- [Vision](#our-vision)
- [Contributing](#contributing)
- [License](#license)

---

## Overview

Healthcare is often fragmented: patients juggle separate tools for appointments, records and reports, while hospitals struggle to prepare for incoming emergencies and manage daily operations. Love With Care brings these together in a single, multilingual, voice-assisted interface.

**Who is it for?**

| Audience | What they get |
|---|---|
| Patients and families | Appointments, health checks, reports, records, blood donor search |
| Hospital staff | Emergency alerts, attender shifts, operations, stock and bed enquiries |
| Hospital administrators | Operational indicators, CCTV setup, staff duty tracking |

---

## Key Features

### 1. Emergency Pre-Arrival Alert System
- Notify hospitals about incoming emergency and accident patients.
- Share patient details, emergency type, severity and pickup location.
- Provide estimated arrival time and vehicle details.
- Display incoming alerts on hospital screens with WhatsApp notification links.

### 2. Multilingual Voice Assistant
- Choose a language and navigate the website using voice commands.
- Makes important services easier to access and supports inclusive healthcare.

### 3. All-in-One Hospital Services
- Browse **29 services across 17 categories**.
- Keyword search and category filters.
- Covers patient care, referrals, beds, pharmacy and hospital operations.

### 4. Appointment and Contact Requests
- Submit appointment and service enquiries.
- Dynamic forms that adapt to the selected service.
- Auto-prepared WhatsApp message for contacting the hospital.

### 5. Full Body Health Check
- Enter temperature, pulse, blood pressure, oxygen, sugar and more.
- BMI calculation from height and weight.
- Symptom and health-concern selection.
- Readings compared against general adult reference ranges.

### 6. Medical Report and Health Tracking
- Add dated health readings.
- View readings as tables and trend charts.
- Print reports for consultations.

### 7. Digital Patient Records and Medicine Management
- Record patient and consultation details and visit summaries.
- Add medicines with dosage, duration, food timing and time of day.
- Generate printable patient summaries.

### 8. Blood Donor Registration and Search
- Register potential donors.
- Search by blood group and filter available donors to support coordination.

### 9. Patient Attender Management
- Record patient and room details.
- Assign attenders with contact numbers.
- Organise morning, evening and night shifts.

### 10. Hospital CCTV and Camera Setup
- Configure multiple camera names and stream addresses.
- View camera tiles and expand individual feeds.
- Test the device camera.

### 11. Hospital Information and Doctor Profiles
- Hospital overview, services and operational indicators.
- Doctor profiles with specialties and qualifications.

### 12. Hospital Operations Management
- Bed and room requests.
- Medicine and equipment stock enquiries.
- Infrastructure issue reporting.
- Staff attendance and duty-hour calculations.
- Pharmacy availability enquiries.
- Financial calculations and hospital efficiency indicators.

---

## What Makes Love With Care Special?

- **One-Stop Healthcare:** multiple services integrated into one platform.
- **Multilingual Accessibility:** voice-assisted navigation and language selection.
- **Emergency Preparedness:** early communication about incoming emergency patients.
- **Patient-Centred Approach:** simplified access to healthcare information and services.
- **Hospital Coordination:** supports organisation of everyday hospital activities.

---

## Tech Stack

| Technology | Purpose |
|---|---|
| **HTML** | Website structure and content |
| **Tailwind CSS** | Styling and responsive layouts |
| **JavaScript** | Interactivity, calculations, search, filters, charts, voice navigation and alerts |
| **Browser Storage** | Temporary demo data and camera settings |

No backend or build step is required for the prototype.

---

## Getting Started

### Prerequisites
- A modern web browser (Chrome, Edge or Firefox recommended).
- Microphone access for the voice assistant.
- Camera access for the camera-test feature.
- Internet connection if Tailwind CSS is loaded from a CDN.

### Run Locally

```bash
# 1. Clone the repository
git clone <your-repository-url>
cd love-with-care

# 2. Open the site
# Option A: double-click index.html
# Option B: serve it locally (recommended, some browser features need http/https)
npx serve .
# or
python -m http.server 8000
```

Then open `http://localhost:8000` (or the URL shown) in your browser.

> Note: Voice recognition and camera access usually work best over `localhost` or HTTPS.

---

## Usage Guide

1. **Pick a language** and optionally use the voice assistant to navigate.
2. **Explore services** with search and category filters.
3. **Request an appointment** and send the prepared WhatsApp message.
4. **Run a health check**, then save readings and view trend charts.
5. **Manage records** such as patient summaries, medicines, attenders and blood donors.
6. **Raise an emergency alert** with patient, severity, location and ETA details.
7. **Hospital staff** can use the operations, CCTV and stock sections.

---

## Data and Storage

All records (patients, donors, readings, attenders, camera settings and so on) are stored **only in the current browser's storage**. They are:

- Not shared between devices or users.
- Not connected to any hospital database.
- Lost if browser data is cleared.

Do **not** enter real, sensitive patient data in this prototype.

---

## Project Status and Disclaimer

Love With Care is currently a **frontend prototype** demonstrating its major features.

- Health screening is an informational aid, **not a medical diagnosis**.
- Appointment requests require hospital confirmation.
- Donor eligibility and availability must be verified.
- Emergency alerts **do not replace** contacting emergency services.
- Live hospital integrations and production-grade security are future enhancements.

---

## Future Enhancements

- [ ] Secure centralised patient database
- [ ] Hospital-wide real-time emergency notifications
- [ ] Secure staff authentication and role management
- [ ] Live bed and medicine availability integration
- [ ] Improved multilingual support
- [ ] Secure medical record access and management
- [ ] Integration with authorised hospital CCTV systems
- [ ] Data encryption, consent management and audit logs

---

## Our Vision

To create a connected healthcare ecosystem where patients can access essential services easily and hospitals can coordinate care more efficiently.

---

## Contributing

Contributions, ideas and feedback are welcome.

1. Fork the repository.
2. Create a feature branch: `git checkout -b feature/your-feature`
3. Commit your changes: `git commit -m "Add your feature"`
4. Push the branch: `git push origin feature/your-feature`
5. Open a Pull Request.

---

## License

Add your preferred license here (for example, MIT) and include a `LICENSE` file.

---

**LOVE WITH CARE - Every Second Matters. Every Patient Deserves Care.**
