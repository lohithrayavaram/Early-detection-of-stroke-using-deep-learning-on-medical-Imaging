# Exam Creation Troubleshooting Guide

## Problem: "Exam creation is failing"

This guide helps diagnose and fix issues with exam creation in the Stroke Detection AI application.

## Symptoms

- ❌ Form submission silently fails
- ❌ "Failed to create exam" error message
- ❌ Exam not appearing in dashboard
- ❌ No error details in console
- ❌ 400 or 500 error responses

## Diagnosis Checklist

### 1. Is Backend Running?

**Test:**
```bash
# In PowerShell or Command Prompt
curl http://localhost:8000/docs
```

**Expected:** Opens Swagger API documentation

**If fails:** Backend is not running

**Fix:**
```bash
cd backend
python main.py
```

Wait for message: `INFO:     Application startup complete`

### 2. Is MongoDB Running?

**Test:**
```bash
mongosh
```

**Expected:** Connected to MongoDB shell

**If fails:** MongoDB is not running

**Fix (Windows):**
- Search for "Services" in Windows
- Find "MongoDB Server"
- Click "Start"

**Fix (Linux/Mac):**
```bash
# Linux
sudo systemctl start mongod

# Mac
brew services start mongodb-community
```

### 3. Check Frontend Console

**Steps:**
1. Open frontend at http://localhost:3000
2. Press F12 to open Developer Tools
3. Go to Console tab
4. Try to create an exam
5. Look for error messages

**Common errors:**
- `Failed to fetch` - Backend not running
- `400 Bad Request` - Invalid form data
- `401 Unauthorized` - Token expired, login again
- `NetworkError` - CORS issue or wrong API URL

### 4. Check Backend Console

**Steps:**
1. Terminal where backend is running
2. Look for error messages when exam creation is attempted
3. Check for MongoDB connection errors

**Common errors:**
```
pymongo.errors.ServerSelectionTimeoutError
→ MongoDB not running

fastapi.exceptions.RequestValidationError
→ Invalid request data

KeyError: 'name'
→ Field name mismatch
```

### 5. Check Network Tab

**Steps:**
1. Open Developer Tools (F12)
2. Go to Network tab
3. Try to create exam
4. Look for POST request to `/exams/new`
5. Click on that request
6. Go to "Response" tab
7. Check response details

## Common Issues & Solutions

### Issue 1: "Cannot reach backend"

**Error message:**
```
Failed to create exam. Please check your connection and try again.
NetworkError: fetch failed
```

**Cause:** Backend is not running

**Solution:**
```bash
cd backend
python main.py
```

Verify output shows:
```
INFO:     Uvicorn running on http://0.0.0.0:8000
INFO:     Application startup complete
```

### Issue 2: "Missing dependencies"

**Error message:**
```
ModuleNotFoundError: No module named 'fastapi'
```

**Cause:** Backend dependencies not installed

**Solution:**
```bash
cd backend
pip install -r requirements.txt
```

### Issue 3: "MongoDB connection failed"

**Error message in backend console:**
```
pymongo.errors.ServerSelectionTimeoutError: 
  localhost:27017: [Errno 111] Connection refused
```

**Cause:** MongoDB is not running

**Solution:**
1. Install MongoDB Community Edition
   - Windows: https://www.mongodb.com/try/download/community
   - Linux: `sudo apt-get install -y mongodb`
   - Mac: `brew tap mongodb/brew && brew install mongodb-community`

2. Start MongoDB service (see instructions above)

3. Verify connection:
   ```bash
   mongosh
   # Should show: "test>"
   ```

### Issue 4: "Invalid form data"

**Error message:**
```
400 Bad Request
detail: "Failed to create exam: ..."
```

**Possible causes:**
- Missing required fields (age, city, state)
- Invalid data types (age not a number)
- Validation rules not met

**Check:**
1. Fill all required fields
2. Age must be 0-150
3. Email must be valid format
4. Click Submit

**Debug:**
1. Check browser Network tab → Response tab
2. Look at error detail message
3. Fix the indicated field

### Issue 5: "Field name mismatch"

**Error message:**
```
500 Internal Server Error
detail: "Failed to create exam: 'name' field required"
```

**Cause:** Frontend and backend field names don't match

**This should already be fixed!** Backend now accepts both:
- Frontend names: `patientName`, `gender`
- Backend names: `name`, `sex`

**If still failing:**
1. Clear browser cache: Ctrl+Shift+Delete
2. Restart frontend: npm start
3. Try again

### Issue 6: "Port already in use"

**Error message:**
```
Address already in use
OSError: [WinError 10048] Only one usage of each socket address
```

**Cause:** Backend or frontend already running on that port

**Solution:**

For backend (port 8000):
```bash
# Windows
netstat -ano | findstr :8000
taskkill /PID <PID> /F

# Linux/Mac
lsof -i :8000
kill -9 <PID>
```

Then try again: `python main.py`

For frontend (port 3000):
```bash
# Windows
netstat -ano | findstr :3000
taskkill /PID <PID> /F

# Linux/Mac
lsof -i :3000
kill -9 <PID>
```

Then try again: `npm start`

## Complete Setup from Scratch

If all else fails, start fresh:

### Backend Setup

```bash
# 1. Navigate to backend
cd backend

# 2. Create virtual environment
python -m venv venv

# 3. Activate virtual environment
# Windows:
venv\Scripts\activate
# Linux/Mac:
source venv/bin/activate

# 4. Install dependencies
pip install -r requirements.txt

# 5. Test endpoints
python test_endpoints.py

# 6. Expected output:
# ✓ PASS: Login Endpoint
# ✓ PASS: Exam Creation
# ✓ PASS: Field Normalization
# ✓ All tests passed! Backend is ready.

# 7. Start backend
python main.py
```

### Frontend Setup

```bash
# 1. Navigate to frontend
cd frontend

# 2. Install dependencies
npm install

# 3. Create .env file
echo REACT_APP_API_URL=http://localhost:8000 > .env.local

# 4. Start frontend
npm start
```

### Test Workflow

1. ✅ Backend running: http://localhost:8000/docs visible
2. ✅ Frontend running: http://localhost:3000 opens
3. ✅ Login with: demo@example.com / demo123
4. ✅ Go to Dashboard → New Exam
5. ✅ Fill form:
   - Full Name: John Test
   - Patient ID: P12345
   - Age: 65
   - Gender: Male
   - City: New York
   - State: NY
   - Modality: CT
6. ✅ Click Submit
7. ✅ Should see: "Exam created successfully!"
8. ✅ Redirect to prediction page

## Testing Without Backend

If you just want to test the UI without a running backend:

1. Frontend has **demo login** built-in
2. Dashboard shows **sample exams**
3. Form validation works
4. Can't create/upload/predict (needs backend)

**To use demo mode:**
```bash
cd frontend
npm start
```

Log in with: demo@example.com / demo123

## Advanced Debugging

### Enable Backend Debug Logging

Edit `backend/main.py` and add at the top:

```python
import logging
logging.basicConfig(level=logging.DEBUG)
```

### Check Database Contents

```bash
mongosh
use stroke_detection_db
db.exams.find().pretty()
db.users.find().pretty()
```

### Test Endpoint Manually

```bash
# Login
curl -X POST http://localhost:8000/auth/login \
  -H "Content-Type: application/json" \
  -d "{\"userId\":\"demo@example.com\",\"password\":\"demo123\"}"

# Create Exam
curl -X POST http://localhost:8000/exams/new \
  -H "Content-Type: application/json" \
  -d "{\"patientName\":\"Test\",\"patientId\":\"P1\",\"age\":50,\"gender\":\"MALE\",\"city\":\"Boston\",\"state\":\"MA\",\"modality\":\"CT\"}"
```

### Use Swagger UI

Visit http://localhost:8000/docs to see interactive API documentation:
- See all endpoints
- Try requests directly
- View request/response examples

## Performance Checks

### Slow exam creation?

Check:
1. MongoDB indexes: `db.exams.getIndexes()`
2. File upload size (limit: 10MB)
3. Network latency: DevTools → Network
4. Disk space: `df -h` (Linux/Mac)

### High CPU/Memory?

Check:
1. Close other applications
2. Clear browser cache
3. Restart backend and frontend
4. Check for runaway processes: `top` or Task Manager

## When Everything Fails

### Nuclear option (Windows PowerShell):

```powershell
# Kill all node processes
Get-Process node | Stop-Process -Force

# Kill all python processes
Get-Process python | Stop-Process -Force

# Clear npm cache
npm cache clean --force

# Reinstall everything
cd backend
if (Test-Path venv) { Remove-Item -Recurse venv }
python -m venv venv
.\venv\Scripts\Activate.ps1
pip install -r requirements.txt

cd ../frontend
if (Test-Path node_modules) { Remove-Item -Recurse node_modules }
if (Test-Path package-lock.json) { Remove-Item package-lock.json }
npm install

# Start fresh
# Terminal 1:
cd frontend
npm start

# Terminal 2:
cd backend
python main.py
```

### Nuclear option (Linux/Mac):

```bash
# Kill all node and python processes
pkill -f node
pkill -f python

# Clear caches
npm cache clean --force

# Reinstall everything
cd backend
rm -rf venv
python3 -m venv venv
source venv/bin/activate
pip install -r requirements.txt

cd ../frontend
rm -rf node_modules package-lock.json
npm install

# Start fresh
# Terminal 1:
cd frontend
npm start

# Terminal 2:
cd backend
python main.py
```

## Getting Help

### Before reporting an issue, provide:

1. Terminal output where backend starts/fails
2. Browser Console output (F12 → Console)
3. Network tab showing failed request details
4. Operating system and Node.js/Python versions
5. Steps to reproduce the issue

### Information to check:

```bash
# Node version
node --version

# npm version
npm --version

# Python version
python --version

# MongoDB status
mongosh --version

# Port availability
# Windows: netstat -ano | findstr :8000
# Linux/Mac: lsof -i :8000
```

## Next Steps

Once exam creation is working:

1. ✅ Try uploading a brain scan image
2. ✅ View AI prediction results
3. ✅ Generate PDF report
4. ✅ Test with multiple exams
5. ✅ Check MongoDB has saved data

See `../INTEGRATION_GUIDE.md` for complete workflow documentation.
