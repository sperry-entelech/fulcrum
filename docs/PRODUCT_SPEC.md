# Fulcrum Product Specification

**Feature Requirements & User Experience Design**

---

## Target Users

### Persona 1: Sarah - DD Coordinator

**Age**: 21, Junior studying Business
**Role**: Social Chair/DD Coordinator at sorority (150 members)

**Pain Points**:
- Spends 10+ hours per week managing DD operations via GroupMe messages
- Constantly fielding "Where's my ride?" texts at 1am
- No visibility into which drivers are actually working vs. ignoring messages
- Manual spreadsheets to track driver hours are always outdated
- Can't prove to chapter leadership that workload is distributed fairly
- Riders complain about long wait times but she has no data to improve operations

**Goals**:
- Set up DD schedule once at semester start, not every week
- See real-time status of all active rides without asking
- Ensure fair driver hour distribution to prevent burnout
- Provide riders with transparency (ETAs, driver location)
- Generate reports for chapter leadership showing DD program effectiveness

**Quote**: *"I just want to know every ride has a driver and everyone gets home safely, without babysitting GroupMe all night."*

---

### Persona 2: Jake - DD Driver

**Age**: 19, Sophomore studying Engineering
**Role**: Pledge/new member fulfilling DD requirement (10 hours per semester)

**Pain Points**:
- GroupMe blows up with overlapping requests, can't tell which are actually for him
- Gets assigned multiple rides simultaneously, can't physically handle both
- No record of hours worked, has to manually text coordinator for confirmation
- Riders don't respect his time (late to pickup, multiple passengers not mentioned)
- Navigation apps open separately, juggling multiple screens while driving
- Uncertain if he'll get credit for the shift if coordinator is offline

**Goals**:
- Clear queue showing exactly which rides are assigned to him
- Track accumulated hours automatically
- Integrated navigation to pickup/dropoff locations
- Simple workflow: accept → navigate → complete
- Proof of completed rides for coordinator verification

**Quote**: *"I want to do my part without the chaos. Just tell me where to go and I'll do it."*

---

### Persona 3: Emily - Rider

**Age**: 20, Sophomore studying Psychology
**Role**: Chapter member using DD service on weekends

**Pain Points**:
- Sends request in GroupMe, never knows if someone saw it
- Waits 30+ minutes with no status update, considers Uber instead
- No idea who's picking her up or when they'll arrive
- Safety concern: no visibility into driver's approach
- Can't plan her night because pickup time is uncertain
- Feels guilty texting coordinator for updates

**Goals**:
- Quick request submission with address autocomplete
- See estimated wait time immediately
- Know which driver is assigned and their ETA
- Track driver on map as they approach for safety
- Rate experience to help improve service

**Quote**: *"I just want to know someone's coming and when they'll be here. The uncertainty is the worst part."*

---

### Persona 4: Mike - Chapter Admin

**Age**: 22, Senior studying Finance
**Role**: Chapter President/Treasurer managing DD program budget and policies

**Pain Points**:
- No centralized system to manage driver qualifications (licenses, insurance)
- Can't generate reports for national organization or university
- Billing is manual (collecting money, tracking who paid)
- No data on program utilization to justify budget allocation
- Liability concerns if unqualified drivers are used
- Can't set policies (operational hours, service boundaries) systematically

**Goals**:
- Centralized driver approval workflow with document verification
- Usage analytics to present to chapter (rides per month, cost per ride)
- Automated billing and payment tracking
- Role-based access control for leadership team
- Compliance reporting for university requirements

**Quote**: *"I need to prove this program is worth the investment and being run safely."*

---

## Core User Flows

### Flow 1: Coordinator Sets Up Semester

**Steps**:
1. Login to Coordinator portal with email/password
2. Navigate to "Semesters" → "Create New Semester"
3. Enter semester name ("Spring 2025"), start date (1/15/25), end date (5/10/25)
4. Click "Generate Shifts" → system creates 5x5 grid (Mon-Fri × Early/Late) for all weekdays
5. Review generated shifts (80+ shifts over 16 weeks)
6. Navigate to shift grid view (interactive table)
7. Drag approved drivers from sidebar onto empty shift slots
8. System validates: Driver is approved, no double-booking, shift within semester dates
9. Save assignments → system updates database, notifies drivers via email

**Success Criteria**: Coordinator can set up entire semester schedule in under 30 minutes

**Edge Cases**:
- Overlapping semesters → System prevents two active semesters simultaneously
- Driver not approved → Cannot assign, shows warning message
- Driver already assigned to same time slot → Prevents double-booking

---

### Flow 2: Rider Requests Ride (Complete Journey)

**Steps**:
1. Login to Rider portal on mobile browser
2. Click "Request Ride" button (prominent on homepage)
3. **Pickup Address Input**: Type "123 Main St" → Google Autocomplete shows suggestions → Select from dropdown
4. System geocodes address to lat/lng coordinates
5. **Dropoff Address Input**: Type "456 Oak Ave" → Autocomplete → Select
6. System geocodes dropoff address
7. Enter passenger count (1-8, defaults to 1)
8. Optional: Add notes ("I'll be wearing a red jacket")
9. Click "Request Ride" → System validates addresses are within service area
10. **Submission Success**: Shows "Request submitted! Finding you a driver..."
11. **Auto-Assignment** (background): System runs dispatch algorithm, assigns driver with lowest workload
12. **Notification**: Page updates → "Jake has been assigned! Estimated wait: 8 minutes"
13. **Tracking View**: Redirects to live tracking page showing:
    - Map with pickup location (blue pin) and driver location (car icon)
    - Driver info card (name, photo, car details: "Jake - Black Honda Civic")
    - Status timeline: Requested ✓ → Assigned ✓ → En Route → Picked Up → Completed
    - ETA countdown: "Arriving in ~6 minutes"
14. **Driver En Route**: Driver accepts and starts driving → map updates with driver location every 10 seconds
15. **Driver Arriving**: Push notification (Phase 2) → "Jake is 2 minutes away!"
16. **Picked Up**: Driver marks "Picked Up" → Status changes, map shows route to dropoff
17. **Completed**: Driver marks "Completed" → Ride ends
18. **Rating**: Modal appears → "How was your ride with Jake?" → Select 1-5 stars → Submit
19. **Confirmation**: "Thanks for riding with Fulcrum! 🎯" → Returns to homepage

**Success Criteria**:
- Entire flow takes under 2 minutes from request to confirmed assignment
- Rider always knows current status and ETA
- 95%+ of rides assigned within 3 minutes

**Edge Cases**:
- No available drivers → Show message "No drivers available right now. Contact your coordinator."
- Address outside service area → Validation error "Address must be within [City] area"
- Driver doesn't accept within 2 minutes → Auto-reassign to next driver
- GPS unavailable → Fallback to address-only mode, notify rider
- Network loss during ride → Local caching maintains last known state, syncs when reconnected

---

### Flow 3: Driver Accepts and Completes Ride

**Steps**:
1. Login to Driver portal (mobile-optimized web app)
2. **Dashboard**: Shows "You're On Shift!" banner with shift time remaining (6:32pm - 12:00am)
3. Navigate to "Queue" tab
4. **Ride Queue**: List of pending rides shows:
   - Ride card: "Emily R. → 123 Main St to 456 Oak Ave"
   - Passenger count: 1 person
   - Requested: 2 minutes ago
   - Distance to pickup: 0.8 miles
5. Click "Accept Ride" button
6. **Confirmation Modal**: "Accept ride for Emily R.?" → Confirms passenger count, shows notes
7. Click "Confirm" → System updates ride status to 'accepted', removes from queue
8. **Active Ride View**: Transitions to active ride screen showing:
   - Rider info card (name, phone number with click-to-call, passenger count)
   - Pickup address with "Navigate" button
9. Click "Navigate to Pickup" → Opens Google Maps with destination pre-filled (or in-app navigation Phase 2)
10. **En Route to Pickup**: Toggle switch "I'm on my way" → Updates status, rider sees tracking
11. **Location Broadcasting**: App sends GPS coordinates to database every 10 seconds
12. **Arrival at Pickup**: Driver arrives, calls/texts rider if needed
13. Click "Picked Up" button → Confirms rider is in car
14. **En Route to Dropoff**: Map updates to show dropoff destination
15. Click "Navigate to Dropoff" → Opens navigation to destination
16. **Arrival at Dropoff**: Rider exits vehicle
17. Click "Complete Ride" → Final confirmation modal
18. **Completion**: System records completion timestamp, calculates ride duration
19. **Return to Queue**: App returns to queue view, ready for next ride
20. **Hours Tracking**: Dashboard updates: "2.5 hours completed this shift"

**Success Criteria**:
- Driver can complete full workflow without leaving the app (except navigation Phase 1)
- Status updates are one-tap actions
- No manual data entry required

**Edge Cases**:
- Rider no-show → "Cancel Ride" button with reason selection
- Wrong address → "Update Address" option (coordinator approval required)
- Car trouble mid-ride → "Emergency Cancel" button, alerts coordinator immediately
- Multiple simultaneous assignments → Prevent in dispatch algorithm
- Phone battery dies → Last known location cached, shown to rider with "Last updated X minutes ago"

---

### Flow 4: Coordinator Monitors Operations

**Steps**:
1. Login to Coordinator portal on laptop/desktop
2. **Dashboard Overview**: See at-a-glance:
   - Active rides right now: 7
   - Drivers on shift: 4
   - Pending requests: 2
   - Rides today: 23
3. Navigate to "Live Operations" view
4. **Map View**: See all active rides plotted on map
   - Driver icons (cars) with names
   - Pickup locations (blue pins)
   - Dropoff locations (green pins)
   - Real-time movement updates
5. **Ride List**: Table showing all rides with columns:
   - Rider name | Driver name | Status | Requested at | ETA | Actions
6. **Manual Assignment**: Click on pending ride → "Assign Driver" → Select from dropdown → Assign
7. **Driver Monitoring**: Click driver name → See their active rides, hours worked today, shift schedule
8. **Issue Resolution**: Ride stuck in "Assigned" for 5+ minutes → Alert icon → Manually reassign
9. Navigate to "Analytics" tab for deeper insights

**Success Criteria**:
- Coordinator can see status of all operations without asking anyone
- Manual intervention available for edge cases
- No need to check GroupMe or answer "where's my ride?" texts

---

## Feature Requirements

### MVP - Phase 1 (Weeks 1-4)

#### Authentication & User Management
- Email/password signup and login
- Role selection during registration (Coordinator, Driver, Rider, Admin)
- Organization association (join existing or create new)
- Session management with JWT tokens
- Password reset via email
- User profile with name, phone, email

#### Shift Management
- Semester creation with start/end dates
- Automatic shift generation (Mon-Fri, 2 time slots)
- 5x5 shift grid visualization (interactive table)
- Drag-and-drop driver assignment
- Shift editing (change driver, time, delete)
- Driver availability view (which drivers approved)

#### Driver Qualification System
- Driver criteria submission form:
  - License number, state, expiration
  - Car make, model, year, color, capacity
  - Insurance provider, policy number, expiration
- Photo upload for license/insurance (Phase 2)
- Coordinator approval workflow
- Approved drivers list with status indicators

#### Ride Request & Dispatch
- Rider request form with Google Autocomplete
- Address validation and geocoding
- Passenger count selection
- Manual dispatch (coordinator assigns from dropdown)
- Ride status tracking (Pending → Assigned → En Route → Picked Up → Completed)
- Cancel ride with reason

#### Driver Queue & Active Rides
- Pending rides queue (assigned to logged-in driver)
- Accept/decline ride actions
- Active ride view with pickup/dropoff addresses
- Status update buttons (Picked Up, Completed)
- Click-to-call rider phone number
- Ride history (completed rides)

#### Live Tracking
- Driver location updates (send coordinates every 10 seconds)
- Rider tracking view with map showing driver position
- Driver info card (name, car details)
- ETA calculation using Google Distance Matrix API
- Real-time map marker movement
- Status timeline visualization

#### Analytics Dashboard
- Driver hours leaderboard (total hours per driver)
- Ride volume chart (rides per day over date range)
- Summary statistics:
  - Total rides this semester
  - Average wait time (requested → accepted)
  - Completion rate
  - Average rating
- Date range filtering

---

### Phase 2 - Pilot Features (Weeks 5-8)

#### Automated Dispatch
- Implement auto-assignment algorithm (find available → sort by hours → assign)
- Configurable auto-dispatch on/off per organization
- Timeout and reassignment (2 minutes no response)
- Driver capacity enforcement (max active rides)

#### SMS Notifications
- Twilio integration for text alerts
- Rider: "Driver assigned", "Driver arriving", "Completed"
- Driver: "New ride assigned", "Shift reminder"
- Coordinator: "No drivers available", "Ride timeout"

#### Safety Features
- Emergency SOS button (alerts coordinator + campus security)
- Ride sharing (send live tracking link to friend)
- Driver background check integration (Checkr API)
- Ride recording (start/end location, timestamps) for disputes

#### Billing & Payments
- Stripe integration for subscription management
- Pricing tiers (50-100 members, 100-200, 200+)
- Automated invoicing per semester
- Payment status tracking
- Usage-based pricing (rides per month)

#### Mobile Optimization
- Progressive Web App (PWA) with install prompt
- Offline mode for driver app (cache last state)
- Push notifications (Web Push API)
- Mobile-first responsive design improvements
- Touch-optimized controls

---

### Phase 3 - Scale Features (Weeks 9-12)

#### Advanced Analytics
- Peak hours heatmap (which times busiest)
- Geographic hotspots (most common pickup/dropoff areas)
- Driver performance metrics (avg rating, acceptance rate, avg ride time)
- Semester-over-semester comparison
- Export reports to PDF/Excel
- Predictive analytics (forecast driver needs for upcoming weekend)

#### Multi-Chapter Support
- University-level admin dashboard (oversee multiple chapters)
- Cross-chapter analytics
- Shared driver pool (drivers can work for multiple chapters)
- Bulk operations (create semesters for all chapters)

#### Integrations
- Calendar sync (iCal export of driver shifts)
- Slack notifications for coordinators
- Google Sheets export for reports
- University ID verification (campus API integration)
- Campus shuttle integration (show shuttle routes + DD coverage)

#### Mobile Native Apps
- React Native iOS app
- React Native Android app
- App Store and Google Play distribution
- Native push notifications
- Better offline support
- Background location tracking

---

## Screen Specifications

### Screen 1: Coordinator Shift Grid

```
╔════════════════════════════════════════════════════════════════════╗
║  FULCRUM                                    [Analytics] [Settings] ║
║  Coordinator Dashboard > Shifts                                     ║
╠════════════════════════════════════════════════════════════════════╣
║                                                                     ║
║  Spring 2025 Semester                                    [+ New]   ║
║  Jan 15 - May 10, 2025                                             ║
║                                                                     ║
║  ┌─────────────────────────────────────────────────────────────┐  ║
║  │ SHIFT GRID                                                  │  ║
║  │                                                             │  ║
║  │       Monday   Tuesday  Wednesday Thursday  Friday          │  ║
║  │  ┌─────────────────────────────────────────────────────┐   │  ║
║  │  │ Early (8pm-12am)                                     │   │  ║
║  │  │  [Jake M.]  [Sarah K.]  [Mike R.]  [Empty]  [Tom B.]│   │  ║
║  │  │                                                       │   │  ║
║  │  │ Late (12am-4am)                                      │   │  ║
║  │  │  [Emma L.]  [Empty]  [Jake M.]  [Sarah K.]  [Empty] │   │  ║
║  │  └─────────────────────────────────────────────────────┘   │  ║
║  │                                                             │  ║
║  │  Week of Jan 15-19, 2025          [← Previous] [Next →]    │  ║
║  └─────────────────────────────────────────────────────────────┘  ║
║                                                                     ║
║  ┌─────────────────────────────────────────────────────────────┐  ║
║  │ AVAILABLE DRIVERS                                           │  ║
║  │  • Jake Martinez (8 hours)                                  │  ║
║  │  • Sarah Kim (6 hours)                                      │  ║
║  │  • Mike Rodriguez (10 hours)                                │  ║
║  │  • Emma Lopez (4 hours)                                     │  ║
║  │  • Tom Brown (7 hours)                                      │  ║
║  │                                                             │  ║
║  │  [+ Add Driver] [View Hours Report]                         │  ║
║  └─────────────────────────────────────────────────────────────┘  ║
║                                                                     ║
╚════════════════════════════════════════════════════════════════════╝

Interaction: Drag driver names from sidebar into empty shift slots
Visual Feedback: Slot highlights blue on hover, checkmark on assignment
Validation: Cannot assign unapproved drivers, no double-booking
```

---

### Screen 2: Rider Request Form

```
╔════════════════════════════════════════════════════════════════════╗
║  FULCRUM                                              [Profile] ☰  ║
║  Request a Ride                                                    ║
╠════════════════════════════════════════════════════════════════════╣
║                                                                     ║
║  🎯 We'll find you a safe ride home                                ║
║                                                                     ║
║  ┌─────────────────────────────────────────────────────────────┐  ║
║  │ PICKUP LOCATION                                             │  ║
║  │                                                             │  ║
║  │  📍 [Search for address or place________]                  │  ║
║  │      ▼ Suggestions:                                         │  ║
║  │         123 Main Street, Athens, GA                         │  ║
║  │         125 Main Street, Athens, GA                         │  ║
║  │         Main Street Cafe, Athens, GA                        │  ║
║  │                                                             │  ║
║  │  Or: [Use Current Location] 📱                              │  ║
║  └─────────────────────────────────────────────────────────────┘  ║
║                                                                     ║
║  ┌─────────────────────────────────────────────────────────────┐  ║
║  │ DROPOFF LOCATION                                            │  ║
║  │                                                             │  ║
║  │  📍 [Search for address or place________]                  │  ║
║  │                                                             │  ║
║  └─────────────────────────────────────────────────────────────┘  ║
║                                                                     ║
║  ┌─────────────────────────────────────────────────────────────┐  ║
║  │ NUMBER OF PASSENGERS                                        │  ║
║  │                                                             │  ║
║  │  [1] [2] [3] [4] [5] [6] [7] [8]                            │  ║
║  │   ^selected                                                 │  ║
║  └─────────────────────────────────────────────────────────────┘  ║
║                                                                     ║
║  ┌─────────────────────────────────────────────────────────────┐  ║
║  │ NOTES (OPTIONAL)                                            │  ║
║  │                                                             │  ║
║  │  [I'll be wearing a red jacket_________________]            │  ║
║  │                                                             │  ║
║  └─────────────────────────────────────────────────────────────┘  ║
║                                                                     ║
║                    [ REQUEST RIDE ] (button)                       ║
║                                                                     ║
║  Estimated wait time: 5-10 minutes                                 ║
║  2 drivers currently available                                     ║
║                                                                     ║
╚════════════════════════════════════════════════════════════════════╝

Autocomplete: Google Places API with autocomplete suggestions
Validation: Both addresses required, must be within service area
Mobile: Large touch targets, bottom sheet UI on mobile
```

---

### Screen 3: Driver Queue View

```
╔════════════════════════════════════════════════════════════════════╗
║  FULCRUM                                                [Menu] ☰   ║
║  Driver Dashboard                                                  ║
╠════════════════════════════════════════════════════════════════════╣
║                                                                     ║
║  🚗 You're On Shift!                                               ║
║  Early Shift (8:00pm - 12:00am) • 3 hours 28 mins remaining        ║
║  Hours Today: 2.5 | Hours This Semester: 8.0                       ║
║                                                                     ║
║  ┌─────────────────────────────────────────────────────────────┐  ║
║  │ PENDING RIDES (3)                                           │  ║
║  │                                                             │  ║
║  │  ┌───────────────────────────────────────────────────────┐ │  ║
║  │  │ Emily R.                                    2 min ago  │ │  ║
║  │  │ 📍 123 Main St → 456 Oak Ave                          │ │  ║
║  │  │ 1 passenger                                           │ │  ║
║  │  │ 0.8 mi away                                           │ │  ║
║  │  │ Notes: I'll be wearing a red jacket                   │ │  ║
║  │  │                                                       │ │  ║
║  │  │                   [ACCEPT RIDE]                        │ │  ║
║  │  └───────────────────────────────────────────────────────┘ │  ║
║  │                                                             │  ║
║  │  ┌───────────────────────────────────────────────────────┐ │  ║
║  │  │ Michael T.                                  5 min ago  │ │  ║
║  │  │ 📍 789 College Ave → 321 Broad St                     │ │  ║
║  │  │ 2 passengers                                          │ │  ║
║  │  │ 1.2 mi away                                           │ │  ║
║  │  │                                                       │ │  ║
║  │  │                   [ACCEPT RIDE]                        │ │  ║
║  │  └───────────────────────────────────────────────────────┘ │  ║
║  │                                                             │  ║
║  │  ┌───────────────────────────────────────────────────────┐ │  ║
║  │  │ Jessica L.                                  8 min ago  │ │  ║
║  │  │ 📍 555 Lumpkin St → 888 Baxter St                     │ │  ║
║  │  │ 3 passengers                                          │ │  ║
║  │  │ 2.1 mi away                                           │ │  ║
║  │  │                                                       │ │  ║
║  │  │                   [ACCEPT RIDE]                        │ │  ║
║  │  └───────────────────────────────────────────────────────┘ │  ║
║  └─────────────────────────────────────────────────────────────┘  ║
║                                                                     ║
║  ┌─────────────────────────────────────────────────────────────┐  ║
║  │ ACTIVE RIDES (0)                                            │  ║
║  │  No active rides                                            │  ║
║  └─────────────────────────────────────────────────────────────┘  ║
║                                                                     ║
╚════════════════════════════════════════════════════════════════════╝

Real-time: New rides appear instantly via Supabase Realtime
Sort Order: Oldest requests first (FIFO)
Auto-refresh: Queue updates every 5 seconds as backup to Realtime
```

---

### Screen 4: Rider Tracking View

```
╔════════════════════════════════════════════════════════════════════╗
║  FULCRUM                                            [← Back]       ║
║  Track Your Ride                                                   ║
╠════════════════════════════════════════════════════════════════════╣
║                                                                     ║
║  ┌─────────────────────────────────────────────────────────────┐  ║
║  │                       MAP VIEW                              │  ║
║  │                                                             │  ║
║  │                      🚗 (driver location)                   │  ║
║  │                       ╎                                     │  ║
║  │                       ╎ (route line)                        │  ║
║  │                       ╎                                     │  ║
║  │                      📍 (your pickup location)              │  ║
║  │                                                             │  ║
║  │  [Google Maps with live driver marker]                     │  ║
║  │                                                             │  ║
║  └─────────────────────────────────────────────────────────────┘  ║
║                                                                     ║
║  ┌─────────────────────────────────────────────────────────────┐  ║
║  │ DRIVER: Jake Martinez                                       │  ║
║  │ Black Honda Civic • ABC 1234                                │  ║
║  │ ⭐ 4.8 rating (23 rides)                                     │  ║
║  │                                                             │  ║
║  │ Arriving in ~6 minutes                                      │  ║
║  │ 0.8 miles away                                              │  ║
║  │                                                             │  ║
║  │ [📞 Call Jake]        [💬 Message]                          │  ║
║  └─────────────────────────────────────────────────────────────┘  ║
║                                                                     ║
║  ┌─────────────────────────────────────────────────────────────┐  ║
║  │ STATUS                                                      │  ║
║  │                                                             │  ║
║  │  ✓ Requested          8:32 PM                               │  ║
║  │  ✓ Driver Assigned    8:34 PM                               │  ║
║  │  ● En Route to You    8:35 PM                               │  ║
║  │  ○ Picked Up                                                │  ║
║  │  ○ Completed                                                │  ║
║  │                                                             │  ║
║  └─────────────────────────────────────────────────────────────┘  ║
║                                                                     ║
║  📍 Pickup: 123 Main Street                                        ║
║  📍 Dropoff: 456 Oak Avenue                                        ║
║                                                                     ║
║                    [Cancel Ride]                                   ║
║                                                                     ║
╚════════════════════════════════════════════════════════════════════╝

Real-time: Driver location updates every 10 seconds
ETA Recalculation: Every 30 seconds using Distance Matrix API
Map: Google Maps JavaScript API with custom markers
Mobile: Full-screen map, driver card overlays on bottom
```

---

### Screen 5: Analytics Dashboard

```
╔════════════════════════════════════════════════════════════════════╗
║  FULCRUM                                    [Shifts] [Settings]    ║
║  Coordinator Dashboard > Analytics                                 ║
╠════════════════════════════════════════════════════════════════════╣
║                                                                     ║
║  Spring 2025 Semester                                              ║
║  📅 Date Range: [Jan 15, 2025] to [Mar 15, 2025]  [Apply]          ║
║                                                                     ║
║  ┌──────────────┬──────────────┬──────────────┬──────────────┐    ║
║  │ TOTAL RIDES  │ AVG WAIT TIME│ COMPLETION % │ AVG RATING   │    ║
║  │    847       │   6.2 min    │    94.3%     │  4.7 ⭐      │    ║
║  └──────────────┴──────────────┴──────────────┴──────────────┘    ║
║                                                                     ║
║  ┌─────────────────────────────────────────────────────────────┐  ║
║  │ RIDES OVER TIME                                             │  ║
║  │                                                             │  ║
║  │  80│                                                        │  ║
║  │    │           ╱╲                                           │  ║
║  │  60│          ╱  ╲        ╱╲                                │  ║
║  │    │    ╱╲   ╱    ╲      ╱  ╲    ╱╲                        │  ║
║  │  40│   ╱  ╲ ╱      ╲    ╱    ╲  ╱  ╲                       │  ║
║  │    │  ╱    ╱        ╲  ╱      ╲╱    ╲                      │  ║
║  │  20│ ╱    ╱          ╲╱              ╲                     │  ║
║  │    └──────────────────────────────────────                 │  ║
║  │     Mon  Tue  Wed  Thu  Fri  Sat  Sun                      │  ║
║  │                                                             │  ║
║  └─────────────────────────────────────────────────────────────┘  ║
║                                                                     ║
║  ┌─────────────────────────────────────────────────────────────┐  ║
║  │ DRIVER HOURS LEADERBOARD                                    │  ║
║  │                                                             │  ║
║  │  Rank  Driver Name       Total Hours    Rides   Avg Rating │  ║
║  │  ──────────────────────────────────────────────────────────│  ║
║  │  🥇 1   Jake Martinez        12.5        28      4.9 ⭐    │  ║
║  │  🥈 2   Sarah Kim            11.0        25      4.8 ⭐    │  ║
║  │  🥉 3   Mike Rodriguez       10.5        23      4.7 ⭐    │  ║
║  │     4   Emma Lopez           9.0         20      4.6 ⭐    │  ║
║  │     5   Tom Brown            8.5         19      4.8 ⭐    │  ║
║  │     6   Lisa Chen            7.0         15      4.7 ⭐    │  ║
║  │                                                             │  ║
║  │  [Export CSV]  [View Full Report]                           │  ║
║  └─────────────────────────────────────────────────────────────┘  ║
║                                                                     ║
║  ┌─────────────────────────────────────────────────────────────┐  ║
║  │ PEAK HOURS HEATMAP                                          │  ║
║  │                                                             │  ║
║  │      8pm  9pm  10pm 11pm 12am 1am  2am  3am                 │  ║
║  │  Mon ████ ████ █████████████████ ████ ███                   │  ║
║  │  Tue ███  ████ ████ █████████████████ ████                  │  ║
║  │  Wed ████ ████████████████████████████ ███                  │  ║
║  │  Thu ████████████████████████████████████████                │  ║
║  │  Fri ████████████████████████████████████████████             │  ║
║  │  Sat ████████████████████████████████████████                │  ║
║  │  Sun ███  ████ ████ ████ ████ ███  ██                      │  ║
║  │                                                             │  ║
║  └─────────────────────────────────────────────────────────────┘  ║
║                                                                     ║
╚════════════════════════════════════════════════════════════════════╝

Data Visualization: Charts.js or Recharts for graphs
Export: CSV download with detailed ride data
Filtering: Date range picker, driver filter, status filter
Real-time: KPI cards update every 30 seconds
```

---

## Design System

### Color Palette

**Primary Colors**:
- Navy Blue: `#1e3a8a` (primary brand color, headers, buttons)
- Gold/Amber: `#f59e0b` (accents, active states, success)
- White: `#ffffff` (backgrounds, cards)
- Gray 50: `#f9fafb` (light backgrounds)
- Gray 900: `#111827` (text)

**Status Colors**:
- Pending: `#6b7280` (gray)
- Assigned: `#3b82f6` (blue)
- En Route: `#8b5cf6` (purple)
- Picked Up: `#f59e0b` (amber)
- Completed: `#10b981` (green)
- Cancelled: `#ef4444` (red)

**Semantic Colors**:
- Success: `#10b981` (green)
- Warning: `#f59e0b` (amber)
- Error: `#ef4444` (red)
- Info: `#3b82f6` (blue)

---

### Typography

**Font Family**: Inter (Google Fonts)
```css
font-family: 'Inter', -apple-system, BlinkMacSystemFont, 'Segoe UI', sans-serif;
```

**Type Scale**:
- `text-xs`: 12px (0.75rem) - captions, helper text
- `text-sm`: 14px (0.875rem) - body small, labels
- `text-base`: 16px (1rem) - body text, inputs
- `text-lg`: 18px (1.125rem) - subheadings
- `text-xl`: 20px (1.25rem) - card titles
- `text-2xl`: 24px (1.5rem) - section headings
- `text-3xl`: 30px (1.875rem) - page titles
- `text-4xl`: 36px (2.25rem) - hero text

**Font Weights**:
- Regular: 400 (body text)
- Medium: 500 (labels, buttons)
- Semibold: 600 (subheadings, emphasis)
- Bold: 700 (headings, numbers)

---

### Spacing Scale

**Base Unit**: 4px

- `spacing-1`: 4px (0.25rem)
- `spacing-2`: 8px (0.5rem)
- `spacing-3`: 12px (0.75rem)
- `spacing-4`: 16px (1rem)
- `spacing-5`: 20px (1.25rem)
- `spacing-6`: 24px (1.5rem)
- `spacing-8`: 32px (2rem)
- `spacing-10`: 40px (2.5rem)
- `spacing-12`: 48px (3rem)
- `spacing-16`: 64px (4rem)

**Common Patterns**:
- Card padding: `spacing-6` (24px)
- Section margins: `spacing-8` (32px)
- Button padding: `spacing-3` `spacing-6` (12px 24px)
- Input padding: `spacing-3` (12px)

---

### Component Library (shadcn/ui)

**Core Components**:
- Button (primary, secondary, outline, ghost variants)
- Input (text, email, password with validation states)
- Select (dropdown with search)
- Dialog/Modal (centered overlay with backdrop)
- Card (elevated container with header/content/footer)
- Table (sortable columns, row actions)
- Badge (status indicators, counts)
- Avatar (user profile pictures with fallback initials)
- Tabs (navigation between views)
- Toast (success/error notifications)

**Form Components**:
- Form (React Hook Form integration)
- Label (accessible form labels)
- Error Message (validation feedback)
- Checkbox (multiple selection)
- Radio Group (single selection)
- Switch/Toggle (on/off states)

**Layout Components**:
- Container (max-width centering)
- Grid (responsive columns)
- Stack (vertical/horizontal spacing)
- Divider (visual separation)

---

## Success Metrics

### User Engagement Metrics

**Target**: Measure active usage and adoption

- **Rides per Week**: 100+ rides per 100 members (1 ride/member/week baseline)
- **Driver Acceptance Rate**: 90%+ of assigned rides accepted within 2 minutes
- **Rider Request Rate**: 60%+ of members request at least one ride per month
- **Coordinator Active Monitoring**: 80%+ of shifts have coordinator check-in at least once
- **Mobile App Usage**: 70%+ of rides requested via mobile (Phase 2)

---

### Operational Efficiency Metrics

**Target**: Improve DD operations vs. GroupMe status quo

- **Average Wait Time**: Under 8 minutes (request → driver accepts)
- **Driver Hour Variance**: Standard deviation under 3 hours per driver (equitable distribution)
- **Manual Assignment Rate**: Under 15% of rides require coordinator intervention
- **No-Driver Situations**: Under 5% of requests have no available driver
- **Ride Completion Rate**: 95%+ of accepted rides completed successfully

---

### Safety & Reliability Metrics

**Target**: Ensure safe, dependable service

- **Zero Incidents**: No safety incidents reported involving impaired drivers or unsafe behavior
- **Driver Approval Rate**: 100% of active drivers have approved license, insurance, and car info
- **Ride Completion Rate**: 95%+ of assigned rides completed (not cancelled)
- **Average Rating**: 4.5+ stars across all drivers
- **SOS Response Time**: Under 1 minute from SOS button to coordinator notification (Phase 2)

---

### Business Metrics

**Target**: Validate market fit and retention

- **Semester Renewal Rate**: 80%+ of chapters renew for following semester
- **Net Promoter Score (NPS)**: 50+ (coordinators and riders surveyed)
- **Customer Lifetime Value (LTV)**: $4,000 (4 semesters × $1,000 average)
- **Customer Acquisition Cost (CAC)**: Under $400 (LTV:CAC ratio of 10:1)
- **Churn Rate**: Under 15% per semester

---

## Edge Cases & Error Handling

### No Available Drivers

**Scenario**: Rider requests ride, but all drivers are offline or at capacity

**Handling**:
1. Show message: "No drivers available right now. We've notified your coordinator."
2. Ride stays in 'pending' status
3. Send push notification to coordinator with alert
4. Coordinator can manually message drivers or adjust schedules
5. Rider receives estimated wait time: "A driver will be assigned as soon as one becomes available"

---

### Request Timeout (Driver Doesn't Accept)

**Scenario**: Ride assigned to driver, but driver doesn't accept within 2 minutes

**Handling**:
1. After 2 minutes, auto-reassign to next available driver (Phase 2)
2. Log timeout event for driver performance tracking
3. Send notification to coordinator if timeouts exceed threshold (3+ per shift)
4. MVP: Coordinator sees "Timeout Alert" and manually reassigns

---

### GPS Unavailable

**Scenario**: Rider's phone has location services disabled or driver in poor GPS area

**Handling**:
1. Fallback to address-only mode (no live tracking)
2. Show message: "Live tracking unavailable. Your driver will call when they arrive."
3. Driver still sees pickup/dropoff addresses and can navigate
4. Coordinator sees "GPS Unavailable" badge on ride card

---

### Network Connection Loss

**Scenario**: Driver loses internet connection mid-ride

**Handling**:
1. Driver app caches last known ride state locally
2. Status update buttons queue actions offline
3. When connection restored, sync queued actions to database
4. Rider sees "Last updated X minutes ago" with last known location
5. Coordinator sees "Driver Offline" warning if no updates for 5+ minutes

---

### Duplicate Ride Requests

**Scenario**: Rider accidentally submits same request twice (double-click)

**Handling**:
1. Client-side debouncing (disable button for 2 seconds after submit)
2. Backend deduplication: Check for identical pickup/dropoff within last 5 minutes
3. If duplicate detected, show message: "You already have a pending request for this location"
4. Offer option: "Cancel previous request and submit new one"

---

### Rider No-Show

**Scenario**: Driver arrives at pickup, rider doesn't respond/show up

**Handling**:
1. Driver taps "Rider No-Show" button
2. Required: Wait 5 minutes at location before cancellation allowed
3. Driver selects reason: "No response to calls/texts", "Wrong address", "Rider cancelled via text"
4. Ride marked as 'cancelled' with reason logged
5. Coordinator receives notification to follow up with rider
6. No negative impact on driver's metrics

---

**Product Spec Version**: 1.0
**Last Updated**: 2025-11-12
