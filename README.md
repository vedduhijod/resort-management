# 🏝️ Ocenica Resort - Resort Management System

Ocenica Resort is a full-stack **Resort Management Website** that allows users to explore rooms, check availability, and book their stays online.  
The project is built using **Flask (Python)** for backend logic and **HTML/CSS/Bootstrap** for the frontend.

---

## ✨ Features

- **Home Page**
  - Welcome message with call-to-action
  - Guest testimonials
  - Quick navigation to bookings and gallery

- **Room Booking**
  - Select room type (Deluxe, Suite, Standard)
  - Choose check-in and check-out dates
  - Real-time availability check

- **Room Gallery**
  - Visual showcase of available rooms
  - Pricing and availability display
  - Different room categories with descriptions

- **User Authentication**
  - Sign in / Sign out functionality
  - View personal booking history (My Stays)

- **Admin Features**
  - Seed initial rooms into the database
  - Create and assign admin users
  - Manage availability

- **Responsive Design**
  - Works seamlessly on desktop and mobile

---

## 📸 Screenshots

### Home Page
![Home Page](screenshots/home.png)

### Booking Page
![Booking Page](screenshots/booking.png)

### Room Gallery
![Room Gallery](screenshots/gallery.png)

---

## 🛠️ Tech Stack

- **Backend:** Flask (Python)
- **Frontend:** HTML5, CSS3, Bootstrap
- **Database:** SQLite (default, but can be swapped with PostgreSQL/MySQL)
- **Hosting:** Localhost / Deployment ready for Heroku, Render, or AWS

---

## 🚀 Getting Started

### 1️⃣ Clone the repository
```bash
git clone https://github.com/your-username/resort-management.git
cd resort-management
````

### 2️⃣ Create and activate a virtual environment

```bash
python -m venv venv
source venv/bin/activate   # On macOS/Linux
venv\Scripts\activate      # On Windows
```

### 3️⃣ Install dependencies

```bash
pip install -r requirements.txt
```

### 4️⃣ Initialize the database

```bash
python seed_rooms.py       # Add default rooms
python make_admin.py       # Create an admin user
```

### 5️⃣ Run the application

```bash
flask run
```

By default, the app runs at:
👉 [http://127.0.0.1:5000/](http://127.0.0.1:5000/)

---

## 📂 Project Structure

```
resort-management/
│── __pycache__/          # Compiled Python files
│── instance/             # Database files (SQLite)
│── routes/               # Flask route handlers
│── static/               # CSS, JS, Images
│── templates/            # HTML templates (Jinja2)
│── venv/                 # Virtual environment
│── app.py                # Main Flask application entry
│── db.py                 # Database setup and connection
│── make_admin.py         # Script to create admin users
│── models.py             # Database models (User, Room, Booking, etc.)
│── seed_rooms.py         # Script to seed rooms into the database
│── set_admin.py          # Utility to update user roles
│── user.py               # User authentication and management
│── README.md             # Project documentation
```

---

## 📌 Future Enhancements

* Payment gateway integration
* Admin dashboard for managing bookings
* Email confirmation for reservations
* AI-based recommendation system for room selection

---

## 👨‍💻 Author

Developed by **\[Your Name]**

---

## 📝 License

This project is licensed under the MIT License.

```

---

Would you like me to also generate a **ready-to-use `requirements.txt`** for your project (with Flask, SQLAlchemy, etc.) so anyone cloning it can run instantly?
```
