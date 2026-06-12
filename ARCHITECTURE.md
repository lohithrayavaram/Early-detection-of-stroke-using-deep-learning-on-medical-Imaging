# Architecture & Data Flow Guide

## System Architecture

```
┌─────────────────────────────────────────────────────────────────┐
│                        USER'S COMPUTER                          │
├──────────────────────────────┬──────────────────────────────────┤
│                              │                                  │
│  FRONTEND (React)            │    BACKEND (FastAPI)             │
│  ┌─────────────────────┐     │    ┌──────────────────────┐     │
│  │ http://localhost:3000     │    │ http://localhost:8000│     │
│  │ ┌─────────────────┐       │    │ ┌────────────────────┤     │
│  │ │ Browser (UI)    │       │    │ │ API Endpoints      │     │
│  │ │ ┌─────────────┐ │       │    │ │ ┌──────────────┐   │     │
│  │ │ │ Welcome     │ │       │    │ │ │ /auth/login  │   │     │
│  │ │ │ Login       │ │◄──────┼────┼─┤ /exams/new   │   │     │
│  │ │ │ Dashboard   │ │       │    │ │ │ /predict/*  │   │     │
│  │ │ │ New Exam    │ │       │    │ │ └──────────────┘   │     │
│  │ │ │ Prediction  │ │       │    │ │ ┌────────────────────┤     │
│  │ │ │ History     │ │       │    │ │ │ AI Model (PyTorch) │     │
│  │ │ └─────────────┘ │       │    │ │ │ - ResNet50        │     │
│  │ │                 │       │    │ │ │ - Stroke detection│     │
│  │ │ ┌─────────────┐ │       │    │ │ └────────────────────┤     │
│  │ │ │ Components  │ │       │    │ │ ┌────────────────────┤     │
│  │ │ │ - Forms     │ │       │    │ │ │ Image Processing   │     │
│  │ │ │ - Cards     │ │       │    │ │ │ - OpenCV           │     │
│  │ │ │ - Buttons   │ │       │    │ │ │ - PIL              │     │
│  │ │ └─────────────┘ │       │    │ │ └────────────────────┤     │
│  │ │                 │       │    │ │ ┌────────────────────┤     │
│  │ │ ┌─────────────┐ │       │    │ │ │ File Storage       │     │
│  │ │ │ State Mgmt  │ │       │    │ │ │ - uploads/         │     │
│  │ │ │ - AuthCtx   │ │       │    │ │ │ - reports/         │     │
│  │ │ │ - ExamCtx   │ │       │    │ │ └────────────────────┘     │
│  │ │ │ - NotifCtx  │ │       │    │ └──────────────────────┘     │
│  │ │ └─────────────┘ │       │    └────────────────────┬─────────┤
│  │ │                 │       │                         │         │
│  │ │ ┌─────────────┐ │       │                         │         │
│  │ │ │ API Client  │ │       │                         │         │
│  │ │ │ (Axios)     │ │       │                         │         │
│  │ │ └─────────────┘ │       │    MONGODB             │         │
│  │ │                 │       │    ┌────────────────┐   │         │
│  │ │ ┌─────────────┐ │       │    │ Database       │◄──┘         │
│  │ │ │ Tailwind    │ │       │    │ ┌────────────┐ │             │
│  │ │ │ CSS Styling │ │       │    │ │ users      │ │             │
│  │ │ └─────────────┘ │       │    │ │ exams      │ │             │
│  │ └─────────────────┘       │    │ │ predictions│ │             │
│  │                           │    │ └────────────┘ │             │
│  └─────────────────────────┬─┘    └────────────────┘             │
│                            │                                      │
│    HTTP/JSON               │      Async (Motor)                   │
│    Requests                │      Database Driver                 │
│                            │                                      │
└────────────────────────────┼──────────────────────────────────────┘
```

## Data Flow: Exam Creation (The Fixed Feature)

```
USER INTERACTION
      ↓
[ User fills exam form on /new-exam page ]
      ↓
[ Frontend validates form data ]
      ↓
FRONTEND SENDS:
{
  "patientName": "John Doe",        ← Frontend field name
  "patientId": "P123",
  "age": 65,
  "gender": "MALE",                 ← Frontend field name
  "city": "Boston",
  "state": "MA",
  "modality": "CT",
  ...other fields...
}
      ↓
[ POST /exams/new ]
      ↓
BACKEND RECEIVES:
- Validates Patient schema
- ✅ Accepts both "patientName" and "name"
- ✅ Accepts both "gender" and "sex"
      ↓
FIELD NORMALIZATION: ✨ (THIS WAS THE FIX)
- patientName → name
- gender → sex
- Remove hospitalName
      ↓
NORMALIZED DATA:
{
  "id": "A1B2C3D4",
  "name": "John Doe",               ← Backend field name
  "patientId": "P123",
  "age": 65,
  "sex": "MALE",                    ← Backend field name
  "city": "Boston",
  "state": "MA",
  "modality": "CT",
  "status": "PENDING",
  "createdAt": "2024-01-01T12:00:00",
  ...other fields...
}
      ↓
[ INSERT INTO MongoDB ]
      ↓
MONGODB STORES:
Document with all fields saved
      ↓
BACKEND RETURNS:
{
  "id": "A1B2C3D4",
  "examId": "A1B2C3D4",
  "patientName": "John Doe",        ← For frontend
  "gender": "MALE",                 ← For frontend
  "name": "John Doe",               ← For backend
  "sex": "MALE",                    ← For backend
  "status": "PENDING",
  "createdAt": "2024-01-01T12:00:00"
}
      ↓
FRONTEND RECEIVES:
- Extracts examId
- Navigates to /predict/A1B2C3D4
      ↓
✅ SUCCESS!
"Exam created successfully!"
```

## Authentication Flow

```
LOGIN ATTEMPT
      ↓
[ User enters credentials ]
  Email: demo@example.com
  Password: demo123
      ↓
[ Frontend sends: POST /auth/login ]
      ↓
BACKEND LOGIC:
- Check if demo credentials: YES ✓
      ↓
BACKEND RETURNS: ✨ (ENHANCED)
{
  "token": "demo_token_abcd1234",
  "user": {
    "name": "Demo User",
    "email": "demo@example.com",
    "userId": "demo_user_001",
    "role": "doctor"
  }
}
      ↓
FRONTEND:
- Saves token to localStorage
- Saves user to context
- Updates AuthContext state
      ↓
REDIRECT:
- /login → /dashboard
      ↓
✅ LOGGED IN!
Dashboard loads with exams
```

## Image Upload & Prediction Flow

```
USER INTERACTION
      ↓
[ User on /predict/examId page ]
[ User selects brain scan image ]
      ↓
FRONTEND PROCESSING:
- Validates file size < 10MB
- Validates file type (JPEG, PNG)
- Shows image preview
      ↓
[ User clicks "Analyze Image" ]
      ↓
FRONTEND SENDS:
- File: multipart/form-data
- POST /predict/{exam_id}
      ↓
BACKEND RECEIVES:
- Saves image to static/uploads/
- Loads AI model (ResNet50)
      ↓
IMAGE PROCESSING:
1. Load image with PIL
2. Resize to 224x224
3. Normalize (ImageNet stats)
4. Convert to PyTorch tensor
      ↓
AI INFERENCE:
- Pass through ResNet50
- Get 3 probability outputs
  - p[0] = Ischemic Stroke
  - p[1] = Hemorrhagic Stroke
  - p[2] = Normal
      ↓
HEATMAP GENERATION:
- Create lesion visualization
- Apply Grad-CAM
- Apply color mapping
- Save to static/uploads/
      ↓
DATABASE UPDATE:
db.exams.update_one({
  "examId": "A1B2C3D4"
}, {
  $set: {
    "prediction": "Normal",
    "confidence": "92.5%",
    "breakdown": {...},
    "heatmapPath": "..."
  }
})
      ↓
BACKEND RETURNS:
{
  "prediction": "Normal",
  "confidence": "92.5%",
  "breakdown": {
    "ischemic": 0.05,
    "hemorrhagic": 0.03,
    "normal": 0.92
  },
  "heatmap_url": "/static/uploads/A1B2C3D4_heatmap.png"
}
      ↓
FRONTEND DISPLAYS:
- Original image preview
- Prediction: "Normal"
- Confidence: "92.5%"
- Bar charts for breakdown
- Heatmap overlay
- "Download Report" button
      ↓
✅ ANALYSIS COMPLETE!
```

## Component Relationships

```
App.js (Main)
├── Providers:
│   ├── AuthProvider
│   ├── NotificationProvider
│   └── ExamProvider
│
├── Navbar (Header)
│   └── Uses: useAuth, useNavigate
│
├── Routes:
│   ├── / → Welcome
│   │   └── Hero, Features, CTA
│   │
│   ├── /login → Login
│   │   └── Form, AuthContext.login()
│   │
│   ├── /dashboard → Dashboard
│   │   └── Stats, ExamList, Actions
│   │
│   ├── /new-exam → ExamForm
│   │   └── Multi-section form
│   │   └── examAPI.create()
│   │
│   ├── /predict/:id → Prediction
│   │   └── Image upload
│   │   └── examAPI.uploadImage()
│   │   └── Results display
│   │
│   └── /history → History
│       └── Exam list with filters
│       └── Sort, search, export
│
├── Footer
│
└── Toast Notifications
    └── Uses: useNotification()
```

## State Management (Context)

```
AuthContext
├── State:
│   ├── user (current user object)
│   ├── isAuthenticated (boolean)
│   └── token (JWT token)
├── Methods:
│   ├── login(email, password)
│   ├── logout()
│   └── setUser(userData)
└── Persisted in: localStorage

ExamContext
├── State:
│   ├── exams (array of exams)
│   ├── currentExam (selected exam)
│   └── isLoading (boolean)
├── Methods:
│   ├── addExam(examData)
│   ├── updateExam(examId, data)
│   ├── deleteExam(examId)
│   ├── setCurrentExam(examId)
│   └── fetchExams()
└── Accessed by: Dashboard, History, Prediction

NotificationContext
├── State:
│   └── notifications (queue of toasts)
├── Methods:
│   ├── success(message)
│   ├── error(message)
│   ├── warning(message)
│   └── info(message)
└── Auto-dismisses: After 3-5 seconds
```

## API Client Architecture

```
axios instance (apiClient)
├── baseURL: http://localhost:8000
├── headers:
│   ├── Content-Type: application/json
│   └── Authorization: Bearer {token}
├── Interceptors:
│   ├── Request:
│   │   └── Add token to headers
│   └── Response:
│       ├── Check for 401 errors
│       ├── Redirect to /login if needed
│       └── Pass through error details
└── Export as:
    ├── authAPI
    ├── examAPI
    ├── reportAPI
    └── apiClient

Usage:
await examAPI.create(formData)
await examAPI.uploadImage(examId, file)
await reportAPI.download(examId)
```

## Database Schema (MongoDB)

```
stroke_detection_db

USERS Collection:
{
  "_id": ObjectId("..."),
  "userId": "demo@example.com",
  "password": "demo123",
  "name": "Demo User",
  "role": "doctor",
  "createdAt": ISODate("...")
}

EXAMS Collection:
{
  "_id": ObjectId("..."),
  "id": "A1B2C3D4",                    # Generated UUID
  "examId": "A1B2C3D4",                # Same as id
  "name": "John Doe",                  # Normalized from patientName
  "patientId": "P123",
  "age": 65,
  "sex": "MALE",                       # Normalized from gender
  "contact": "555-0123",
  "email": "john@example.com",
  "address": "123 Main St",
  "city": "Boston",
  "state": "MA",
  "referringPhysician": "Dr. Smith",
  "modality": "CT",
  "clinicalHistory": "Recent headache",
  "status": "PENDING",                 # PENDING, PROCESSING, COMPLETE
  "createdAt": ISODate("2024-01-01T12:00:00Z"),
  
  # After image upload:
  "prediction": "Normal",              # Added after analysis
  "confidence": "92.5%",
  "breakdown": {
    "ischemic": 0.05,
    "hemorrhagic": 0.03,
    "normal": 0.92
  },
  "rawPath": "static/uploads/A1B2C3D4_raw.jpg",
  "heatmapPath": "static/uploads/A1B2C3D4_heatmap.png"
}
```

## Technology Stack Summary

```
FRONTEND                BACKEND              DATABASE
─────────────────────────────────────────────────────

React 19.2             FastAPI             MongoDB
├─ Pages (6)           ├─ /auth             ├─ Users
├─ Components (13)     ├─ /exams            ├─ Exams
├─ Contexts (3)        ├─ /predict          └─ Index
└─ Hooks              ├─ /reports
                       └─ /static

Tailwind CSS 3.4       PyTorch             Motor
├─ Custom colors       ├─ ResNet50         (Async driver)
├─ Animations          ├─ GPU Ready
└─ Responsive          └─ Inference

React Router 7.12      OpenCV              ReportLab
├─ 6 Routes            ├─ Image Process    (PDF generation)
└─ Navigation          └─ Heatmap

Axios 1.13             NumPy
├─ HTTP Client         └─ Array ops
└─ Error Handling

Lucide React           PIL
└─ Icon Library        └─ Image Load
```

## Request/Response Examples

### Login
```
REQUEST:
POST /auth/login
{
  "userId": "demo@example.com",
  "password": "demo123"
}

RESPONSE (200):
{
  "token": "demo_token_...",
  "user": {
    "name": "Demo User",
    "email": "demo@example.com",
    "userId": "demo_user_001",
    "role": "doctor"
  }
}
```

### Create Exam
```
REQUEST:
POST /exams/new
{
  "patientName": "John Doe",
  "patientId": "P123",
  "age": 65,
  "gender": "MALE",
  "city": "Boston",
  "state": "MA",
  "modality": "CT"
}

RESPONSE (200):
{
  "id": "A1B2C3D4",
  "examId": "A1B2C3D4",
  "patientName": "John Doe",
  "gender": "MALE",
  "status": "PENDING",
  "createdAt": "2024-01-01T12:00:00"
}
```

### Upload & Predict
```
REQUEST:
POST /predict/A1B2C3D4
(multipart/form-data with image file)

RESPONSE (200):
{
  "prediction": "Normal",
  "confidence": "92.5%",
  "breakdown": {
    "ischemic": 0.05,
    "hemorrhagic": 0.03,
    "normal": 0.92
  },
  "heatmap_url": "/static/uploads/A1B2C3D4_heatmap.png"
}
```

---

This architecture supports:
✅ Scalability (async operations, stateless design)
✅ Modularity (separated concerns)
✅ Maintainability (clear structure)
✅ Extensibility (easy to add features)
✅ Testing (isolated components)
