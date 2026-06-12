# 🎯 Quick Reference Card

Print this and keep it handy while developing!

---

## 🚀 Getting Started (Copy & Paste)

### Backend Setup & Run
```bash
# One-time setup
cd backend
pip install -r requirements.txt

# Start server
python main.py
# or test first:
python test_endpoints.py
```

### Frontend Setup & Run
```bash
# One-time setup
cd frontend
npm install

# Start app
npm start
# Browser opens automatically to http://localhost:3000
```

---

## 📍 URLs

| Service | URL | Note |
|---------|-----|------|
| Frontend | http://localhost:3000 | React app |
| Backend | http://localhost:8000 | API server |
| API Docs | http://localhost:8000/docs | Swagger UI |
| Database | localhost:27017 | MongoDB |

---

## 🔐 Demo Credentials

```
Email: demo@example.com
Password: demo123

Or:
Email: admin
Password: 123
```

---

## 📁 Important Files

### Backend
```
backend/
├── main.py               ← Main API code
├── requirements.txt      ← Dependencies to install
├── test_endpoints.py     ← Run tests: python test_endpoints.py
└── static/uploads/       ← Uploaded images go here
```

### Frontend
```
frontend/
├── src/
│   ├── components/       ← React components
│   ├── context/          ← State management
│   ├── services/api.js   ← API client (connects to backend)
│   └── App.js            ← Main app
└── package.json          ← npm packages to install
```

---

## 🔌 API Endpoints

### Login
```
POST /auth/login
Body: {
  "userId": "demo@example.com",
  "password": "demo123"
}
```

### Create Exam ✅ FIXED
```
POST /exams/new
Body: {
  "patientName": "John Doe",
  "patientId": "P123",
  "age": 65,
  "gender": "MALE",
  "city": "Boston",
  "state": "MA",
  "modality": "CT"
}
```

### Upload & Predict
```
POST /predict/{examId}
Body: (multipart/form-data with image file)
```

### Download Report
```
GET /download-report/{examId}
```

---

## 🐛 Common Problems

| Problem | Solution |
|---------|----------|
| Backend won't start | `python main.py` from backend/ folder |
| "Port already in use" | Kill process or use different port |
| "ModuleNotFoundError" | `pip install -r requirements.txt` |
| MongoDB error | Start MongoDB service or use Atlas |
| Frontend won't load | `npm install && npm start` from frontend/ |
| "Cannot reach backend" | Check http://localhost:8000/docs opens |
| CORS errors | Backend CORS is already configured |
| API 400 errors | Check [TROUBLESHOOTING.md](TROUBLESHOOTING.md) |

---

## 🧪 Testing

### Test Backend Endpoints
```bash
cd backend
python test_endpoints.py
# Expected: 3/3 tests pass ✓
```

### Test Frontend
1. Open http://localhost:3000
2. Login with demo@example.com / demo123
3. Try creating exam
4. Should see "Exam created successfully!"

### Test API Directly
```bash
# Login
curl -X POST http://localhost:8000/auth/login \
  -H "Content-Type: application/json" \
  -d '{"userId":"demo@example.com","password":"demo123"}'

# View API docs
curl http://localhost:8000/docs
```

---

## 💾 Database

### Check MongoDB is Running
```bash
mongosh
# Should connect to MongoDB shell
```

### View Database Contents
```bash
mongosh
use stroke_detection_db
db.exams.find().pretty()
```

### Reset Database (DELETE ALL DATA)
```bash
mongosh
use stroke_detection_db
db.exams.deleteMany({})
db.users.deleteMany({})
```

---

## 🎨 Frontend Components

### Available UI Components
- Button
- Input
- Select
- Textarea
- Card
- Alert
- Badge
- Modal
- Loading
- Toast

### Available Pages
- Welcome (/)
- Login (/login)
- Dashboard (/dashboard)
- New Exam (/new-exam)
- Prediction (/predict/:examId)
- History (/history)

### State Management (Context)
- AuthContext - User auth state
- ExamContext - Exam data state
- NotificationContext - Toast messages

---

## 📊 What's Fixed ✅

| Feature | Status |
|---------|--------|
| Exam creation | ✅ Working |
| Field name mapping | ✅ Automatic |
| Login endpoint | ✅ Enhanced |
| Error handling | ✅ Improved |
| Error messages | ✅ Detailed |

---

## 📚 Quick Docs

| Topic | File |
|-------|------|
| Setup steps | [QUICKSTART.md](QUICKSTART.md) |
| Troubleshooting | [TROUBLESHOOTING.md](TROUBLESHOOTING.md) |
| System design | [ARCHITECTURE.md](ARCHITECTURE.md) |
| What was fixed | [EXAM_CREATION_FIX.md](EXAM_CREATION_FIX.md) |
| How to verify | [VERIFICATION_CHECKLIST.md](VERIFICATION_CHECKLIST.md) |
| All docs index | [DOCUMENTATION_INDEX.md](DOCUMENTATION_INDEX.md) |

---

## 🎯 Development Workflow

### Making a Change to Frontend
1. Edit file in `frontend/src/`
2. Save (app hot-reloads)
3. View in browser
4. Check console (F12) for errors

### Making a Change to Backend
1. Edit file in `backend/`
2. Kill backend with Ctrl+C
3. Run `python main.py` again
4. Test with http://localhost:8000/docs

### Making a Database Change
1. Edit MongoDB query in backend
2. Test with `mongosh`
3. Restart backend
4. Test endpoint

---

## 🔍 Debugging

### Browser Console (F12)
- Frontend errors
- Network requests/responses
- State changes

### Backend Terminal
- Server status
- Request logs
- Database errors
- AI model logs

### MongoDB Shell
```bash
mongosh
show dbs           # List databases
use stroke_detection_db  # Select database
db.exams.count()   # Count exams
db.exams.findOne() # View one exam
```

---

## 📦 Key Dependencies

### Backend
- FastAPI (web framework)
- PyTorch (AI model)
- OpenCV (image processing)
- MongoDB (database)
- Motor (async DB driver)

### Frontend
- React (UI library)
- React Router (navigation)
- Tailwind CSS (styling)
- Axios (HTTP client)
- Lucide React (icons)

---

## 🚀 Commands at a Glance

```bash
# Setup
pip install -r requirements.txt
npm install

# Run
python main.py                 # Backend
npm start                      # Frontend

# Test
python test_endpoints.py       # Backend tests

# Debug
mongosh                        # Database shell
curl http://localhost:8000/docs # API docs

# Clean
rm -rf backend/venv           # Remove backend env
rm -rf frontend/node_modules  # Remove npm packages
```

---

## ⏱️ Typical Startup Time

- Backend: 2-3 seconds
- Frontend: 10-15 seconds
- MongoDB: 1-2 seconds (if already running)
- First time (with installations): 20-30 minutes

---

## 🎓 Learning Path

1. Read [START_HERE.md](START_HERE.md) - 5 min
2. Follow [QUICKSTART.md](QUICKSTART.md) - 30 min
3. Run tests - 5 min
4. Read [ARCHITECTURE.md](ARCHITECTURE.md) - 20 min
5. Explore code - 30 min
6. Modify something - 30 min
7. ✅ You're productive!

---

## 📞 Need Help?

### Quick Fixes
1. Check [TROUBLESHOOTING.md](TROUBLESHOOTING.md)
2. Run `python test_endpoints.py`
3. Check console errors (F12 or terminal)
4. Verify MongoDB is running

### Getting More Info
1. Check [DOCUMENTATION_INDEX.md](DOCUMENTATION_INDEX.md) for all docs
2. Read [ARCHITECTURE.md](ARCHITECTURE.md) for system design
3. View API docs at http://localhost:8000/docs
4. Check component examples in code

---

## ✨ Pro Tips

1. **Keep terminals open** - Don't close backend/frontend while testing
2. **Use demo mode** - Test frontend without full backend setup
3. **Watch console** - Browser (F12) and terminal show all issues
4. **Test incrementally** - Small changes are easier to debug
5. **Use Git** - Commit before major changes so you can revert
6. **Read error messages** - They usually tell you exactly what's wrong
7. **Check network tab** - See exactly what API calls are happening
8. **Use Swagger UI** - http://localhost:8000/docs for API testing

---

## 🎯 Success Checklist

When everything is working:
- ✅ Backend test: 3/3 PASS
- ✅ Frontend opens in browser
- ✅ Can login with demo credentials
- ✅ Can create exam successfully
- ✅ Exam appears in dashboard
- ✅ No console errors
- ✅ MongoDB has saved data

---

## 🏁 Getting Started NOW

```bash
# Copy & paste these commands in order:

# Terminal 1:
cd backend
python test_endpoints.py
python main.py

# Terminal 2:
cd frontend
npm start
```

Then visit http://localhost:3000 and start using the app!

---

## 📋 One-Page Summary

**What was fixed:** Exam creation now works with proper field name mapping

**How to verify:** Run `python test_endpoints.py`

**To set up:** Follow [QUICKSTART.md](QUICKSTART.md)

**To troubleshoot:** Check [TROUBLESHOOTING.md](TROUBLESHOOTING.md)

**To understand:** Read [ARCHITECTURE.md](ARCHITECTURE.md)

**Everything else:** Check [DOCUMENTATION_INDEX.md](DOCUMENTATION_INDEX.md)

---

**You're ready to go! Good luck! 🚀**
