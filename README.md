# 🏠 Pro-Rental – Property Rental Platform

A full-stack property rental web application inspired by Airbnb, built using the MERN ecosystem. The platform enables users to browse, create, edit, and manage rental property listings with secure authentication, image uploads, interactive maps, and review functionality.

## 🚀 Live Demo

🔗 https://your-render-link.onrender.com

## 📂 GitHub Repository

🔗 https://github.com/anjaliitgit/Rental-App

---

## ✨ Features

- 🔐 Secure user authentication using Passport.js
- 🏡 Create, edit, and delete property listings
- 📸 Image upload and cloud storage using Cloudinary
- ⭐ Add and manage reviews for listings
- 📍 Interactive location mapping using Mapbox
- 🗄️ MongoDB Atlas cloud database integration
- 🔒 Authorization to ensure only owners can edit or delete listings
- 💬 Flash messages for user feedback
- 📱 Responsive user interface using Bootstrap
- ☁️ Production deployment on Render

---

## 🛠️ Tech Stack

### Frontend
- HTML
- CSS
- Bootstrap
- EJS

### Backend
- Node.js
- Express.js

### Database
- MongoDB Atlas
- Mongoose

### Authentication
- Passport.js
- Passport Local
- Express Session

### Cloud & APIs
- Cloudinary
- Multer
- Mapbox Geocoding API

### Deployment
- Render
- GitHub

---

## 📁 Project Structure

```
Rental-App
│
├── controllers/
├── models/
├── routes/
├── views/
├── public/
├── utils/
├── init/
├── app.js
├── cloudConfig.js
├── middleware.js
├── schema.js
├── package.json
└── README.md
```

---

## ⚙️ Installation

### Clone the repository

```bash
git clone https://github.com/anjaliitgit/Rental-App.git
```

Move into the project

```bash
cd Rental-App
```

Install dependencies

```bash
npm install
```

Create a `.env` file in the project root and add the following variables:

```env
ATLASDB_URL=your_mongodb_connection_string

SECRET=your_session_secret

CLOUD_NAME=your_cloudinary_cloud_name
CLOUD_API_KEY=your_cloudinary_api_key
CLOUD_API_SECRET=your_cloudinary_api_secret

MAP_TOKEN=your_mapbox_access_token
```

Run the application

```bash
npm start
```

or

```bash
npm run dev
```

Open in your browser

```
http://localhost:8080
```

---

## 🔑 Environment Variables

| Variable | Description |
|----------|-------------|
| ATLASDB_URL | MongoDB Atlas Connection String |
| SECRET | Express Session Secret |
| CLOUD_NAME | Cloudinary Cloud Name |
| CLOUD_API_KEY | Cloudinary API Key |
| CLOUD_API_SECRET | Cloudinary API Secret |
| MAP_TOKEN | Mapbox Access Token |

---

## 📸 Screenshots

Add screenshots of:

- Home Page
- Listing Details
- Add Listing
- Login Page
- Signup Page

---

## 📌 Future Improvements

- Search and filtering
- Wishlist functionality
- Booking system
- Payment gateway integration
- User profile management
- Admin dashboard

---

## 👩‍💻 Author

**Anjali Yadav**


## 📄 License

This project is licensed under the MIT License.
