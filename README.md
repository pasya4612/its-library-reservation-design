# ITS Library Reservation System — Software Design

A requirements and UML design case study for online book reservation at ITS Library.

**Tools:** StarUML · Use Case Modeling · Class Modeling · Activity and Sequence Diagrams · Requirements Analysis

## Problem

The original coursework identified long service queues, uncertainty about book availability, and inconsistent manual loan records. A web reservation workflow would allow students to find books remotely and library staff to validate and process requests.

## System design

The design covers student registration and activation, sign-in, catalogue search, stock availability, reservation requests, staff verification, collection, loan recording, notifications and returns. The use case diagram defines interactions between students, staff and supporting services; the class model defines the data relationships. The sequence and activity diagrams describe registration, while the reservation lifecycle describes approval, collection, expiration and return.

The requirements matrix maps the 11 primary use cases and their extensions to acceptance criteria. The collection deadline is configurable because the report contains two different durations.

## Deliverables

- `models/LibraryReservation.mdj` — original StarUML project containing the use case and class diagrams. Open in StarUML.
- `models/registration-sequence.mmd` — editable reconstruction of the UC-01 registration sequence from the report.
- `models/registration-activity.mmd` — editable reconstruction of the UC-01 registration activity diagram.
- `models/reservation-lifecycle.mmd` — additional derived process model describing reservation approval, pickup and return.
- `docs/requirements.md` — functional requirements, use case mapping, acceptance criteria, and known ambiguity.

Mermaid text diagrams are compatible with Mermaid Live Editor and GitHub Markdown Mermaid blocks.

## Scope

This is a **software design project**, not a deployed library application. The StarUML model is the original coursework artifact. Supplementary models and documentation were reconstructed from the original reports for portfolio presentation.

## Academic context

Ary Pasya Fernanda — Software Design, Institut Teknologi Sepuluh Nopember, 2026. All interactions and identity information in these models are conceptual, with no real student credentials or personal files.
