# Muse Ticket Buddy

An intelligent multilingual museum ticket booking assistant powered by AI. This application combines a modern React frontend with a Python Flask backend to provide an interactive chatbot experience for booking museum tickets.

## 🎯 Features

- **AI-Powered Chatbot**: Uses Google's Gemini AI for natural language understanding
- **Multilingual Support**: Communicate in multiple languages
- **Smart Ticket Booking**: Book gate entry or show tickets with ease
- **User Authentication**: Secure login and signup system
- **MongoDB Integration**: Persistent storage for users and bookings
- **Modern UI**: Built with React, TypeScript, and Tailwind CSS
- **Email Notifications**: Automated booking confirmations

## 🛠️ Technologies Used

### Frontend
- React + TypeScript
- Vite
- Tailwind CSS
- shadcn-ui components
- Three.js for 3D effects

### Backend
- Python Flask
- LangChain
- Google Gemini AI (gemini-1.5-flash)
- MongoDB
- Email integration

## 📋 Prerequisites

- Node.js & npm (v16+)
- Python 3.8+
- MongoDB
- Google AI API key

## 🚀 Getting Started

### 1. Clone the repository

```sh
git clone <YOUR_GIT_URL>
cd muse-ticket-buddy
```

### 2. Setup Environment Variables

Create a `.env` file in the root directory (see `.env.example` for reference):

```env
GOOGLE_API_KEY=your_google_api_key_here
MONGO_URI=mongodb://localhost:27017
SENDER_MAIL=your_email@example.com
SENDER_PASSWORD=your_email_app_password
SECRET_KEY=your_secure_secret_key_here
```

### 3. Install Frontend Dependencies

```sh
npm install
```

### 4. Install Backend Dependencies

```sh
pip install -r requirements.txt
```

### 5. Start MongoDB

Make sure MongoDB is running on your system:

```sh
# On Windows with MongoDB installed
net start MongoDB

# On macOS/Linux
mongod
```

### 6. Run the Application

**Backend (Flask):**
```sh
python app.py
```

**Frontend (React):**
```sh
npm run dev
```

The frontend will be available at `http://localhost:5173` and the backend at `http://localhost:5000`.

## 📁 Project Structure

```
muse-ticket-buddy/
├── src/                    # React frontend source
│   ├── components/         # Reusable UI components
│   ├── pages/             # Page components
│   └── lib/               # Utilities
├── templates/             # HTML templates
├── public/               # Static assets
├── backendpy/            # Python backend modules
├── app.py               # Flask application
└── .env                 # Environment variables (not in git)
```

## 🔒 Security Notes

- Never commit `.env` file to version control
- Use strong secret keys in production
- Keep your API keys confidential
- Use environment variables for all sensitive data

## 📝 License

This project is open source and available under the MIT License.

## 🤝 Contributing

Contributions, issues, and feature requests are welcome! Feel free to check the issues page.
