# PhishGuard – URL Phishing Detection System

## 1. About the Project

PhishGuard is a web-based phishing URL detection system designed to identify and detect potentially malicious websites.

Phishing is a cybercrime in which attackers create fake websites that look similar to genuine websites to steal sensitive information such as usernames, passwords, banking details and personal information.

PhishGuard analyzes submitted URLs and determines whether a website is **Legitimate or Phishing**.

The main purpose of this project is to help users identify suspicious websites before visiting them and reduce the risk of online fraud.

## 2. Objectives

- Detect phishing and malicious URLs.
- Protect users from fake websites.
- Analyze URL characteristics to identify suspicious links.
- Provide quick URL scanning.
- Display detection results through a user-friendly dashboard.
- Increase awareness about phishing attacks.

## 3. Key Features

### URL Detection
- Accepts website URLs from users.
- Analyzes URL structure and characteristics.
- Detects suspicious and potentially malicious URLs.
- Classifies URLs as phishing or legitimate.

### Dashboard
- Displays URL scanning results.
- Shows phishing and legitimate URL statistics.
- Provides a visual representation of detection results.
- Displays analysis information.

### Security Analysis
- Identifies suspicious URL patterns.
- Examines domain and URL characteristics.
- Helps users recognize potentially dangerous websites.

### User Interface
- Simple and user-friendly interface.
- Easy URL submission.
- Displays detection results clearly.
- Provides a convenient scanning experience.

## 4. Technologies Used

| Technology | Purpose |
|---|---|
| Python | Backend programming |
| Flask | Backend web framework |
| React.js | Frontend development |
| TypeScript | Frontend programming |
| JavaScript | Application functionality |
| HTML5 | Webpage structure |
| CSS3 | Website styling |
| Machine Learning | URL classification |
| Node.js | Frontend development server |
| REST API | Communication between frontend and backend |

## 5. System Architecture

PhishGuard follows a frontend-backend architecture.

1. **Frontend:** React and TypeScript provide the user interface.
2. **Backend:** Python handles URL processing and detection.
3. **Detection Engine:** Analyzes URL features and classifies suspicious URLs.
4. **REST API:** Transfers URL data and detection results between frontend and backend.

## 6. Working of the Project

1. The user opens the PhishGuard application.
2. The user enters a website URL.
3. The frontend sends the URL to the backend using a REST API.
4. The backend processes the submitted URL.
5. The detection engine analyzes its characteristics.
6. The system predicts whether the URL is phishing or legitimate.
7. The result is returned to the frontend.
8. The dashboard displays the detection result.

## 7. Installation and Setup

### Prerequisites

- Python 3.x
- Node.js and npm
- Visual Studio Code
- Modern web browser

### Step 1: Clone the Repository

```bash
git clone <repository-url>
cd PhishGuard
```

### Step 2: Install Frontend Dependencies

```bash
npm install
```

### Step 3: Create Python Virtual Environment

```bash
python -m venv venv
```

Activate the virtual environment:

**Windows:**

```bash
venv\Scripts\activate
```

### Step 4: Install Python Dependencies

```bash
pip install -r requirements.txt
```

### Step 5: Run the Project

```bash
npm run dev
```

### Step 6: Open in Browser

Open the local URL displayed in the terminal, generally:

```text
http://localhost:3000
```

*The actual port and startup commands depend on the project configuration.*

## 8. Advantages

- Helps identify phishing websites.
- Reduces the risk of online scams.
- Provides quick URL analysis.
- Easy-to-use interface.
- Combines frontend and backend technologies.
- Helps improve cybersecurity awareness.

## 9. Future Scope

- Browser extension integration.
- Real-time threat intelligence integration.
- QR code phishing detection.
- Email phishing detection.
- Advanced machine learning models.
- Automatic suspicious website reporting.
- Mobile application integration.

## 10. Limitations

- Newly created phishing websites may not always be detected.
- Detection accuracy depends on the analysis method and training data.
- Some legitimate URLs may be incorrectly classified.
- A detection result cannot guarantee that a website is completely safe.

## 11. Disclaimer

PhishGuard is developed for educational and cybersecurity awareness purposes. Users should avoid entering sensitive information on suspicious websites, even if a URL is classified as legitimate.

## 12. Author

**Project Name:** PhishGuard  
**Project Type:** URL Phishing Detection System  
**Domain:** Cybersecurity  
**Frontend:** React + TypeScript  
**Backend:** Python + Flask
