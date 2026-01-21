# MINIMUM VIABLE PRODUCT (MVP)
## Telehealth Platform for Rural Barangay with AI-Assisted Triage
### (MoSCoW Prioritization)

---

## I. MVP DESIGN PRINCIPLES (NON-NEGOTIABLE)

The MVP is designed to:
- Function in low-resource, low-bandwidth rural barangay settings
- Position AI as a Decision Support System (DSS), not an autonomous diagnostic tool
- Be deployable for extension activities within 1–2 barangays
- Produce measurable research outputs (accuracy, usability, effectiveness)
- Be ethically compliant and auditable

---

## II. USER ROLES (MVP SCOPE)

| Role | Description |
|------|-------------|
| **Patient** | Barangay resident requesting telehealth support |
| **Barangay Health Worker (BHW)** | First-level health worker conducting assisted triage |
| **Nurse / Doctor** | Licensed professional validating triage and consultations |
| **System Administrator** | User management, system configuration |

---

## III. MoSCoW PRIORITIZATION OVERVIEW

| Priority | Meaning |
|----------|---------|
| **Must Have** | Core system; without these, the system fails |
| **Should Have** | Important but not mission-critical |
| **Could Have** | Value-adding; can be deferred |
| **Won't Have (for MVP)** | Explicitly excluded to prevent scope creep |

---

## IV. MUST HAVE FEATURES (CORE MVP)

These features define the MVP and are required for research, extension, and JC-3 defensibility.

### A. Patient & Case Intake Module
**Priority:** MUST HAVE

**Features:**
- Basic patient registration (name, age, sex, barangay)
- Consent capture (data use and telehealth disclaimer)
- Symptom input via structured questionnaire
- Medical history (basic comorbidities)

**Justification:**
- Required for ethical compliance
- Enables standardized data collection for AI triage
- Supports research validity

---

### B. AI-Assisted Triage Engine (Decision Support)
**Priority:** MUST HAVE

**Features:**
- Rule-based + weighted scoring triage logic
- Risk level classification:
  - Emergency
  - Urgent
  - Non-urgent
  - Home care / monitoring
- Explainable output (factors contributing to risk score)
- Human override mechanism

**Justification:**
- Core research contribution
- Publishable DSS artifact
- Supports BHW decision-making

---

### C. Teleconsultation (Low-Bandwidth)
**Priority:** MUST HAVE

**Features:**
- Secure text-based chat
- Asynchronous messaging
- Consultation log storage

**Justification:**
- Works in low-connectivity environments
- Essential for extension deployment
- Avoids reliance on video infrastructure

---

### D. Role-Based Access Control
**Priority:** MUST HAVE

**Features:**
- Separate access for patients, BHWs, clinicians, admin
- Permission-based data visibility
- Audit logging

**Justification:**
- Required for data privacy compliance
- Enables ethical research and extension use

---

### E. Electronic Health Record (Basic EHR)
**Priority:** MUST HAVE

**Features:**
- Patient visit history
- Triage results
- Consultation notes
- Referral records

**Justification:**
- Supports continuity of care
- Enables longitudinal research analysis

---

### F. Referral & Escalation Workflow
**Priority:** MUST HAVE

**Features:**
- Automatic flagging of high-risk cases
- Manual referral to RHU / hospital
- Status tracking (pending, referred, resolved)

**Justification:**
- Aligns with DOH telehealth governance
- Demonstrates real-world healthcare integration

---

### G. Data Security & Privacy Controls
**Priority:** MUST HAVE

**Features:**
- Authentication and authorization
- Encrypted data storage and transmission
- Consent and privacy notices

**Justification:**
- Mandatory under RA 10173
- Required for ethics approval and JC-3 validation

---

## V. SHOULD HAVE FEATURES (IMPORTANT BUT NON-BLOCKING)

These features strengthen usability and impact but can be completed after core MVP.

### H. Appointment Scheduling
**Priority:** SHOULD HAVE

- Schedule teleconsultations
- Queue management for clinicians

**Value:**
- Improves workflow efficiency
- Enhances user satisfaction metrics

---

### I. Basic Analytics Dashboard
**Priority:** SHOULD HAVE

- Case counts by urgency
- Common symptoms
- Referral rates

**Value:**
- Supports extension reporting
- Enables secondary research outputs

---

### J. SMS Notifications (Optional Gateway)
**Priority:** SHOULD HAVE

- Case status updates
- Appointment reminders

**Value:**
- Useful for low-smartphone penetration areas

---

## VI. COULD HAVE FEATURES (VALUE-ADDING, DEFERRABLE)

These features are not required for MVP success but can enhance innovation later.

### K. Voice or Video Consultation
**Priority:** COULD HAVE

- Optional real-time calls

**Note:**
- Bandwidth-dependent
- Not required for MVP publication or extension

---

### L. Multi-Language Support
**Priority:** COULD HAVE

- Local dialect interface

**Note:**
- Enhances inclusivity
- Not mandatory for pilot barangay

---

### M. Offline Data Capture with Sync
**Priority:** COULD HAVE

- Temporary offline mode
- Auto-sync when online

**Note:**
- Technically complex
- Can be introduced in Phase 2

---

## VII. WON'T HAVE (EXPLICITLY OUT OF MVP)

These features are intentionally excluded to protect scope, ethics, and research clarity.

### N. Automated Medical Diagnosis
**Status:** WON'T HAVE

- No disease diagnosis
- No prescription generation

**Reason:**
- Ethical and legal risk
- Violates telehealth and AI governance standards

---

### O. Wearable or IoT Device Integration
**Status:** WON'T HAVE

- No sensor data input

**Reason:**
- Not required for triage MVP
- Adds cost and complexity

---

### P. Insurance, Billing, or Payment Systems
**Status:** WON'T HAVE

- No PhilHealth or payment modules

**Reason:**
- Not relevant to research and extension objectives

---

## VIII. FINAL MVP FEATURE PRIORITIZATION SUMMARY

| MoSCoW | Feature Count | Purpose |
|--------|---------------|---------|
| **MUST** | 7 | Core system & research artifact |
| **SHOULD** | 3 | Workflow & impact enhancement |
| **COULD** | 3 | Optional future innovation |
| **WON'T** | 3 | Scope and risk control |
