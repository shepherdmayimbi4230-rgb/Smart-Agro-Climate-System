# Smart Agro-Climate System

## Overview

The **Smart Agro-Climate System** is a comprehensive Python-based platform designed to strengthen agricultural extension services through timely weather forecasting and early warning systems. The system aims to enhance food security by providing accurate, actionable climate information to farmers and agricultural stakeholders.

## Key Features

- 🌤️ **Real-time Weather Forecasting**: Integration with weather APIs for accurate predictions
- 📊 **Data Analytics**: Advanced analysis of climate and agricultural data
- ⚠️ **Early Warning System**: Alerts for adverse weather conditions
- 👥 **Extension Services Portal**: User-friendly interface for agricultural advisors
- 📱 **Multi-channel Notifications**: SMS, Email, and Push notifications
- 🗺️ **Geographic Targeting**: Region-specific weather and agricultural recommendations
- 📈 **Decision Support Tools**: Data-driven insights for farm planning

## Project Structure

```
Smart-Agro-Climate-System/
├── docs/                          # Documentation
├── src/
│   ├── weather/                   # Weather forecasting module
│   │   ├── __init__.py
│   │   ├── fetcher.py            # Weather data fetching
│   │   ├── processor.py          # Data processing
│   │   └── models.py             # Weather data models
│   ├── alerts/                    # Alert and warning system
│   │   ├── __init__.py
│   │   ├── engine.py             # Alert generation engine
│   │   ├── notifier.py           # Notification dispatcher
│   │   └── rules.py              # Alert rules
│   ├── analytics/                 # Data analytics module
│   │   ├── __init__.py
│   │   ├── analyzer.py           # Climate analysis
│   │   └── predictions.py        # Predictive models
│   ├── api/                       # REST API
│   │   ├── __init__.py
│   │   ├── routes.py             # API endpoints
│   │   └── auth.py               # Authentication
│   ├── database/                  # Database models and queries
│   │   ├── __init__.py
│   │   └── models.py             # SQLAlchemy models
│   ├── utils/                     # Utility functions
│   │   ├── __init__.py
│   │   ├── config.py             # Configuration management
│   │   └── logger.py             # Logging setup
│   └── main.py                    # Application entry point
├── tests/                         # Unit and integration tests
│   ├── __init__.py
│   ├── test_weather.py
│   ├── test_alerts.py
│   └── test_api.py
├── requirements.txt               # Python dependencies
├── .env.example                   # Environment variables template
├── .gitignore                     # Git ignore patterns
├── LICENSE                        # License file
└── setup.py                       # Package setup configuration

```

## Installation

### Prerequisites
- Python 3.8+
- pip package manager
- Git

### Setup Instructions

1. **Clone the repository**
   ```bash
   git clone https://github.com/shepherdmayimbi4230-rgb/Smart-Agro-Climate-System.git
   cd Smart-Agro-Climate-System
   ```

2. **Create a virtual environment**
   ```bash
   python -m venv venv
   source venv/bin/activate  # On Windows: venv\Scripts\activate
   ```

3. **Install dependencies**
   ```bash
   pip install -r requirements.txt
   ```

4. **Configure environment variables**
   ```bash
   cp .env.example .env
   # Edit .env with your configuration
   ```

5. **Initialize the database**
   ```bash
   python src/database/init_db.py
   ```

6. **Run the application**
   ```bash
   python src/main.py
   ```

## Configuration

Create a `.env` file in the root directory with the following variables:

```env
# API Configuration
API_HOST=0.0.0.0
API_PORT=5000
DEBUG=True

# Database
DATABASE_URL=sqlite:///smart_agro.db
# For production: postgresql://user:password@localhost/smart_agro

# Weather API
WEATHER_API_KEY=your_api_key_here
WEATHER_API_PROVIDER=openweathermap  # or weatherapi, etc.

# Notification Services
SMTP_SERVER=smtp.gmail.com
SMTP_PORT=587
SMTP_USER=your_email@gmail.com
SMTP_PASSWORD=your_app_password

SMS_PROVIDER=twilio  # or other provider
SMS_API_KEY=your_sms_api_key
SMS_API_SECRET=your_sms_api_secret

# Logging
LOG_LEVEL=INFO
LOG_FILE=logs/app.log

# Security
SECRET_KEY=your_secret_key_here
JWT_ALGORITHM=HS256
JWT_EXPIRY=3600
```

## API Endpoints

### Weather Data
- `GET /api/weather/current/<region>` - Get current weather for a region
- `GET /api/weather/forecast/<region>` - Get weather forecast
- `POST /api/weather/subscribe` - Subscribe to weather alerts

### Alerts & Warnings
- `GET /api/alerts/active` - Get active alerts
- `GET /api/alerts/history` - Get alert history
- `POST /api/alerts/acknowledge` - Acknowledge an alert

### Analytics
- `GET /api/analytics/climate-summary/<region>` - Climate summary
- `GET /api/analytics/crop-recommendations/<region>` - Crop recommendations

## Usage Examples

### Getting Weather Data
```python
from src.weather.fetcher import WeatherFetcher

fetcher = WeatherFetcher(api_key="your_key")
weather = fetcher.get_current_weather("Nairobi")
print(weather)
```

### Setting Up Alerts
```python
from src.alerts.engine import AlertEngine

engine = AlertEngine()
engine.create_alert_rule(
    region="Western Kenya",
    condition="heavy_rain",
    severity="high"
)
```

### Running Analytics
```python
from src.analytics.analyzer import ClimateAnalyzer

analyzer = ClimateAnalyzer()
summary = analyzer.generate_climate_summary("Central Province")
recommendations = analyzer.get_farm_recommendations(summary)
```

## Testing

Run the test suite:
```bash
pytest tests/ -v
```

With coverage:
```bash
pytest tests/ --cov=src --cov-report=html
```

## Contributing

1. Fork the repository
2. Create a feature branch (`git checkout -b feature/AmazingFeature`)
3. Commit your changes (`git commit -m 'Add some AmazingFeature'`)
4. Push to the branch (`git push origin feature/AmazingFeature`)
5. Open a Pull Request

## Roadmap

- [ ] Phase 1: Core weather data integration
- [ ] Phase 2: Alert and warning system
- [ ] Phase 3: Mobile app development
- [ ] Phase 4: Advanced analytics and ML models
- [ ] Phase 5: Extension agent portal
- [ ] Phase 6: Farmer SMS/USSD interface
- [ ] Phase 7: Integration with agricultural extension offices

## License

This project is licensed under the MIT License - see the LICENSE file for details.

## Support & Contact

For support, please open an issue in the GitHub repository or contact the development team.

## Acknowledgments

- Agricultural extension services stakeholders
- Weather data providers
- Open-source community contributors
