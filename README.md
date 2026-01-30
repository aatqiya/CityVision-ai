# CityVision
**By Atqiya Ahmed, Abkariyyah Ahmed, Linh Le, and Lina Ngo**

CityVision is an AI-powered traffic intelligence dashboard that analyzes traffic video footage to generate real-time metrics, short-term congestion forecasts, accident hotspot detection, and signal optimization recommendations. By combining computer vision, predictive analytics, and conversational AI, CityVision helps users better understand and interact with traffic conditions in the physical world.

🎥 **Demo Video:**  
https://drive.google.com/file/d/183KnUtciA7QYWfQ6X73i77eCYvyKE_DR/view?usp=sharing

---

## 🚦 Features

- Real-time vehicle and pedestrian detection  
- Live congestion tracking with severity indicators  
- 5–30 minute congestion forecasting  
- Accident hotspot detection with risk scoring  
- AI-generated traffic signal optimization recommendations  
- Voice-based AI agent for natural language interaction  
- Real-time alerts and system status updates  

---

## 🧠 Technologies Used

**Frontend**
- HTML, CSS, JavaScript  
- Chart.js for data visualization  
- ElevenLabs Conversational AI (voice agent)

**Backend**
- Python  
- Flask (REST API)  
- Computer vision–based traffic analysis  
- Predictive modeling for congestion forecasting  

**Tools**
- Git & GitHub  

---

## 🗂️ Project Structure

```txt
cityvision-ai/
├── index.html
├── README.md
└── backend/
    ├── app.py
    ├── traffic_analyzer.py
    ├── test.py
    ├── test_2.json
    └── traffic_analysis_report.json
⚙️ Setup & Usage
Prerequisites
Python 3.8+

pip

A modern web browser

API key (for analysis and agent context)

Run the Backend
cd backend
pip install -r requirements.txt
python app.py
The backend runs locally at:

http://localhost:5010
Run the Frontend
Open index.html in your browser.

Using CityVision
Enter a local traffic video path

Provide an API key and sampling interval

Click Start Analysis

View live metrics, forecasts, and recommendations as the analysis runs

To use the voice agent:

Click Copy Agent Context

Paste it into the agent widget

Ask questions about traffic patterns and predictions

🏗️ How It Works
CityVision samples frames from traffic video footage and applies computer vision techniques to estimate traffic density and movement. These metrics feed into predictive models that forecast short-term congestion and identify high-risk accident zones. The system then generates signal optimization recommendations and exposes all results through a REST API, which powers both the dashboard and the voice-based AI agent.

🧩 Hackathon Context
CityVision was built during the Bootstrapping Reality: AI x Reality Hackathon
📍 New York City | 🗓 October 18–19, 2025

The hackathon focused on building AI systems that interact directly with the real world through modalities such as vision and voice. CityVision explores how AI can act as an interpretive layer between raw physical data and human decision-making.

🔮 Future Improvements
Map-based traffic visualization (Mapbox / Google Maps)

Multi-camera and multi-intersection support

Historical trend analysis

Cloud deployment for live city feeds

Expanded voice agent personalization

👥 Team
Atqiya Ahmed

Abkariyyah Ahmed

Linh Le

Lina Ngo

