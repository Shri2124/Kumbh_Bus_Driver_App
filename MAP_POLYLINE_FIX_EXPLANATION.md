# FIXED: Missing Map Polyline Issue

The polyline was missing or appearing incorrectly because the application was not ordering the route stops before drawing the line.

### 🛠️ Root Cause
1. **Unordered Stops**: Firestore returns documents in a semi-random order. Without explicit sorting by a `seq` (sequence) field, the map tries to connect Stop 5 to Stop 1 to Stop 3, resulting in a mess or a failure to render.
2. **Data Source Priority**: The polyline must always come from the `stops[]` array inside the `routes` collection (the blueprint), as `bus_schedules` might only contain partial data.

### ✅ Implemented Solution
1. **Auto-Sorting**: I have updated the `LiveMapScreen` to automatically sort all stops by the `seq` or `sequence` field before mapping them to GPS coordinates.
2. **Strict Ordered Points**: The polyline is now built in this exact order: `[Source (seq 0) → Intermediate Stops (seq 1, 2...) → Destination (seq N)]`.
3. **Robust Fallback**: If the Road-Accurate (Google Directions) API fails, the app now falls back to a clean, straight-line polyline connecting the ordered stops so the driver is never left with an empty map.

### 🔍 How to verify in DB
Ensure your `routes` document has a `stops` array where each object has a `seq` field:
```json
"stops": [
  {"name": "Stop A", "seq": 0, "lat": 20.1, "lng": 73.1},
  {"name": "Stop B", "seq": 1, "lat": 20.2, "lng": 73.2}
]
```
