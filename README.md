# Chai Website ☕  

A Django-based web application built as a learning project, inspired by Hitesh Choudhary's Django YouTube course.  
This project demonstrates the fundamentals of Django including routing, templates, models, and the admin panel.

---

## 🚀 Features

- Dynamic routing and views using Django
- Template rendering with HTML & CSS
- Database integration for managing Chai items
- Django Admin panel for backend data management
- SQLite database (default Django database)

---

## 🛠️ Tech Stack

- **Backend:** Python, Django  
- **Frontend:** HTML, CSS  
- **Database:** SQLite  

---

## 📂 Project Structure


chai-website/
│── chai/ # Main app
│── templates/ # HTML Templates
│── static/ # CSS/Static files
│── db.sqlite3 # Default database
│── manage.py
│── requirements.txt # (Optional)


---

## ⚙️ Local Setup & Installation

### 1️⃣ Clone the Repository

- git clone https://github.com/yourusername/chai-website.git
- cd chai-website

### 2️⃣ Create & Activate Virtual Environment
- python -m venv venv

# On Windows
- venv\Scripts\activate

# On macOS/Linux
- source venv/bin/activate

### 3️⃣ Install Dependencies

- pip install -r requirements.txt


### 4️⃣ Apply Migrations
- python manage.py makemigrations
- python manage.py migrate

### 5️⃣ Create Superuser (Optional – For Admin Access)
- python manage.py createsuperuser

### 6️⃣ Run Development Server
- python manage.py runserver

- Now open your browser and visit:

- http://127.0.0.1:8000/chai

- For admin panel:

- http://127.0.0.1:8000/admin/

## 📚 Learning Source

This project was built while following the Django series by Hitesh Choudhary on YouTube.

## 🤝 Contributing

This is a learning project, but suggestions and improvements are welcome!

## 📄 License

This project is open-source and available under the MIT License.