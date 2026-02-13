# Conductor Ticket Issuing System - User Guide

## ✅ Implementation Complete!

The conductor ticket issuing system has been fully implemented with proper database structure, QR code generation, and passenger management.

---

## 🎯 Key Features

### 1. **Multiple Passengers Per Ticket**
- Add up to 10 passengers in a single booking
- Each passenger can have different type (Male/Female/Child/Senior Citizen)
- Optional mobile number for each passenger
- Real-time total amount calculation

### 2. **Proper Database Structure**
- ONE booking = ONE PNR (regardless of passenger count)
- Correct `passengers_count` field
- `passenger_details` array with all passenger info
- Source identification (CONDUCTOR_APP)

### 3. **Scannable QR Code**
- Plain JSON format (works with any QR scanner)
- Contains: PNR, Bus Number, Route, Date, Passengers, Amount
- Displayed on confirmation screen
- Ready for scanning by admin/conductor apps

---

## 📱 How to Use (Conductor App)

### Step 1: Open Issue Ticket Screen
- Tap "Issue Ticket" from conductor dashboard
- Select boarding and drop stops

### Step 2: Add Passengers
1. Select passenger type (Male/Female/Child/Senior Citizen)
2. Enter mobile number (optional)
3. Click "Add Passenger+"
4. Repeat for each passenger

**Passenger List Shows**:
- Total count
- Each passenger's type and mobile
- Delete button to remove passengers

### Step 3: Select Payment Mode
- UPI (GPay/PhonePe/Paytm)
- Wallet
- Cash

### Step 4: Issue Ticket
- Review total amount (₹20 × passenger count)
- Click "Issue Ticket"
- Wait for confirmation

### Step 5: Show QR Code
- QR code displayed on confirmation screen
- Shows booking summary (PNR, Bus, Route, Passengers, Amount)
- Passenger can scan with any QR app
- Click "Done" to return to dashboard

---

## 💾 Database Structure

### Collection: `bookings`

**One Document Per Ticket**:
```json
{
  "pnr": "KUMBH1768402292071",
  "source": "CONDUCTOR_APP",
  "bus_id": "BUS-101",
  "bus_number": "MH-15-ST-5678",
  "route_id": "RT-131",
  "route_name": "Route 131",
  "schedule_id": "SCHED-123",
  "journey_date": "2026-01-14",
  "boarding_stop": {
    "name": "Main Kumbh Mela Gate",
    "seq": 0,
    "time": "09:00 AM"
  },
  "drop_stop": {
    "name": "Panchavati Station",
    "seq": 5,
    "time": "09:25 AM"
  },
  "passengers_count": 3,
  "passenger_details": [
    {"type": "Male", "mobile": "9876543210"},
    {"type": "Female", "mobile": ""},
    {"type": "Child", "mobile": ""}
  ],
  "payment_mode": "CASH",
  "payment_status": "SUCCESS",
  "amount": 60,
  "ticket_status": "CONFIRMED",
  "issued_at": Timestamp,
  "issued_by": "conductor_id"
}
```

---

## 🔍 QR Code Content

**Format**: Plain JSON (scannable by any QR app)

```json
{
  "pnr": "KUMBH1768402292071",
  "bus_number": "MH-15-ST-5678",
  "route": "Main Kumbh Mela Gate → Panchavati Station",
  "date": "2026-01-14",
  "passengers": 3,
  "amount": 60
}
```

**Scanning**:
- Use any QR scanner app
- Admin app can parse JSON to fetch full booking details
- PNR can be used to lookup booking in Firestore

---

## 📊 Admin Dashboard Requirements

### Booking Table Display

| Column | Value | Source |
|--------|-------|--------|
| **PNR** | KUMBH1768402292071 | `booking.pnr` |
| **Bus No** | MH-15-ST-5678 | `booking.bus_number` |
| **Route** | Main Gate → Panchavati | `booking.boarding_stop.name` → `booking.drop_stop.name` |
| **Boarding** | Main Gate, 09:00 AM | `booking.boarding_stop.name`, `booking.boarding_stop.time` |
| **Drop** | Panchavati, 09:25 AM | `booking.drop_stop.name`, `booking.drop_stop.time` |
| **Passengers** | 3 | `booking.passengers_count` |
| **Amount** | ₹60 | `booking.amount` |
| **Source** | Conductor | `booking.source` |
| **Status** | CONFIRMED | `booking.ticket_status` |

### Metrics Calculations

```javascript
// Total Tickets
const totalTickets = await db.collection('bookings').count();

// Total Passengers
const bookings = await db.collection('bookings').get();
const totalPassengers = bookings.docs.reduce((sum, doc) => 
  sum + (doc.data().passengers_count || 0), 0
);

// Total Revenue
const totalRevenue = bookings.docs.reduce((sum, doc) => 
  sum + (doc.data().amount || 0), 0
);

// Active Buses (today)
const today = new Date().toISOString().split('T')[0];
const todayBookings = await db.collection('bookings')
  .where('journey_date', '==', today)
  .get();
const activeBuses = new Set(todayBookings.docs.map(doc => doc.data().bus_id)).size;
```

### Filter by Source

```javascript
// Conductor-issued tickets
const conductorTickets = await db.collection('bookings')
  .where('source', '==', 'CONDUCTOR_APP')
  .get();

// Passenger-issued tickets
const passengerTickets = await db.collection('bookings')
  .where('source', '==', 'PASSENGER_APP')
  .get();
```

---

## ✅ Expected Behavior

### Before Fix
```
❌ Each passenger = separate ticket
❌ Passenger count = 0 in admin
❌ Duplicate PNRs
❌ QR code not scannable
❌ Admin shows raw JSON
```

### After Fix
```
✅ ONE booking = ONE PNR
✅ Passenger count = actual count (3)
✅ Unique PNR per booking
✅ QR code scans in any app
✅ Admin shows clean data
```

---

## 🎨 UI Flow

### Issue Ticket Screen
```
┌─────────────────────────────────┐
│ Bus Tickets                     │
│ From: Main Kumbh Mela Gate      │
│ To: Panchavati Station          │
├─────────────────────────────────┤
│ [Male] [Female]                 │
│ [Child] [Senior Citizen]        │
├─────────────────────────────────┤
│ Mobile: [Enter number]          │
│                  [Add Passenger+]│
├─────────────────────────────────┤
│ Passengers (3)                  │
│ 1. Male - 9876543210      [×]   │
│ 2. Female                 [×]   │
│ 3. Child                  [×]   │
├─────────────────────────────────┤
│ ₹20 per person  Total: ₹60      │
├─────────────────────────────────┤
│ Payment: [UPI] Wallet Cash      │
├─────────────────────────────────┤
│      [Issue Ticket]             │
└─────────────────────────────────┘
```

### Confirmation Screen
```
┌─────────────────────────────────┐
│         ✓ Ticket Confirmed      │
│      9:32 pm - Jan 14, 2026     │
├─────────────────────────────────┤
│       ┌─────────────┐           │
│       │             │           │
│       │  QR CODE    │           │
│       │             │           │
│       └─────────────┘           │
├─────────────────────────────────┤
│ PNR: KUMBH1768402292071         │
│ Bus: MH-15-ST-5678              │
│ Route: Main Gate → Panchavati  │
│ Date: 2026-01-14                │
│ Passengers: 3                   │
│ Amount: ₹60                     │
├─────────────────────────────────┤
│  [Share]          [Done]        │
└─────────────────────────────────┘
```

---

## 🔧 Technical Details

### Files Modified
1. **`lib/services/firebase_service.dart`**
   - Changed `issueTicket` to return booking data
   - Creates proper booking structure
   - Generates unique PNR

2. **`lib/issue_ticket_screen.dart`**
   - Complete rewrite
   - Passenger list management
   - Multiple passenger support
   - Real-time total calculation

3. **`lib/ticket_confirmation_screen.dart`**
   - QR code display
   - Booking summary
   - Share functionality (UI ready)

4. **`pubspec.yaml`**
   - Added `qr_flutter: ^4.1.0`

### Dependencies
- `qr_flutter` - QR code generation
- `intl` - Date formatting
- `cloud_firestore` - Database

---

## 🚀 Testing Checklist

### Conductor App
- [ ] Add single passenger → Issue ticket
- [ ] Add multiple passengers (3) → Issue ticket
- [ ] Remove passenger from list
- [ ] Change payment mode
- [ ] Verify QR code displays
- [ ] Scan QR code with phone camera
- [ ] Check Firestore for booking document

### Admin Dashboard
- [ ] Verify booking appears in table
- [ ] Check passenger count shows "3" (not 0)
- [ ] Verify route shows "Source → Destination"
- [ ] Check amount is correct
- [ ] Verify source shows "Conductor"
- [ ] Test metrics (total passengers, revenue)

---

## 📋 Summary

| Feature | Status |
|---------|--------|
| **Multiple Passengers** | ✅ Implemented |
| **Proper Database Schema** | ✅ Implemented |
| **PNR Generation** | ✅ Implemented |
| **QR Code (Scannable)** | ✅ Implemented |
| **Passenger Count Tracking** | ✅ Implemented |
| **Source Identification** | ✅ Implemented |
| **Admin Dashboard** | ⏳ Requires separate implementation |

**The conductor app is fully functional and ready for testing!** 🎉
