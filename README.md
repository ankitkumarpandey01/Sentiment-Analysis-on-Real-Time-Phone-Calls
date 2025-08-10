# Sentiment Analysis on Real Phone Calls

## Overview
**Sentiment Analysis on Real Phone Calls** is a project designed to analyze and interpret the sentiment expressed in spoken language from phone call conversations.  
This tool helps businesses understand the emotions and sentiments of their customers by analyzing phone call data.  
Leveraging advancements in **Machine Learning (ML)** and **Natural Language Processing (NLP)**, the system provides valuable insights into customer satisfaction, market trends, and more.

---

## Features
- **Speech Recognition**: Converts spoken language from phone calls into text.
- **Text Preprocessing**: Cleans and prepares transcribed text for sentiment analysis.
- **Sentiment Analysis**: Uses lexicon-based methods to identify emotions and sentiments.
- **Visualization**: Generates visual representations of sentiment analysis results, including emotion distribution, polarity, and subjectivity.
- **User Interface**: Provides a user-friendly interface for uploading recordings or using the microphone for real-time analysis.

---

## Requirements
- **Python 3**: Ensure Python 3 is installed on your system.
- **Libraries**:
  - `tkinter` – For creating the graphical user interface.
  - `speech_recognition` – For converting speech to text.
  - `pyaudio` – For capturing audio data from the microphone.
  - `matplotlib` – For visualizing sentiment analysis results.
  - `numpy` *(optional but recommended)*.

---

## Installation

### Step 1: Clone the Repository
```bash
git clone https://github.com/ankitkumarpandey01/Sentiment-Analysis-on-Real-Time-Phone-Calls

### Step 2: Install Required Libraries
```bash
pip install tkinter speech_recognition pyaudio matplotlib numpy

### Step 3: Usage
```bash
python main.py
Upload Recording: Click on the "Upload Recording" button and select a .wav file. The transcribed text and sentiment results will be displayed in the interface.
Real-Time Analysis: Click on the "Listen" button to record from your microphone and analyze the sentiment instantly.


