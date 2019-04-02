## Sample Summary Markdown Template…

### All Required Coded Elements:

1.  **[CareTeam.status](https://build.fhir.org/ig/HL7/US-Core-R4/StructureDefinition-us-core-careteam-definitions.html#CareTeam.status)**

<!-- end list -->

  - **required**
  - http://hl7.org/fhir/ValueSet/care-team-status ( proposed, \#\#
    Sample Summary Markdown Template…

### All Required Coded Elements:

1.  **[CareTeam.status](https://build.fhir.org/ig/HL7/US-Core-R4/StructureDefinition-us-core-careteam-definitions.html#CareTeam.status)**

<!-- end list -->

  - **required**
  - http://hl7.org/fhir/ValueSet/care-team-status ( proposed, active,
    suspended, inactive, entered-in-error)

<!-- end list -->

1.  **[CareTeam.participant.role](https://build.fhir.org/ig/HL7/US-Core-R4/StructureDefinition-us-core-careteam-definitions.html#CareTeam.participant.role)**

<!-- end list -->

  - extensible
  - max binding = true
  - http://hl7.org/fhir/us/core/ValueSet/us-core-careteam-provider-roles

<!-- end list -->

1.  **[MedicationStatement.status](https://build.fhir.org/ig/HL7/US-Core-R4/StructureDefinition-us-core-medicationstatement-definitions.html#MedicationStatement.status)**

<!-- end list -->

  - **required**
  - http://hl7.org/fhir/ValueSet/medication-statement-status ( active,
    completed, entered-in-error, intended, stopped, on-hold,
    **unknown**, not-taken)

<!-- end list -->

1.  **[MedicationStatement.medication\[x\]](https://build.fhir.org/ig/HL7/US-Core-R4/StructureDefinition-us-core-medicationstatement-definitions.html#MedicationStatement.medication%5Bx%5D)**

<!-- end list -->

  - extensible
  - http://hl7.org/fhir/us/core/ValueSet/us-core-medication-codes
    active, suspended, inactive, entered-in-error)