# AI/ML Model Integration Guide

This guide explains how to integrate your AI/ML pest prediction model into the AgriPredict AI application.

## Overview

There are **2 main integration points**:
1. **Weather API** - Fetch real-time weather data (MaxT, MinT, RH1, RH2, RF, WS, SSH, EVP)
2. **Pest Prediction ML Model** - Predict pest risks or identify detected pests

---

## 1️⃣ Weather Data API Integration

### Location: `/src/app/components/PestAssessment.tsx`
### Function: `fetchWeatherData()` (around line 129-154)

### Current Code (Mock):
```typescript
// Mock weather data for demonstration
await new Promise(resolve => setTimeout(resolve, 2000));

const mockWeatherData: WeatherData = {
  maxT: 32 + Math.random() * 5,
  minT: 18 + Math.random() * 5,
  rh1: 70 + Math.random() * 15,
  rh2: 50 + Math.random() * 15,
  rf: Math.random() * 25,
  ws: 8 + Math.random() * 12,
  ssh: 6 + Math.random() * 4,
  evp: 3 + Math.random() * 3,
  location: `Field Location (${latitude}, ${longitude})`,
  latitude: latitude,
  longitude: longitude,
};
setWeatherData(mockWeatherData);
```

### Replace With Your Weather API:

**Option A: Using OpenWeatherMap API**
```typescript
const fetchWeatherData = async (latitude: string, longitude: string) => {
  try {
    const API_KEY = 'YOUR_OPENWEATHERMAP_API_KEY'; // Add your API key
    
    const response = await fetch(
      `https://api.openweathermap.org/data/2.5/weather?lat=${latitude}&lon=${longitude}&appid=${API_KEY}&units=metric`
    );
    
    if (!response.ok) {
      throw new Error('Weather API request failed');
    }
    
    const data = await response.json();
    
    const weatherData: WeatherData = {
      maxT: data.main.temp_max,              // Maximum temperature
      minT: data.main.temp_min,              // Minimum temperature
      rh1: data.main.humidity,               // Morning humidity (approximate)
      rh2: data.main.humidity - 10,          // Evening humidity (approximate)
      rf: data.rain?.['1h'] || 0,            // Rainfall in last 1 hour
      ws: data.wind.speed * 3.6,             // Wind speed (convert m/s to kmph)
      ssh: 8,                                // Calculate based on clouds or sunrise/sunset
      evp: 4,                                // Calculate using Penman equation
      location: data.name,
      latitude: latitude,
      longitude: longitude,
    };
    
    setWeatherData(weatherData);
    setStep("crop-input");
    
  } catch (err) {
    setError("Failed to fetch weather data. Please try again.");
    setStep("initial");
  }
};
```

**Option B: Using Your Custom Weather API**
```typescript
const fetchWeatherData = async (latitude: string, longitude: string) => {
  try {
    const response = await fetch('https://your-weather-api.com/api/weather', {
      method: 'POST',
      headers: {
        'Content-Type': 'application/json',
        'Authorization': 'Bearer YOUR_API_TOKEN', // If needed
      },
      body: JSON.stringify({
        latitude: parseFloat(latitude),
        longitude: parseFloat(longitude),
      })
    });
    
    if (!response.ok) {
      throw new Error('Weather API request failed');
    }
    
    const data = await response.json();
    
    // Map your API response to the WeatherData structure
    const weatherData: WeatherData = {
      maxT: data.max_temperature,      // Maximum temperature (°C)
      minT: data.min_temperature,      // Minimum temperature (°C)
      rh1: data.morning_humidity,      // Morning relative humidity (%)
      rh2: data.evening_humidity,      // Evening relative humidity (%)
      rf: data.rainfall,               // Rainfall (mm)
      ws: data.wind_speed,             // Wind speed (kmph)
      ssh: data.sunshine_hours,        // Sunshine hours (hrs)
      evp: data.evaporation,           // Evaporation (mm)
      location: data.location_name || `${latitude}, ${longitude}`,
      latitude: latitude,
      longitude: longitude,
    };
    
    setWeatherData(weatherData);
    setStep("crop-input");
    
  } catch (err) {
    console.error('Weather API Error:', err);
    setError("Failed to fetch weather data. Please try again.");
    setStep("initial");
  }
};
```

---

## 2️⃣ AI/ML Pest Prediction Model Integration

### Location: `/src/app/components/PestAssessment.tsx`
### Function: `generatePrediction()` (around line 181-276)

### Current Code (Mock):
```typescript
const generatePrediction = (weather: WeatherData, crop: string, image: string | null) => {
  setIsProcessing(true);
  
  // Mock AI/ML prediction
  setTimeout(() => {
    // ... mock results
    setPrediction(mockResult);
    setIsProcessing(false);
    setStep("results");
  }, 2500);
};
```

### Replace With Your AI/ML Model:

**Scenario 1: Prevention Mode (No Pest Occurred)**
```typescript
const generatePrediction = async (weather: WeatherData, crop: string, image: string | null) => {
  setIsProcessing(true);
  
  try {
    if (!hasPest) {
      // PREVENTION MODE: Predict future pest risks
      
      const response = await fetch('https://your-ml-api.com/api/predict', {
        method: 'POST',
        headers: {
          'Content-Type': 'application/json',
          'Authorization': 'Bearer YOUR_ML_API_TOKEN', // If needed
        },
        body: JSON.stringify({
          // Send all 8 weather features
          maxT: weather.maxT,
          minT: weather.minT,
          rh1: weather.rh1,
          rh2: weather.rh2,
          rf: weather.rf,
          ws: weather.ws,
          ssh: weather.ssh,
          evp: weather.evp,
          
          // Additional context
          crop: crop,
          latitude: weather.latitude,
          longitude: weather.longitude,
          mode: 'prevention',
        })
      });
      
      if (!response.ok) {
        throw new Error('ML API request failed');
      }
      
      const data = await response.json();
      
      // Map your ML API response to the expected format
      const result: PredictionResult = {
        predictedPests: data.predictions.map((p: any) => ({
          name: p.pest_name,
          probability: p.risk_probability,
          severity: p.severity_level, // 'high' | 'medium' | 'low'
          expectedDate: p.expected_date,
        })),
        precautions: data.recommended_precautions,
        treatments: [],
      };
      
      setPrediction(result);
      setIsProcessing(false);
      setStep("results");
      
    } else {
      // TREATMENT MODE: Identify pest from image
      await identifyPestFromImage(weather, crop, image!);
    }
    
  } catch (err) {
    console.error('ML API Error:', err);
    setError("Failed to generate prediction. Please try again.");
    setIsProcessing(false);
    setStep("initial");
  }
};
```

**Scenario 2: Treatment Mode (Pest Already Occurred)**
```typescript
const identifyPestFromImage = async (weather: WeatherData, crop: string, image: string) => {
  try {
    // Convert base64 image to blob if needed, or send base64 directly
    const response = await fetch('https://your-ml-api.com/api/identify-pest', {
      method: 'POST',
      headers: {
        'Content-Type': 'application/json',
        'Authorization': 'Bearer YOUR_ML_API_TOKEN',
      },
      body: JSON.stringify({
        // Image data
        image: image, // base64 encoded image
        
        // Weather context for better predictions
        maxT: weather.maxT,
        minT: weather.minT,
        rh1: weather.rh1,
        rh2: weather.rh2,
        rf: weather.rf,
        ws: weather.ws,
        ssh: weather.ssh,
        evp: weather.evp,
        
        // Additional context
        crop: crop,
        latitude: weather.latitude,
        longitude: weather.longitude,
        mode: 'treatment',
      })
    });
    
    if (!response.ok) {
      throw new Error('Pest identification failed');
    }
    
    const data = await response.json();
    
    // Map your ML API response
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
    setIsProcessing(false);
    setStep("results");
    
  } catch (err) {
    console.error('Pest identification error:', err);
    setError("Failed to identify pest. Please try again.");
    setIsProcessing(false);
    setStep("initial");
  }
};
```

---

## 📊 Expected Data Structures

### Input to Your ML Model (Prevention Mode):
```json
{
  "maxT": 32.5,          // Maximum temperature (°C)
  "minT": 18.3,          // Minimum temperature (°C)
  "rh1": 75.2,           // Morning relative humidity (%)
  "rh2": 55.8,           // Evening relative humidity (%)
  "rf": 12.5,            // Rainfall (mm)
  "ws": 15.2,            // Wind speed (kmph)
  "ssh": 8.5,            // Sunshine hours (hrs)
  "evp": 4.2,            // Evaporation (mm)
  "crop": "Cotton",      // Crop type
  "latitude": "34.0522",
  "longitude": "-118.2437",
  "mode": "prevention"
}
```

### Expected Output from Your ML Model (Prevention):
```json
{
  "predictions": [
    {
      "pest_name": "Aphids",
      "risk_probability": 78,
      "severity_level": "high",
      "expected_date": "Jan 14-18, 2026"
    },
    {
      "pest_name": "Whiteflies",
      "risk_probability": 65,
      "severity_level": "medium",
      "expected_date": "Jan 16-20, 2026"
    }
  ],
  "recommended_precautions": [
    "Install yellow sticky traps around field perimeter",
    "Deploy beneficial insects (ladybugs, lacewings)",
    "Apply neem oil spray every 5-7 days"
  ]
}
```

### Input to Your ML Model (Treatment Mode):
```json
{
  "image": "data:image/jpeg;base64,/9j/4AAQSkZJRgABAQAA...",
  "maxT": 32.5,
  "minT": 18.3,
  "rh1": 75.2,
  "rh2": 55.8,
  "rf": 12.5,
  "ws": 15.2,
  "ssh": 8.5,
  "evp": 4.2,
  "crop": "Cotton",
  "latitude": "34.0522",
  "longitude": "-118.2437",
  "mode": "treatment"
}
```

### Expected Output from Your ML Model (Treatment):
```json
{
  "pest_name": "Cotton Aphid (Aphis gossypii)",
  "confidence_score": 92,
  "pest_description": "Small, soft-bodied insects typically green or yellow in color...",
  "recommended_treatments": [
    "Apply neem oil solution (2-3% concentration) every 3 days",
    "Introduce beneficial insects: ladybugs (50-100 per plant)",
    "Use insecticidal soap spray in early morning or evening"
  ],
  "additional_precautions": [
    "Isolate affected plants immediately",
    "Remove heavily infested plant parts",
    "Increase monitoring frequency"
  ]
}
```

---

## 🔐 Environment Variables (Recommended)

Create a `.env` file in your project root:

```env
VITE_WEATHER_API_KEY=your_weather_api_key_here
VITE_WEATHER_API_URL=https://your-weather-api.com/api
VITE_ML_API_KEY=your_ml_api_key_here
VITE_ML_API_URL=https://your-ml-api.com/api
```

Then use in your code:
```typescript
const WEATHER_API_KEY = import.meta.env.VITE_WEATHER_API_KEY;
const WEATHER_API_URL = import.meta.env.VITE_WEATHER_API_URL;
const ML_API_KEY = import.meta.env.VITE_ML_API_KEY;
const ML_API_URL = import.meta.env.VITE_ML_API_URL;
```

---

## 🚀 Quick Start Steps

1. **Get your API keys** for weather service and ML model
2. **Add API keys** to `.env` file
3. **Replace mock code** in `fetchWeatherData()` with real API call
4. **Replace mock code** in `generatePrediction()` with ML model API call
5. **Test with real data**
6. **Handle errors** appropriately with user-friendly messages

---

## 🧪 Testing Tips

1. **Test weather API first** - Make sure all 8 features are fetched correctly
2. **Test ML model separately** - Verify prediction accuracy
3. **Test error handling** - Network failures, invalid responses
4. **Test edge cases** - Bad GPS coordinates, no weather data, image upload failures
5. **Monitor API usage** - Check rate limits and costs

---

## 📝 Example: Complete Integration

Here's a complete example you can copy and modify:

```typescript
const fetchWeatherData = async (latitude: string, longitude: string) => {
  try {
    const API_KEY = import.meta.env.VITE_WEATHER_API_KEY;
    const API_URL = import.meta.env.VITE_WEATHER_API_URL;
    
    const response = await fetch(`${API_URL}/weather`, {
      method: 'POST',
      headers: {
        'Content-Type': 'application/json',
        'Authorization': `Bearer ${API_KEY}`,
      },
      body: JSON.stringify({ latitude, longitude })
    });
    
    if (!response.ok) throw new Error('Weather fetch failed');
    
    const data = await response.json();
    
    setWeatherData({
      maxT: data.maxT,
      minT: data.minT,
      rh1: data.rh1,
      rh2: data.rh2,
      rf: data.rf,
      ws: data.ws,
      ssh: data.ssh,
      evp: data.evp,
      location: data.location,
      latitude,
      longitude,
    });
    
    setStep("crop-input");
  } catch (err) {
    setError("Weather data unavailable");
    setStep("initial");
  }
};

const generatePrediction = async (weather: WeatherData, crop: string, image: string | null) => {
  setIsProcessing(true);
  
  try {
    const ML_API_KEY = import.meta.env.VITE_ML_API_KEY;
    const ML_API_URL = import.meta.env.VITE_ML_API_URL;
    
    const endpoint = hasPest ? '/identify-pest' : '/predict';
    
    const response = await fetch(`${ML_API_URL}${endpoint}`, {
      method: 'POST',
      headers: {
        'Content-Type': 'application/json',
        'Authorization': `Bearer ${ML_API_KEY}`,
      },
      body: JSON.stringify({
        ...weather,
        crop,
        image,
        mode: hasPest ? 'treatment' : 'prevention',
      })
    });
    
    if (!response.ok) throw new Error('Prediction failed');
    
    const data = await response.json();
    
    setPrediction(data);
    setStep("results");
  } catch (err) {
    setError("Prediction failed");
  } finally {
    setIsProcessing(false);
  }
};
```

---

## 🎯 Next Steps

1. Review your ML model's API documentation
2. Identify the exact endpoint URLs and authentication method
3. Map your API response fields to the expected data structures
4. Test integration with sample data
5. Deploy and monitor in production

For questions or issues, check the console logs for detailed error messages!
