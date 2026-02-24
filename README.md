# 🍽️ Recipe Discovery Platform

A **modern, discovery‑focused recipe web application** built as part of a technical assessment. This project demonstrates strong **frontend engineering skills**, clean **UI/UX design**, and **full‑stack integration** using React and FastAPI.

The goal of the project was not only to implement functionality, but to design a **professional, aesthetically pleasing user experience** that closely resembles a real‑world product.

---

## 🎯 Project Overview

The Recipe Discovery Platform allows users to explore a large recipe dataset through an intuitive interface that supports:

* Advanced filtering
* Backend‑driven pagination
* Search‑first user experience
* Clean, modern, and creative UI

The application follows a **data‑driven architecture**, where the frontend consumes REST APIs exposed by the backend.

---

## ✨ Features

### 🔍 Search & Discovery

* Prominent hero search bar for searching recipes by title
* Discovery‑focused layout instead of table‑based UI

### 🧩 Advanced Filtering (5 Filters)

The application implements **five filters**, as required in the assessment:

1. **Recipe Title** (search)
2. **Cuisine Type**
3. **Minimum Rating**
4. **Maximum Total Cooking Time**
5. **Calories**

Filters are backend‑driven and can be combined. Pagination continues to work correctly even when filters are applied.

### 📄 Pagination

* Server‑side pagination
* Works seamlessly in both normal and filtered modes
* Prevents unnecessary data loading

### 🎨 UI / UX Design

* Modern, creative, and professional design
* Organic card layout (no rigid grids or tables)
* Aesthetic gradient background
* Glassmorphism‑inspired recipe cards
* Integrated food images for visual engagement
* Responsive and user‑friendly interface

### 🖼️ Food Images

* Curated placeholder food images based on cuisine
* Enhances visual appeal while keeping backend data clean

---

## 🧠 Technical Highlights

* Clear separation between frontend and backend
* State‑driven UI using React Hooks
* Proper handling of filter state with pagination
* RESTful API design
* Clean and maintainable code structure

---

## 🛠️ Tech Stack

### Frontend

* **React.js** (Functional Components & Hooks)
* JavaScript (ES6+)
* CSS3 (Custom styling, no UI frameworks)
* Fetch API for HTTP requests

### Backend

* **Python**
* **FastAPI**
* SQLAlchemy ORM
* SQLite Database

---

## 📁 Project Structure

```
securin/
│
├── backend/
│   ├── main.py            # FastAPI application
│   ├── models.py         # Database models
│   ├── load_data.py      # Script to load JSON data into DB
│   ├── recipes.db        # SQLite database
│   └── venv/             # Virtual environment
│
└── cve-frontend/
    ├── src/
    │   ├── App.js        # Main React component
    │   ├── App.css       # Global styling
    │   ├── services/
    │   │   └── api.js    # API service layer
    │   └── index.js
    └── package.json
```

---

## 🚀 How to Run the Project

### 1️⃣ Backend Setup

```bash
cd backend
venv\Scripts\activate
uvicorn main:app --reload
```

Backend will be available at:

```
http://127.0.0.1:8000
```

API documentation:

```
http://127.0.0.1:8000/docs
```

---

### 2️⃣ Frontend Setup

```bash
cd cve-frontend
npm install
npm start
```

Frontend will be available at:

```
http://localhost:3000
```

---

## 📌 Key Learning Outcomes

* Designing discovery‑focused user interfaces
* Managing complex UI state in React
* Handling pagination with filters correctly
* Integrating frontend with REST APIs
* Writing clean, interview‑ready code
* Making UI decisions beyond basic templates

---

## 🧪 Future Enhancements

* Recipe detail view / modal
* Skeleton loaders for better UX
* Mobile‑first optimizations
* Accessibility improvements (ARIA, keyboard navigation)

---

## 👨‍💻 Author

**Karunyan K**
Frontend / Full‑Stack Developer

---

## 📄 License

This project is created for educational and assessment purposes.

