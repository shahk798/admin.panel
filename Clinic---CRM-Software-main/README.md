# Clinic CRM Software - Complete Suite

A comprehensive Clinic Management System with Admin Panel and WhatsApp Bot integration.

## 📁 Project Structure

This repository contains three main components:

### 1. **admin-panel/**
Admin dashboard for managing clinics, patients, and analytics across all registered clinics.

**Features:**
- 🔐 Secure admin authentication
- 📊 Real-time analytics and statistics
- 🏥 Multi-clinic management
- 👥 Patient records across all clinics
- 💰 Revenue tracking

**Tech Stack:** Node.js, Express.js, MongoDB, Vanilla JavaScript

**Deployment:** Vercel
- Live URL: [Admin Panel](https://admin-panel-lovat-one.vercel.app)

---

### 2. **Clinics-CRM/**
Main CRM system for individual clinic management with patient scheduling and records.

**Features:**
- 📅 Appointment scheduling
- 👤 Patient management
- 🔒 Clinic-specific authentication
- 📱 Responsive design
- 📊 Dashboard analytics

**Tech Stack:** Node.js, Express.js, MongoDB, HTML/CSS/JavaScript

---

### 3. **Dental-Whatsapp-BOT/**
WhatsApp bot integration for automated appointment booking and patient communication.

**Features:**
- 💬 Automated WhatsApp responses
- 📅 Appointment booking via WhatsApp
- 🔔 Appointment reminders
- 📝 Patient inquiry handling

**Tech Stack:** Node.js, WhatsApp Business API

---

## 🚀 Getting Started

### Prerequisites
- Node.js (v14 or higher)
- MongoDB (local or Atlas)
- Git

### Installation

1. **Clone the repository:**
```bash
git clone https://github.com/DevFarhanCoder/Clinic---CRM-Software.git
cd Clinic-CRM-Software
```

2. **Set up Admin Panel:**
```bash
cd admin-panel
npm install
cp .env.example .env
# Configure your MongoDB URI in .env
npm start
```

3. **Set up Clinics CRM:**
```bash
cd ../Clinics-CRM
npm install
# Configure environment variables
npm start
```

4. **Set up WhatsApp Bot:**
```bash
cd ../Dental-Whatsapp-BOT
npm install
# Configure WhatsApp API credentials
npm start
```

---

## 📦 Environment Variables

### Admin Panel
```env
MONGODB_URI=your_mongodb_connection_string
PORT=5000
```

### Clinics CRM
```env
MONGODB_URI=your_mongodb_connection_string
PORT=3000
```

### WhatsApp Bot
```env
MONGODB_URI=your_mongodb_connection_string
WHATSAPP_API_KEY=your_api_key
```

---

## 🔐 Default Credentials

**Admin Panel:**
- Password: `Lum005`

**Note:** Change default passwords in production!

---

## 📱 Features Overview

- **Multi-tenant Architecture:** Support for multiple clinics
- **Role-based Access:** Admin, Clinic Staff, Patients
- **Real-time Updates:** Live dashboard statistics
- **WhatsApp Integration:** Automated patient communication
- **Responsive Design:** Works on all devices
- **Secure Authentication:** Password-protected access
- **Data Analytics:** Revenue and patient tracking

---

## 🛠️ Tech Stack

- **Backend:** Node.js, Express.js
- **Database:** MongoDB with Mongoose
- **Frontend:** HTML5, CSS3, Vanilla JavaScript
- **Deployment:** Vercel (Admin Panel), Render (CRM)
- **APIs:** WhatsApp Business API

---

## 📄 License

ISC

---

## 👨‍💻 Author

**Lumonex Agency**

For support or inquiries, please contact the development team.

---

## 🤝 Contributing

This is a private project. For collaboration inquiries, please contact the repository owner.

---

## 📝 Notes

- Ensure MongoDB is running before starting any service
- Update `.env` files with actual credentials
- For production deployment, enable HTTPS
- Configure CORS settings for security
- Set up proper backup strategies for MongoDB

---

**Built with ❤️ by Lumonex Agency**
