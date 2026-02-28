# Dental Check-Up AI App - Comparison Spec (V1 Baseline)

## A) One-page summary of the app idea

**One sentence purpose:**  
This app captures and structures dental diagnostic data, then generates an editable patient synopsis (risk + prognosis), a treatment roadmap, dentist red flags, clinical documentation text, and a priced treatment plan/report for the patient.

### Why this app matters
- Current dental workflows are fragmented across paper forms, charting tools, and manual notes.
- Clinicians lose time synthesizing high-volume, nuanced data (history + exam + radiology + charting).
- A mobile, device-agnostic tool can standardize UK-style diagnostics and accelerate decisions from **overview -> detail**.

### Target users and how they use it
- **Dentist (primary user):** review data, chart findings, validate AI outputs, adjust risk/prognosis, finalize roadmap and treatment plan.
- **Assistant or AI scribe:** enter structured findings during consultation.
- **Receptionist / treatment coordinator:** use approved roadmap/plan to support follow-up, forms, and patient communication.
- **Patient:** receive understandable oral-health report, roadmap, education materials, and treatment options.

### Core workflow concept
1. **Inputs:** Medical history, dental history, check-up findings, radiographs, (later: full perio chart, photos).
2. **Processing:** Rule engine maps findings into diagnostic domains and chart markers; runs consistency checks and red flags.
3. **Outputs:**  
   - Dentist-facing: data summary, diagnostic opinion by domain, risk/prognosis, documentation text.  
   - Patient-facing: roadmap, health report, treatment options with costs/visits/duration/alternatives.

### Diagnostic domains to support
- Medical concerns (+ ASA)
- TMJ
- Functional
- Biomechanical
- Periodontal
- (Future/extended: morphological, dentofacial, occlusion split views if needed by clinic templates)

### Principles for V1
- Dentist remains decision owner; AI suggestions are editable.
- Structured capture first, automation second.
- Hard validation for chart consistency (tooth-level logic).
- Output must be usable immediately (copy/paste into existing documentation systems, PDF/email/print).

---

## B) Simple first-version scope checklist (for comparing your current draft)

Use this as a **pass/fail comparison** against the existing app.

### Must-have (Day 1)
- [ ] Patient profile + visit record created.
- [ ] Medical History form captured (including meds, allergies, smoking/alcohol, key systemic risks, ASA support).
- [ ] Dental History form captured (36-question style, chief concern, past treatment context).
- [ ] **Dental chart is mandatory** and supports tooth-level findings (missing tooth, implants, restorations, caries, cracks, etc.).
- [ ] Data-collection sections available: neck/face, intraoral, functional, biomechanical, periodontal (at least BPE/BOP-lite), radiological, PA X-ray assessment.
- [ ] Rule engine supports configurable **IF -> THEN** mapping from findings to:
  - [ ] Dental chart markers
  - [ ] Diagnostic opinion sections
  - [ ] Risk and prognosis suggestions
  - [ ] Red flags/referral prompts
- [ ] Consistency checks exist (examples):
  - [ ] Finding recorded on a tooth marked as missing -> warning
  - [ ] Secondary caries/restoration issues without restoration context -> warning
- [ ] Auto-generated, editable **Patient Synopsis** produced from captured data.
- [ ] Auto-generated, editable **General Roadmap** (problem priority + sequence of treatment).
- [ ] Auto-generated dentist documentation text (ready to paste into external clinical software).
- [ ] Export/Share: printable and email-ready summary.

### Nice-to-have (later)
- [ ] Full periodontal charting module (probing depths, full periodontal workflow).
- [ ] Patient online pre-visit forms portal.
- [ ] Patient health report with richer visual explanations.
- [ ] Fully editable chart anatomy (add/move/customize teeth).
- [ ] Automated article/brochure recommendations per diagnosis.

### Out of scope for now
- [ ] Calendar/scheduling system
- [ ] Full booking system
- [ ] Full clinic-management suite (staff schedules, complete practice CRM like Dentally)

---

## C) Step-by-step user flow (before, during, after check-up)

### 1) Before check-up
1. Patient receives and submits Medical + Dental History forms.
2. System pre-flags missing required answers and high-risk medical alerts.
3. Dentist/assistant reviews forms before chairside exam.

### 2) During check-up
1. Assistant/AI enters structured findings in real time:
   - Neck/face (LN, palpation, TMJ signs, range of motion)
   - Intraoral/pathology
   - Functional
   - Biomechanical
   - Periodontal (lite in V1; full later)
   - Radiological + PA assessments
2. Dentist/assistant updates dental chart simultaneously.
3. Rule engine evaluates dependencies and IF/THEN logic, updates:
   - chart annotations,
   - diagnostic domains,
   - risk/prognosis draft,
   - red-flag prompts.
4. System produces draft Patient Synopsis + high-level treatment options.
5. Dentist discusses findings, risks, prognosis, and broad sequence (roadmap) with patient.

### 3) After check-up
1. Dentist reviews and approves/edits generated outputs.
2. System finalizes:
   - Clinical documentation note (paste-ready),
   - Patient oral-health report,
   - Detailed treatment plan (costs, visits, duration, alternatives, treatment consent context).
3. Results shared digitally (email/portal) and optionally printed.
4. Coordinator uses approved roadmap/plan for next-step guidance.

---

## D) Assumptions and open questions

### Assumptions
- V1 must work on mobile/tablet/laptop (responsive web app).
- AI outputs are always editable before finalization.
- UK diagnostic standards/templates are configurable per clinic.
- Each exam finding can be mapped to one or more destinations (chart, synopsis, diagnostic opinion, referral warning).

### Open questions to resolve before build/compare sign-off
1. Is **full perio chart mandatory in V1**, or is BPE/BOP-lite acceptable for V1 with full perio in V1.1?
2. Which risk scale is final for each domain (Low/Moderate/High only, or numeric score + label)?
3. What exact legal format is required for treatment consent text in target clinics?
4. Should patient-facing report language be auto-simplified (plain language mode)?
5. Is bilingual output (PL/EN) required in V1?
6. Must documentation be only copy/paste text, or also direct integration/API with current practice software?
7. What is the minimum required pricing logic in V1 (manual line items vs. rule-based estimator)?
8. Which alerts are blocking vs. non-blocking (e.g., missing mandatory chart fields)?
9. Which user role can edit template logic (dentist owner only vs. role-based permissions)?
10. Is receptionist/coordinator workflow needed in V1 UI, or only dentist + assistant screens first?

---

## E) Clear “what to build first” plan

### Phase 1 - Structured data capture + mandatory chart (foundation)
Build first:
1. Patient/visit model.
2. Medical + Dental history intake forms.
3. Chairside check-up form sections.
4. Dental chart engine with tooth-level annotation.
5. Required-field validation and save/reopen workflow.

**Exit criteria:** complete exam can be captured reliably with mandatory dental chart.

### Phase 2 - Rules + synthesis (clinical intelligence)
Build:
1. Configurable IF/THEN rule layer (user-programmable mappings).
2. Consistency checks and red flags.
3. Auto-draft Patient Synopsis.
4. Domain risk/prognosis suggestions (editable by dentist).
5. General roadmap generator.

**Exit criteria:** app converts raw findings into a coherent, editable clinical summary.

### Phase 3 - Outputs for real-world use (delivery)
Build:
1. Documentation text export (copy/paste-ready).
2. Patient report output (email + print/PDF).
3. Detailed treatment plan builder (costs, visits, duration, alternatives).
4. Approval/finalization workflow for dentist.

**Exit criteria:** one end-to-end check-up produces clinician-ready and patient-ready outputs.

### Phase 4 - Next upgrades
- Full perio charting.
- Online patient pre-forms.
- Advanced chart customization.
- Educational article/brochure auto-linking.

