# 🚀 GAS AI - Quick Start Guide

## ⚡ Get Up and Running in 3 Minutes

### Step 1: Install Dependencies (1 min)

```bash
# Frontend
npm install

# Backend
cd backend
pip install -r requirements.txt
cd ..
```

---

### Step 2: Start Backend (30 sec)

**Terminal 1:**
```bash
cd backend
python app.py
```

✅ You should see:
```
🚀 GAS AI - ML API Server
📡 Server running on: http://localhost:5000
```

---

### Step 3: Start Frontend (30 sec)

**Terminal 2:**
```bash
npm run dev
```

✅ You should see:
```
➜  Local:   http://localhost:5173/
```

---

### Step 4: Open Browser (30 sec)

1. Navigate to: **http://localhost:5173**
2. Watch the **GAS AI intro animation** 🎬
3. After ~6 seconds, dashboard loads automatically

---

## 🎯 What You'll See

### 1. **Intro Animation** (6 seconds)
- Dark gradient background
- Animated GAS AI logo
- AI loading messages
- Progress bar

### 2. **Main Dashboard** (Overview Tab)
- Climate monitoring cards
- 14-day pest risk forecast
- Historical analysis chart
- Impact metrics
- Active alerts

### 3. **Assessment Flow** (Assessment Tab)
Click to test:
- "**No, Prevention Mode**" - Predict future risks
- "**Yes, Pest Occurred**" - Identify pest and get treatment

---

## 🧪 Test the Assessment

### Prevention Mode Test:
1. Go to **Assessment** tab
2. Click "**No, Prevention Mode**"
3. Allow location access when prompted
4. Wait for weather data fetch (~2 seconds)
5. Enter crop: **"Cotton"**
6. Click **Continue**
7. View AI predictions!

### Treatment Mode Test:
1. Go to **Assessment** tab
2. Click "**Yes, Pest Occurred**"
3. Allow location access
4. Enter crop: **"Cotton"**
5. Upload a pest image
6. Click **Analyze Image**
7. View pest identification!

---

## 🔧 Optional: Train Your Own Model

```bash
cd backend
python train_model.py
```

This creates:
- `pest_data.csv` - Sample dataset (500 samples)
- `model.pkl` - Trained Random Forest model
- `scaler.pkl` - Feature scaler

**Training takes ~10 seconds**

---

## 🐛 Troubleshooting

### Backend Won't Start?
```bash
cd backend
pip install --upgrade pip
pip install -r requirements.txt
python app.py
```

### Frontend Error?
```bash
npm install
npm run dev
```

### Location Detection Failed?
- Enable location services in browser
- Allow location access when prompted
- Refresh page (F5)

### API Connection Error?
- Make sure backend is running on port 5000
- Check: http://localhost:5000/api/health
- Should return: `{"status": "healthy"}`

---

## 📱 Features to Explore

### 5 Tabs:
1. **Overview** - Dashboard with everything
2. **Assessment** - Pest prediction flow ⭐
3. **Alerts** - Risk notifications (3 active)
4. **Forecast** - 14-day predictions
5. **Field Map** - Geographic distribution

### Key Features:
- ✅ Auto GPS location detection
- ✅ Real-time weather fetching (8 features)
- ✅ ML pest prediction
- ✅ Treatment recommendations
- ✅ Animated intro on every reload

---

## 🎨 Customization

### Change App Name:
Edit `/src/app/App.tsx`:
```tsx
<h1>YOUR NAME</h1>
```

### Change Logo Colors:
Edit `/src/app/GasIntro.tsx`:
```tsx
className="bg-gradient-to-br from-YOUR-COLOR to-YOUR-COLOR"
```

### Skip Intro Animation:
Edit `/src/app/App.tsx`:
```tsx
const [showIntro, setShowIntro] = useState(false); // was: true
```

---

## 📊 Your ML Model Integration

### Using Mock Predictions (Default)
- Backend will use mock data until you train a model
- You'll see a note: "MOCK DATA - Train your model..."

### Using Real Predictions (After Training)
1. Prepare your dataset: `backend/pest_data.csv`
2. Run: `python train_model.py`
3. Restart backend server
4. Real predictions will now be used!

---

## 🎯 Next Steps

### 1. Integrate Real Weather API
- Get API key from OpenWeatherMap/WeatherAPI
- Update `fetchWeatherData()` in PestAssessment.tsx
- See `/API_INTEGRATION_GUIDE.md`

### 2. Train with Your Data
- Replace `backend/pest_data.csv` with your dataset
- Format: MaxT,MinT,RH1,RH2,RF,WS,SSH,EVP,Pest_Type
- Run training script

### 3. Deploy to Production
- Frontend: Vercel/Netlify
- Backend: Render/Railway/Heroku
- Update API URLs in code

---

## 📚 Documentation

- **Full README**: `/README.md`
- **API Guide**: `/API_INTEGRATION_GUIDE.md`
- **ML Deployment**: `/ML_MODEL_DEPLOYMENT_GUIDE.md`
- **Changelog**: `/CHANGELOG.md`

---

## ✅ Checklist

- [ ] Backend running on port 5000
- [ ] Frontend running on port 5173
- [ ] Intro animation works
- [ ] Dashboard loads after intro
- [ ] Assessment flow works
- [ ] Location detection works
- [ ] Weather data fetches
- [ ] Predictions display

---

**You're all set! Enjoy GAS AI! 🌾🤖**

Press **F5** anytime to see the intro animation again! 🎬
