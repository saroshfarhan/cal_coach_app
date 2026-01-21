# AI Calorie Coach

AI Calorie Coach is a Flask-based web application that uses IBM Watson AI to analyze food images and provide detailed nutritional assessments. The app allows users to upload an image of food, input a query, and receive a formatted response with nutritional information, calorie estimates, and health evaluations.

## Features
- Upload food images for analysis.
- AI-powered nutritional assessment.
- Detailed breakdown of calories, nutrients, and health evaluation.
- User-friendly web interface built with Flask.

## Prerequisites
1. Python 3.11 installed on your system.
2. Virtual environment setup.
3. IBM Watson AI API credentials.

## Getting Started

### 1. Clone the Repository
```bash
# Navigate to your desired directory
cd /path/to/your/directory

# Clone the repository
git clone <repository-url>

# Navigate into the project directory
cd cal_coach_app
```

### 2. Set Up Virtual Environment
```bash
# Create a virtual environment
python3 -m venv my_env

# Activate the virtual environment
source my_env/bin/activate  # For macOS/Linux
my_env\Scripts\activate   # For Windows

# Install dependencies
pip install -r requirements.txt
```

### 3. Create the `.env` File
The application requires a `.env` file to store sensitive API credentials. Follow the steps below to create and configure the `.env` file:

1. Create a new file named `.env` in the root directory of the project.
2. Add the following environment variables to the file:

```env
# IBM Watson AI Credentials
PROJECT_URL=<Your IBM Watson AI Project URL>
API_KEY=<Your IBM Watson AI API Key>
PROJECT_ID=<Your IBM Watson AI Project ID>
```

3. Replace `<Your IBM Watson AI Project URL>`, `<Your IBM Watson AI API Key>`, and `<Your IBM Watson AI Project ID>` with your actual credentials. You can obtain these credentials by:
   - Logging into your IBM Cloud account.
   - Navigating to the Watson AI service dashboard.
   - Generating API keys and project details.

### 4. Run the Application
```bash
# Ensure the virtual environment is activated
source my_env/bin/activate  # For macOS/Linux

# Run the Flask app
python app.py
```

The application will be accessible at `http://127.0.0.1:5000/` in your web browser.

### 5. Using the Application
1. Open the application in your browser.
2. Upload an image of food.
3. Enter a query (optional).
4. Submit the form to receive a detailed nutritional assessment.

## Project Structure
```
cal_coach_app/
├── app.py               # Main application file
├── requirements.txt     # Python dependencies
├── my_env/              # Virtual environment directory
├── static/              # Static files (e.g., CSS)
├── templates/           # HTML templates
└── .env                 # Environment variables (not included in the repository)
```

## Notes
- Ensure that the `.env` file is not committed to version control to protect sensitive information.
- The nutritional information provided by the app is approximate and should not replace professional dietary advice.
