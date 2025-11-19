Online College Enquiry Chatbot

This project is a simple College Enquiry Chatbot that helps students and parents get quick information related to college details like courses, admissions, facilities, fees, hostel, etc.
It is built using Python (Flask) for backend and HTML/CSS for the frontend.
The chatbot replies to user queries using predefined responses stored in a JSON file.

Features

-User login & registration
-Forgot and reset password pages
-Chatbot interface to ask college-related questions
-Clean UI using HTML templates
-Stores user activity in a database
-Static images for homepage UI
-Simple and lightweight project – easy to understand

Technologies Used
-Frontend
-HTML
-CSS
-Basic JS (only for form/UI handling)

Backend
-Python
-Flask
-SQLite database

📁 Project Structure
📦 Online College Enquiry Chatbot
 ┣ 📂 static/  
 ┃ ┣ home1.jpeg  
 ┃ ┣ home2.jpeg  
 ┃ ┣ home3.jpeg  
 ┃ ┣ homel.jpeg  
 ┃ ┗ homel1.jpeg  
 ┣ 📂 templates/  
 ┃ ┣ index.html  
 ┃ ┣ chat.html  
 ┃ ┣ login.html  
 ┃ ┣ register.html  
 ┃ ┣ forgot.html  
 ┃ ┣ reset_password.html  
 ┃ ┗ login_activities.html  
 ┣ 📂 instance/  
 ┃ ┗ college_enquiry.db  
 ┣ bot.py  
 ┣ responses.json.json (ignored in git)  
 ┗ README.md

 How the Chatbot Works

-User types a question
-Backend reads the input
-The script checks matching keywords in the responses.json file
-Sends the appropriate answer back to the user
-If no match is found → shows a default reply

How to Run the Project

1.Install dependencies:

pip install flask


2.Run the application:

python bot.py


3.Open the browser and go to:

http://127.0.0.1:5000
