# Organized Database Schema Guide

To solve the confusion and prevent "messy" data, we need to decouple the **Blueprint** (Route) from the **Event** (Trip). Here is the recommended organized structure:

## 1. The Relationship Diagram

```mermaid
graph TD
    R[Routes Collection] -- "One-to-Many" --> S[Schedules/Trips Collection]
    B[Buses Collection] -- "Assigned to" --> S
    U[Users Collection] -- "Operates" --> S
```

---

## 2. Collection Breakdown

### A. `routes` (The Blueprint)
This is a **one-time definition**. It defines the general path but NOT the timing or the specific bus.
- `routeId`: "RT-PANCH-01"
- `routeName`: "Panchavati to Main Gate"
- `source`: "Panchavati"
- `destination`: "Main Gate"
- `stops`: `[{name, lat, lng, sequence}]` (Every possible stop on this path)

### B. `buses` (The Assets)
The physical vehicles in your fleet.
- `busId`: "BUS-101"
- `busNumber`: "MH-15-AB-1234"
- `status`: "active" | "offline"
- `currentLocation`: `GeoPoint(lat, lng)`

### C. `trips` (The LIVE Activity) - **CRITICAL**
This is where the "messiness" is fixed. Each Trip document represents **one specific bus running at one specific time**. Even if two buses follow the same route, they have **different Trip documents**.

- `tripId`: (Auto-generated)
- `routeId`: "RT-PANCH-01" (Link to the blueprint)
- `busId`: "BUS-101" (Which bus is doing it)
- `startTime`: "09:00 AM" (The specific timing)
- `stops`: `[{name, lat, lng, sequence}]`  
  > [!TIP]
  > **Why redundant stops here?** If Bus A skips stop #3 but Bus B hits all stops, you store the **actual stops for this specific trip** inside the trip document. This ensures that when a passenger tracks this bus, they see the *correct* stops for *this* timing.
- `status`: "assigned" | "active" | "completed"
- `coveredStops`: `[0, 1]` (Indices of reached stops)

---

## 3. Why this solves your confusion

### "Routes are single, but buses are multiple"
- You define the Route **once** in the `routes` collection.
- You create **multiple entries** in the `trips` collection—one for the 9:00 AM bus and one for the 10:30 AM bus. both point to the same `routeId`.

### "Different timings and different bus stops"
- By putting the `startTime` and the `stops` list **inside the Trip document**, you allow each bus to be unique. 
- The 9:00 AM trip can have 5 stops, and the 10:30 AM trip can have 7 stops, even if they are both on "Route 101".

### "Organized Synchronization"
- When the App opens, it queries the `trips` collection for `status: "active"`.
- It gets a list of unique Trip IDs. 
- For each trip, it immediately knows: **Which bus** is moving, **what time** it started, and **exactly which stops** it will hit.

---

## 4. Summary Action Plan
1. **Cleanup `routes`**: Only store the name and the "master" list of stops.
2. **Move Logic to `trips`**: When a driver starts a day, create a `trip` document that copies the stops from the `route` but allows for changes.
3. **Query `trips` for UI**: Your "Fleet Tracking" screen should only look at `trips`, never the raw `buses` or `routes` collections directly for live data.
