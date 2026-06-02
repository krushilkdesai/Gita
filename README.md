# 🕉️ Bhagavad Gita AI

Bhagavad Gita AI is a premium, web-based search and question-answering tool that extracts eternal spiritual wisdom from the Bhagavad Gita. Powered by a Flask backend and styled with a custom-designed, spiritual-themed frontend, the application uses TF-IDF (Term Frequency-Inverse Document Frequency) vectorization and Cosine Similarity to map user questions to the most relevant verses and English meanings from the Gita.

🔗 **Live Deployment**: [gita-nlp.vercel.app](https://gita-nlp.vercel.app/)

---

## ✨ Features

* **Premium Visual Design**: A dark-themed, glassmorphic UI featuring a custom saffron-and-gold color palette, smooth gradients, and immersive micro-animations.
* **Ambient Atmosphere**: A subtle, dynamically animated starry background and glowing Lotus Mandala header.
* **Semantic Search Engine**: Leverages TF-IDF vectorization and Cosine Similarity to retrieve the top 3 most relevant verses matching the context of your query.
* **Interactive Quick Queries**: Pre-loaded question chips (e.g., *"Who is Krishna?"*, *"What is Karma?"*) for instant feedback.
* **Dharmachakra Loader**: An animated Wheel of Dharma (Dharmachakra) SVG spinner shown during query processing.
* **Relevance Meters**: Percentage-based match confidence indicators that dynamically animate when the results load.
* **Responsive Layout**: Seamlessly adapted for mobile devices, tablets, and desktop displays.

---

## 📁 Project Structure

```text
Gita/
├── app.py                   # Flask server containing search API and routing
├── df.pkl                   # Pickled pandas DataFrame containing chapters, verses, and meanings
├── tfidf.pkl                # Pickled scikit-learn TF-IDF vectorizer
├── tfidf_matrix.pkl         # Pickled pre-computed TF-IDF matrix for all verses
├── templates/
│   └── index.html           # Embedded HTML/CSS/JS frontend application page
├── .gitignore               # Ignored local environments and cache files
└── README.md                # Project documentation (this file)
```

---

## 🛠️ Prerequisites & Installation

### 1. Requirements
Ensure you have **Python 3.8+** installed on your system.

### 2. Environment Setup
It is recommended to use a virtual environment (`venv`) to keep dependencies isolated:

```bash
# Create virtual environment
python3 -m venv venv

# Activate virtual environment
# On macOS / Linux:
source venv/bin/activate
# On Windows:
# venv\Scripts\activate
```

### 3. Install Dependencies
Install the required packages using `pip`:

```bash
pip install flask pandas scikit-learn
```

---

## 🚀 Running the Application

1. **Start the Flask Server**:
   Run the following command from the root of the project:
   ```bash
   python app.py
   ```
   By default, the server runs on `http://127.0.0.1:5001` with debug mode enabled.

2. **Access the Web Interface**:
   Open your preferred web browser and navigate to:
   ```text
   http://127.0.0.1:5001/
   ```

---

## 🔌 API Documentation

The application exposes a simple REST endpoint to query teachings programmatically.

### Ask the Gita
* **Endpoint**: `/ask`
* **Method**: `GET`
* **Query Parameters**:
  * `question` (string, required): The spiritual or general question to query.
* **Response Format**: `JSON`

#### Example Request
```http
GET http://127.0.0.1:5001/ask?question=How+to+find+peace
```

#### Example Response
```json
{
  "answers": [
    {
      "Chapter": 2,
      "Verse": 66,
      "Meaning": "He who is not disciplined has no understanding, nor has he power of concentration; and for him who has no concentration there is no peace, and for the peaceless how can there be happiness?",
      "Score": 0.4132
    },
    ...
  ]
}
```

---

## 🎨 Design System

The frontend application uses a bespoke vanilla CSS design system located within `templates/index.html` featuring:
- **Typography**: Google Fonts [Cinzel](https://fonts.google.com/specimen/Cinzel) for classic, spiritual serif headers and [Inter](https://fonts.google.com/specimen/Inter) for clean, highly readable modern body text.
- **Glassmorphism**: Cards styled using translucent backdrops (`backdrop-filter: blur(15px)`) combined with dark-purple card overlays and high-contrast gold/saffron accents.
- **Micro-interactions**: Linear-gradient borders that illuminate and transform on card hover/focus-within states.
