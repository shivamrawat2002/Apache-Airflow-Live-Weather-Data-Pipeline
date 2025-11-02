# 🌦️ Apache Airflow Live Weather Data Pipeline

## 📘 Project Overview
This project implements an **automated data pipeline** using **Apache Airflow** to fetch, process, and analyze **live weather data** from multiple cities around the world.  
The pipeline runs **every hour**, processes the data automatically, and generates **JSON-based weather reports** with key insights.

---

## 🚀 Key Features
- **Real-time Data Collection:** Fetches live weather data from 5 major cities  
- **Automated Processing:** Runs hourly with no manual intervention  
- **Statistical Analysis:** Computes averages and identifies temperature extremes  
- **Report Generation:** Saves JSON weather reports with timestamps  
- **Free API:** Uses [Open-Meteo API](https://open-meteo.com) (no API key required)

---

## 🧱 Architecture

```text
┌─────────────────────────────────────────────┐
│         Apache Airflow Webserver (UI)       │
│                Port 8080                    │
└─────────────────────────────────────────────┘
                    ↓
┌─────────────────────────────────────────────┐
│         Apache Airflow Scheduler            │
│       (Task Execution Engine)               │
└─────────────────────────────────────────────┘
                    ↓
┌─────────────────────────────────────────────┐
│             PostgreSQL Database             │
│        (Metadata & State Storage)           │
└─────────────────────────────────────────────┘
🧰 Technology Stack
Component	Technology
Orchestration	Apache Airflow 2.7.3
Containerization	Docker & Docker Compose
Database	PostgreSQL 13
Language	Python 3.8+
API	Open-Meteo Weather API

📂 Project Structure
bash
Copy code
apache/
├── dags/
│   └── live_weather_pipeline.py      # Main DAG definition
├── logs/
│   └── weather_report_*.json         # Generated weather reports
├── plugins/                          # Custom Airflow plugins (if any)
├── docker-compose.yml                # Docker configuration
└── README.md                         # Project documentation
⚙️ Installation & Setup
🧩 Prerequisites
Windows 10/11

Docker Desktop (running)

4GB+ RAM

10GB+ free disk space

🪜 Step-by-Step Setup
1️⃣ Create Project Directory
powershell
Copy code
mkdir apache
cd apache
2️⃣ Create Required Folders
powershell
Copy code
New-Item -ItemType Directory -Path dags, logs, plugins
3️⃣ Create docker-compose.yml
Create a file named docker-compose.yml and paste the configuration provided in the project documentation.

4️⃣ Start Airflow
powershell
Copy code
docker-compose up -d
Wait 1–2 minutes for all services to initialize.

5️⃣ Access Airflow UI
URL: http://localhost:8080

Username: admin

Password: admin

🪄 DAG Details: live_weather_pipeline
🧩 Workflow
Start → Fetch Weather → Process Data → Save Report → End

Task	Type	Purpose
start	BashOperator	Logs pipeline start time
fetch_weather	PythonOperator	Fetches live weather data from Open-Meteo API
process_weather	PythonOperator	Calculates averages, max/min temps, humidity
save_report	PythonOperator	Saves results to JSON file
end	BashOperator	Logs pipeline completion time

🌍 Cities Monitored
New York 🇺🇸

London 🇬🇧

Tokyo 🇯🇵

Mumbai 🇮🇳

Sydney 🇦🇺

📅 Schedule
Frequency: Every 1 hour

Catchup: Disabled

Start Date: January 1, 2024

Tags: weather, api, live-data

📈 Example Output Report
json
Copy code
{
  "report_generated": "2025-11-02T14:30:00",
  "summary": {
    "total_cities": 5,
    "avg_temperature": 18.5,
    "max_temperature": 28.3,
    "min_temperature": 8.7,
    "avg_humidity": 65.2
  },
  "detailed_data": [
    {
      "city": "New York",
      "temperature_celsius": 15.2,
      "humidity_percent": 68,
      "wind_speed_kmh": 12.5,
      "timestamp": "2025-11-02T14:00:00"
    }
  ]
}
🧾 Usage Guide
▶️ Run the Pipeline
Method 1: Manual Trigger

Go to http://localhost:8080

Find live_weather_pipeline

Toggle the DAG ON

Click ▶️ Trigger DAG

Method 2: Automatic
Once unpaused, it runs every hour automatically.

🧭 Monitoring & Logs
Graph View: Shows DAG workflow visually

Task Logs: Check detailed logs per task

XCom Data: View data shared between tasks

Reports:

Local: C:\Users\Shivam Rawat\Desktop\POC_blackcoffer\apache\logs\

Container: /opt/airflow/logs/

🧩 Common Commands
🐳 Docker Management
powershell
Copy code
docker-compose up -d       # Start Airflow
docker-compose down        # Stop Airflow
docker ps                  # View containers
docker-compose logs -f     # View logs live
docker-compose restart     # Restart services
🧠 Airflow CLI (inside container)
powershell
Copy code
docker exec -it apache-airflow-webserver-1 bash
airflow dags list
airflow dags trigger live_weather_pipeline
airflow tasks test live_weather_pipeline fetch_weather 2024-01-01
🧯 Troubleshooting
Issue	Possible Fix
Port 8080 already in use	Change port to 8081:8080 in docker-compose.yml
DAG not visible	Wait 30–60s, refresh, check scheduler logs
Database init failed	Restart containers, check airflow-init logs
API calls failing	Check network/firewall, API status

🧩 Customization
➕ Add More Cities
Edit in live_weather_pipeline.py:

python
Copy code
cities = {
    'New York': {'lat': 40.7128, 'lon': -74.0060},
    'Paris': {'lat': 48.8566, 'lon': 2.3522},  # Added example
}
🕒 Change Schedule
python
Copy code
schedule_interval=timedelta(hours=1)     # Every hour
schedule_interval='0 0 * * *'            # Every midnight
🌡️ Add More Weather Metrics
python
Copy code
'current': 'temperature_2m,relative_humidity_2m,wind_speed_10m,precipitation,pressure_msl'
📊 Performance Metrics
Metric	Value
CPU Usage	5–10%
RAM Usage	500MB–1GB
Execution Time	15–20 sec per run
Max Cities Recommended	50

🌍 API Details
Base URL: https://open-meteo.com

Documentation: https://open-meteo.com/en/docs

Rate Limit: 10,000 calls/day

No API Key Required ✅

Data Refresh: Every 15 minutes

🔒 Security Considerations
Change Default Credentials!

yaml
Copy code
_AIRFLOW_WWW_USER_USERNAME: your_username
_AIRFLOW_WWW_USER_PASSWORD: your_secure_password
Use HTTPS / reverse proxy for production

No personal data collected (public weather data only)

🌱 Future Enhancements
📊 Add interactive dashboard

📧 Send email alerts for extreme weather

🗃️ Store data in database for long-term analytics

🤖 Integrate ML-based weather forecasting

📱 Mobile app integration

🧭 Air quality & map visualization

📚 References
Apache Airflow Documentation

Open-Meteo API Docs

Docker Documentation

PostgreSQL Documentation

🪪 License
This project is created for educational purposes and is free to use and modify.

📬 Contact & Support
Author: Shivam Rawat
📧 Email: rawatshivam9041@gmail.com
📍 Location: Gurugram, Haryana

Document Version: 1.0
Last Updated: November 2, 2025
Project Status: 🟢 Active Development