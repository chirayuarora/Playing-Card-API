# Playing Card API 🎴

A simple RESTful API built with Node.js and Express to manage a deck of playing cards. This project demonstrates CRUD operations, validation, error handling, and filtering.

## Features
- Retrieve all cards
- Get a card by ID
- Add new cards with validation
- Update existing cards
- Delete cards
- Filter cards by suit or value
- Error handling for invalid requests

## Installation
1. Clone this repository:
   ```bash
   git clone https://github.com/your-username/playing-card-api.git
   cd playing-card-api
Install dependencies:

bash
Copy code
npm install
Usage
Start the server:

bash
Copy code
node index.js
Server will run at:

arduino
Copy code
http://localhost:3000
API Endpoints
GET /cards → Get all cards

GET /cards/:id → Get a card by ID

POST /cards → Add a new card

PUT /cards/:id → Update a card

DELETE /cards/:id → Delete a card

GET /cards/suit/:suit → Get cards by suit

GET /cards/value/:value → Get cards by value

Example Request
http
Copy code
POST /cards
Content-Type: application/json

{
  "suit": "Hearts",
  "value": "10"
}
Technologies
Node.js

Express.js

License
This project is open source under the MIT License.

NodeJS + Express
======================
This is a simple NodeJS + Express application. This application serves as a basic template for a web server using NodeJS for the backend, Express as the web application framework.

What does this application do?
-------------------------------
This application serves a simple web server that listens on defined port, default: `3000`.


# How to run?
You can run the application in one of the following ways:

1. Press `F5`. This will start the application in debug mode.

2. Open a terminal by going to 'View' -> 'Terminal'. Then run: 
    > `npm run dev`

This will start the application in development mode.


Via curl command:
-----------------
1. Open a terminal.
2. Type the following command: 
   > `curl http://localhost:3000`
3. Press 'Enter' to make the request.

Via Thunder Client:
-------------------
1. Click on the Thunder Client icon on the activity bar on the side. If you can't find it, you can search for 'Thunder Client' in the 'View' -> 'Extensions' menu.
2. Once Thunder Client is open, click on 'New Request'.
3. In the 'Request URL' field, enter the URL of your application (e.g., http://localhost:3000) and select the HTTP method from the dropdown menu.
5. Click on 'Send' to make the request.

Happy coding! 🙂