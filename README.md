# MLS Spatial — NSW Cadastral Search Service

A FastAPI service that queries NSW Spatial Services APIs to return cadastral
lots, survey plans, and survey marks for a given address — built for a land
surveying firm to speed up the manual cadastral research that precedes every
job.

<img width="800" height="450" alt="Cadastral search result" src="https://github.com/user-attachments/assets/b207a83e-a027-48a0-a022-bf34d3fe87e1" />

## Overview

Before a surveyor can start a job, they need to pull together the cadastral
picture of a site — nearby lots, relevant survey plans, existing survey
marks, and reference documents. Done manually, that's a lot of clicking
through government portals and cross-referencing plan numbers. MLS Spatial
automates it: give it an address, and it returns a structured, mapped, and
documented cadastral picture in seconds, plus a full report (including
downloaded plan PDFs) in a few minutes for more thorough jobs.

## What it does

- **Address → cadastral data** — resolves a plain-text NSW address to lots,
  survey plans, and nearby survey marks via the NSW Spatial Services APIs
- **Automatic GDA2020 MGA zone detection** — correctly handles NSW's zone
  boundaries without manual lookup
- **Generated cadastral drawings** — colour-coded PNG drawings of the search
  result, plus CRE (Cadastral Record Enquiry) map images
- **Plan document retrieval** — automatically locates and downloads the
  relevant survey plan PDFs from a personal Google Drive folder used to
  store plan documents
- **GeoJSON output for CAD integration** — returns a full GeoJSON
  FeatureCollection of the search result, enabling automated rendering of
  lots directly in AutoCAD/Civil 3D via a separate add-in
- **REST API** — exposes search, mapping, and plan/mark lookups as
  endpoints, enabling integration with other internal tools (e.g. an
  AutoCAD/Civil 3D add-in)
- **Console app** — a simple interactive interface for day-to-day use by
  non-developers

## Architecture

```
                ┌─────────────────────┐
   address ────▶│   FastAPI service   │
                │  (search, mapping,  │
                │   plan/mark lookup) │
                └──────────┬──────────┘
                           │
          ┌────────────────┼────────────────┐
          ▼                ▼                 ▼
  NSW Spatial Services  Drawing/CRE      Google Drive
      APIs (lots,        map render      (personal plan
   plans, survey marks)                   folder)
```

**Stack:** FastAPI · Python · Docker · GDA2020/MGA geodesy · Google Drive
API · `pytest` with mocked HTTP fixtures · GitHub Actions CI (170+ passing
tests)

## Technical highlights

**GDA2020 MGA zone detection**
NSW spans multiple MGA zones under the GDA2020 datum. Rather than requiring
the user to know or specify a zone, the service automatically determines the
correct zone from the search coordinates, so coordinate transformations are
always correct without manual input.

**Fully mocked, deterministic test suite**
All 170+ tests run against mocked HTTP responses (via the `responses`
library) using fixture JSON captured from real API responses — meaning the
full suite runs in CI with no network access and no dependency on the NSW
Spatial Services APIs being up, while still testing real-world response
shapes.

**Multi-source pipeline orchestration**
A single search coordinates three independent external systems — the NSW
Spatial Services APIs (lots, plans, survey marks), a custom map/drawing
renderer, and a personal Google Drive folder used for plan storage — into
one consolidated report and folder of outputs, handling partial failures
(e.g. a plan PDF that isn't in the folder) gracefully rather than failing
the whole search.

**Dockerised service, native console client**
The FastAPI service runs fully isolated in Docker, while the console app
runs natively against it over HTTP — letting non-technical staff run
day-to-day searches via a simple prompt-driven interface without needing a
local Python environment themselves.

## Example: automatic MGA zone resolution

```python
# Simplified from the actual zone resolution logic
def resolve_mga_zone(longitude: float) -> int:
    """Determine the correct GDA2020 MGA zone for a given longitude."""
    zone = int((longitude + 180) / 6) + 1
    if not (54 <= zone <= 56):  # NSW spans zones 54-56
        raise ValueError(f"Longitude {longitude} falls outside NSW MGA zones")
    return zone
```

## Notes

This is a showcase repository — the full source (including internal
deployment configuration and API endpoint details) is private. This README
documents the architecture and my technical contributions. Happy to walk
through any part of the system in more detail.
