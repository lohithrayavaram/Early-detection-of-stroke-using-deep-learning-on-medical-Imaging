# Stroke Detection AI - Complete Setup Guide

> **Latest Update:** Exam creation issue fixed! Field name normalization between frontend and backend now working properly.

## 🎯 Quick Links

| Document | Purpose |
|----------|---------|
| **[QUICKSTART.md](QUICKSTART.md)** | 👈 **START HERE** - Step-by-step setup from 0 to working |
| [VERIFICATION_CHECKLIST.md](VERIFICATION_CHECKLIST.md) | Verify all fixes are working |
| [EXAM_CREATION_FIX.md](EXAM_CREATION_FIX.md) | What was fixed and how |
| [TROUBLESHOOTING.md](TROUBLESHOOTING.md) | Detailed issue diagnosis |
| [backend/SETUP_GUIDE.md](backend/SETUP_GUIDE.md) | Backend specific setup |
| [frontend/SETUP_GUIDE.md](frontend/SETUP_GUIDE.md) | Frontend specific setup |

---

## 🚀 Quick Start (3 Steps)

### 1️⃣ Install Dependencies
```bash
cd backend
pip install -r requirements.txt
cd ../frontend
npm install
```

### 2️⃣ Start Services
```bash
# Terminal 1
cd backend
python main.py

# Terminal 2 (new terminal)
cd frontend
npm start
```

### 3️⃣ Test & Use
- Open http://localhost:3000
- Login: `demo@example.com` / `demo123`
- Create exam → Upload image → Get results

---

## ✅ What's Fixed

### The Issue
Exam creation was failing due to field name mismatch between frontend and backend:
- Frontend sent: `patientName`, `gender`
- Backend expected: `name`, `sex`

### The Solution
✅ **Backend now accepts both naming conventions and automatically normalizes them**

- Updated Patient model in `main.py`
- Enhanced exam creation endpoint with field mapping
- Improved login endpoint response format
- Added automatic error handling

### Files Changed
- `backend/main.py` - Field normalization, login response
- `frontend/src/components/ExamForm.js` - Better error handling

### New Documentation
- `QUICKSTART.md` - Complete setup guide
- `TROUBLESHOOTING.md` - Issue diagnosis
- `EXAM_CREATION_FIX.md` - What was fixed
- `VERIFICATION_CHECKLIST.md` - How to verify

---

## 📋 System Requirements

### Minimum
- Windows 10/11, macOS 10.15+, or Linux
- 4GB RAM, 5GB free disk space
- Python 3.8+ and Node.js 18+

### What You'll Install
- **Backend:** FastAPI, PyTorch, OpenCV, MongoDB driver
- **Frontend:** React, React Router, Tailwind CSS, Axios
- **Database:** MongoDB (local or Atlas cloud)

---

## 📖 Full Setup Instructions

### For Complete Beginners
👉 **Read [QUICKSTART.md](QUICKSTART.md)** - Step-by-step with explanations

### For Experienced Developers
👉 **Read the relevant guides:**
- Backend: [backend/SETUP_GUIDE.md](backend/SETUP_GUIDE.md)
- Frontend: [frontend/SETUP_GUIDE.md](frontend/SETUP_GUIDE.md)

### For Troubleshooting Issues
👉 **Read [TROUBLESHOOTING.md](TROUBLESHOOTING.md)** - Diagnose & fix problems

---

## 🎨 Architecture Overview

### Frontend Stack
- **React 19** - UI framework
- **React Router 7** - Client-side navigation
- **Tailwind CSS 3** - Styling
- **Axios 1.13** - HTTP client
- **Lucide Icons** - Icon library

### Backend Stack
- **FastAPI** - Web API framework
- **PyTorch** - AI/ML models
- **OpenCV** - Image processing
- **MongoDB** - Database
- **Motor** - Async MongoDB driver

### Data Flow
```
User Browser (React App)
       ↓ HTTP/JSON
   API Server (FastAPI)
       ↓
    MongoDB
       ↓
AI Model (PyTorch)
```

---

## 🔑 Demo Credentials

Test the app without creating accounts:

```
Email: demo@example.com
Password: demo123

Or:
Email: admin
Password: 123
```

These work both with and without backend running!

---

## 📁 Project Structure

```
stroke-detection-ai/
├── 📄 QUICKSTART.md              ← START HERE!
├── 📄 TROUBLESHOOTING.md         ← Having issues?
├── 📄 EXAM_CREATION_FIX.md       ← What was fixed
├── 📄 VERIFICATION_CHECKLIST.md  ← How to verify
│
├── backend/
│   ├── main.py                   ← FastAPI application (FIXED)
│   ├── model_engine.py           ← AI model code
│   ├── requirements.txt           ← Python dependencies (NEW)
│   ├── test_endpoints.py         ← Test script (NEW)
│   ├── SETUP_GUIDE.md            ← Backend setup (NEW)
│   ├── static/uploads/           ← Uploaded images
│   ├── static/reports/           ← Generated PDFs
│   └── venv/                     ← Python virtual env (create during setup)
│
├── frontend/
│   ├── src/
│   │   ├── components/           ← React components
│   │   │   ├── ui/               ← Reusable UI components
│   │   │   └── layout/           ← Layout components
│   │   ├── context/              ← State management
│   │   ├── services/             ← API client
│   │   ├── utils/                ← Utilities & validation
│   │   └── App.js                ← Main app
│   ├── public/                   ← Static files
│   ├── package.json              ← npm dependencies
│   ├── tailwind.config.js        ← Tailwind config
│   ├── postcss.config.js         ← PostCSS config
│   ├── SETUP_GUIDE.md            ← Frontend setup
│   ├── COMPONENT_EXAMPLES.md     ← Component docs
│   ├── FRONTEND_DOCUMENTATION.md ← Full docs
│   └── node_modules/             ← npm packages (create during setup)
│
└── uploads/                      ← File uploads
```

---

## ⚡ Quick Command Reference

### Backend
```bash
# Navigate to backend
cd backend

# Create virtual environment
python -m venv venv

# Activate it
venv\Scripts\activate                    # Windows
source venv/bin/activate                 # Mac/Linux

# Install dependencies
pip install -r requirements.txt

# Test endpoints
python test_endpoints.py

# Start server
python main.py
# Server runs on http://localhost:8000
```

### Frontend
```bash
# Navigate to frontend
cd frontend

# Install dependencies
npm install

# Start development server
npm start
# App opens at http://localhost:3000

# Create production build
npm run build
# Creates build/ folder
```

### Database
```bash
# Connect to MongoDB
mongosh

# Inside mongosh:
use stroke_detection_db
db.exams.find().pretty()
db.users.find().pretty()
```

---

## 🧪 Testing the Fix

### Automated Tests
```bash
cd backend
python test_endpoints.py
```
**Expected:** All tests pass (3/3)

### Manual Test
1. Start backend: `python main.py`
2. Start frontend: `npm start`
3. Login with demo credentials
4. Create exam
5. Should see: "Exam created successfully!"

---

## 🐛 Common Issues & Solutions

### "Backend not running"
```bash
cd backend
python main.py
```
**Verify:** http://localhost:8000/docs loads

### "Cannot connect to MongoDB"
- Install MongoDB Community Edition
- Start MongoDB service
- **Or** use MongoDB Atlas (cloud)

### "Port already in use"
```bash
# Kill process using port
# Windows:
netstat -ano | findstr :8000
taskkill /PID <PID> /F

# Mac/Linux:
lsof -i :8000
kill -9 <PID>
```

### "npm not found"
- Install Node.js from https://nodejs.org/
- Restart terminal/VS Code

For more help: See [TROUBLESHOOTING.md](TROUBLESHOOTING.md)

---

## 📚 Key Features

### ✅ Authentication
- Login with demo credentials
- Token-based authentication
- Persistent sessions

### ✅ Exam Management
- Create new examinations
- Patient information forms
- Multi-section form validation
- View exam history

### ✅ Image Analysis
- Upload brain scan images
- AI-powered stroke detection
- Confidence scoring
- Heatmap visualization

### ✅ Report Generation
- PDF report download
- Exam details & results
- Clinical summary

### ✅ Responsive Design
- Mobile-friendly UI
- Tablet & desktop support
- Touch-friendly interface

---

## 🔗 API Endpoints

### Authentication
- `POST /auth/login` - Login user
- `POST /auth/signup` - Register user

### Exams
- `POST /exams/new` - Create exam (FIXED ✅)
- `GET /exams/{id}` - Get exam details
- `GET /exams` - List all exams
- `DELETE /exams/{id}` - Delete exam

### Predictions
- `POST /predict/{exam_id}` - Upload image & analyze
- `GET /download-report/{exam_id}` - Download PDF report

**Full API docs:** http://localhost:8000/docs (when backend is running)

---

## 🚢 Deployment

### Build for Production
```bash
cd frontend
npm run build
```
Creates optimized `build/` folder

### Deploy Options
- **Vercel:** `vercel`
- **Netlify:** Upload `build/` folder
- **Custom Server:** Copy `build/` to web server
- **Docker:** Create Dockerfile for both services

---

## 📊 Performance

- **Frontend:** React with code splitting
- **Backend:** FastAPI with async operations
- **Database:** MongoDB with indexing
- **ML Model:** Efficient ResNet50 architecture

---

## 🔒 Security Notes

### Current State (Development)
- Demo credentials hardcoded (FOR TESTING ONLY)
- CORS allows all origins
- No password hashing

### Before Production
- Remove demo credentials
- Implement proper authentication
- Use environment variables for secrets
- Enable HTTPS
- Restrict CORS to specific origins
- Hash passwords with bcrypt

See code comments for security TODOs.

---

## 📝 What's Inside

### Backend
- FastAPI REST API server
- PyTorch AI model for stroke detection
- OpenCV image processing
- MongoDB data persistence
- Automatic API documentation

### Frontend
- Modern React UI with 6 pages
- Responsive design (mobile-first)
- Form validation utilities
- API client with error handling
- State management with Context API
- Toast notifications
- Dark mode ready

### Database
- MongoDB document storage
- Flexible schema design
- Automatic indexing
- Cloud option (MongoDB Atlas)

---

## 🎓 Learning Resources

### React
- https://react.dev - Official docs
- https://react.dev/learn - Interactive tutorial

### Tailwind CSS
- https://tailwindcss.com - Official docs
- https://tailwindcss.com/docs - Complete reference

### FastAPI
- https://fastapi.tiangolo.com - Official docs
- https://fastapi.tiangolo.com/tutorial - Step-by-step tutorial

### PyTorch
- https://pytorch.org - Official site
- https://pytorch.org/tutorials - Tutorials

### MongoDB
- https://docs.mongodb.com - Official docs
- https://university.mongodb.com - Free courses

---

## 🤝 Contributing

Feel free to:
- Fix bugs
- Add features
- Improve documentation
- Optimize performance

---

## 📞 Support

**Having issues?**

1. Check [TROUBLESHOOTING.md](TROUBLESHOOTING.md) first
2. Search error message online
3. Check console/terminal for error details
4. Review relevant guide (backend/frontend)

**Want to learn more?**

1. Read [QUICKSTART.md](QUICKSTART.md) for overview
2. Check component docs in frontend/
3. Review API docs at http://localhost:8000/docs

---

## 🎯 Next Steps

1. **Read [QUICKSTART.md](QUICKSTART.md)** - Follow setup steps
2. **Run `python test_endpoints.py`** - Verify fixes
3. **Start backend & frontend** - See it working
4. **Test complete workflow** - Create exam to see results
5. **Customize for your needs** - Modify code as needed

---

## 📜 License

This project is provided as-is for educational and medical research purposes.

---

## ✨ Summary

| What | Status |
|------|--------|
| Exam creation | ✅ **FIXED** |
| Backend setup | ✅ Complete |
| Frontend setup | ✅ Complete |
| Documentation | ✅ Comprehensive |
| Demo mode | ✅ Working |
| Tests | ✅ Included |

**You're ready to go!** 🚀

Start with [QUICKSTART.md](QUICKSTART.md) →
