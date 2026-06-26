# 🧠 Brain Tumor Detection Web Application using Flask

## Overview

This project is a Flask-based web application that uses a trained Convolutional Neural Network (CNN) model to detect brain tumors from MRI images. Users can upload an MRI scan through a simple web interface and receive an AI-generated prediction indicating whether a brain tumor is present.

---

## Project Objective

The objective of this project is to deploy a trained Deep Learning model as a web application, allowing users to perform brain tumor detection through an easy-to-use graphical interface.

---

## Features

* Upload MRI brain images
* AI-powered tumor detection
* Displays prediction result
* Shows prediction confidence
* Responsive web interface
* Built using Flask and TensorFlow

---

## Technologies Used

* Python
* Flask
* TensorFlow / Keras
* NumPy
* Pillow
* HTML5
* CSS3

---

## Project Structure

```text
Brain-Tumor-Detection-Flask/
│
├── app.py
├── brain_tumor_model.keras
├── requirements.txt
├── README.md
├── LICENSE
│
├── templates/
│   ├── index.html
│   └── result.html
│
├── static/
│   ├── style.css
│   └── uploads/
│
└── screenshots/
```

---

## Installation

Create and activate a virtual environment:

```bash
python -m venv venv
```

Windows:

```bash
venv\Scripts\activate
```

Install dependencies:

```bash
pip install -r requirements.txt
```

---

## Run the Application

```bash
python app.py
```

Open your browser and visit:

```text
http://127.0.0.1:5000
```

---

## Workflow

1. Open the web application.
2. Upload an MRI image.
3. Click **Predict with AI**.
4. The CNN model processes the image.
5. The application displays:

   * Tumor / No Tumor
   * Prediction confidence

---

## Future Improvements

* Deploy to Render or Railway
* Add drag-and-drop upload
* Improve model accuracy using Transfer Learning
* Add patient report generation
* Add prediction history

---

## Author
RS DEEPTHI

B.Tech – Computer Science and Engineering 

Presidency University

---

## License

MIT License

