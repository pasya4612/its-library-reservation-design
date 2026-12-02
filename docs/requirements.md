# Requirements and acceptance criteria

Based on the original use case, class diagram and UC-01 activity/sequence reports. This is a design specification; requirements have not been implemented or integration-tested.

| ID | Requirement | Acceptance criterion |
| --- | --- | --- |
| UC-01 | Student registration | Valid unique student record can create an inactive account; email activation changes account status. |
| UC-02 | Sign-in | Active account can sign in and access permitted features; invalid credentials do not grant access. |
| UC-03 | View catalogue | Browse book details and filter category, year or availability. |
| UC-04 | Search books | Query by relevant metadata; results identify current availability. |
| UC-04a | Check stock | Search shows availability or estimated availability. |
| UC-05 | Reserve book | A valid reservation request is accepted only after required eligibility checks. |
| UC-05a | Validate loan limit | Existing active loans and outstanding reservations are counted against configured borrowing limit. |
| UC-05b | Verify student identity | Required evidence is reviewed; use test identities only in demonstrations. |
| UC-06 | Cancel booking | Cancelling an eligible reservation releases the reserved copy. |
| UC-06a | Expire uncollected booking | An approved booking expires after a configured collection deadline. |
| UC-07 | Reservation status | Student can view their own current status and loan history. |
| UC-08 | Staff verification | Staff may approve or reject pending requests after checking availability and membership. |
| UC-09 | Collect book | Approved, unexpired reservation can transition to a loan after verification. |
| UC-09a | Verify receipt | Staff checks a receipt against the matching approved reservation. |
| UC-10 | Record loan | The system records the loan and updates inventory availability. |
| UC-10a | Notification | A notification containing relevant loan details may be sent after successful processing; failed delivery is tracked. |
| UC-11 | Return book | A returned book becomes available; any late fine is recorded according to the library policy. |

## Open requirement

The source report gives two different collection deadlines (1×24 hours in the introduction and summary, 2×24 hours in the detailed UC-06a). The reconstructed lifecycle leaves the value as a configurable pickup deadline. Actual duration requires stakeholder confirmation.

## Actors

Student, library staff, reservation system, email notification service, messaging notification service. The original model contains a class diagram and use case diagram, preserved in the StarUML file.

## Data privacy

Data collection, document verification, retention, and access permissions must be defined before implementation. No real student card images, authentication details, or personal contact data belong in a portfolio demonstration.
