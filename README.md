# Digital Evidence Management System

A secure web-based application designed to store, manage, and protect digital evidence while maintaining its integrity and chain of custody.

## Project Overview

The Digital Evidence Management System provides a platform for securely handling digital evidence such as images, videos, and documents. It uses encryption, hashing, and digital signatures to protect evidence and help verify that it has not been tampered with.

## Key Features

- **Secure Evidence Storage:** Upload and manage digital evidence.
- **AES-256-GCM Encryption:** Protects stored evidence using encryption.
- **SHA-256 Hashing:** Verifies the integrity of digital evidence.
- **Digital Signatures:** Supports digital signing of evidence.
- **User Authentication:** Firebase-based user authentication.
- **Chain of Custody:** Maintains records of evidence handling and activities.
- **Audit Records:** Uses HMAC-SHA-256 to help detect unauthorized changes to audit records.

## Technologies Used

| Component | Technologies |
|---|---|
| Frontend | React, Vite, Tailwind CSS |
| Backend | Python, Flask |
| Database | SQLite |
| Authentication | Firebase |
| Encryption | AES-256-GCM |
| Hashing | SHA-256 |
| Digital Signatures | ML-DSA-65 |
| Audit Integrity | HMAC-SHA-256 |

## Project Structure

```text
DigitalEvidenceSystem/
│
├── backend/
│   ├── app.py
│   ├── database.py
│   └── requirements.txt
│
├── frontend/
│   ├── src/
│   ├── public/
│   ├── package.json
│   └── index.html
│
└── README.md
```

## Installation and Setup

### 1. Clone the Repository

```bash
git clone https://github.com/prapthi-ng/digital-evidence-management-system.git
```

### 2. Navigate to the Project

```bash
cd digital-evidence-management-system/DigitalEvidenceSystem
```

### 3. Backend Setup

```bash
cd backend
python -m venv venv
```

Activate the virtual environment:

Windows:
```bash
venv\Scripts\activate
```

Install dependencies:

```bash
pip install -r requirements.txt
```

Start the backend:

```bash
python app.py
```

### 4. Frontend Setup

Open another terminal:

```bash
cd frontend
npm install
```

Configure the required Firebase environment variables in your local `.env` file.

Start the frontend:

```bash
npm run dev
```

## Future Enhancements

- Integration with additional digital forensic tools.
- Enhanced access control and backend authentication.
- Improved evidence tracking and reporting.

## Author

**Prapthi N G**

Computer Science and Engineering Student

GitHub: [prapthi-ng](https://github.com/prapthi-ng)
