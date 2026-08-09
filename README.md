# 💬 WhatsApp Chat Analysis

An interactive data analytics project that analyzes exported WhatsApp conversations and provides meaningful insights through **statistics, data visualization, activity analysis, word analysis, emoji analysis, and link analysis**.

The project demonstrates an end-to-end workflow using **Python, Data Analysis, Natural Language Processing, Data Visualization, and Streamlit** to transform raw WhatsApp chat data into an interactive analytics dashboard.

> **Disclaimer:** This project is developed for educational and learning purposes. Users should avoid uploading sensitive, private, or confidential conversations to a publicly deployed application.

---

## 📌 Project Overview

WhatsApp conversations contain valuable information about communication patterns, user activity, frequently used words, emojis, and conversation trends.

This project analyzes exported WhatsApp `.txt` chat files and converts raw conversation data into meaningful visual insights.

The application provides an interactive dashboard where users can explore:

- Overall conversation statistics
- Individual user activity
- Daily and monthly message trends
- Most active hours and days
- Frequently used words
- Word Cloud
- Emoji usage
- Shared links
- Conversation activity patterns

The application is built using **Streamlit** and deployed online for easy access.

---

## 🎯 Objectives

The main objectives of this project are to:

- Process exported WhatsApp chat data
- Clean and preprocess raw chat messages
- Extract useful information from conversations
- Analyze user participation
- Identify conversation activity patterns
- Analyze frequently used words
- Analyze emoji usage
- Extract shared URLs
- Visualize conversation statistics
- Build an interactive analytics dashboard
- Deploy the application online

---

## 📂 Dataset

The application works with **WhatsApp exported chat files in `.txt` format**.

Users can export a WhatsApp conversation and upload the resulting text file to the application.

### Input Format

`WhatsApp Chat Export (.txt)`

The application processes information such as:

- Date
- Time
- User
- Message
- Media messages
- URLs
- Words
- Emojis

The application is designed to work with commonly exported WhatsApp chat formats.

---

## 🛠️ Technologies Used

| Technology | Purpose |
|------------|---------|
| **Python** | Core programming language |
| **Pandas** | Data manipulation and analysis |
| **NumPy** | Numerical computation |
| **Matplotlib** | Data visualization |
| **Seaborn** | Statistical visualization |
| **Streamlit** | Interactive web application |
| **WordCloud** | Word frequency visualization |
| **Regular Expressions** | Chat message parsing |
| **URLExtract** | URL extraction and analysis |
| **Git** | Version control |
| **GitHub** | Source code management |
| **Streamlit Community Cloud** | Application deployment |

---

## 📊 Data Analysis

The project performs several types of analysis on the uploaded WhatsApp conversation.

### 📌 Overall Statistics

The dashboard provides:

- Total messages
- Total words
- Total media messages
- Total links
- Number of participants

### 👥 User Analysis

The application analyzes individual participant activity:

- Most active users
- User-wise message count
- Message contribution
- Individual participation
- User activity comparison

### 📅 Timeline Analysis

Conversation activity is analyzed over time:

- Daily message activity
- Monthly message activity
- Conversation trends
- Message frequency
- High-activity periods

### ⏰ Activity Analysis

The application identifies when conversations are most active:

- Most active hours
- Most active days
- Weekly activity
- Monthly activity
- Hourly message distribution

### ☁️ Word Analysis

Frequently used words are analyzed to understand common vocabulary and conversation patterns.

The application also generates a **Word Cloud** to visually represent word frequency.

### 😀 Emoji Analysis

The application analyzes emoji usage, including:

- Most frequently used emojis
- Emoji frequency
- Popular emojis
- User-wise emoji usage

### 🔗 Link Analysis

URLs shared in the conversation are extracted and analyzed.

The analysis includes:

- Total links
- Shared URLs
- Link frequency
- User-wise link sharing

---

## 🤖 Natural Language Processing

The project uses basic Natural Language Processing techniques for text analysis.

These include:

- Text preprocessing
- Stop-word removal
- Word frequency analysis
- Word Cloud generation
- Emoji extraction
- Message content analysis

---

## 📈 Visualizations

The application provides different visualizations to make the analysis easier to understand.

### Visualization Types

- 📊 Bar Charts
- 📈 Line Charts
- 🥧 Pie Charts
- 🔥 Activity Heatmaps
- ☁️ Word Clouds
- 📋 Statistical Summaries

These visualizations help users identify communication patterns and activity trends.

---

## 🧠 How It Works

WhatsApp Chat Export  
↓  
Upload `.txt` File  
↓  
Data Preprocessing  
↓  
Message Parsing  
↓  
Data Extraction  
↓  
Data Analysis  
↓  
NLP & Text Analysis  
↓  
Data Visualization  
↓  
Interactive Dashboard

---

## ✨ Key Features

- ✅ WhatsApp `.txt` chat file analysis
- ✅ Total message statistics
- ✅ Total word count
- ✅ Media message analysis
- ✅ Link analysis
- ✅ User-wise message analysis
- ✅ Most active user identification
- ✅ Daily activity analysis
- ✅ Monthly activity analysis
- ✅ Hourly activity analysis
- ✅ Word frequency analysis
- ✅ Word Cloud generation
- ✅ Emoji analysis
- ✅ Interactive data visualizations
- ✅ Streamlit-based dashboard
- ✅ Cloud deployment

---

## 📁 Project Structure

    Whatsapp-Chat-Analysis/
    │
    ├── app.py
    ├── helper.py
    ├── preprocessor.py
    ├── requirements.txt
    ├── Procfile
    ├── setup.sh
    ├── stop_hinglish.txt
    ├── README.md
    └── .gitignore

### File Description

| File | Description |
|------|-------------|
| `app.py` | Main Streamlit application |
| `helper.py` | Data analysis and visualization functions |
| `preprocessor.py` | WhatsApp chat preprocessing and parsing |
| `requirements.txt` | Required Python dependencies |
| `Procfile` | Deployment configuration |
| `setup.sh` | Application setup configuration |
| `stop_hinglish.txt` | Stop words used during text analysis |
| `README.md` | Project documentation |
| `.gitignore` | Files excluded from Git |

---

## ⚙️ Installation & Setup

### Step 1: Clone the Repository

    git clone https://github.com/anahita31/Whatsapp-Chat-Analysis.git

### Step 2: Navigate to the Project

    cd Whatsapp-Chat-Analysis

### Step 3: Create a Virtual Environment

    python -m venv venv

### Step 4: Activate the Virtual Environment

**Windows:**

    venv\Scripts\activate

**macOS / Linux:**

    source venv/bin/activate

### Step 5: Install Dependencies

    pip install -r requirements.txt

### Step 6: Run the Application

    streamlit run app.py

The application will be available at:

    http://localhost:8501

---

## 📱 How to Use

### Step 1

Export a WhatsApp conversation as a `.txt` file.

### Step 2

Open the **WhatsApp Chat Analysis** application.

### Step 3

Upload the exported `.txt` file.

### Step 4

Select the required user or analysis option.

### Step 5

Explore the generated statistics and visualizations.

### Step 6

Analyze messages, users, timeline, activity, words, emojis, links, and visualizations.

---

## 🚀 Deployment

The application is deployed using **Streamlit Community Cloud**.

### 🌐 Live Demo

**WhatsApp Chat Analysis:**

https://whatsapp-chat-analysis-girerj6etmfnaufhsesr8g.streamlit.app/

The live application allows users to upload a WhatsApp `.txt` file and explore the generated analytics dashboard.

---

## 🔗 GitHub Repository

👉 **[Whatsapp-Chat-Analysis](https://github.com/anahita31/Whatsapp-Chat-Analysis)**

---

## 🔐 Privacy & Security

WhatsApp conversations may contain personal and sensitive information.

Please follow these precautions:

- Do not upload private conversations containing sensitive information.
- Avoid uploading confidential conversations.
- Use sample or test chat files whenever possible.
- Do not publicly share exported WhatsApp chat files.
- Review the privacy implications before using a publicly deployed application.

> This project is intended primarily for **educational and demonstration purposes**.

---

## 🎓 Learning Outcomes

This project provided practical experience with:

### Data Analysis

- Data cleaning
- Data preprocessing
- Data transformation
- Statistical analysis
- Exploratory Data Analysis

### Data Visualization

- Bar charts
- Line charts
- Pie charts
- Heatmaps
- Word Clouds

### Natural Language Processing

- Text preprocessing
- Stop-word removal
- Word frequency analysis
- Emoji analysis
- Text extraction

### Python Development

- Pandas
- NumPy
- Regular Expressions
- Modular Python programming
- File processing

### Web Development

- Streamlit
- Interactive dashboards
- File upload handling
- Data visualization in web applications

### Deployment

- Git
- GitHub
- Streamlit Community Cloud
- Cloud application deployment

---

## 🔮 Future Improvements

Some possible improvements for this project include:

- 🤖 AI-powered conversation summaries
- ❤️ Sentiment analysis
- 😊 Emotion detection
- 🧠 Advanced Natural Language Processing
- 📌 Topic detection
- 🔍 Advanced keyword extraction
- 📊 User interaction network analysis
- 📄 Downloadable PDF reports
- 📥 Exportable analytics
- 📱 Improved mobile responsiveness
- 🔐 Private deployment options

---

## 💼 Project Context

This project was developed as a **personal Data Analytics and Python project** to explore how raw conversational data can be transformed into meaningful insights using programming, data analysis, visualization, and Natural Language Processing techniques.

The project demonstrates the complete workflow:

Local Development  
↓  
Python Data Analysis  
↓  
Data Visualization  
↓  
Streamlit Application  
↓  
Git & GitHub  
↓  
Cloud Deployment  
↓  
Live Web Application

---

## 👨‍💻 Author

### Anahita Singh

**B.Tech Computer Science & Engineering Student**

Interested in:

- Machine Learning
- Artificial Intelligence
- Data Analytics
- Web Development
- Software Development
- Python

### 🔗 GitHub

https://github.com/anahita31

---

## ⭐ Support

If you found this project useful or interesting, consider giving the repository a ⭐ on GitHub.

Your feedback and suggestions are always welcome.

---

## 🙏 Thank You

Thank you for taking the time to explore this project!

I hope you find the **WhatsApp Chat Analysis** application useful and interesting. 😊

**Happy Analyzing! 📊💬**
