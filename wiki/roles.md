# Roles

**Summary**: LTI 1.3 role vocabularies — three levels (system, institution, context) plus LTI-specific roles. All use full URIs.

**Sources**: `Learning Tools Interoperability Core Specification 1.3 - IMS Global Learning Consortium.md`

**Last updated**: 2026-05-21

---

## Overview

Roles appear in the `https://purl.imsglobal.org/spec/lti/claim/roles` claim as an array of URIs. Can be empty. If not empty, MUST contain at least one role from the vocabularies below.

Use full URIs. Simple names (e.g., `Instructor`) and URN forms are deprecated but recognized for backward compatibility.

Best practice: when specifying a sub-role, also include the principal role.

## System roles

| Core | `http://purl.imsglobal.org/vocab/lis/v2/system/person#Administrator` |
|------|-----------------------------------------------------------------------|
|      | `http://purl.imsglobal.org/vocab/lis/v2/system/person#None` |
| Non-core | `http://purl.imsglobal.org/vocab/lis/v2/system/person#AccountAdmin` |
|          | `http://purl.imsglobal.org/vocab/lis/v2/system/person#Creator` |
|          | `http://purl.imsglobal.org/vocab/lis/v2/system/person#SysAdmin` |
|          | `http://purl.imsglobal.org/vocab/lis/v2/system/person#SysSupport` |
|          | `http://purl.imsglobal.org/vocab/lis/v2/system/person#User` |

Note: URIs using `http://purl.imsglobal.org/vocab/lis/v2/person#` (without `system`) are deprecated.

## Institution roles

| Core | `http://purl.imsglobal.org/vocab/lis/v2/institution/person#Administrator` |
|------|---------------------------------------------------------------------------|
|      | `http://purl.imsglobal.org/vocab/lis/v2/institution/person#Faculty` |
|      | `http://purl.imsglobal.org/vocab/lis/v2/institution/person#Guest` |
|      | `http://purl.imsglobal.org/vocab/lis/v2/institution/person#None` |
|      | `http://purl.imsglobal.org/vocab/lis/v2/institution/person#Other` |
|      | `http://purl.imsglobal.org/vocab/lis/v2/institution/person#Staff` |
|      | `http://purl.imsglobal.org/vocab/lis/v2/institution/person#Student` |
| Non-core | `http://purl.imsglobal.org/vocab/lis/v2/institution/person#Alumni` |
|          | `http://purl.imsglobal.org/vocab/lis/v2/institution/person#Instructor` |
|          | `http://purl.imsglobal.org/vocab/lis/v2/institution/person#Learner` |
|          | `http://purl.imsglobal.org/vocab/lis/v2/institution/person#Member` |
|          | `http://purl.imsglobal.org/vocab/lis/v2/institution/person#Mentor` |
|          | `http://purl.imsglobal.org/vocab/lis/v2/institution/person#Observer` |
|          | `http://purl.imsglobal.org/vocab/lis/v2/institution/person#ProspectiveStudent` |

## Context roles

These are the most commonly used in LTI launches.

| Core | `http://purl.imsglobal.org/vocab/lis/v2/membership#Administrator` |
|------|-------------------------------------------------------------------|
|      | `http://purl.imsglobal.org/vocab/lis/v2/membership#ContentDeveloper` |
|      | `http://purl.imsglobal.org/vocab/lis/v2/membership#Instructor` |
|      | `http://purl.imsglobal.org/vocab/lis/v2/membership#Learner` |
|      | `http://purl.imsglobal.org/vocab/lis/v2/membership#Mentor` |
| Non-core | `http://purl.imsglobal.org/vocab/lis/v2/membership#Manager` |
|          | `http://purl.imsglobal.org/vocab/lis/v2/membership#Member` |
|          | `http://purl.imsglobal.org/vocab/lis/v2/membership#Officer` |

## Context sub-roles

Format: `http://purl.imsglobal.org/vocab/lis/v2/membership/{rolename}#{sub-rolename}`

Example: `http://purl.imsglobal.org/vocab/lis/v2/membership/Instructor#TeachingAssistant`

| Principal role | Available sub-roles |
|---------------|-------------------|
| `Administrator` | `Administrator`, `Developer`, `ExternalDeveloper`, `ExternalSupport`, `ExternalSystemAdministrator`, `Support`, `SystemAdministrator` |
| `ContentDeveloper` | `ContentDeveloper`, `ContentExpert`, `ExternalContentExpert`, `Librarian` |
| `Instructor` | `ExternalInstructor`, `Grader`, `GuestInstructor`, `Lecturer`, `PrimaryInstructor`, `SecondaryInstructor`, `TeachingAssistant`, `TeachingAssistantGroup`, `TeachingAssistantOffering`, `TeachingAssistantSection`, `TeachingAssistantSectionAssociation`, `TeachingAssistantTemplate` |
| `Learner` | `ExternalLearner`, `GuestLearner`, `Instructor`, `Learner`, `NonCreditLearner` |
| `Manager` | `AreaManager`, `CourseCoordinator`, `ExternalObserver`, `Manager`, `Observer` |
| `Member` | `Member` |
| `Mentor` | `Advisor`, `Auditor`, `ExternalAdvisor`, `ExternalAuditor`, `ExternalLearningFacilitator`, `ExternalMentor`, `ExternalReviewer`, `ExternalTutor`, `LearningFacilitator`, `Mentor`, `Reviewer`, `Tutor` |
| `Officer` | `Chair`, `Communications`, `Secretary`, `Treasurer`, `Vice-Chair` |

## LTI-specific roles

`http://purl.imsglobal.org/vocab/lti/system/person#TestUser` — marks a test/preview user (e.g., instructor viewing course as student). Tools may filter from roster and ignore for grading, but should otherwise treat as a real user.

## Mentor role and role_scope_mentor

When `Mentor` role is present, the `role_scope_mentor` claim MAY be included with an array of user IDs that the mentor can access. See [[jwt-claims]].

## Anonymous launch

`roles` claim required even for anonymous users. Send as empty array if no role info available.

## Related pages

- [[jwt-claims]]
- [[context]]
- [[lti-launch-flow]]
