# RESTFUL-API-DEVELOPMENT

# CODTECH Internship – Task 2
# RESTful API Development for Library / Inventory System
# 📌 Internship Details

# 📖 Project Overview

This project involves designing and developing a RESTful API for a Library / Inventory Management System.
The API allows users to Create, Read, Update, and Delete (CRUD) resources such as books/items using standard HTTP methods.
The system follows REST principles, ensuring scalability, maintainability, and ease of integration with frontend or mobile applications.

# 🎯 Objectives
Design a RESTful API following industry standards
Implement full CRUD operations
Use proper HTTP methods and status codes
Structure the project for scalability and readability
Provide clear API documentation

# 🛠️ Technologies Used
(Modify based on what you used)
Backend Language: Python
Framework: Flask
API Type: REST
Data Format: JSON
Tools: Postman (for API testing)

 # ✨ Features
RESTful API architecture
CRUD operations for library/inventory items
JSON-based request and response handling
Proper HTTP status codes
Modular and readable code structure
Easy to extend with database integration

# 📂 Project Structure
Library-REST-API/
│
├── app.py               # Main application file
├── routes/
│   └── items.py         # API routes
├── models/
│   └── item.py          # Data model
├── requirements.txt     # Dependencies
└── README.md            # Documentation

# 🔁 API Endpoints
Base URL
http://127.0.0.1:5000

Create a New Item
POST /items

Request Body (JSON):

{
  "name": "Python Book",
  "author": "Guido van Rossum",
  "quantity": 5
}

Get All Items
GET /items

Get Item by ID
GET /items/<id>

Update an Item
PUT /items/<id>


Request Body (JSON):

{
  "quantity": 10
}

Delete an Item
DELETE /items/<id>



# 🧪 Testing
API tested using Postman
Verified CRUD functionality
Checked proper HTTP responses:
200 OK
201 Created
404 Not Found
400 Bad Request

# 📌 Key Learnings
RESTful API design principles
CRUD operations implementation
HTTP methods and status codes
JSON request and response handling
Backend project structuring

# 🏁 Conclusion
This project successfully fulfills CODTECH Internship Task – 2 by delivering a fully functional RESTful API for a library/inventory system.
The API demonstrates backend development fundamentals and follows best practices required for real-world applications.
