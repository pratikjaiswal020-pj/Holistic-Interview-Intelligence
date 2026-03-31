# Holistic Interview Intelligence (HII)

A comprehensive, real-time interview coaching and analysis platform. HII uses AI to provide instant feedback on your verbal delivery, body language, and content quality during interviews.

## ✨ Features

- **Real-time Transcription**: Powered by AssemblyAI for high-accuracy speech-to-text.
- **Visual Analysis**: Uses YOLOv8 to monitor body language and presence.
- **Live Feedback**: Instant metrics on Words Per Minute (WPM), filler word usage, and sentiment.
- **AI Coaching**: Integrated with Google Gemini to generate role-specific interview questions and personalized improvement tips.
- **Sentiment Analysis**: Real-time tone detection to ensure you sound confident and professional.

## 🛠️ Tech Stack

- **Frontend**: HTML5, CSS3 (Modern UI with Glassmorphism), Vanilla JavaScript.
- **Backend**: FastAPI (Python).
- **AI/ML**:
  - **AssemblyAI**: Speech transcription and disfluency detection.
  - **Ultralytics YOLOv8**: Real-time object/person detection.
  - **Google Gemini**: Advanced question generation and coaching.
  - **TextBlob**: Lightweight sentiment analysis.

## 🚀 Getting Started

### Prerequisites

- Python 3.8+
- [AssemblyAI API Key](https://www.assemblyai.com/)
- [Google Gemini API Key](https://ai.google.dev/) (Optional for advanced features)

### Installation

1. **Clone the repository**:
   ```bash
   git clone <your-repository-url>
   cd hii
   ```

2. **Set up a virtual environment**:
   ```bash
   python -m venv .venv
   source .venv/bin/activate  # On Windows use: .venv\Scripts\activate
   ```

3. **Install dependencies**:
   ```bash
   pip install -r requirements.txt
   ```
   *(Note: Ensure you generate a requirements.txt if not present)*

4. **Set Environment Variables**:
   ```bash
   export ASSEMBLYAI_API_KEY="your_key_here"
   export GEMINI_API_KEY="your_key_here"
   ```

5. **Run the application**:
   ```bash
   python backend.py
   ```
   Access the app at `http://localhost:8000`.

## 📂 Project Structure

- `backend.py`: FastAPI server and AI logic.
- `live.html`: Main dashboard for real-time analysis.
- `live.js`: Frontend logic for camera and microphone handling.
- `style.css`: Custom UI styling.
- `yolov8s.pt`: YOLO model weights for visual analysis.

## 📄 License

MIT License - see the [LICENSE](LICENSE) file for details.
