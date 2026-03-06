# Store API

A RESTful API for managing products in an online store.

## Features

- Create products
- Get all products
- Get single product
- Update product
- Delete product
- Filtering and sorting

## Tech Stack

- Node.js
- Express.js
- MongoDB
- Mongoose

## Installation

Clone the repo:

git clone https://github.com/yourusername/store-api.git

Install dependencies:

npm install

Create .env file:

PORT=3000
MONGO_URI=your_mongodb_connection

Run the server:

npm run dev

## API Endpoints

GET /api/v1/products  
GET /api/v1/productsStatic
POST /api/v1/products  
PATCH /api/v1/products/:id  
DELETE /api/v1/products/:id
