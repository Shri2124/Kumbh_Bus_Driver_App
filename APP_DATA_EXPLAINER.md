# App Data Structure & Sync Explainer

This document explains how the Kumbh Driver app handles data and why you might have seen "outdated" information previously.

## 1. The Core Data Structure (Firestore)

The app relies on four main collections in Firebase. Understanding how these link together is key:

### A. `users` (The Profile)
- **Primary Key**: `employeeId` (e.g., "EMP12345")
- **Purpose**: Stores the name, role (Driver/Conductor), and assigned bus number.
- **Sync**: The app listens to this profile to show the name in the Sidebar.

### B. `buses` (The Registry)
- **Primary Key**: `busId` (e.g., "BUS01")
- **Content**: Stores permanent data like the plate number and current status and location.
- **Confusion Note**: Previously, the "Routes" screen was showing *all* buses from this list, even if they weren't on a trip. This is why you saw old Punjab (PB) buses.

### C. `routes` (The Map)
- **Primary Key**:- `routeId`: "RT-PANCH-01"
- `routeName`: "Panchavati to Main Gate"
- `source`: "Panchavati"
- `destination`: "Main Gate"
- `stops`: `[{name, lat, lng, sequence}]` (Every possible stop on this path)
- **Sync**: I've changed this to "Real-Time Sync". If you change a stop name in Firebase, it updates in the app instantly.

### D. `bus_schedules` (The Active Work)
- **Primary Key**:- `tripId`: (Auto-generated)
- `routeId`: "RT-PANCH-01" (Link to the blueprint)
- `busId`: "BUS-101" (Which bus is doing it)
- `startTime`: "09:00 AM" (The specific timing)
- `stops`: `[{name, lat, lng, sequence}]`  
  > [!TIP]
  > **Why redundant stops here?** If Bus A skips stop #3 but Bus B hits all stops, you store the **actual stops for this specific trip** inside the trip document. This ensures that when a passenger tracks this bus, they see the *correct* stops for *this* timing.
- `status`: "Scheduled" | "In Progress" | "Completed"
- `coveredStops`: `[0, 1]` (Indices of reached stops)

---

## 2. How Data "Syncs" (Real-Time vs. Static)

### The "Old" Way (Static)
The app used to use `.get()`. This fetches data once. If you updated the database while the app was open, the app wouldn't know.

### The "New" Way (Reactive)
The app now uses `.snapshots()`. This creates a "Stream" (a live pipe). 
- **Database Change** → **Pipe Updates** → **App UI Redraws Automatically**.
- This is implemented using `StreamBuilder` widgets throughout the screens.

---

## 3. Why data looked "Outdated"

1. **Firestore Caching**: Firebase is designed to work offline. It stores a "cache" on your phone. Sometimes, it prefers the cache over the server to save battery/data, leading to "stale" info.
2. **Hardcoded IDs**: The app was stuck looking for `EMP12345`. I've added the **ID input field** so you can tell the app which specific user's data to sync.
3. **Status Logic**: If a trip was marked as `completed` in the DB but the app didn't refresh its list, it might show old data.

---

## 4. Recent Fixes Summary

- **Force Sync Button**: Added to the Tracking screen to manually "kill" the cache and pull from the server.
- **Employee ID Field**: Added to the first screen so you can log in as different users.
- **Fleet View Revamp**: Switched the "Routes" screen to look at `trips` (live activity) instead of `buses` (static registry).
- **Stream Everything**: All critical paths (Routes, Stops, User Profiles) are now live listeners.

## 5. How to test properly
1. **Open Firestore Console** in your browser.
2. **Change a value** (like a Route Name).
3. **Watch the App**—it should change within 1 second without you clicking anything.
