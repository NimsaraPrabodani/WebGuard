# PhishingDetSys
# 🛡️ WebGuard – Phishing Detection System

**WebGuard** is a web-based phishing detection system designed to identify potentially dangerous websites by analyzing URLs using rule-based detection techniques. It helps users recognize suspicious websites before sharing sensitive information such as passwords, banking details, and personal data.

The system provides a user-friendly web interface and a browser extension that allows users to scan URLs manually or check the currently visited webpage. It generates a risk score, classifies websites, and provides explanations for detected security risks.

---

## 🚀 Key Features

### 1. URL Scanning
- Enter a website URL manually for security analysis.
- Scan URLs to identify potentially dangerous websites.
- Receive detection results with a risk score and explanation.

### 2. Rule-Based Detection Engine
WebGuard analyzes URLs using multiple suspicious URL characteristics, including:

- **URL Length:** Identifies unusually long URLs.
- **Suspicious Characters:** Detects unusual or potentially misleading characters.
- **Suspicious Domain Patterns:** Identifies potentially misleading domain structures.
- **Suspicious Keywords:** Detects suspicious words commonly associated with malicious websites.
- **HTTPS Availability:** Checks whether the website uses HTTPS.
- **IP-Based URLs:** Identifies URLs that use IP addresses instead of domain names.

### 3. Website Classification

WebGuard classifies scanned websites into three categories:

| Classification | Description |
|---|---|
| 🟢 Safe | No significant suspicious indicators detected. |
| 🟡 Suspicious | Some potentially risky characteristics identified. |
| 🔴 Dangerous | Multiple or significant suspicious indicators detected. |

### 4. Risk Score Generation
- Generates a risk score based on detected URL characteristics.
- Provides an understandable classification.
- Displays reasons behind the detection result.

### 5. Browser Extension
- Scans the currently visited webpage.
- Sends the active URL to the backend for analysis.
- Displays security results and warnings.
- Helps users identify potentially dangerous websites while browsing.

### 6. Scan History
- Stores previously scanned URLs and their detection results.
- Allows users to review previous scanning activities.
- Reuses previously stored detection results when the same URL is scanned again.

### 7. Admin Dashboard
- Provides an administrative interface.
- Displays total scanned URLs.
- Shows Safe, Suspicious, and Dangerous URL statistics.
- Presents scanning statistics using graphical visualizations.
- Supports monitoring of stored scan records.

---

## 🏗️ System Architecture

WebGuard follows a modular architecture consisting of the following components:

1. **User Interface:** Allows users to enter URLs and view detection results.
2. **Browser Extension:** Captures the currently visited webpage URL and requests security analysis.
3. **Backend Server:** Receives URL scanning requests and processes them.
4. **Detection Engine:** Extracts URL characteristics and applies detection rules.
5. **Database:** Stores scanned URLs, risk scores, classifications, and detection explanations.
6. **Admin Dashboard:** Displays scanning statistics and system information.

### System Workflow

```text
       User / Browser Extension
                  |
                  v
             URL Input
                  |
                  v
          Python Flask Backend
                  |
                  v
        Check Previous Scan Result
                  |
          +-------+-------+
          |               |
       Exists          Not Exists
          |               |
          v               v
     Retrieve       URL Feature
     Stored Result   Extraction
          |               |
          |               v
          |        Rule-Based Analysis
          |               |
          |               v
          |        Risk Score Calculation
          |               |
          |               v
          |        Website Classification
          |               |
          |               v
          |         Save Scan Result
          |               |
          +-------+-------+
                  |
                  v
          Display Scan Result
                  |
                  v
           User / Dashboard
```

---

## 🛠️ Technologies Used

| Component | Technology |
|---|---|
| Frontend | HTML, CSS, JavaScript |
| Backend | Python, Flask |
| Database | MongoDB |
| Detection Method | Rule-Based URL Analysis |
| Browser Extension | JavaScript, Chrome Extension APIs |
| Development Environment | Visual Studio Code |
| UI/UX Design | Figma |
| Version Control | Git and GitHub |
| Deployment | Vercel |

---

## 📂 Project Repository

**GitHub Repository:**  
https://github.com/NimsaraPrabodani/WebGuard

---

## ⚙️ Installation and Setup

Follow these steps to run the project locally.

### Prerequisites

Make sure you have installed:

- Python
- Node.js (if required by the frontend setup)
- MongoDB
- Visual Studio Code
- Google Chrome
- Git

### 1. Clone the Repository

```bash
git clone https://github.com/NimsaraPrabodani/WebGuard.git
```

### 2. Navigate to the Project

```bash
cd WebGuard
```

### 3. Set Up the Backend

Navigate to the backend directory:

```bash
cd backend
```

Create a virtual environment:

```bash
python -m venv venv
```

Activate the virtual environment.

**Windows:**
```bash
venv\Scripts\activate
```

**macOS / Linux:**
```bash
source venv/bin/activate
```

Install the required dependencies:

```bash
pip install -r requirements.txt
```

Configure the required environment variables, including the MongoDB connection string.

Start the Flask application using the project's configured entry point.

### 4. Configure the Frontend

Open the frontend files and configure the backend API URL according to your local environment.

Start the frontend using the development setup configured for the project.

### 5. Configure the Browser Extension

1. Open Google Chrome.
2. Navigate to `chrome://extensions/`.
3. Enable **Developer mode**.
4. Select **Load unpacked**.
5. Select the browser extension directory.
6. Open a website and use the extension to scan the current webpage.

---

## 🌐 Deployment

The WebGuard backend is deployed using Vercel.

**Backend Deployment URL:**

https://webguard-frontend-lyart.vercel.app/

The backend provides the URL scanning API and processes requests from the web interface and browser extension.

---

## 🔐 Security Classification Example

WebGuard generates a detection result based on the characteristics of the submitted URL.

| URL Characteristic | Analysis |
|---|---|
| Unusually long URL | Suspicious indicator |
| Suspicious keywords | Suspicious indicator |
| Unusual characters | Suspicious indicator |
| Misleading domain structure | Suspicious indicator |
| IP address instead of domain | Suspicious indicator |
| HTTPS unavailable | Additional risk indicator |

*Note: The final classification depends on the combined detection rules and calculated risk score.*

---

## 🔮 Future Enhancements

Potential improvements include:

- Machine learning-based phishing prediction.
- QR code phishing detection.
- Email phishing analysis.
- Mobile application development.
- Advanced threat intelligence integration.
- Screenshot-based website analysis.
- Improved detection accuracy through additional rules.

---

## 👥 Project Team

**Group 05 – ICT 222-2**

| Team Member | Contribution |
|---|---|
| K. A. N. P. Perera | Documentation |
| A. W. D. H. T. Jayawickrama | Frontend Development |
| S. H. Thebuwana | Backend and Database Development |
| L. V. C. S. U. Kumari | UI/UX Designing |
| S. A. N. Rathnasinghe | Browser Extension Development |

**Project Supervisor:** Mr. V. Dishankan

**Department:** Department of Information and Communication Technology  
**Faculty:** Faculty of Technological Studies  
**University:** Uva Wellassa University

---

## 🎓 Academic Project

This project was developed as part of the ICT 222-2 academic group project at Uva Wellassa University.

**Project Name:** WebGuard – Phishing Detection System  
**Group Number:** 05  
**Academic Year:** 2025/2026

---

## ⚠️ Disclaimer

WebGuard is an academic cybersecurity project developed to help users identify potentially dangerous websites. Its rule-based detection mechanism cannot guarantee the identification of every phishing website. Users should always follow safe browsing practices and avoid sharing sensitive information with untrusted websites.

---
