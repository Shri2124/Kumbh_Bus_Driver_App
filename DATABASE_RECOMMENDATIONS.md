# Database Recommendations for Kumbh Path Application

## Executive Summary
For the Kumbh Path public transport tracking application, I recommend a **hybrid database approach** combining Firebase (for real-time features) and PostgreSQL (for structured data).

---

## Recommended Database Architecture

### Primary Database: **Firebase (Cloud Firestore + Realtime Database)**

**Why Firebase?**
- ✅ Real-time synchronization (critical for live bus tracking)
- ✅ Offline support built-in (essential for conductors/drivers in low-network areas)
- ✅ Automatic data syncing when connection restored
- ✅ Easy Flutter integration with official packages
- ✅ Scalable for event-based traffic (Kumbh Mela)
- ✅ Built-in authentication
- ✅ Cloud Functions for backend logic

**Use Cases in Your App:**
1. **Live GPS Tracking** (Realtime Database)
   - Bus location updates every 5-10 seconds
   - Real-time position streaming to passengers
   
2. **Trip Progress** (Cloud Firestore)
   - Active trip status
   - Stop coverage updates
   - Driver/Conductor current status

3. **Incident Reports** (Cloud Firestore)
   - Real-time incident submission
   - Control room notifications
   - Offline-first storage with auto-sync

4. **Ticket Issuance** (Cloud Firestore)
   - Ticket generation with unique IDs
   - Transaction records
   - Revenue tracking

---

### Secondary Database: **PostgreSQL (via Supabase or direct)**

**Why PostgreSQL?**
- ✅ Strong relational structure for routes, schedules, users
- ✅ Complex queries (route planning, analytics)
- ✅ ACID compliance for financial transactions
- ✅ Better for historical data and reporting
- ✅ Cost-effective for large datasets

**Use Cases in Your App:**
1. **Route Management**
   - Route definitions (stops, sequences, distances)
   - Schedule templates
   - Bus assignments

2. **User Management**
   - Driver/Conductor profiles
   - Authentication records
   - Role-based permissions

3. **Historical Data**
   - Trip history
   - Ticket sales records
   - Performance analytics

4. **Announcements & Notifications**
   - System-wide announcements
   - Scheduled notifications

---

## Recommended Database Schema

### Firebase Cloud Firestore Collections

```
/users/{userId}
  - name, phone, role, conductorId, busNumber, etc.

/activeTrips/{tripId}
  - routeId, busNumber, driverId, conductorId
  - startTime, estimatedEndTime
  - currentStopIndex, status
  - gpsLocation: {lat, lng, timestamp}

/routes/{routeId}
  - routeName, source, destination
  - stops: [{name, lat, lng, sequence}]
  - assignedBuses: [busNumbers]

/incidents/{incidentId}
  - conductorId, busNumber, routeId, tripId
  - incidentType, severity
  - timestamp, gpsLocation
  - voiceNoteUrl, photoUrl
  - status: "pending" | "resolved"

/tickets/{ticketId}
  - ticketNumber, routeId, tripId
  - from, to, fare, passengerType
  - paymentMode, timestamp
  - conductorId, busNumber

/announcements/{announcementId}
  - title, message, priority
  - timestamp, expiryDate
  - targetRoles: ["driver", "conductor"]
```

### Firebase Realtime Database Structure

```json
{
  "liveLocations": {
    "busNumber": {
      "lat": 30.2082,
      "lng": 74.9455,
      "timestamp": 1234567890,
      "speed": 45,
      "heading": 180
    }
  },
  "tripProgress": {
    "tripId": {
      "currentStop": 3,
      "nextStopETA": "10:45 AM",
      "lastUpdated": 1234567890
    }
  }
}
```

### PostgreSQL Tables (via Supabase)

```sql
-- Routes Master
CREATE TABLE routes (
  route_id VARCHAR(20) PRIMARY KEY,
  route_name VARCHAR(200),
  source VARCHAR(100),
  destination VARCHAR(100),
  total_distance_km DECIMAL(6,2),
  estimated_duration_mins INT,
  created_at TIMESTAMP DEFAULT NOW()
);

-- Route Stops
CREATE TABLE route_stops (
  id SERIAL PRIMARY KEY,
  route_id VARCHAR(20) REFERENCES routes(route_id),
  stop_name VARCHAR(100),
  stop_sequence INT,
  latitude DECIMAL(10,8),
  longitude DECIMAL(11,8),
  estimated_time_from_start_mins INT
);

-- Users (Drivers/Conductors)
CREATE TABLE users (
  user_id UUID PRIMARY KEY DEFAULT gen_random_uuid(),
  name VARCHAR(100),
  phone VARCHAR(15) UNIQUE,
  role VARCHAR(20), -- 'driver' or 'conductor'
  employee_id VARCHAR(50) UNIQUE,
  assigned_depot VARCHAR(100),
  created_at TIMESTAMP DEFAULT NOW()
);

-- Trip History
CREATE TABLE trip_history (
  trip_id UUID PRIMARY KEY DEFAULT gen_random_uuid(),
  route_id VARCHAR(20) REFERENCES routes(route_id),
  bus_number VARCHAR(20),
  driver_id UUID REFERENCES users(user_id),
  conductor_id UUID REFERENCES users(user_id),
  start_time TIMESTAMP,
  end_time TIMESTAMP,
  total_tickets_issued INT,
  total_revenue DECIMAL(10,2),
  status VARCHAR(20) -- 'completed', 'cancelled', 'ongoing'
);

-- Ticket Sales (for analytics)
CREATE TABLE ticket_sales (
  ticket_id UUID PRIMARY KEY DEFAULT gen_random_uuid(),
  trip_id UUID REFERENCES trip_history(trip_id),
  ticket_number VARCHAR(50) UNIQUE,
  from_stop VARCHAR(100),
  to_stop VARCHAR(100),
  fare DECIMAL(6,2),
  passenger_type VARCHAR(20),
  payment_mode VARCHAR(20),
  issued_at TIMESTAMP DEFAULT NOW()
);
```

---

## Implementation Recommendations

### 1. **Firebase Setup**

```yaml
# pubspec.yaml
dependencies:
  firebase_core: ^2.24.2
  cloud_firestore: ^4.13.6
  firebase_database: ^10.4.0
  firebase_auth: ^4.15.3
  firebase_storage: ^11.5.6  # For voice notes and photos
```

**Offline Persistence:**
```dart
// Enable offline persistence
FirebaseFirestore.instance.settings = const Settings(
  persistenceEnabled: true,
  cacheSizeBytes: Settings.CACHE_SIZE_UNLIMITED,
);
```

### 2. **Supabase Setup (for PostgreSQL)**

```yaml
# pubspec.yaml
dependencies:
  supabase_flutter: ^2.0.0
```

**Initialization:**
```dart
await Supabase.initialize(
  url: 'YOUR_SUPABASE_URL',
  anonKey: 'YOUR_SUPABASE_ANON_KEY',
);
```

### 3. **Data Sync Strategy**

**For Offline Support:**
1. Use Firebase for all real-time and offline-critical data
2. Sync to PostgreSQL periodically for analytics
3. Use Cloud Functions to sync data between Firebase and PostgreSQL

**Example Cloud Function:**
```javascript
// Sync completed trips to PostgreSQL
exports.syncTripToPostgres = functions.firestore
  .document('activeTrips/{tripId}')
  .onUpdate(async (change, context) => {
    const newData = change.after.data();
    if (newData.status === 'completed') {
      // Insert into PostgreSQL via Supabase API
      await supabase.from('trip_history').insert({
        trip_id: context.params.tripId,
        route_id: newData.routeId,
        // ... other fields
      });
    }
  });
```

---

## Cost Estimation (Monthly)

### Firebase (Google Cloud)
- **Free Tier**: 1GB storage, 50K reads, 20K writes/day
- **Blaze Plan** (Pay-as-you-go):
  - Firestore: ~₹500-2000 for moderate usage
  - Realtime Database: ~₹300-1000
  - Storage: ~₹200 (for images/voice notes)
  - **Total: ₹1000-3500/month**

### Supabase (PostgreSQL)
- **Free Tier**: 500MB database, 2GB bandwidth
- **Pro Plan**: $25/month (~₹2100)
  - 8GB database
  - 100GB bandwidth
  - **Total: ₹2100/month**

**Combined Monthly Cost: ₹3000-5500** (for moderate usage during Kumbh Mela)

---

## Alternative: Single Database Approach

If you prefer simplicity, use **Firebase only**:

**Pros:**
- Single platform
- Easier to manage
- Better offline support
- Faster development

**Cons:**
- More expensive at scale
- Complex queries are harder
- Less suitable for analytics

---

## Recommended Approach for Your Project

**Phase 1 (MVP - Current):**
- ✅ Use **Firebase Cloud Firestore** for everything
- ✅ Enable offline persistence
- ✅ Focus on core features (tracking, tickets, incidents)

**Phase 2 (Production):**
- ✅ Add **PostgreSQL (Supabase)** for historical data
- ✅ Implement data sync via Cloud Functions
- ✅ Use PostgreSQL for analytics dashboard

**Phase 3 (Scale):**
- ✅ Optimize Firebase rules and indexes
- ✅ Implement caching strategies
- ✅ Add Redis for session management (if needed)

---

## Security Recommendations

### Firebase Security Rules

```javascript
// Firestore Rules
rules_version = '2';
service cloud.firestore {
  match /databases/{database}/documents {
    // Only authenticated users can read/write
    match /activeTrips/{tripId} {
      allow read: if request.auth != null;
      allow write: if request.auth != null && 
                     request.auth.token.role in ['driver', 'conductor'];
    }
    
    match /incidents/{incidentId} {
      allow create: if request.auth != null && 
                      request.auth.token.role == 'conductor';
      allow read: if request.auth != null;
    }
  }
}
```

### PostgreSQL (Supabase) Row-Level Security

```sql
-- Enable RLS
ALTER TABLE trip_history ENABLE ROW LEVEL SECURITY;

-- Policy: Users can only see their own trips
CREATE POLICY "Users can view own trips"
  ON trip_history
  FOR SELECT
  USING (auth.uid() = driver_id OR auth.uid() = conductor_id);
```

---

## Backup Strategy

1. **Firebase**: Automatic backups via Cloud Firestore export
2. **PostgreSQL**: Daily automated backups via Supabase
3. **Critical Data**: Export to Cloud Storage weekly

---

## Conclusion

**Start with Firebase Cloud Firestore** for rapid development and excellent offline support. Add PostgreSQL later for analytics and complex queries as your application scales.

**Next Steps:**
1. Set up Firebase project
2. Configure Flutter Firebase packages
3. Implement authentication
4. Create Firestore collections as outlined
5. Test offline functionality

For any questions or implementation help, refer to:
- Firebase Docs: https://firebase.google.com/docs/flutter
- Supabase Docs: https://supabase.com/docs/guides/getting-started/quickstarts/flutter
