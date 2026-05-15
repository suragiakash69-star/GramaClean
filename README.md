# GramaClean
Grama-Waste Tracker

A smart village waste management system that enables residents to track waste collection vehicles in real time, receive arrival notifications, and report illegal dumping locations (blackspots) directly to the Panchayat administration.

1. Project Overview

Grama-Waste Tracker is a smart collection application designed for rural and semi-urban communities. The system improves waste collection transparency by allowing residents to know exactly when the collection vehicle is approaching their area.

The application also empowers citizens to actively participate in keeping their surroundings clean by reporting illegal dumping locations using photos and GPS-tagged reports.

Panchayat officials receive these reports in an administrative dashboard where they can monitor operations, assign cleanup tasks, and track issue resolution.

2. Problem Statement

Traditional waste management systems face several operational challenges:

Residents are unaware of vehicle arrival timings.
Missed waste collection due to poor communication.
Illegal dumping areas remain unnoticed.
Panchayat authorities lack live operational visibility.
Complaint handling is manual and inefficient.
No performance tracking for waste collection staff.

These issues reduce cleanliness, citizen satisfaction, and operational efficiency.

3. Solution

Grama-Waste Tracker solves these issues by providing:

Real-time GPS tracking of collection vehicles.
Smart notifications before vehicle arrival.
Citizen reporting of blackspots with image evidence.
Centralized Panchayat monitoring dashboard.
Route completion and analytics reports.
4. Key Features
4.1 Live Vehicle Tracking

Residents can view the live location of the waste collection tractor on an interactive map.

Features:
Real-time GPS updates.
Route visualization.
Current street information.
Estimated arrival prediction.
Benefits:
Reduces missed pickups.
Improves resident convenience.
4.2 Smart Notifications

Residents receive alerts when the vehicle is approximately 2 streets away.

Features:
Push notifications.
Geofence-based triggering.
Configurable alert distance.
Example Notification:

"Waste collection vehicle is approaching your street. Please keep waste ready."

4.3 Blackspot Reporting

Residents can report illegal dumping spots.

Features:
Camera integration.
Gallery upload.
GPS auto-location.
Optional comments.
Example Use Cases:
Open garbage dumping.
Construction waste.
Plastic waste accumulation.
4.4 Panchayat Dashboard

Administrative web dashboard for monitoring operations.

Features:
Live map.
Complaint management.
Driver activity monitoring.
Route reports.
Analytics.
4.5 Driver Module

Driver-specific functionality.

Features:
Route start.
Live GPS sharing.
Mark street completed.
Route completion.
5. System Architecture

Frontend (Mobile App + Dashboard) ↓ API Layer ↓ Backend Server ↓ Database + Cloud Storage ↓ GPS + Notification Services

6. Technology Stack
Mobile Application
Android Studio
Kotlin / Flutter
Backend
Node.js
Express.js
Database
Firebase Firestore
PostgreSQL
Cloud Services
Firebase Cloud Messaging
Firebase Storage
Maps & Tracking
Google Maps API
GPS Services
Dashboard
React.js
7. Project Modules
Resident Module

Functions:

Registration/Login
Live tracking
Notification preferences
Blackspot reporting
Complaint history
Driver Module

Functions:

Secure login
Route tracking
Status updates
Admin Module

Functions:

User management
Complaint management
Analytics
Route monitoring
8. Folder Structure
Grama-Waste-Tracker/
│
├── mobile-app/
│   ├── screens/
│   ├── models/
│   ├── services/
│   ├── widgets/
│   └── assets/
│
├── backend/
│   ├── routes/
│   ├── controllers/
│   ├── middleware/
│   ├── models/
│   └── services/
│
├── dashboard/
│   ├── components/
│   ├── pages/
│   └── api/
│
└── docs/
9. Installation Guide
Clone Repository
git clone <repository-url>
Navigate
cd Grama-Waste-Tracker
Backend Setup
cd backend
npm install
npm start
Dashboard Setup
cd dashboard
npm install
npm start
Mobile Setup
cd mobile-app
flutter pub get
flutter run
10. API Endpoints
Authentication

POST /api/auth/register POST /api/auth/login

Vehicle Tracking

GET /api/vehicle/live-location POST /api/vehicle/update-location

Blackspot Reports

POST /api/reports/create GET /api/reports/all PUT /api/reports/status

Notifications

POST /api/notifications/send

11. Database Design
Users Table
id
name
phone
role
address
Vehicles Table
id
driver_id
latitude
longitude
status
Reports Table
id
user_id
image_url
latitude
longitude
status
12. User Roles
Resident

Can:

Track vehicle
Receive alerts
Report blackspots
Driver

Can:

Share live location
Update route status
Admin

Can:

Monitor vehicles
Resolve reports
View analytics
13. Application Workflow
Driver starts route.
GPS tracking starts.
Residents see live vehicle.
Geofence triggers notifications.
Residents submit blackspot reports.
Admin reviews reports.
Cleanup task assigned.
Issue marked resolved.
14. Security Features
JWT authentication.
Role-based access control.
Encrypted API communication.
Secure cloud image storage.
Session timeout.
15. Testing Strategy
Unit Testing
API testing.
UI component testing.
Integration Testing
GPS integration.
Notification flow.
User Acceptance Testing
Residents.
Drivers.
Panchayat officials.
16. Deployment
Backend
AWS / Render / Railway
Dashboard
Vercel / Netlify
Mobile App
Google Play Store
17. Future Enhancements
AI-based waste hotspot prediction.
Route optimization.
QR verification.
Local language voice assistant.
Offline sync mode.

19. License

This project is intended for academic and research purposes.

MIT License.
