# Passenger App - Real-Time Data Sync Guide

## 🔄 How Passenger App Receives Live Bus Location

The passenger app uses **Firestore real-time listeners** to automatically receive updates when the driver's location changes.

---

## 📊 Data Flow Overview

```
DRIVER APP                    FIRESTORE                    PASSENGER APP
-----------                   ---------                    -------------
GPS moves                        ↓
  ↓                         
Updates location          →  buses collection      →     Listens to changes
every 5 meters                   ↓                            ↓
                            currentLocation              Updates bus marker
                            lastUpdated                  on passenger's map
```

---

## 🔥 Firestore Collection Structure

### Collection: `buses`
**Document ID**: Bus ID (e.g., "BUS-101")

**Fields Updated by Driver**:
```json
{
  "busId": "BUS-101",
  "busNumber": "MH-15-ST-5678",
  "status": "In Progress",
  "currentLocation": {
    "_latitude": 20.123456,
    "_longitude": 73.123456
  },
  "lastUpdated": Timestamp(2026-01-14 12:00:00),
  "current_route": "RT-131"
}
```

---

## 💻 Passenger App Implementation

### Step 1: Set Up Firestore Listener

```dart
import 'package:cloud_firestore/cloud_firestore.dart';
import 'package:google_maps_flutter/google_maps_flutter.dart';

class PassengerMapScreen extends StatefulWidget {
  final String busId; // The bus passenger wants to track
  
  @override
  _PassengerMapScreenState createState() => _PassengerMapScreenState();
}

class _PassengerMapScreenState extends State<PassengerMapScreen> {
  GoogleMapController? _mapController;
  Marker? _busMarker;
  
  @override
  void initState() {
    super.initState();
    _listenToBusLocation();
  }
  
  void _listenToBusLocation() {
    // Real-time listener - automatically updates when driver moves
    FirebaseFirestore.instance
        .collection('buses')
        .doc(widget.busId)
        .snapshots()
        .listen((DocumentSnapshot snapshot) {
      
      if (snapshot.exists) {
        final data = snapshot.data() as Map<String, dynamic>;
        
        // Extract location
        final GeoPoint? location = data['currentLocation'];
        
        if (location != null) {
          _updateBusMarker(
            LatLng(location.latitude, location.longitude)
          );
        }
      }
    });
  }
  
  void _updateBusMarker(LatLng position) {
    setState(() {
      _busMarker = Marker(
        markerId: MarkerId('bus_${widget.busId}'),
        position: position,
        icon: BitmapDescriptor.defaultMarkerWithHue(
          BitmapDescriptor.hueBlue
        ),
        infoWindow: InfoWindow(
          title: 'Bus Location',
          snippet: 'Last updated: ${DateTime.now()}'
        ),
      );
    });
    
    // Move camera to follow bus
    _mapController?.animateCamera(
      CameraUpdate.newLatLng(position)
    );
  }
}
```

---

## 🎯 Key Concepts

### 1. **Firestore Snapshots (Real-Time)**
```dart
.snapshots() // Returns a Stream that emits data whenever it changes
```
- **Not polling**: Firestore pushes updates to the app
- **Instant**: Changes appear within 1-2 seconds
- **Efficient**: Only sends changed data, not entire document

### 2. **Stream Listener**
```dart
.listen((snapshot) {
  // This code runs AUTOMATICALLY every time driver updates location
})
```

### 3. **GeoPoint Data Type**
```dart
GeoPoint location = data['currentLocation'];
double lat = location.latitude;
double lng = location.longitude;
```

---

## 🚀 Complete Passenger App Features

### Feature 1: Track Single Bus
```dart
// Listen to one specific bus
FirebaseFirestore.instance
    .collection('buses')
    .doc('BUS-101')
    .snapshots()
    .listen((snapshot) {
      // Update UI
    });
```

### Feature 2: Track All Active Buses on Route
```dart
// Listen to all buses on a specific route
FirebaseFirestore.instance
    .collection('buses')
    .where('current_route', isEqualTo: 'RT-131')
    .where('status', isEqualTo: 'In Progress')
    .snapshots()
    .listen((QuerySnapshot snapshot) {
      for (var doc in snapshot.docs) {
        final data = doc.data() as Map<String, dynamic>;
        final location = data['currentLocation'];
        // Create marker for each bus
      }
    });
```

### Feature 3: Show ETA (Estimated Time of Arrival)
```dart
// Calculate distance from bus to passenger's stop
import 'package:geolocator/geolocator.dart';

double calculateDistance(LatLng busLocation, LatLng stopLocation) {
  return Geolocator.distanceBetween(
    busLocation.latitude,
    busLocation.longitude,
    stopLocation.latitude,
    stopLocation.longitude
  );
}

// Estimate time (assuming average speed)
int estimateArrivalMinutes(double distanceInMeters) {
  double speedKmh = 30; // Average bus speed
  double speedMs = speedKmh * 1000 / 3600;
  return (distanceInMeters / speedMs / 60).round();
}
```

---

## 📱 Passenger App UI Flow

```
1. Passenger opens app
   ↓
2. Selects route/bus to track
   ↓
3. App starts Firestore listener
   ↓
4. Map shows bus location
   ↓
5. AUTOMATIC UPDATES:
   - Driver moves → Firestore updates → Passenger sees new position
   - No refresh needed!
   - No polling!
   - Instant updates!
```

---

## 🔍 Data Sync Verification

### Check if Data is Syncing:

**In Passenger App Console:**
```dart
.listen((snapshot) {
  print('📍 Bus location updated: ${snapshot.data()}');
  // You'll see this print every time driver moves 5+ meters
});
```

**Expected Output:**
```
📍 Bus location updated: {currentLocation: GeoPoint(20.123, 73.456), lastUpdated: ...}
📍 Bus location updated: {currentLocation: GeoPoint(20.124, 73.457), lastUpdated: ...}
📍 Bus location updated: {currentLocation: GeoPoint(20.125, 73.458), lastUpdated: ...}
```

---

## ⚡ Performance Optimization

### 1. **Limit Updates** (if needed)
```dart
// Only update if bus moved significantly
double lastLat = 0, lastLng = 0;

.listen((snapshot) {
  final location = snapshot.data()['currentLocation'];
  double distance = Geolocator.distanceBetween(
    lastLat, lastLng,
    location.latitude, location.longitude
  );
  
  if (distance > 10) { // Only update if moved 10+ meters
    _updateBusMarker(location);
    lastLat = location.latitude;
    lastLng = location.longitude;
  }
});
```

### 2. **Dispose Listener** (prevent memory leaks)
```dart
StreamSubscription? _locationSubscription;

@override
void initState() {
  _locationSubscription = FirebaseFirestore.instance
      .collection('buses')
      .doc(widget.busId)
      .snapshots()
      .listen(...);
}

@override
void dispose() {
  _locationSubscription?.cancel(); // Stop listening
  super.dispose();
}
```

---

## 🎨 Enhanced Passenger Features

### Show Bus Trail (Breadcrumbs)
```dart
List<LatLng> busTrail = [];

.listen((snapshot) {
  final location = snapshot.data()['currentLocation'];
  busTrail.add(LatLng(location.latitude, location.longitude));
  
  // Draw polyline of bus's path
  Polyline(
    polylineId: PolylineId('bus_trail'),
    points: busTrail,
    color: Colors.blue,
    width: 3,
  );
});
```

### Show "Bus Approaching" Notification
```dart
.listen((snapshot) {
  final location = snapshot.data()['currentLocation'];
  double distance = calculateDistance(location, myStopLocation);
  
  if (distance < 500) { // Bus within 500m
    showNotification('Bus is approaching your stop!');
  }
});
```

---

## 📋 Summary

| Aspect | Details |
|--------|---------|
| **Data Source** | Firestore `buses` collection |
| **Update Method** | Real-time `.snapshots()` listener |
| **Update Trigger** | Driver moves 5+ meters |
| **Latency** | 1-2 seconds |
| **Data Format** | GeoPoint (latitude, longitude) |
| **Passenger Code** | ~20 lines for basic tracking |
| **No Server Needed** | Firestore handles all sync |

---

## 🚀 Quick Start for Passenger App

**Minimal Implementation:**
```dart
// Just add this to your passenger app!
FirebaseFirestore.instance
    .collection('buses')
    .doc(busId)
    .snapshots()
    .listen((snapshot) {
      final location = snapshot.data()?['currentLocation'];
      if (location != null) {
        updateMapMarker(LatLng(location.latitude, location.longitude));
      }
    });
```

**That's it!** The passenger app will automatically receive real-time updates whenever the driver moves. No polling, no manual refresh, no backend server needed! 🎉
