# ML Model Training & Deployment Guide

This guide shows you how to train, deploy, and integrate your own ML model for pest prediction.

---

## 📊 Model Training Overview

### Your ML Model Should:
1. **Accept 8 weather features as input**: MaxT, MinT, RH1, RH2, RF, WS, SSH, EVP
2. **Accept crop type** (optional, can be categorical feature)
3. **Output pest predictions** with probabilities
4. **Support 2 modes**:
   - **Prevention**: Predict future pest risks
   - **Treatment**: Identify pest from image (if using image classification)

---

## 🎯 Step-by-Step Integration

### **OPTION 1: Python Backend (Recommended)**

This is the most common approach for ML models.

---

## 1️⃣ Create Python API Server

### A. Using Flask (Simple & Popular)

Create a new folder `/backend` in your project:

```
your-project/
├── backend/
│   ├── app.py              # Flask server
│   ├── model.pkl           # Your trained model
│   ├── requirements.txt    # Python dependencies
│   └── utils.py            # Helper functions
├── src/                    # Your React app
└── package.json
```

**File: `/backend/requirements.txt`**
```txt
flask==3.0.0
flask-cors==4.0.0
numpy==1.24.3
pandas==2.0.3
scikit-learn==1.3.0
joblib==1.3.2
tensorflow==2.15.0  # If using deep learning
torch==2.1.0        # If using PyTorch
pillow==10.0.0      # For image processing
```

**File: `/backend/app.py`**
```python
from flask import Flask, request, jsonify
from flask_cors import CORS
import numpy as np
import joblib
import json
from datetime import datetime, timedelta

app = Flask(__name__)
CORS(app)  # Allow requests from React frontend

# Load your trained model
try:
    model = joblib.load('model.pkl')  # Replace with your model file
    print("✅ Model loaded successfully!")
except Exception as e:
    print(f"❌ Error loading model: {e}")
    model = None

# Pest information database (customize based on your model)
PEST_INFO = {
    'aphids': {
        'name': 'Aphids',
        'description': 'Small, soft-bodied insects that suck plant sap',
        'treatments': [
            'Apply neem oil solution (2-3% concentration) every 3 days',
            'Introduce beneficial insects: ladybugs (50-100 per plant)',
            'Use insecticidal soap spray in early morning or evening'
        ]
    },
    'whiteflies': {
        'name': 'Whiteflies',
        'description': 'Tiny white flying insects found on leaf undersides',
        'treatments': [
            'Use yellow sticky traps',
            'Apply horticultural oil',
            'Release parasitic wasps'
        ]
    },
    # Add more pests...
}

@app.route('/api/health', methods=['GET'])
def health_check():
    """Check if API is running"""
    return jsonify({
        'status': 'healthy',
        'model_loaded': model is not None,
        'timestamp': datetime.now().isoformat()
    })

@app.route('/api/predict', methods=['POST'])
def predict_pests():
    """Predict future pest risks (Prevention Mode)"""
    try:
        data = request.json
        
        # Extract features from request
        features = [
            float(data.get('maxT', 0)),     # Maximum temperature
            float(data.get('minT', 0)),     # Minimum temperature
            float(data.get('rh1', 0)),      # Morning humidity
            float(data.get('rh2', 0)),      # Evening humidity
            float(data.get('rf', 0)),       # Rainfall
            float(data.get('ws', 0)),       # Wind speed
            float(data.get('ssh', 0)),      # Sunshine hours
            float(data.get('evp', 0)),      # Evaporation
        ]
        
        # Optional: Add crop type as categorical feature
        crop = data.get('crop', '').lower()
        
        # Convert to numpy array
        input_data = np.array([features])
        
        # Make prediction
        if model is None:
            raise Exception("Model not loaded")
        
        # Get predictions (adjust based on your model output)
        predictions = model.predict_proba(input_data)[0]
        
        # Get predicted classes
        predicted_classes = model.classes_
        
        # Format results
        results = []
        for idx, pest_class in enumerate(predicted_classes):
            probability = float(predictions[idx] * 100)
            
            # Only include predictions with >30% probability
            if probability > 30:
                # Determine severity
                if probability >= 70:
                    severity = 'high'
                elif probability >= 50:
                    severity = 'medium'
                else:
                    severity = 'low'
                
                # Calculate expected date (example logic)
                days_ahead = int(5 + (100 - probability) / 10)
                expected_start = datetime.now() + timedelta(days=days_ahead)
                expected_end = expected_start + timedelta(days=3)
                expected_date = f"{expected_start.strftime('%b %d')}-{expected_end.strftime('%d, %Y')}"
                
                pest_info = PEST_INFO.get(pest_class.lower(), {
                    'name': pest_class.title(),
                    'treatments': ['Consult agricultural expert']
                })
                
                results.append({
                    'pest_name': pest_info['name'],
                    'risk_probability': round(probability, 1),
                    'severity_level': severity,
                    'expected_date': expected_date
                })
        
        # Sort by probability (highest first)
        results.sort(key=lambda x: x['risk_probability'], reverse=True)
        
        # Generate precautions
        precautions = generate_precautions(results, features)
        
        return jsonify({
            'success': True,
            'predictions': results[:5],  # Top 5 predictions
            'recommended_precautions': precautions,
            'weather_summary': {
                'temperature_range': f"{features[1]:.1f}°C - {features[0]:.1f}°C",
                'humidity': f"{features[2]:.0f}% (morning) / {features[3]:.0f}% (evening)",
                'rainfall': f"{features[4]:.1f} mm"
            }
        })
        
    except Exception as e:
        return jsonify({
            'success': False,
            'error': str(e)
        }), 400

@app.route('/api/identify-pest', methods=['POST'])
def identify_pest():
    """Identify pest from image (Treatment Mode)"""
    try:
        data = request.json
        
        # Get image and weather data
        image_base64 = data.get('image', '')
        
        # TODO: Implement image classification model
        # For now, using rule-based approach with weather data
        
        features = [
            float(data.get('maxT', 0)),
            float(data.get('minT', 0)),
            float(data.get('rh1', 0)),
            float(data.get('rh2', 0)),
            float(data.get('rf', 0)),
            float(data.get('ws', 0)),
            float(data.get('ssh', 0)),
            float(data.get('evp', 0)),
        ]
        
        crop = data.get('crop', '').lower()
        
        # Image processing (if you have image classification model)
        # from PIL import Image
        # import base64, io
        # image_data = base64.b64decode(image_base64.split(',')[1])
        # image = Image.open(io.BytesIO(image_data))
        # pest_prediction = image_model.predict(image)
        
        # For demonstration, using weather-based prediction
        input_data = np.array([features])
        predictions = model.predict_proba(input_data)[0]
        predicted_classes = model.classes_
        
        # Get most likely pest
        max_idx = np.argmax(predictions)
        pest_class = predicted_classes[max_idx]
        confidence = float(predictions[max_idx] * 100)
        
        pest_info = PEST_INFO.get(pest_class.lower(), {
            'name': pest_class.title(),
            'description': 'Pest identified based on weather conditions',
            'treatments': ['Consult agricultural expert']
        })
        
        return jsonify({
            'success': True,
            'pest_name': pest_info['name'],
            'confidence_score': round(confidence, 1),
            'pest_description': pest_info['description'],
            'recommended_treatments': pest_info['treatments'],
            'additional_precautions': [
                'Isolate affected plants immediately to prevent spread',
                'Remove heavily infested plant parts',
                'Increase monitoring frequency to daily inspections'
            ]
        })
        
    except Exception as e:
        return jsonify({
            'success': False,
            'error': str(e)
        }), 400

def generate_precautions(predictions, features):
    """Generate precautions based on predictions and weather"""
    precautions = []
    
    if len(predictions) > 0:
        precautions.append('Install yellow sticky traps around field perimeter within 24 hours')
        
        # High risk precautions
        high_risk = [p for p in predictions if p['severity_level'] == 'high']
        if high_risk:
            precautions.append('Deploy beneficial insects (ladybugs, lacewings) as preventive measure')
            precautions.append('Increase field monitoring to twice daily during high-risk period')
        
        precautions.append('Apply neem oil spray as preventive treatment every 5-7 days')
    
    # Weather-based precautions
    temp_max = features[0]
    humidity = features[2]
    rainfall = features[4]
    
    if temp_max > 30 and humidity > 70:
        precautions.append('High temperature and humidity detected - increase ventilation')
    
    if rainfall > 20:
        precautions.append('Heavy rainfall detected - improve drainage to prevent waterlogging')
    
    precautions.append('Maintain optimal soil moisture levels (45-55%)')
    precautions.append('Ensure proper plant spacing for air circulation')
    
    return precautions

if __name__ == '__main__':
    print("🚀 Starting ML API Server...")
    print("📡 Server will run on http://localhost:5000")
    app.run(debug=True, host='0.0.0.0', port=5000)
```

---

### B. Using FastAPI (Modern & Fast)

**File: `/backend/main.py`**
```python
from fastapi import FastAPI, HTTPException
from fastapi.middleware.cors import CORSMiddleware
from pydantic import BaseModel
import numpy as np
import joblib
from typing import List, Optional

app = FastAPI(title="Pest Prediction API")

# CORS middleware
app.add_middleware(
    CORSMiddleware,
    allow_origins=["http://localhost:5173", "http://localhost:3000"],
    allow_credentials=True,
    allow_methods=["*"],
    allow_headers=["*"],
)

# Load model
model = joblib.load('model.pkl')

# Request/Response models
class PredictionRequest(BaseModel):
    maxT: float
    minT: float
    rh1: float
    rh2: float
    rf: float
    ws: float
    ssh: float
    evp: float
    crop: str
    latitude: Optional[str] = None
    longitude: Optional[str] = None

class PestPrediction(BaseModel):
    pest_name: str
    risk_probability: float
    severity_level: str
    expected_date: str

class PredictionResponse(BaseModel):
    success: bool
    predictions: List[PestPrediction]
    recommended_precautions: List[str]

@app.post("/api/predict", response_model=PredictionResponse)
async def predict(request: PredictionRequest):
    try:
        # Extract features
        features = np.array([[
            request.maxT,
            request.minT,
            request.rh1,
            request.rh2,
            request.rf,
            request.ws,
            request.ssh,
            request.evp
        ]])
        
        # Make prediction
        predictions = model.predict_proba(features)[0]
        
        # Format and return results
        # ... (similar to Flask example)
        
        return PredictionResponse(
            success=True,
            predictions=[],  # Your formatted predictions
            recommended_precautions=[]
        )
    except Exception as e:
        raise HTTPException(status_code=400, detail=str(e))

@app.get("/api/health")
async def health():
    return {"status": "healthy", "model_loaded": model is not None}
```

**Run FastAPI:**
```bash
pip install fastapi uvicorn
uvicorn main:app --reload --port 5000
```

---

## 2️⃣ Train Your ML Model

Here's example code for training your model:

**File: `/backend/train_model.py`**
```python
import pandas as pd
import numpy as np
from sklearn.model_selection import train_test_split
from sklearn.ensemble import RandomForestClassifier, GradientBoostingClassifier
from sklearn.preprocessing import StandardScaler
import joblib

# Load your dataset
# Expected format: CSV with columns [MaxT, MinT, RH1, RH2, RF, WS, SSH, EVP, Pest_Type]
df = pd.read_csv('pest_data.csv')

# Features (8 weather parameters)
X = df[['MaxT', 'MinT', 'RH1', 'RH2', 'RF', 'WS', 'SSH', 'EVP']]

# Target (Pest type)
y = df['Pest_Type']

# Split data
X_train, X_test, y_train, y_test = train_test_split(
    X, y, test_size=0.2, random_state=42, stratify=y
)

# Scale features (optional but recommended)
scaler = StandardScaler()
X_train_scaled = scaler.fit_transform(X_train)
X_test_scaled = scaler.transform(X_test)

# Train model (choose one)

# Option 1: Random Forest
model = RandomForestClassifier(
    n_estimators=100,
    max_depth=10,
    random_state=42,
    class_weight='balanced'  # Handle imbalanced data
)

# Option 2: Gradient Boosting
# model = GradientBoostingClassifier(
#     n_estimators=100,
#     learning_rate=0.1,
#     max_depth=5,
#     random_state=42
# )

# Train
print("Training model...")
model.fit(X_train_scaled, y_train)

# Evaluate
train_score = model.score(X_train_scaled, y_train)
test_score = model.score(X_test_scaled, y_test)

print(f"Training Accuracy: {train_score:.2%}")
print(f"Testing Accuracy: {test_score:.2%}")

# Feature importance
feature_importance = pd.DataFrame({
    'feature': X.columns,
    'importance': model.feature_importances_
}).sort_values('importance', ascending=False)

print("\nFeature Importance:")
print(feature_importance)

# Save model and scaler
joblib.dump(model, 'model.pkl')
joblib.dump(scaler, 'scaler.pkl')

print("\n✅ Model saved as 'model.pkl'")
print("✅ Scaler saved as 'scaler.pkl'")

# Test prediction
sample = np.array([[32, 18, 75, 55, 12, 15, 8, 4]])
sample_scaled = scaler.transform(sample)
prediction = model.predict(sample_scaled)
probabilities = model.predict_proba(sample_scaled)

print(f"\nSample Prediction: {prediction[0]}")
print(f"Probabilities: {probabilities[0]}")
```

---

## 3️⃣ Integrate with React Frontend

Update `/src/app/components/PestAssessment.tsx`:

```typescript
const generatePrediction = async (weather: WeatherData, crop: string, image: string | null) => {
  setIsProcessing(true);
  
  try {
    const API_URL = 'http://localhost:5000'; // Your Python backend
    
    if (!hasPest) {
      // PREVENTION MODE
      const response = await fetch(`${API_URL}/api/predict`, {
        method: 'POST',
        headers: {
          'Content-Type': 'application/json',
        },
        body: JSON.stringify({
          maxT: weather.maxT,
          minT: weather.minT,
          rh1: weather.rh1,
          rh2: weather.rh2,
          rf: weather.rf,
          ws: weather.ws,
          ssh: weather.ssh,
          evp: weather.evp,
          crop: crop,
          latitude: weather.latitude,
          longitude: weather.longitude,
        })
      });
      
      if (!response.ok) {
        throw new Error('Prediction request failed');
      }
      
      const data = await response.json();
      
      if (!data.success) {
        throw new Error(data.error || 'Prediction failed');
      }
      
      // Map API response to expected format
      const result: PredictionResult = {
        predictedPests: data.predictions.map((p: any) => ({
          name: p.pest_name,
          probability: p.risk_probability,
          severity: p.severity_level,
          expectedDate: p.expected_date,
        })),
        precautions: data.recommended_precautions,
        treatments: [],
      };
      
      setPrediction(result);
      setStep("results");
      
    } else {
      // TREATMENT MODE (with image)
      const response = await fetch(`${API_URL}/api/identify-pest`, {
        method: 'POST',
        headers: {
          'Content-Type': 'application/json',
        },
        body: JSON.stringify({
          image: image,
          maxT: weather.maxT,
          minT: weather.minT,
          rh1: weather.rh1,
          rh2: weather.rh2,
          rf: weather.rf,
          ws: weather.ws,
          ssh: weather.ssh,
          evp: weather.evp,
          crop: crop,
          latitude: weather.latitude,
          longitude: weather.longitude,
        })
      });
      
      if (!response.ok) {
        throw new Error('Pest identification failed');
      }
      
      const data = await response.json();
      
      if (!data.success) {
        throw new Error(data.error || 'Identification failed');
      }
      
      const result: PredictionResult = {
        detectedPest: {
          name: data.pest_name,
          confidence: data.confidence_score,
          description: data.pest_description,
        },
        predictedPests: [],
        precautions: data.additional_precautions,
        treatments: data.recommended_treatments,
      };
      
      setPrediction(result);
      setStep("results");
    }
    
  } catch (err) {
    console.error('ML Prediction Error:', err);
    setError(err instanceof Error ? err.message : 'Failed to generate prediction');
  } finally {
    setIsProcessing(false);
  }
};
```

---

## 4️⃣ Run Everything Together

### Terminal 1: Start Python Backend
```bash
cd backend
pip install -r requirements.txt
python app.py
```

### Terminal 2: Start React Frontend
```bash
npm run dev
```

Your app will now:
- Frontend: http://localhost:5173
- Backend: http://localhost:5000

---

## 📊 Dataset Format

Your training data should look like this:

**File: `pest_data.csv`**
```csv
MaxT,MinT,RH1,RH2,RF,WS,SSH,EVP,Pest_Type
32.5,18.3,75.2,55.8,12.5,15.2,8.5,4.2,aphids
28.1,16.7,68.5,48.3,8.2,12.1,9.2,3.8,whiteflies
35.2,22.1,82.3,62.1,18.7,10.5,6.8,5.1,spider_mites
30.8,19.5,71.2,52.4,15.3,14.8,7.9,4.5,aphids
...
```

---

## 🚀 Deployment Options

### Option 1: Local Development
- Python backend: `localhost:5000`
- React frontend: `localhost:5173`

### Option 2: Cloud Deployment

**Backend (Python API):**
- **Heroku**: Easy Python deployment
- **AWS Lambda**: Serverless (use Zappa or AWS SAM)
- **Google Cloud Run**: Container-based
- **Railway.app**: Simple deployment
- **Render**: Free tier available

**Frontend:**
- **Vercel** (recommended for Vite/React)
- **Netlify**
- **GitHub Pages**

---

## ✅ Quick Start Checklist

1. ☐ Prepare your dataset (CSV with 8 weather features + pest labels)
2. ☐ Train your model using `train_model.py`
3. ☐ Create Flask/FastAPI backend
4. ☐ Test backend: `curl http://localhost:5000/api/health`
5. ☐ Update React frontend with backend URL
6. ☐ Test end-to-end prediction flow
7. ☐ Deploy both frontend and backend

---

## 🎯 Example: Complete Flow

1. User clicks "Prevention Mode"
2. GPS location detected: `(34.0522, -118.2437)`
3. Weather API returns: `MaxT=32.5, MinT=18.3, ...`
4. User enters crop: `"Cotton"`
5. Frontend sends to Python backend:
```json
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
6. Python ML model predicts:
```json
{
  "predictions": [
    {"pest_name": "Aphids", "risk_probability": 78.5, ...}
  ]
}
```
7. Frontend displays results with treatments

---

## 📞 Need Help?

- Check Flask logs: See terminal running `python app.py`
- Check React logs: Browser console (F12)
- Test API: Use Postman or `curl`

```bash
# Test health endpoint
curl http://localhost:5000/api/health

# Test prediction
curl -X POST http://localhost:5000/api/predict \
  -H "Content-Type: application/json" \
  -d '{"maxT":32,"minT":18,"rh1":75,"rh2":55,"rf":12,"ws":15,"ssh":8,"evp":4,"crop":"cotton"}'
```

Good luck with your ML model training! 🎉
