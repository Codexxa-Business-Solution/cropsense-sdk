# CropSense — Agricultural AI SDK

<div align="center">
  <p align="center">
    <img src="https://img.shields.io/npm/v/@codexxa/cropsense-sdk" alt="npm version">
    <img src="https://img.shields.io/npm/dm/@codexxa/cropsense-sdk" alt="npm downloads">
    <img src="https://img.shields.io/badge/Python-3.10+-blue" alt="Python">
    <img src="https://img.shields.io/badge/YOLO-v9-red" alt="YOLO">
    <img src="https://img.shields.io/badge/license-MIT-green" alt="License">
  </p>
  <p align="center">
    <h3>Agricultural AI for Indian Farmers</h3>
    <p>Built by <a href="https://codexxa.in" target="_blank">Codexxa Business Solutions Pvt Ltd</a> — India's Premier AI/ML Development Company</p>
    <p>Crop Disease Detection • Yield Prediction • Weather AI • 140M Farmers</p>
  </p>
</div>

---

## 🎯 Key Features

- **Crop Disease Detection** — YOLO-based plant disease identification
- **Yield Prediction** — ML models for harvest forecasting
- **Weather Integration** — AI-powered weather analysis
- **Market Price Prediction** — Mandi price forecasting
- **Low-Camera Optimization** — Works on 3MP Android phones
- **Indic Language Support** — Hindi, Marathi, Tamil, Telugu voice AI
- **Government Integration** — PM-KISAN, soil health card APIs
- **Offline Mode** — Works without internet in rural areas

---

## 🔗 Live Demo & Documentation

| Resource | Link |
|----------|------|
| **Live Demo** | [codexxa.in/project-name-come-here](https://codexxa.in/project-name-come-here) |
| **Company Website** | [codexxa.in](https://codexxa.in) |
| **Full Documentation** | [docs.codexxa.in](https://docs.codexxa.in) |
| **AI/ML Solutions** | [codexxa.in/ai-ml-development](https://codexxa.in/ai-ml-development) |
| **Request Consultation** | [codexxa.in/contact](https://codexxa.in/contact) |

---

## 🚀 Quick Start

### Installation

```bash
pip install cropsense-sdk

# Or with all dependencies
pip install cropsense-sdk[all]

# For mobile deployment
pip install cropsense-sdk[mobile]
```

### Initialize CropSense

```python
from cropsense import CropSense

# Initialize with disease detection model
crop_ai = CropSense(
    disease_model_path="./models/crop_disease_v3.onnx",
    yield_model_path="./models/yield_prediction.onnx",
    language="hi"  # Hindi interface
)

# Or with pre-trained models
crop_ai = CropSense(
    provider="pretrained",
    language="hi"
)
```

---

## 📋 Core Features

### 1. Crop Disease Detection

```python
from cropsense import CropSense
import cv2

crop_ai = CropSense(
    disease_model_path="./models/crop_disease.onnx",
    confidence_threshold=0.7
)

# Detect disease from image
image = cv2.imread("./farmer_upload/leaf_photo.jpg")

result = crop_ai.detect_disease(
    image=image,
    crop_type="tomato",  # or 'auto' for detection
    plant_part="leaf"
)

print(f"Detected: {result.disease_name}")
print(f"Confidence: {result.confidence:.2%}")
print(f"Severity: {result.severity}")  # LOW, MEDIUM, HIGH
print(f"Treatment: {result.treatment}")
print(f"Organic Solution: {result.organic_treatment}")
print(f"Chemical Solution: {result.chemical_treatment}")
print(f"Estimated Loss: {result.estimated_loss_percent}%")
```

### 2. Yield Prediction

```python
# Predict crop yield based on farm data
yield_result = crop_ai.predict_yield(
    crop="wheat",
    area_hectares=2.5,
    soil_type="black",
    irrigation="drip",
    fertilizer_history=["urea", "DAP"],
    weather_data={
        "monsoon_rainfall_mm": 850,
        "avg_temperature_c": 25,
        "humidity_percent": 65
    },
    region="Maharashtra"
)

print(f"Predicted Yield: {yield_result.bags_per_hectare} bags/ha")
print(f"Total Production: {yield_result.total_bags} bags")
print(f"Confidence: {yield_result.confidence:.2%}")
print(f"Harvest Date: {yield_result.estimated_harvest_date}")
```

### 3. Weather-Based Advisory

```python
# Get AI-powered weather advisory
weather = crop_ai.get_weather_advisory(
    location={"lat": 19.0760, "lng": 72.8777},
    crop="cotton",
    growth_stage="flowering"
)

print(f"7-Day Forecast:")
for day in weather.forecast[:7]:
    print(f"  {day['date']}: {day['temp_c']}°C, {day['rain_mm']}mm rain")
    print(f"    Advisory: {day['advisory']}")

print(f"\nPest Alert: {weather.pest_alert}")
print(f"Spray Recommendation: {weather.spray_recommendation}")
```

### 4. Mandi Price Prediction

```python
# Predict market prices
price_data = crop_ai.predict_price(
    crop="tomato",
    market="Vashi Mumbai",
    forecast_days=7
)

print(f"Current Price: ₹{price_data.current_price}/quintal")
print(f"Predicted Day 3: ₹{price_data.predictions[2]['price']}/quintal")
print(f"Trend: {price_data.trend}")  # INCREASING, STABLE, DECREASING
print(f"Best Selling Day: {price_data.best_sell_date}")
```

### 5. Voice AI for Farmers

```python
# Voice query in Hindi
result = crop_ai.voice_query(
    audio_data=farmer_audio,
    language="hi",
    query_type="general"  # 'disease', 'weather', 'price', 'general'
)

print(f"Query: {result.transcription}")
print(f"Intent: {result.intent}")  # disease_info, weather_alert, price_query
print(f"Response: {result.response_text}")
print(f"Follow-up: {result.follow_up_questions}")
```

---

## 🏡 Real-World Use Cases

### Use Case 1: Mobile App for Farmers

```python
# Integrate into farmer mobile app
from cropsense import CropSense

crop_ai = CropSense(
    provider="mobile",  # Optimized for mobile
    offline_mode=True,
    language="hi"
)

# Handle image from 3MP camera with poor lighting
result = crop_ai.detect_disease(
    image=low_quality_image,
    auto_enhance=True,  # AI-powered image enhancement
    crop_type="rice"
)

if result.disease_name:
    # Show diagnosis in Hindi
    print(f"रोग: {result.disease_name_hindi}")
    print(f"उपचार: {result.treatment_hindi}")
```

### Use Case 2: Government Scheme Integration

```python
# Integrate with PM-KISAN and soil health cards
crop_ai = CropSense(
    government_integration=True
)

# Get farmer profile from government database
farmer_profile = await crop_ai.get_farmer_profile(
    aadhaar_number="XXXX-XXXX-1234"
)

print(f"Farmer: {farmer_profile.name}")
print(f"Land Size: {farmer_profile.land_hectares} ha")
print(f"Schemes: {farmer_profile.schemes}")

# Get soil health card data
soil_data = crop_ai.get_soil_health(
    soil_card_id="SHC-MH-123456"
)
```

### Use Case 3: Cooperative Society Dashboard

```python
# Dashboard for agriculture cooperative
crop_ai = CropSense(provider="dashboard")

# Get society-level analytics
analytics = crop_ai.get_society_analytics(
    society_id="COOP-MH-001",
    season="kharif_2024"
)

print(f"Total Farmers: {analytics.total_farmers}")
print(f"Disease Alerts: {analytics.active_alerts}")
print(f"Yield Estimate: {analytics.yield_estimate} tonnes")
print(f"Market Arrivals: {analytics.market_arrivals}")
```

---

## 🔐 Architecture

### System Architecture

```
┌──────────────────────────────────────────────────────────────────┐
│                   CROPSENSE SYSTEM ARCHITECTURE                  │
├──────────────────────────────────────────────────────────────────┤
│                                                                 │
│  ┌──────────┐    ┌──────────┐    ┌──────────┐    ┌──────────┐ │
│  │  Mobile  │───▶│  Image  │───▶│  Disease│───▶│Treatment│ │
│  │   App    │    │Enhance  │    │ Detector│    │ Advisor │ │
│  └──────────┘    └──────────┘    └──────────┘    └──────────┘ │
│                                                                 │
│  ┌──────────┐    ┌──────────┐    ┌──────────┐    ┌──────────┐ │
│  │ Weather  │───▶│   AI    │───▶│   Yield │───▶│  Market │ │
│  │   API    │    │ Advisory│    │Predictor│    │  Price  │ │
│  └──────────┘    └──────────┘    └──────────┘    └──────────┘ │
│                                                                 │
│  ┌──────────┐    ┌──────────┐    ┌──────────┐    ┌──────────┐ │
│  │  Bhashini │───▶│   Voice  │───▶│  Hindi  │───▶│ Farmer  │ │
│  │    API    │    │   AI     │    │  TTS    │    │ Response │ │
│  └──────────┘    └──────────┘    └──────────┘    └──────────┘ │
│                                                                 │
└──────────────────────────────────────────────────────────────────┘
```

### Supported Crops & Diseases

| Crop | Diseases Detected |
|------|-------------------|
| **Rice** | Blast, Brown Spot, Bacterial Leaf Blight, Leaf Folder |
| **Wheat** | Rust, Powdery Mildew, Smut |
| **Cotton** | Pink Bollworm, Aphids, Leaf Curl |
| **Tomato** | Early Blight, Late Blight, Leaf Curl Virus |
| **Potato** | Late Blight, Early Blight, Black Scurf |
| **Grapes** | Powdery Mildew, Downy Mildew, Anthracnose |
| **Apple** | Scab, Fire Blight, Cedar Apple Rust |

---

## 📊 SDK API Reference

### Core Methods

| Method | Parameters | Returns | Description |
|--------|------------|---------|-------------|
| `detect_disease()` | image, crop_type | DiseaseResult | Detect plant disease |
| `predict_yield()` | farm_data | YieldResult | Predict crop yield |
| `get_weather_advisory()` | location, crop | WeatherResult | Weather-based advice |
| `predict_price()` | crop, market | PriceResult | Market price prediction |
| `voice_query()` | audio_data | VoiceResult | Voice query handling |
| `get_soil_health()` | soil_card_id | SoilResult | Soil health data |

---

## 📚 Related SDKs from Codexxa

| SDK | Description | Repository |
|-----|-------------|------------|
| **[DocuBot SDK](https://github.com/Codexxa-Business-Solution/docubot-sdk)** | RAG chatbot | [codexxa/docubot-sdk](https://github.com/Codexxa-Business-Solution/docubot-sdk) |
| **[VisionInspect SDK](https://github.com/Codexxa-Business-Solution/visioninspect-sdk)** | Defect detection | [codexxa/visioninspect-sdk](https://github.com/Codexxa-Business-Solution/visioninspect-sdk) |
| **[SpeakEasy SDK](https://github.com/Codexxa-Business-Solution/speakeasy-sdk)** | Voice AI | [codexxa/speakeasy-sdk](https://github.com/Codexxa-Business-Solution/speakeasy-sdk) |
| **[FraudShield SDK](https://github.com/Codexxa-Business-Solution/fraudshield-sdk)** | Fraud detection | [codexxa/fraudshield-sdk](https://github.com/Codexxa-Business-Solution/fraudshield-sdk) |

---

## 💼 Enterprise Solutions

Codexxa Business Solutions Pvt Ltd specializes in:

- **Agriculture AI** — Crop disease, yield prediction
- **India Agriculture** — 140M farmers, government schemes
- **Voice AI** — Indic language farmer support
- **Mobile AI** — Low-resource device optimization

### Contact Us

- **Website:** [codexxa.in](https://codexxa.in)
- **Contact:** [codexxa.in/contact](https://codexxa.in/contact)
- **Email:** contact@codexxa.in

---

## 📄 License

MIT License - Copyright © 2024 [Codexxa Business Solutions Pvt Ltd](https://codexxa.in)

<div align="center">
  <strong>Built with ❤️ by <a href="https://codexxa.in" target="_blank">Codexxa Business Solutions Pvt Ltd</a></strong>
</div>
