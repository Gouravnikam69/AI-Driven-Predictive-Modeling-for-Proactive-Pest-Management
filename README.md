# 🌾 GAS AI - Predictive Pest Control System

AI-driven pest prediction system that replaces reactive methods with proactive intervention using real-time climate data and ML predictions.

---

## 🚀 Quick Start

### **1. Install Dependencies**

```bash
# Install frontend dependencies
npm install

# Install backend dependencies
cd backend
pip install -r requirements.txt
cd ..
```

### **2. Train Your ML Model** (Optional - will use mock data if skipped)

```bash
cd backend
python train_model.py
cd ..
```

This will:
- Create a sample dataset (`pest_data.csv`) if none exists
- Train a Random Forest model
- Save the model as `model.pkl`
- Save the scaler as `scaler.pkl`

### **3. Start the Backend Server**

Open Terminal 1:
```bash
cd backend
python app.py
```

You should see:
```
🚀 AgriPredict AI - ML API Server
📡 Server running on: http://localhost:5000
```

### **4. Start the Frontend**

Open Terminal 2:
```bash
npm run dev
```

You should see:
```
VITE v6.3.5  ready in XXX ms

➜  Local:   http://localhost:5173/
```

### **5. Open Your Browser**

Navigate to: **http://localhost:5173**

---

## 📊 Features

### **Dashboard (Overview Tab)**
- Real-time climate monitoring (Temperature, Humidity, Rainfall, Wind Speed)
- 14-day pest risk forecast with interactive charts
- Historical analysis of infestations vs preventions
- Impact metrics (Chemical Reduction, Cost Savings, Crop Protection)
- Geographic risk distribution map

### **Pest Assessment (Assessment Tab)**

#### **Prevention Mode** (No Pest Yet)
1. Auto-detects GPS location
2. Fetches 8 weather features: MaxT, MinT, RH1, RH2, RF, WS, SSH, EVP
3. User enters crop type only
4. ML model predicts future pest risks with probability & timeline
5. Provides preventive precautions

#### **Treatment Mode** (Pest Already Occurred)
1. Auto-detects GPS location
2. Fetches 8 weather features
3. User enters crop type
4. User uploads pest image
5. ML model identifies pest with confidence score
6. Provides treatment recommendations

---

## 🤖 ML Model Integration

### **Your Model Should:**

**Input:** 8 weather features
- `maxT`: Maximum temperature (°C)
- `minT`: Minimum temperature (°C)
- `rh1`: Morning relative humidity (%)
- `rh2`: Evening relative humidity (%)
- `rf`: Rainfall (mm)
- `ws`: Wind speed (kmph)
- `ssh`: Sunshine hours (hrs)
- `evp`: Evaporation (mm)

**Output:** Pest predictions with probabilities

### **Training Your Own Model:**

1. Prepare dataset as `pest_data.csv`:
```csv
MaxT,MinT,RH1,RH2,RF,WS,SSH,EVP,Pest_Type
32.5,18.3,75.2,55.8,12.5,15.2,8.5,4.2,aphids
28.1,16.7,68.5,48.3,8.2,12.1,9.2,3.8,whiteflies
...
```

2. Run training script:
```bash
cd backend
python train_model.py
```

3. The model will be saved as `model.pkl`

### **Using Your Existing Model:**

If you already have a trained model:

1. Save your model as `backend/model.pkl` using joblib:
```python
import joblib
joblib.dump(your_model, 'model.pkl')
joblib.dump(your_scaler, 'scaler.pkl')  # Optional
```

2. Make sure your model has `predict_proba()` method

3. Restart the backend server

---

## 🔌 API Endpoints

### **Health Check**
```bash
GET http://localhost:5000/api/health
```

### **Predict Pests (Prevention Mode)**
```bash
POST http://localhost:5000/api/predict
Content-Type: application/json

{
  "maxT": 32.5,
  "minT": 18.3,
  "rh1": 75.2,
  "rh2": 55.8,
  "rf": 12.5,
  "ws": 15.2,
  "ssh": 8.5,
  "evp": 4.2,
  "crop": "Cotton"
}
```

### **Identify Pest (Treatment Mode)**
```bash
POST http://localhost:5000/api/identify-pest
Content-Type: application/json

{
  "image": "data:image/jpeg;base64,...",
  "maxT": 32.5,
  "minT": 18.3,
  ...
}
```

---

## 📁 Project Structure

```
agripredict-ai/
├── backend/
│   ├── app.py                 # Flask API server
│   ├── train_model.py         # Model training script
│   ├── requirements.txt       # Python dependencies
│   ├── model.pkl             # Trained ML model (generated)
│   └── scaler.pkl            # Feature scaler (generated)
├── src/
│   ├── app/
│   │   ├── App.tsx           # Main React component
│   │   └── components/
│   │       ├── PestAssessment.tsx    # Assessment flow
│   │       ├── RiskForecast.tsx      # Forecast charts
│   │       ├── ClimateMonitor.tsx    # Weather display
│   │       └── ...
│   └── styles/
├── index.html
├── package.json
├── README.md
├── API_INTEGRATION_GUIDE.md   # Detailed API guide
└── ML_MODEL_DEPLOYMENT_GUIDE.md   # ML deployment guide
```

---

## 🌐 Weather API Integration

Currently using mock weather data. To integrate real weather API:

1. **Get API Key** from:
   - OpenWeatherMap: https://openweathermap.org/api
   - WeatherAPI: https://www.weatherapi.com/
   - Tomorrow.io: https://www.tomorrow.io/

2. **Update** `/src/app/components/PestAssessment.tsx`:
   - Replace the `fetchWeatherData()` function mock code
   - Map API response to the 8 weather features

See `API_INTEGRATION_GUIDE.md` for detailed instructions.

---

## 🧪 Testing

### Test Backend API:
```bash
# Health check
curl http://localhost:5000/api/health

# Test prediction
curl -X POST http://localhost:5000/api/predict \
  -H "Content-Type: application/json" \
  -d '{"maxT":32,"minT":18,"rh1":75,"rh2":55,"rf":12,"ws":15,"ssh":8,"evp":4,"crop":"cotton"}'
```

### Test Frontend:
1. Open http://localhost:5173
2. Go to "Assessment" tab
3. Click "No, Prevention Mode" or "Yes, Pest Occurred"
4. Allow location access
5. Enter crop type (e.g., "Cotton")
6. View AI predictions

---

## 🐛 Troubleshooting

### "Failed to fetch" error in frontend
- Make sure backend is running on http://localhost:5000
- Check browser console for CORS errors
- Restart both frontend and backend

### "Model not loaded" warning
- Run `python train_model.py` to create the model
- Or place your own `model.pkl` in `/backend` folder
- Restart backend server

### Location detection fails
- Allow location permissions in browser
- Use HTTPS in production (browsers require it for geolocation)

### Python dependencies issues
```bash
cd backend
pip install --upgrade pip
pip install -r requirements.txt
```

---

## 📚 Documentation

- **API Integration Guide**: `/API_INTEGRATION_GUIDE.md`
- **ML Model Deployment**: `/ML_MODEL_DEPLOYMENT_GUIDE.md`

---

## 🚢 Deployment

### Frontend (Vercel):
```bash
npm run build
# Deploy dist/ folder to Vercel
```

### Backend (Render/Railway):
1. Create `Procfile`:
```
web: cd backend && python app.py
```
2. Deploy to Render/Railway
3. Update frontend `API_URL` to your backend URL

---

## 🛠️ Tech Stack

- **Frontend**: React 18.3.1, TypeScript, Vite, Tailwind CSS v4
- **Backend**: Python, Flask, scikit-learn
- **ML**: Random Forest Classifier (customizable)
- **Charts**: Recharts
- **Icons**: Lucide React

---

## 📝 License

MIT License - Feel free to use for your agricultural projects!

---

## 🤝 Contributing

Contributions welcome! Please read the guides in `/API_INTEGRATION_GUIDE.md` before submitting PRs.

---

## 📧 Support

For issues or questions:
1. Check `/ML_MODEL_DEPLOYMENT_GUIDE.md`
2. Review browser/Python console logs
3. Test API endpoints with curl/Postman

---

**Happy Farming! 🌱**