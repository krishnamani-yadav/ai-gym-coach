# AI Real-Time Gym Coach

An interactive, AI-powered real-time fitness and workout assistant built with **Python, Streamlit, MediaPipe, OpenCV, WebRTC, and Groq LLM**. It tracks body posture via webcam, counts exercise repetitions, checks workout form, and provides real-time voice coaching.

## Key Features
- **Real-Time Pose Estimation:** Uses MediaPipe, OpenCV, and Streamlit WebRTC to track body landmarks.
- **Rep Counting & Form Feedback:** Measures joint angles to count reps and spot posture issues.
- **AI Coaching & Voice Output:** Uses Groq LLM API and gTTS for live guidance and audio cues.
- **Workout Analytics:** Stores session data in SQLite and visualizes progress with Pandas and Matplotlib.

## Tech Stack
- **UI:** Streamlit, Streamlit-WebRTC
- **Computer Vision:** MediaPipe, OpenCV
- **AI & Audio:** Groq LLM, gTTS
- **Data:** SQLite, Pandas, Matplotlib

## Setup & Installation
1. Clone the repository: git clone https://github.com/krishnamani-yadav/ai-gym-coach.git
2. Open the project folder: cd ai-gym-coach/"Main App"
3. Install dependencies: pip install -r requirements.txt
4. Add GROQ_API_KEY inside a .env file in Main App.
5. Start the app: python -m streamlit run main.py
