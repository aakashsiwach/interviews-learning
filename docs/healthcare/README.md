# Healthcare Technology & Interoperability

These are interview-preparation notes for healthcare technology topics discussed in chat. Treat regulatory and implementation details carefully; confirm the applicable jurisdiction, contract, and current standards before giving compliance advice.

## 1. What is HIPAA?

HIPAA is a United States law that includes requirements for protecting certain health information. Its Privacy Rule addresses permitted uses and disclosures of protected health information (PHI); its Security Rule establishes safeguards for electronic PHI; and its Breach Notification Rule addresses notification following breaches.

A software engineer should understand access control, least privilege, audit logging, encryption, secure transmission, data minimization, and incident handling. HIPAA applicability depends on the organization and its role; do not say every healthcare application is automatically subject to HIPAA.

## 2. What are common communication methods in healthcare?

Healthcare systems exchange information through several approaches:

- **HL7 v2 messaging:** event-driven messages such as ADT (admission, discharge, transfer), ORM (orders), and ORU (observations/results).
- **FHIR APIs:** RESTful resource-based exchange, commonly using JSON.
- **DICOM:** standard for medical imaging data and related workflows.
- **Direct messaging / secure messaging:** secure clinical information exchange between participating organizations.
- **System integrations:** interfaces, APIs, message brokers, and integration engines connecting EHR/EMR, labs, pharmacies, and other systems.

The appropriate method depends on the systems, workflow, implementation guides, and partner requirements.

## 3. What is HL7 v2?

HL7 Version 2 is a widely used healthcare messaging standard. It represents information in delimited segments and fields. Messages typically have a message type and trigger event.

Examples:
- **ADT:** patient admission, discharge, or transfer events.
- **ORM:** orders.
- **ORU:** observations and results.

A common integration flow is for an EHR or registration system to send an ADT message to another system through an interface engine. The receiving system validates, maps, processes, and acknowledges the message.

## 4. What is FHIR?

FHIR (Fast Healthcare Interoperability Resources) is a standard for exchanging healthcare information using modular resources and modern web technologies. Implementations commonly expose RESTful APIs and use JSON or XML.

Common resources include:
- Patient
- Practitioner
- Encounter
- Observation
- Condition
- Medication
- MedicationRequest
- DiagnosticReport
- ServiceRequest
- Organization

FHIR resources are linked by references and can be grouped into Bundles. Real implementations also rely on profiles, terminology bindings, implementation guides, and often SMART on FHIR / OAuth-based authorization.

## 5. HL7 v2 vs FHIR

| HL7 v2 | FHIR |
|---|---|
| Message and segment oriented | Resource oriented |
| Commonly delimited text messages | Commonly REST APIs with JSON/XML |
| Widely used for event-driven hospital integrations | Designed to support modern interoperable APIs and exchange |
| Often integrated through interface engines | Often integrated through API gateways and FHIR servers |

They coexist in many healthcare environments. A system may receive HL7 v2 and map it to FHIR resources, or translate FHIR requests into existing downstream workflows.

## 6. What is the difference between EHR and EMR?

An **EMR** generally refers to a digital record used within a clinical organization or practice. An **EHR** is intended to support a broader longitudinal patient record and interoperability across care settings. Usage varies by vendor and organization, so clarify how the terms are used in a particular environment.

## 7. How would you design healthcare data integration?

I would clarify the workflow and source of truth first. Then define the standard and implementation guide, map fields and terminology, validate identifiers and required data, secure transport and authorization, handle acknowledgements and retries, make processing idempotent, and maintain audit trails and monitoring.

For HL7 v2, account for message control IDs, acknowledgements, duplicate messages, and ordering. For FHIR, validate resource profiles, references, terminology, API authorization, and version compatibility.
