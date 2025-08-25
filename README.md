# Multimodal-Fake-News-detection
A multimodal machine learning project for detecting fake news using text, images, videos, and social signals.
# 📰 Multimedia Fake News & AI-Generated Content Detection

## 📌 Project Overview  
This project aims to detect **fake or AI-generated multimedia news content** (text, audio, video) shared via platforms like **YouTube, Instagram, Twitter**, or direct uploads. Unlike traditional fake news detection, this system does not classify AI usage as “fake” if the content is genuine. Instead, it detects **misleading cases** such as:  
- Old/repurposed video clips presented as new events.  
- AI-generated voices/videos falsely claimed as “real.”  
- News articles/images modified or taken out of context.  

The system integrates **multimedia tools and techniques** to process **text, images, audio, and video**, and outputs a **probability score with reasoning** on whether the content is authentic.

---

## 🚀 Key Features  
- **Multimodal Analysis**: Combines text, audio, video, and image signals.  
- **URL & File Upload Support**: Users can input a link or upload a file.  
- **Explainable Output**: Gives a **fake/not fake result**, confidence percentage, and reasoning.  
- **Optional Report**: Full analysis report generated only on user request.  
- **User-Friendly UI**: Minimal interface for easy academic + practical usage.  

---

## 🏗️ System Architecture  
![System Architecture](./docs/system_architecture.png)  
*(See `/docs` for detailed multi-page diagrams of data flow, pipelines, and deployment.)*

**Core Components**:  
- **Frontend (React/HTML-CSS-JS)** → User interaction.  
- **Backend (Express/Flask API)** → Handles requests, integrates ML models.  
- **Processing Modules**:  
  - Text Analysis (FakeNewsNet)  
  - Image/Video Verification (InVID, DFDC dataset models)  
  - Audio Verification (ASVspoof models)  
- **Fusion Layer**: Combines outputs of all modules → final decision.  
- **Database (MongoDB/Postgres)**: Metadata + logs.  
- **Storage (Local/S3)**: Uploaded media.  

---

## 📊 Datasets Used  
- **Text**: [FakeNewsNet](https://github.com/KaiDMML/FakeNewsNet)  
- **Video**: [DeepFake Detection Challenge (DFDC) Sample Dataset](https://www.kaggle.com/c/deepfake-detection-challenge/data)  
- **Audio**: [ASVspoof Challenge Dataset](https://www.asvspoof.org/)  

---

## ⚙️ Technologies & Tools  
- **Programming**: Python (ML), Node.js/Express (API), JavaScript/React (UI)  
- **ML/DL Frameworks**: PyTorch, TensorFlow, HuggingFace Transformers  
- **Preprocessing**: OpenCV (video/image), Librosa (audio), NLTK/Spacy (text)  
- **Deployment**: Docker, GitHub Actions (CI/CD), Flask/FastAPI for ML models  
- **Verification APIs**: Google Reverse Image Search, InVID Toolkit  

---

## 🖥️ Hardware & Requirements  
- Laptop/PC with minimum **8GB RAM**, GPU recommended (NVIDIA CUDA).  
- Python 3.9+, Node.js 16+, Docker (optional for deployment).  

---

## 📅 Timeline (till 25 Nov)  
- **Week 1-2**: Literature review, dataset setup.  
- **Week 3-4**: Implement text/audio/video pipelines.  
- **Week 5**: Fusion module + reasoning mechanism.  
- **Week 6**: UI integration + backend API.  
- **Week 7**: Testing with real cases.  
- **Week 8**: Documentation, polish, final demo.  

---

## 🎯 Demo Goal  
When a user uploads a video or URL, the system returns:  
✅ Authentic / ❌ Fake  
🔢 Confidence Score (%)  
📝 Short Reason (e.g., "Video appeared earlier on Twitter, AI-generated voice detected").  
📄 Option to generate **full report** for detailed analysis.  

---

## 📌 License  
This project is for **academic and research purposes** only. Not for commercial use.  


## 📂 Repository Structure  

