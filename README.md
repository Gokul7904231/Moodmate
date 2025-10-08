# 🎧 MoodMate: Emotion Detection + Music Recommendation  
> Detect moods. Recommend songs. Feel the vibe.  

![Python](https://img.shields.io/badge/Python-3.10+-blue.svg)
![Framework](https://img.shields.io/badge/Framework-Streamlit-red.svg)
![ML](https://img.shields.io/badge/ML-TensorFlow-orange.svg)
![License](https://img.shields.io/badge/License-MIT-green.svg)

---

## 💡 What is MoodMate?

**MoodMate** is your AI-powered emotion companion — it detects emotions from your **face** 😄 or **text** 💬, then recommends songs that match your vibe 🎵.  

This project helps you **build the full workflow** step-by-step — from model training to deploying an interactive app.

---

## 🧠 You Will Learn

1️⃣ Train a **CNN** on **FER-2013** for facial emotion recognition  
2️⃣ Build a **content-based music recommender** using **TF-IDF**  
3️⃣ Launch a **Streamlit app** that fuses both into one smooth experience  

---

## ⚙️ 0) Setup

### 🔹 Create and Activate a Virtual Environment
```bash
# Create a new environment (recommended)
python -m venv .venv

# or, using conda:
conda create -n moodmate python=3.10 -y
conda activate moodmate
```

### 🔹 Activate Environment
```bash
# Windows
.venv\Scripts\activate

# macOS/Linux
source .venv/bin/activate
```

### 🔹 Install Dependencies
```bash
pip install -r requirements.txt
```

---

## 📁 1) Prepare Your Data

### 🧩 Facial Emotion Dataset (FER-2013)
Download from [Kaggle - FER2013](https://www.kaggle.com/datasets/msambare/fer2013)  
Then place it here:
```
data/fer2013/fer2013.csv
```

### 🎵 Music Dataset
Place your CSV file here:
```
data/music/songs.csv
```
**Expected Columns:**  
`track_id, title, artist, genre, tags, mood`

> 💡 A small sample is included — replace it with your real playlist export (Spotify / Last.fm / etc.) for best results.

---

## 🧩 2) Train the Emotion Recognition Model

```bash
python src/train_cnn_fer2013.py --epochs 20 --batch_size 128
```

✅ Saves model → `models/fer_cnn.keras`  
✅ Saves label mapping → `models/class_names.json`

---

## 🎵 3) Build the Music Recommender

```bash
python src/recommender/build_recommender.py
```

Creates:
- `models/tfidf_vectorizer.joblib`
- `models/song_index.joblib`
- `models/songs_clean.parquet`

---

## 🚀 4) Run the Streamlit App

```bash
streamlit run app.py
```

### 🖼️ **Image Tab**
- Upload a face image  
- Model predicts your emotion  
- Displays **Top 10 recommended songs** 🎶

### 💬 **Text Tab**
- Type how you feel (e.g., “I’m a bit sad but hopeful”)  
- VADER + custom lexicon predict emotion  
- Get mood-based track recommendations instantly  

---

## 💡 Tips & Tricks

💾 Replace the demo dataset with your own playlist export for personalization.  
🎯 Tweak emotion-to-keyword mapping in:  
```
src/recommender/emotion_mapping.py
```
🌈 For better accuracy: use **well-lit, front-facing images** for emotion detection.

---

## 🧰 Tech Stack

| Component | Technology |
|------------|-------------|
| Emotion Detection | CNN (TensorFlow / Keras) |
| NLP Sentiment | VADER + Lexicon |
| Music Recommender | TF-IDF + Cosine Similarity |
| Web App | Streamlit |
| Datasets | FER-2013 + Custom Music CSV |

---

## ❤️ Made For

Developers, students, and music lovers who want to explore **AI + Emotion + Music**.  
Build it, tweak it, and make **MoodMate** your own creative AI project! 🎧  

---

## 📜 License

This project is licensed under the **MIT License** — feel free to use, modify, and share it.

---

⭐ **If you like this project, don’t forget to give it a star on GitHub!** ⭐  
