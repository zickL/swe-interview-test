# Simple Card List Application

This is a simple web application that displays a list of products in card format, allowing users to view and delete products. It is built using React (Frontend) and Node.js/Express (Backend).

## Tech Stack

- **Frontend**: React, Material UI, Axios
- **Backend**: Node.js, Express.js

## How to Launch

### Prerequisites

- Node.js installed on your machine.

### 1. Backend Setup

1. Open a terminal and navigate to the backend directory:
   cd StarterCode/backend
2. Install dependencies:
   npm install
3. Start the backend server:
   node index.js
   
   The server will start on `http://localhost:5001`.

### 2. Frontend Setup

1. Open a new terminal and navigate to the frontend directory:
   cd StarterCode/frontend
2. Install dependencies:
   npm install
3. Start the React application:
   npm start
   
   The application will open in your browser at `http://localhost:3000`.

## Features

- **Product List**: Fetches product data from the backend API.
- **Random Images**: Each product is assigned a random image from Picsum Photos.
- **Delete Functionality**: Click the trash icon on a card to delete the product (persists to backend).
- **Responsive Design**: Cards adjust layout based on screen size.
