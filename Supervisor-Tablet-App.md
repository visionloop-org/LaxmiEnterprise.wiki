# 📱 Supervisor Tablet Application Guide

The **Supervisor Application** is a specialized, mobile-optimized progressive web app designed for field supervisors operating at industrial worksites during high-pressure shift roll calls.

---

## 🌅 Daily Shift Workflow

```mermaid
sequenceDiagram
    autonumber
    actor Sup as Field Supervisor
    participant App as Tablet App (Local Cache)
    participant Cloud as Google Sheets Cloud API

    Sup->>App: 1. Launch App (06:00 AM)
    App->>Cloud: Fetch latest employee master roster
    Sup->>App: 2. Tap employee card (Cycle: On Time / Arrived / Absent)
    App->>App: Instant zero-latency UI update
    Sup->>App: 3. Assign employees to buses / travelers
    App->>App: Verify passenger count <= Vehicle capacity
    Sup->>App: 4. Tap "Confirm Attendance & Close Shift"
    App->>Cloud: Atomic batch upload to Attendance_Records & Vehicle_Assignments
    Cloud-->>App: Sync Confirmed (Notice displayed)
```

---

## 🔑 Key Features

### 1. High-Contrast Field Visuals
- Designed with high-contrast color badges to ensure clear readability under direct bright sunlight.
- Touch targets exceed 48px to enable rapid single-tap inputs without precision issues.

### 2. Vehicle Dispatch & Capacity Guard
- Shows real-time passenger counters on vehicle cards (e.g., `12 / 14 Seats`).
- If an additional employee is assigned to a full vehicle, a **Capacity Conflict Warning Dialog** is triggered preventing unsafe transport overloads.

### 3. Extra Labour On-Demand Requests
- When additional hands are required at the worksite, the supervisor can submit an **Extra Worker Request** specifying headcounts and contractor agencies directly from the field.

### 4. Zero-Latency Offline Storage
- Every tap immediately writes to `localStorage`. If field cellular signal is lost, the supervisor continues operations uninterrupted; data pushes automatically once signal recovers.
