# CMSC 4223/5223 – Cyber Infrastructure and Cloud Computing  
## Project 3 – Serverless Participation Verification App  

### 👥 Group 13
- **Anand Kumar Gedala** – agedala@uco.edu  
- **Ramya Sree Salividi** – rsalividi@uco.edu  

---
## 📖 Introduction
A simple **AWS serverless application** to verify event participation by matching names and faces using AWS services.  
Built with **AWS CDK (Java)** and deployed via **CI/CD (GitHub Actions + AWS Amplify)**.

## 📖 Overview
Users submit their **name, email, date, and a face image** via a web form. The app:
- 📄 Extracts names from `proj3/names.jpg` (S3) using Textract.  
- 🖼️ Matches faces against `proj3/faces.jpg` (S3) using Rekognition.  
- 🗄️ Stores results in DynamoDB (`proj3-participation`).  
- 🌐 Exposes an API (`/process-image`) via API Gateway.  
- 🎨 Hosts the frontend on Amplify.  

## ✨ Features
- **Frontend**: HTML form for submissions (Amplify hosted).  
- **Backend**: Lambda function (`Proj3ParticipationFunction`) in Java 21.  
- **API**: `POST /process-image` with CORS support.  
- **Storage**: S3 (`group13awsbucket`), DynamoDB.  
- **CI/CD**: GitHub Actions + AWS CDK.  

## 🚀 Setup
### 1. Clone Repository
```bash
git clone https://github.com/Anand0213/ServerlessParticipationVerificationSystem.git
cd ServerlessParticipationVerificationSystem
