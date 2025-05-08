# 🧾 Guided Interview: Tenant Response to Requests for Admission (RFAs)

> 📌 Purpose: Help tenants draft accurate responses to Requests for Admission in landlord-tenant cases using plain language.  
> ⚠️ Disclaimer: This tool is not a substitute for legal advice. This is for Legal Tech Developers
> About This Interview Flow
> This guided questionnaire is designed to collect structured, plain-language responses from tenants who have received Requests for 
> Admission (RFAs) in landlord-tenant disputes. The form intentionally avoids legal jargon and does not require prior legal knowledge. Its > purpose is to empower tenants to provide relevant facts and narrative context in their own words. Once completed, the responses are 
> reviewed by a human attorney and also processed by an integrated back-end system that uses both Natural Language Processing (NLP) and 
> Symbolic AI. These systems work together to generate appropriate legal responses—admissions, denials, or objections—aligned with
> California Civil Discovery rules. This hybrid human+AI pipeline ensures legal accuracy while reducing the burden on self-represented 
> litigants.

---

## 🟦 Section 1: Basic Information
<!-- Collect contact and case metadata -->

- **Your Full Name**  
  `Text input: full_name`

- **Landlord’s Name or Property Management Company**  
  `Text input: landlord_name`

- **Property Address**  
  `Multiline text input: property_address`

- **County or Court Location**  
  `Text input: court_location`

- **Case Number (if available)**  
  `Text input: case_number`

- **Date You Received the RFAs**  
  `Date picker: rfa_received_date`

- **Best Way to Contact You**  
  - `Email: email_address`
  - `Phone: phone_number`

---

## 🟩 Section 2: Lease Details
<!-- Lease structure affects admissibility and defenses -->

- **Type of Lease Agreement**
  - ☐ Month-to-Month
  - ☐ Fixed-Term (e.g., 1-year)
  - ☐ Verbal / Oral Agreement
  - ☐ Other: `Text input: lease_type_other`

- **Lease Start and End Dates**  
  - `Start Date Picker: lease_start_date`  
  - `End Date Picker: lease_end_date`

- **Is the Lease in Writing?**  
  - ☐ Yes  
  - ☐ No  
  - ☐ Not Sure

- **Monthly Rent Amount**  
  `Currency input: monthly_rent`

- **How Do You Pay Rent?**
  - ☐ Online Portal
  - ☐ Check or Cash
  - ☐ Money Order
  - ☐ Other: `Text input: rent_payment_method`

---

## 🟥 Section 3: Dispute & Notices Received
<!-- Understand full notice history and trigger legal logic -->

- **What Written Notices Have You Received From the Landlord?**  
  > Select all that apply. If you're not sure, check the document titles or headers.
  - ☐ 3-Day Notice to Pay Rent or Quit  
  - ☐ 3-Day Notice to Perform Covenant or Quit (e.g., fix a lease violation)  
  - ☐ 30-Day or 60-Day Notice to Terminate Tenancy  
  - ☐ Lease Violation Warning  
  - ☐ Notice of Rent Increase  
  - ☐ Notice of Entry or Inspection  
  - ☐ Habitability or Repair-Related Notice  
  - ☐ Court Summons and Complaint (Eviction Lawsuit)  
  - ☐ Other: `Text input: notice_type_other`

- **Date of the Most Recent Notice You Received**  
  `Date picker: most_recent_notice_date`

- **Have You Been Served With a Summons and Complaint for Eviction?**
  - ☐ Yes → `Text input: date_served`  
  - ☐ No  
  - ☐ Not Sure

- **Has a Court Hearing Been Scheduled?**
  - ☐ Yes → `Text input: hearing_date`  
  - ☐ No  
  - ☐ Not Sure

- **What Is the Landlord Asking You to Admit in the RFAs?**  
  > Examples: “Admit you owe $1,200,” “Admit you violated the lease.”  
  `Multiline text input: rfa_claim_summary`

---

## 🟨 Section 4: Key Facts for Your Defense
<!-- Gather defenses and supporting facts -->

- **Do You Dispute Any of the Landlord's Claims?**
  - ☐ Yes  
    `Text input: dispute_explanation`
  - ☐ No

- **Do You Still Live at the Property?**
  - ☐ Yes  
  - ☐ No – `Text input: move_out_date`

- **Proof You Have (check all that apply):**
  - ☐ Lease Agreement
  - ☐ Rent Receipts
  - ☐ Photos/Videos (e.g., mold, damage)
  - ☐ Inspection Reports or Repair Requests
  - ☐ Texts/Emails with Landlord
  - ☐ Witness Statements (e.g., neighbors, roommates)
  - ☐ Other: `Text input: other_evidence`

---

## 🟧 Section 5: Upload Required Documents

- **Upload the RFA Document(s) You Received**
  `File upload: required_rfa_documents`

- **Upload Supporting Documents**  
  > You may upload multiple files.
  - Lease Agreement
  - Rent Receipts
  - Communication Logs (texts/emails)
  - Photos
  - Court Filings or Notices
  - Other Proofs

---

## 🟪 Section 6: Review & Confirmation

- **Summary of Your Responses**
  > (Auto-generated preview of all inputs for confirmation)

- **Do You Want a Copy of Your Draft Response?**
  - ☐ Yes, email it to me
  - ☐ No

- **Final Acknowledgment**
  > “I understand this tool generates a draft only and is not legal advice.”
  - ☐ I Agree

- **Submit & Generate My Draft**
  `Button: [Generate Response Packet]`

---

## 📌 Notes for Developers / Designers

<!-- Implementation notes -->

- All steps should include a **progress bar** (e.g., "Step 3 of 6").
- Include **tooltips** or info icons (ℹ️) for legal terms like *"RFAs"*, *"Summons"*, *"Lease Violation"*, etc.
- All logic should be built for **modular branching**:
  - “Eviction” selection triggers *court-related questions*.
  - “Lease Violation” triggers *lease provision inputs*.
  - “Multiple notices” allows upload of each and assignment of response text.
- Plan to output:
  - ✅ Draft RFA Response (admit/deny/object)
  - 📋 Filing checklist (e.g., mail via certified mail)
  - 🗓️ Deadline reminder (based on RFA receipt date)
- Add **language toggle (English/Spanish)** and screen-reader support.
- Integrate **Save & Resume** via local storage or user login.

---
## 🏗️ System Architecture: Guided RFA Interview + AI Processing Pipeline

```plaintext
                          ┌─────────────────────────────┐
                          │   Tenant Interview Module   │
                          │  (Plain-Language Web Form)  │
                          └────────────┬────────────────┘
                                       │
                     User inputs (structured + free text)
                                       │
                                       ▼
          ┌────────────────────────────────────────────────────┐
          │     Intake Parser & Validator (Client-Side JS)     │
          │  - Validates required fields                       │
          │  - Normalizes dates, lease types, yes/no flags     │
          └────────────┬───────────────────────────────────────┘
                       │
         Structured JSON Document (tenant_responses.json)
                       │
                       ▼
┌────────────────────────────────────────────────────────────────────┐
│            Server-Side Review + Dual AI Processing Stack           │
├────────────────────────────────────────────────────────────────────┤
│  1. 🔍 Human Attorney Review (Optional layer for pro bono projects)│
│     - Reviews facts and evidence                                   │
│     - Confirms applicability of objections and defenses            │
│                                                                    │
│  2. 🤖 AI Pipeline                                                  │
│    ├─ NLP Engine (e.g., GPT-based):                                │
│    │   - Summarizes tenant's claims                                │
│    │   - Detects linguistic intent (e.g., dispute, defense, denial)│
│    ├─ Symbolic AI / Rule Engine (e.g., ASP or IDP-Z3):             │
│    │   - Applies formal legal rules (CCP §§ 2033.210–2033.280)     │
│    │   - Flags inconsistencies and legal exceptions                │
│    │   - Outputs logical conclusion: admit / deny / object         │
└────────────┬───────────────────────────────────────────────────────┘
             │
    Final Output: Draft RFA Response Packet (.pdf / .docx)
             │
             ▼
   ┌────────────────────────────────────────────┐
   │   Filing & Service Guidance + Checklist    │
   └────────────────────────────────────────────┘

```
---

## 🔄 Next Steps After Draft

Once the draft is generated, the system should also:

- Offer a **PDF download of the full draft**
- Provide **instructions for mailing, filing, and deadlines**
- Highlight any missing or weak areas needing clarification

---
