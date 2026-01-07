# Phishing Website Checker

A web-based security application built during **GDG TechSprint Hackathon** to detect phishing and malicious websites using **Google Safe Browsing API**.

## 🚨 Problem Statement
Phishing websites are one of the most common cybersecurity threats, often tricking users into sharing sensitive information such as passwords and banking details. Many users are unable to verify whether a website is safe before visiting it.

## 💡 Solution
Phishing Website Checker allows users to enter a website URL and instantly checks whether it is **SAFE** or **UNSAFE** using Google Safe Browsing threat intelligence.

## 🛠️ Tech Stack
**Google Technologies**
- Google Safe Browsing API
- Firebase Hosting

**Other Technologies**
- HTML, CSS, JavaScript
- Node.js
- Express.js

## 🚀 Live Demo (MVP)
https://zinc-iterator-433013-q1.web.app

## 🧪 How It Works
1. User enters a website URL
2. Backend checks the URL using Google Safe Browsing API
3. Application displays SAFE or UNSAFE result

## ⚠️ Demo Note
This is a hackathon demo.  
The frontend is deployed using Firebase Hosting.  
The backend runs locally and uses Google Safe Browsing API.  
Full functionality is demonstrated during the live demo.

## ▶️ Run Backend Locally
```bash
npm install
node server.js
