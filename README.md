# 🎙️ YTB Audio-to-Text Transcriber

A local, open-source web application that ingests YouTube URLs, extracts audio streams, and generates accurate text transcripts using OpenAI's Whisper model—running entirely on local hardware without paid cloud APIs.

![Python](https://img.shields.io/badge/Python-3.10+-3776AB?style=for-the-badge&logo=python&logoColor=white)
![Streamlit](https://img.shields.io/badge/Streamlit-1.28+-FF4B4B?style=for-the-badge&logo=streamlit&logoColor=white)
![OpenAI Whisper](https://img.shields.io/badge/OpenAI_Whisper-Local_Inference-000000?style=for-the-badge&logo=openai&logoColor=white)

---

## 📌 Features

- **Direct YouTube Extraction**: Download audio streams seamlessly via `yt-dlp`.
- **Local Machine Learning**: Performs speech-to-text inference locally using OpenAI's Whisper (`base` model).
- **Self-Contained Binaries**: Employs `static-ffmpeg` for automatic cross-platform audio post-processing without requiring manual OS-level dependencies.
- **Interactive Web Interface**: Lightweight, reactive frontend built with Streamlit.
- **Transcript Export**: Download generated transcripts instantly as `.txt` files.
- **Zero Cost**: Built entirely using open-source packages and local execution.



## 🏗️ Architecture & Pipeline Flow

```text
[ YouTube URL ]
       │
       ▼
[ yt-dlp + static-ffmpeg ] ──► (Extracts & processes audio to 16kHz .wav)
       │
       ▼
[ OpenAI Whisper Model ]  ──► (Performs local speech-to-text inference)
       │
       ▼
[ Streamlit UI ]         ──► (Displays transcript & offers .txt download)
```



## 🛠️ Project Structure

```text
Audio-to-Text-Transcriber/
├── app.py              # Application UI and audio processing pipeline
├── requirements.txt    # Project Python dependencies
├── .gitignore          # Keeps build files and temporary audio out of Git
└── README.md           # Project documentation

```


## ⛶ ScreenShots

<div align="center">

|  | Processing |
|--------|---------|
| <img width="1339" height="587" alt="Capture d’écran (754)" src="https://github.com/user-attachments/assets/ead01ea7-f705-4d3e-bdbd-b3816457d5fe" /> | <img width="1309" height="620" alt="Capture d’écran (757)" src="https://github.com/user-attachments/assets/c1037793-348e-492f-8f36-16c617a13a10" /> |

</div>

<div align="center">

| Audio Transcription | Transcript Download |
|--------|---------|
| <img width="1300" height="893" alt="Capture d’écran (758)" src="https://github.com/user-attachments/assets/9f9af3a0-c331-4f52-a3d4-a3befe784067" /> | <img width="1457" height="829" alt="Capture d’écran (761)-redacted" src="https://github.com/user-attachments/assets/6ea14517-80ea-4daa-841a-b5875a114931" /> |

</div>

<div align="center">

| French Audio Transcription | Arabic Audio Transcription |
|--------|---------|
| <img width="1209" height="862" alt="Capture d’écran (763)" src="https://github.com/user-attachments/assets/d1b40ffc-588e-4a27-a819-7f0e40068875" /> | <img width="1110" height="843" alt="Capture d’écran (764)" src="https://github.com/user-attachments/assets/233c2523-0840-4cd2-acc4-cdc2ffca736e" /> |

</div>

## 🚀 Getting Started

### Prerequisites

* Python 3.10 or higher installed on your machine.

### Installation

1. **Clone the repository:**
```bash
git clone [https://github.com/YOUR_USERNAME/yt-audio-transcriber.git](https://github.com/YOUR_USERNAME/yt-audio-transcriber.git)
cd Audio-to-Text-Transcriber

```


2. **Create and activate a virtual environment:**
* **On Windows:**
```powershell
python -m venv .venv
.\.venv\Scripts\Activate.ps1

```


* **On macOS/Linux:**
```bash
python3 -m venv .venv
source .venv/bin/activate

```




3. **Install required dependencies:**
```bash
pip install -r requirements.txt

```



---

## ⚡ Running the Application

Launch the Streamlit interface using your active virtual environment:

```bash
streamlit run app.py

```

Once executed, the application will open automatically in your browser at `http://localhost:8501`.

---

## 📄 License

This project is licensed under the MIT License - see the [LICENSE](https://www.google.com/search?q=LICENSE) file for details.

```
