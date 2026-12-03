# Research Visit Access Plan v1.1: files for study systems

The one-page Research Visit Access Plan ([`../Access_Plan_Template_DRAFT_v1.1.pdf`](../Access_Plan_Template_DRAFT_v1.1.pdf)), in two formats that study teams can load instead of retyping it. Same questions, same order; every question is optional, because the plan records only what the participant chooses to share. DBbun LLC. License: CC BY 4.0.

| File | For | How to use it |
|---|---|---|
| `Access_Plan_v1.1_REDCap_DataDictionary.csv` | REDCap, the survey and data tool many research teams use | In REDCap: Project Setup, Data Dictionary, upload the file (or add it to an existing project as a new form). One form, 38 fields. |
| `Access_Plan_v1.1_FHIR_Questionnaire.json` | Health record and research systems that use FHIR (Fast Healthcare Interoperability Resources, version R4), the HL7 standard for exchanging health data | Load it as a Questionnaire resource; answers are stored as a QuestionnaireResponse. |

## What differs from the paper form
- Where the paper question lists choices (for example "phone, text, email, mail", or "pictures, audio, or short step-by-step text reminders"), the files offer those choices as tick boxes. Everything else is a free-text box, as on paper.
- Yes/no questions are yes/no fields; two of them ("Is the drop-off point close enough to the door?" and "Will a caregiver or companion come?") also allow "Not sure".
- Two follow-up questions appear only when they apply: "What should we plan for them?" (if a companion is coming) and "Sent to your doctor too?" (if the person wants results).
- One added box: "Anything else about tests?"
- The REDCap file marks "Who else may we contact" as an identifier, because it may hold other people's names.

## Checks
- FHIR file: checked with the official HL7 FHIR validator (validator.fhir.org, FHIR R4 4.0.1) on 2026-12-02: no errors, warnings or notes. The same validator flagged a deliberately broken copy, so the check works.
- REDCap file: checked by script against the data dictionary format (record_id first, field names, field types, choice lists, follow-up logic). **Not yet test-loaded into a REDCap project**; please report any import problem.

## Related standard question (not used in this form)
LOINC (a standard code set for health questions and results) has a code for a common screening question about transportation: 93030-5, "Has lack of transportation kept you from medical appointments, meetings, work, or from getting things needed for daily living" (confirmed in the National Library of Medicine's LOINC lookup, 2026-12-02). Teams that already ask it can keep it next to the access plan. The access plan's Travel questions ask something different (how the person will get to this visit, and what the study should arrange), so they are not given that code.

No diagnosis codes are used: the plan asks what a person needs, not their diagnosis.

*AI disclosure: converted from the one-page template with Claude (model claude-opus-5-5, Anthropic) and reviewed by the author. Not reviewed or endorsed by NIH.*
