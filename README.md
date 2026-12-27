# Car Rental and Fleet (MongoDB Data Model)

Semester project for **Advanced Databases (NoSQL)** at Astana IT University (Academic Year 2026-2027).

- **Topic:** #15 — Car Rental and Fleet (Astana, Kazakhstan)
- **Group:** SE-2531
- **Team:** Altynbek Yeszhanov (`@AltynbekTuT`), Dayana Rebotunova

## Project Overview

This repository holds the MongoDB data model and course deliverables for a city-wide car rental service in Astana, covering 5 branches and 200 cars today and planning for 8 branches and 360 cars within one year. The schema follows a balanced ("a bit of both") approach driven by the ranked workload: fixed 1:1 details are embedded, growing entities (`rentals`, `maintenance`) are referenced, and high-frequency read paths use the Extended Reference, Subset (`recentMaintenance` capped at 3 entries), and Computed patterns.

The same repository will be used for the Midterm, Assignments 4-6, Endterm, and the Project Defense.

## Repository Structure

```text
car-rental-nosql/
├── README.md
├── docs/
│   └── a3/
│       ├── erd_car_rental.png
│       ├── crd_car_rental.png
│       └── A3_Yeszhanov_Altynbek_SE-2531.pdf
└── data/
    └── samples/
        ├── branches.json
        ├── cars.json
        ├── customers.json
        ├── rentals.json
        └── maintenance.json
```

## Assignment 3 Artifacts

- **Diagrams (`docs/a3/`):** Conceptual ERD and MongoDB CRD covering the five collections (`branches`, `cars`, `customers`, `rentals`, `maintenance`).
- **Sample Documents (`data/samples/`):** One valid Extended JSON document per collection matching the schemas and top-three queries in the report.
- **Report:** `A3_Yeszhanov_Altynbek_SE-2531.pdf` (submitted in the LMS with both team members listed on the title page).

## Collections

| Collection | Role | Key Design Choice |
| --- | --- | --- |
| `branches` | Branch offices, hours, and fleet counters | Embedded `address` and `hours`; computed `stats` |
| `cars` | Fleet inventory and search catalog | Embedded `specs`; extended reference `branch`; subset `recentMaintenance` (last 3) |
| `customers` | Registered drivers and license details | Embedded `license`; computed `totalRentals` |
| `rentals` | Bookings and rental history | Referenced `carId`, `customerId`, `branchId` with small display snapshots |
| `maintenance` | Full service and repair history | Referenced `carId` so `cars` documents stay bounded |