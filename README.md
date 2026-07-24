# DeepTag 🏷️

**DeepTag** is a deep-learning image-captioning project that automatically generates natural-language descriptions for images and turns them into useful **hashtags** and **searchable photo tags**. It pairs a CNN–LSTM caption model with two ready-to-run Flask web apps that show the model off in real-world scenarios.

---

## ✨ What it does

At its core is an **image-captioning neural network** (VGG16 encoder + LSTM decoder) trained on the Flickr30k dataset. Two web applications are built on top of the same model:

| App | What it does |
|-----|--------------|
| **Twitter Web App** | A Twitter/X-style feed where you upload an image, the model writes a caption for it, and it suggests relevant **hashtags** — including live, trending **sports hashtags** pulled from real-time cricket and football/soccer/tennis/hockey match APIs. |
| **Gallery Web App** | A personal photo gallery that auto-captions every image, **embeds the tags into the photo's EXIF metadata**, and lets you **search your photos by keyword**. |

---

## 🧠 The model

The captioning model uses the classic **encoder–decoder ("merge") architecture**:

```
Image ──► VGG16 (pretrained, ImageNet) ──► 1000-d feature vector ─┐
                                                                  ├─► add ─► Dense ─► Softmax ─► next word
Caption so far ──► Embedding ──► Dropout ──► LSTM (256) ──────────┘
```

- **Encoder:** `VGG16` (ImageNet weights) with the classification head removed, used to extract a fixed-length image feature vector.
- **Decoder:** an `Embedding → Dropout → LSTM(256)` branch for the text, merged with the image features via an `add` layer, followed by `Dense(256, relu)` and a `Dense(vocab_size, softmax)` output.
- **Training:** `categorical_crossentropy` loss, `adam` optimizer, trained on **Flickr30k** captions with `startseq` / `endseq` sentinel tokens (`max_length = 74`).
- **Inference:** greedy decoding — the model predicts one word at a time until it emits `endseq`.
- **Evaluation:** BLEU scores (`nltk.translate.bleu_score`).

The full training pipeline lives in [`CaptureTag/Twitter_Web_App/Image_Captioning_Model.ipynb`](CaptureTag/Twitter_Web_App/Image_Captioning_Model.ipynb).

### 📥 Pre-trained weights

The trained model file (`best_model.h5`) is **not** in this repo because of its size. Download it here:

👉 **[Download best_model.h5 (Google Drive)](https://drive.google.com/file/d/12cbOOjYKALyMt2iCCwO7hBpwoKefN6gl/view?usp=drive_link)**

Place `best_model.h5` next to `app.py` in whichever app you want to run (the matching `tokenizer.pkl` is already included).

---

## 📁 Project structure

```
DeepTag/
└── CaptureTag/
    ├── Twitter_Web_App/
    │   ├── app.py                       # Flask app: feed, image upload, hashtag suggestions
    │   ├── model.py                     # ImageDescriptionGenerator (VGG16 + caption model)
    │   ├── hashtags.py                  # Keyword extraction + live sports-hashtag APIs
    │   ├── Image_Captioning_Model.ipynb # Full training notebook
    │   ├── tokenizer.pkl                # Fitted Keras tokenizer
    │   ├── requirements.txt
    │   ├── templates/upload.html
    │   └── static/                      # CSS + JS
    │
    └── Gallery_Web_App/
        ├── app.py                       # Flask app: auto-caption gallery + tag search
        ├── model.py                     # Same ImageDescriptionGenerator
        ├── metadata.py                  # Embed/read EXIF tags; search images by tag
        ├── tokenizer.pkl
        ├── requirements.txt
        ├── templates/                   # index.html, template.html
        ├── static/
        ├── images/                      # Sample gallery images
        └── test_images/                 # Sample test images
```

---

## 🚀 Getting started

### 1. Prerequisites
- Python 3.9–3.11
- ~2 GB free space (TensorFlow + VGG16 weights are downloaded on first run)

### 2. Clone the repo
```bash
git clone https://github.com/MahalakshmiPillalamarri/DeepTag.git
cd DeepTag/CaptureTag
```

### 3. Pick an app and install dependencies
```bash
cd Twitter_Web_App          # or: cd Gallery_Web_App
python -m venv venv
source venv/bin/activate     # Windows: venv\Scripts\activate
pip install -r requirements.txt
```

### 4. Download NLTK data (first run only)
```python
import nltk
nltk.download('punkt')
nltk.download('averaged_perceptron_tagger')
nltk.download('stopwords')
```

### 5. Add the model file
Download **`best_model.h5`** (link above) and drop it into the app folder.

### 6. (Optional) Configure paths & API key
By default the apps look for `best_model.h5` and `tokenizer.pkl` **next to `app.py`**, and the Gallery app reads images from its `test_images/` folder — so if you follow the steps above, no configuration is needed. To point elsewhere, set environment variables instead of editing code:

```bash
export MODEL_PATH="/path/to/best_model.h5"
export TOKENIZER_PATH="/path/to/tokenizer.pkl"
export IMAGE_DIR="/path/to/your/images"     # Gallery app only
```

The Twitter app's live sports-hashtag feature needs a [RapidAPI](https://rapidapi.com/) key:

```bash
export RAPIDAPI_KEY="your_rapidapi_key"
```

### 7. Run
```bash
python app.py
```
Then open **http://127.0.0.1:5000** in your browser.

---

## 🔌 The two apps in detail

### Twitter Web App
- `/` – renders a Twitter-style feed.
- `POST /upload` – accepts an image (`png/jpg/jpeg`), returns the model-generated caption.
- `POST /hashtags` – takes the caption + selected hashtags and returns enriched hashtags. If the text mentions a sport (cricket, football, tennis, hockey…), it fetches **live match fixtures** and formats them as hashtags via:
  - **Cricbuzz API** (cricket)
  - **LiveScore API** (other sports)

### Gallery Web App
- `/` – renders the gallery UI.
- `/images` – lists every image in the configured directory, auto-captioning each one and returning it base64-encoded with its date.
- `POST /check_and_embed_tags` – writes the given tags into an image's **EXIF `XPKeywords`** metadata (skips if tags already exist), making photos searchable by keyword.
- `metadata.py` also provides `find_images_with_tags()` to search a folder for images whose embedded tags match a query.

---

## ⚙️ Tech stack
- **Deep learning:** TensorFlow / Keras, VGG16, LSTM
- **NLP:** NLTK (tokenization, POS tagging, stopwords), BLEU scoring
- **Web:** Flask, HTML/CSS/JS
- **Imaging / metadata:** Pillow, piexif
- **Data:** Flickr30k dataset

---

## 🔒 Security note
The live sports-hashtag feature reads its RapidAPI key from the **`RAPIDAPI_KEY` environment variable** — no secrets are committed to source control. The original project shipped a hard-coded key; it has been removed here. If you reuse that old key, treat it as compromised and rotate it.

---

## 🙏 Credits
Originally developed as an image-captioning capstone project (upstream: [`samrdd/Deep-Learning`](https://github.com/samrdd/Deep-Learning)). Adapted and maintained here as **DeepTag**.
