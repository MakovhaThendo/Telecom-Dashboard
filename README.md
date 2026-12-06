# Telecom Network Performance Analytics Dashboard

A full-stack analytics platform that helps telecom operators monitor network performance, analyse KPIs and generate reports from real-world network datasets.

## Key Features
- **CSV Uploads:** Import and validate telecom network datasets.
- **KPI Monitoring:** Analyse latency, throughput and signal strength.
- **Interactive Visualisation:** Explore network performance using charts.
- **Regional Analysis:** Compare performance across regions and base stations.
- **Advanced Filtering:** Filter records by region and date range.
- **PDF Reporting:** Generate downloadable performance reports.

## Technology Stack

**Frontend:** React, JavaScript, Vite, Chart.js  
**Backend:** Node.js, Express.js, REST APIs  
**Database:** MongoDB Atlas, Mongoose  
**Data Processing:** CSV Parser, Multer, Axios  
**Reporting:** jsPDF, html2canvas  
**Deployment:** Render, Firebase Hosting

## Architecture

React frontend communicates with an Express REST API, which processes network datasets and retrieves stored records from MongoDB Atlas. Chart.js supports data visualisation, while PDF tools enable report generation.

## Getting Started

**Prerequisites:** Node.js, npm and MongoDB.

```bash
git clone https://github.com/MakovhaThendo/Telecom-Dashboard.git
cd Telecom-Dashboard
```

Install dependencies in both the `backend` and `frontend` directories using `npm install`. Configure the backend `.env` file with your MongoDB connection string, then run the backend and frontend development servers using their respective `npm run dev` commands.

## Deployment

Backend: Render  
Frontend: Firebase Hosting  
Database: MongoDB Atlas

## Developer

**Makovha Thendo Leon**  
Computer Science & Information Systems | University of the Witwatersrand

[GitHub Repository](https://github.com/MakovhaThendo/Telecom-Dashboard)
