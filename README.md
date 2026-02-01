A pure React.js CRUD application built using Create React App, React Router, Axios, and Bootstrap.
This project demonstrates how to perform Create, Read, Update, and Delete (CRUD) operations by consuming a REST API.

 Features

Create new records

View list of records

Update existing records

Delete records

Search records by title

Client-side routing using React Router

API communication using Axios

Responsive UI using Bootstrap

 Application Overview

In this application:

Each item (Tutorial) contains:

id

title

description

published status

Users can:

Add a new tutorial

Edit tutorial details

Delete a tutorial

Search tutorials by title

 Tech Stack

React JS (Create React App)

JavaScript (ES6+)

React Router DOM

Axios

Bootstrap

npm (no yarn used)

📁 Project Structure
src/
 ├── components/
 │    ├── add-tutorial.component.js
 │    ├── tutorial.component.js
 │    └── tutorials-list.component.js
 ├── services/
 │    └── tutorial.service.js
 ├── App.js
 └── index.js


components/ → UI components

services/ → API calls (separated from UI logic)

▶️ Getting Started
1️⃣ Clone the repository
git clone <your-repo-url>
cd react-crud-app

2️⃣ Install dependencies
npm install


⚠️ This project uses npm only. Yarn is not required.

3️⃣ Start the application
npm start


The app will run at:



 Environment Configuration

Create a .env file in the root directory:

PORT=8081

 Key Learning Outcomes

Understanding component-based architecture in React

Using React Router for navigation

Managing API calls using Axios

Separating concerns using service files

Building scalable CRUD applications

📌 Notes

This project was bootstrapped with Create React App

Designed as a practice + portfolio project

Structure follows real-world frontend application standards

 Author

Varsha G.P
Frontend Developer (React.js)


