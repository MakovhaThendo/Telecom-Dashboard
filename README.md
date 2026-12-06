# Telecom Network Performance Analytics Dashboard

A full-stack web application for importing, analysing and visualising telecom network performance data. The platform enables users to monitor key performance indicators (KPIs), explore regional performance trends, filter network records and generate downloadable PDF reports.

## Overview

The Telecom Network Performance Analytics Dashboard provides an interactive environment for analysing telecommunications network performance using CSV datasets.

Users can upload network data, examine performance indicators across regions and base stations, and generate reports to support performance monitoring and analysis.

## Features

- **CSV Data Import:** Upload telecom network datasets using a file selector or drag-and-drop interface.
- **Interactive Dashboard:** Visualise network performance through interactive charts.
- **KPI Monitoring:** Analyse average latency, throughput, signal strength and total records.
- **Data Filtering:** Filter network records by region and date range.
- **Regional Analysis:** Explore performance trends across different geographical regions.
- **PDF Report Generation:** Export reports containing KPI summaries, chart visualisations and network records.
- **Data Validation:** Validate uploaded CSV files and provide feedback on upload results.
- **REST API:** Communicate with the backend through dedicated API endpoints.

## Technology Stack

| Category | Technologies |
|---|---|
| Frontend | React, JavaScript, HTML, CSS |
| Build Tool | Vite |
| Backend | Node.js, Express.js |
| Database | MongoDB Atlas, Mongoose |
| Data Visualisation | Chart.js, React Chart.js |
| API Communication | Axios, REST APIs |
| Data Processing | CSV Parser, Multer |
| Report Generation | jsPDF, html2canvas |
| Deployment | Render, Firebase Hosting |

## System Architecture

The application follows a client-server architecture:

1. **Frontend:** React provides the user interface for uploading datasets, filtering information and viewing performance dashboards.
2. **Backend:** Node.js and Express handle API requests, CSV uploads and data retrieval.
3. **Database:** MongoDB stores structured telecom network performance records.
4. **Visualisation:** Chart.js transforms retrieved network information into interactive visual representations.
5. **Reporting:** jsPDF and html2canvas support downloadable PDF reports.

## Network Data Structure

The application processes CSV datasets containing the following fields:

| Field | Description |
|---|---|
| region | Geographical region |
| baseStationId | Base station identifier |
| timestamp | Date and time of measurement |
| latencyMs | Network latency in milliseconds |
| throughputMbps | Network throughput in Mbps |
| signalStrengthDbm | Signal strength in dBm |

Example CSV structure:

```csv
region,baseStationId,timestamp,latencyMs,throughputMbps,signalStrengthDbm
North,BS001,2025-01-01T10:00:00Z,45,120,-65
North,BS001,2025-01-01T10:05:00Z,52,110,-70
```

## Getting Started

### Prerequisites

- Node.js
- npm
- MongoDB database

### 1. Clone the repository

```bash
git clone https://github.com/MakovhaThendo/Telecom-Dashboard.git
cd Telecom-Dashboard
```

### 2. Configure the backend

```bash
cd backend
npm install
```

Create a `.env` file inside the backend directory:

```env
PORT=5000
MONGODB_URI=your_mongodb_connection_string
```

Start the backend:

```bash
npm run dev
```

The backend uses port 5000 by default.

### 3. Configure the frontend

Open another terminal:

```bash
cd frontend
npm install
npm run dev
```

Vite starts the frontend development server.

**Development note:** The current frontend API service is configured to use the deployed Render backend. Connecting it to a locally running backend requires changing the API base URL in `frontend/src/services/api.js`.

## API Endpoints

| Method | Endpoint | Description |
|---|---|---|
| POST | `/api/data/upload` | Upload a CSV dataset |
| GET | `/api/data` | Retrieve network records |
| GET | `/api/data/summary` | Retrieve KPI summaries |
| GET | `/api/health` | Check API status |

## Deployment

The application uses:

- **Backend:** Render
- **Frontend:** Firebase Hosting
- **Database:** MongoDB Atlas

The repository includes Render deployment configuration through `render.yaml`.

## Project Structure

```text
Telecom-Dashboard/
│
├── backend/
│   ├── src/
│   │   ├── config/
│   │   ├── controllers/
│   │   ├── middleware/
│   │   ├── models/
│   │   └── routes/
│   └── server.js
│
├── frontend/
│   └── src/
│       ├── pages/
│       ├── services/
│       └── components/
│
├── .github/
├── render.yaml
└── README.md
```

## Author

**Makovha Thendo Leon**

Computer Science and Information Systems  
University of the Witwatersrand

[GitHub Profile](https://github.com/MakovhaThendo)
