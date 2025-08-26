cat > README.md << 'EOF'
# 📝 Meeting Summarizer (Free & Local)

A **real-time(ish) meeting summarizer** built with **open-source models** — no paid APIs required!  
Transcribes audio/video using [faster-whisper](https://github.com/SYSTRAN/faster-whisper), summarizes with [DistilBART](https://huggingface.co/sshleifer/distilbart-cnn-12-6), and extracts action items/decisions with simple heuristics or [FLAN-T5](https://huggingface.co/google/flan-t5-base) (optional).  

Runs entirely **on your machine** with **Streamlit UI**.

---

## ✨ Features
- 🎙️ **Transcription** with faster-whisper (supports multiple model sizes)
- 📄 **Summarization** using Hugging Face’s DistilBART (2-pass long text summarization)
- ✅ **Action items / decisions / risks** extraction
- 🖥️ **Streamlit web app** for easy use
- 📦 **Downloadable outputs** (SRT transcript + Markdown minutes)
- ⚡ 100% local, free, open-source

---

## 🚀 Getting Started

### 1. Clone this repo

git clone https://github.com/YOUR_USERNAME/meeting-summarizer.git
cd meeting-summarizer


### 2. Install dependencies
⚠️ Recommended: use Python 3.12 (since many ML wheels aren’t yet available for 3.13+).


python -m venv venv
source venv/bin/activate    # Linux/macOS
# OR
venv\Scripts\activate       # Windows PowerShell

pip install --upgrade pip
pip install -r requirements.txt


### 3. Run the app

streamlit run app.py


---

## 📦 Outputs
- `.srt` file → full timestamped transcript  
- `.md` file → meeting minutes with summary + action items  

---

## ⚡ Notes
- Works fully offline once models are downloaded  
- You can swap summarization model with any Hugging Face seq2seq model  
- For lighter setup, disable FLAN-T5 and use heuristics for action items  

---

## 📜 License
MIT License
EOF
