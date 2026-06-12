# Complete Setup & Running Instructions

This document provides step-by-step instructions to get the Stroke Detection AI application running end-to-end.

## System Requirements

### Minimum
- Windows 10/11, macOS 10.15+, or Linux (Ubuntu 18.04+)
- 4GB RAM
- 5GB free disk space
- Modern web browser (Chrome, Firefox, Safari, Edge)

### Recommended
- 8GB+ RAM
- 10GB+ free disk space
- SSD for faster builds
- Node.js 18+ LTS
- Python 3.9+

## Part 1: Backend Setup

### Step 1.1: Install Prerequisites

#### Python
1. Download from https://www.python.org/downloads/
2. Run installer
3. ✅ Check "Add Python to PATH"
4. Verify installation:
   ```bash
   python --version
   ```
   Should show: `Python 3.x.x`

#### MongoDB
1. Download from https://www.mongodb.com/try/download/community
2. Run installer
3. Accept license
4. Select "Complete" installation
5. Verify service is running (Services app on Windows)
6. Test connection:
   ```bash
   mongosh
   ```
   Should show: `test>`

### Step 1.2: Install Backend Dependencies

```bash
# Navigate to backend directory
cd backend

# Create virtual environment
python -m venv venv

# Activate virtual environment
# Windows:
venv\Scripts\activate
# Mac/Linux:
source venv/bin/activate

# Install dependencies (this may take a few minutes)
pip install -r requirements.txt

# Verify installation
python test_endpoints.py
```

**Expected output:**
```
TEST SUMMARY
✓ PASS: Login Endpoint
✓ PASS: Exam Creation
✓ PASS: Field Normalization

Total: 3/3 tests passed
✓ All tests passed! Backend is ready.
```

### Step 1.3: Start Backend Server

```bash
# From backend directory with venv activated
python main.py
```

**Expected output:**
```
INFO:     Uvicorn running on http://0.0.0.0:8000
INFO:     Application startup complete
```

✅ **Backend is running!** Leave this terminal open.

**Optional:** Visit http://localhost:8000/docs to see API documentation

## Part 2: Frontend Setup

### Step 2.1: Install Prerequisites

#### Node.js & npm
1. Download LTS from https://nodejs.org/
2. Run installer
3. Accept license
4. Accept default paths
5. Verify installation:
   ```bash
   node --version
   npm --version
   ```
   Should show versions (Node 18+, npm 9+)

### Step 2.2: Install Frontend Dependencies

```bash
# Open NEW terminal (keep backend running in first terminal)
# Navigate to frontend directory
cd frontend

# Install dependencies (this may take 2-3 minutes)
npm install

# Verify installation
npm start
```

**Expected:**
- Browser opens to http://localhost:3000
- App loads with Stroke Detection AI logo
- No console errors

✅ **Frontend is running!**

### Step 2.3: Configure Frontend (Optional)

Create `.env.local` file in `frontend/` directory:

```env
REACT_APP_API_URL=http://localhost:8000
REACT_APP_DEBUG=true
```

If you don't create this file, defaults are used.

## Part 3: Test the Application

### Login Test

1. Frontend should be open at http://localhost:3000
2. See login form
3. **Option A: Demo Login** (no backend needed)
   - Email: `demo@example.com`
   - Password: `demo123`
   - Click "Login"
   
4. **Option B: Admin Login**
   - Email: `admin`
   - Password: `123`
   - Click "Login"

Expected: Dashboard loads with sample exams

### Create Exam Test

1. From Dashboard, click "New Exam" button
2. Fill in the form:
   - **Full Name:** John Test
   - **Patient ID:** P123456
   - **Age:** 65
   - **Gender:** Male
   - **City:** New York
   - **State:** NY
   - **Modality:** CT
   - (Other fields optional)
3. Click "Create Exam"

**Expected:**
- Success message appears
- Redirects to prediction page
- Exam appears in dashboard

If this works: ✅ **Full integration is working!**

### Upload Image Test (Optional)

On the Prediction page:
1. Click "Select Image" or drag-drop a JPEG/PNG file
2. File should be a brain scan image (any image works for demo)
3. Click "Analyze Image"

Expected:
- Shows image preview
- Shows "Normal", "Ischemic Stroke", or "Hemorrhagic Stroke" prediction
- Shows confidence percentage
- Shows heatmap visualization

## Stopping the Application

### To stop cleanly:

**Terminal 1 (Backend):**
- Press `Ctrl+C`
- Terminal closes

**Terminal 2 (Frontend):**
- Press `Ctrl+C` 
- Terminal closes

**To stop services:**
- MongoDB: Services app → MongoDB Server → Stop
  (Or restart your computer)

## Quick Restart

After stopping, to restart:

**Terminal 1:**
```bash
cd backend
# Activate venv if needed
venv\Scripts\activate  # Windows
source venv/bin/activate  # Mac/Linux
python main.py
```

**Terminal 2:**
```bash
cd frontend
npm start
```

Both should start immediately (2-3 seconds for backend, 10-15 seconds for frontend).

## Troubleshooting

### Backend won't start

**"ModuleNotFoundError: No module named 'fastapi'"**
```bash
cd backend
venv\Scripts\activate  # or source venv/bin/activate
pip install -r requirements.txt
python main.py
```

**"pymongo.errors.ServerSelectionTimeoutError"**
- MongoDB not running
- Start MongoDB service (Services app on Windows)
- Or start with `mongod --version` to check installation

**"Address already in use"**
- Another process using port 8000
- See TROUBLESHOOTING.md for port resolution

### Frontend won't start

**"npm: command not found"**
- Node.js not installed
- Restart computer after installation
- Or update PATH environment variable

**"npm ERR! code ERESOLVE"**
```bash
cd frontend
rm -rf node_modules package-lock.json
npm install --legacy-peer-deps
npm start
```

**Port 3000 already in use**
- Kill the process using port 3000
- Or use different port: `PORT=3001 npm start`

### Can't login

**"Cannot reach backend"**
- Is backend running? Check Terminal 1
- Check http://localhost:8000/docs opens
- If not: backend crashed, check error message

**"Invalid credentials"**
- Try demo login: demo@example.com / demo123
- Check TROUBLESHOOTING.md for more options

### Can't create exam

**"Failed to create exam"**
1. Check backend console for error messages
2. Check browser console (F12) for error
3. Check all required fields are filled:
   - Name, Patient ID, Age
   - City, State
   - Modality (CT or MRI)
4. See TROUBLESHOOTING.md for detailed diagnosis

## File Structure

```
stroke-detection-ai/
├── backend/
│   ├── main.py                 # FastAPI application
│   ├── model_engine.py         # AI model handler
│   ├── requirements.txt        # Python dependencies
│   ├── SETUP_GUIDE.md         # Backend setup details
│   ├── test_endpoints.py      # Test script
│   ├── static/
│   │   ├── uploads/           # Uploaded images
│   │   └── reports/           # Generated PDFs
│   └── venv/                  # Python virtual environment
│
├── frontend/
│   ├── src/
│   │   ├── components/        # React components
│   │   ├── context/           # State management
│   │   ├── services/          # API client
│   │   ├── utils/             # Utilities & validation
│   │   ├── index.css          # Tailwind styles
│   │   └── App.js             # Main app
│   ├── public/
│   │   └── index.html         # HTML entry point
│   ├── package.json           # npm dependencies
│   ├── tailwind.config.js     # Tailwind configuration
│   ├── SETUP_GUIDE.md         # Frontend setup details
│   └── node_modules/          # npm packages
│
├── TROUBLESHOOTING.md         # Detailed troubleshooting
└── README.md                  # Project overview
```

## Common Tasks

### Check if services are running

```bash
# Backend (from any directory)
curl http://localhost:8000/docs

# Frontend (from any directory)
curl http://localhost:3000
```

Both should return HTML content.

### View database contents

```bash
mongosh
use stroke_detection_db
db.exams.find().pretty()
```

### Check logs

**Backend:** Check Terminal 1 for errors
**Frontend:** Check browser Console (F12 → Console)

### Clear data

**To reset MongoDB:**
```bash
mongosh
use stroke_detection_db
db.exams.deleteMany({})
db.users.deleteMany({})
```

**To reset frontend cache:**
- Open Developer Tools (F12)
- Right-click refresh button
- Select "Empty cache and hard refresh"

## Advanced Setup

### Using MongoDB Atlas (Cloud)

If you don't want to run MongoDB locally:

1. Create account: https://www.mongodb.com/cloud/atlas
2. Create free cluster
3. Get connection string (looks like: `mongodb+srv://...`)
4. Edit `backend/main.py` line 23:
   ```python
   MONGO_DETAILS = "mongodb+srv://username:password@cluster..."
   ```
5. Save and restart backend

### Production Deployment

**Build frontend for production:**
```bash
cd frontend
npm run build
```
Creates `frontend/build/` folder with optimized files.

**Deploy:**
1. Upload `frontend/build/` to web server
2. Set `REACT_APP_API_URL` to production backend URL
3. Ensure backend is running on production server
4. Point domain to web server

## Performance Tips

- **Clear cache** if styles or behavior seem wrong
- **Close unused tabs** if app is slow
- **Use Chrome DevTools** for performance analysis
- **Check network tab** if uploads are slow
- **Monitor RAM usage** if app crashes

## Getting Help

### Check these resources:

1. [TROUBLESHOOTING.md](TROUBLESHOOTING.md) - Detailed issue diagnosis
2. [backend/SETUP_GUIDE.md](backend/SETUP_GUIDE.md) - Backend details
3. [frontend/SETUP_GUIDE.md](frontend/SETUP_GUIDE.md) - Frontend details
4. Error messages in console or terminal

### Information to gather:

- OS and version (Windows 10? Mac 12?)
- Node/Python versions (`node -v`, `python --version`)
- Full error message from console
- Steps to reproduce
- What you expect vs what happens

## Next Steps After Setup

1. ✅ Test the complete workflow
2. 📋 Try uploading different image types
3. 📋 Create multiple exams to test
4. 📋 Download PDF reports
5. 📋 Check MongoDB for saved data
6. 📋 Customize for your hospital/clinic

## Support

For issues:
1. Check [TROUBLESHOOTING.md](TROUBLESHOOTING.md)
2. Review error messages carefully
3. Check that all prerequisites are installed
4. Try the "nuclear option" restart in TROUBLESHOOTING.md

For features/requests:
- Modify the code as needed
- Both frontend and backend are open source
- See component documentation in `frontend/COMPONENT_EXAMPLES.md`

---

**You're now ready to use Stroke Detection AI!**

Good luck with your medical imaging analysis! 🎯
